---
title: "De DPAPI à l'App-Bound Encryption : comment on extrayait les cookies et mots de passe des navigateurs"
icon: "fas fa-cookie-bite"
order: 1
---

# Le coffre-fort avait une porte vitrée : de DPAPI à l'App-Bound Encryption

**Public :** hackers, pentesters certifiés, débutants motivés. Chaque étape donne ce qu'il faut pour reproduire, ce qu'on doit observer, et quoi faire si ça échoue.
**Labo :** VM Windows 11, Chrome 144, Edge 158, Firefox, outils standards (PowerShell, sqlite3, Go/Python).
**Portée :** recherche personnelle sur mon propre labo. Ne lance rien de tout ça ailleurs que sur des machines que tu possèdes ou pour lesquelles tu as une autorisation écrite.

En bidouillant mon propre outil de collecte, je me suis posé une question bête : *pourquoi j'arrive encore à lire les cookies de mon navigateur alors qu'il annonce les protéger ?* La réponse tient en une image : le coffre-fort était fermé, mais la porte était en verre. Cet article raconte comment fonctionnait l'ancienne extraction, pourquoi Chrome a fini par la fermer, et où ça casse aujourd'hui.

---

## TL;DR

- Les navigateurs Chromium stockent cookies et mots de passe dans SQLite, chiffrés avec des clés protégées par DPAPI puis, depuis Chrome 127+, par l'**App-Bound Encryption (ABE)**.
- En dessous de l'ABE, n'importe quel programme tournant sous ton utilisateur pouvait appeler `CryptUnprotectData` et tout lire : c'est exactement la porte vitrée.
- L'ABE ajoute un service COM d'élévation qui vérifie **qui** l'appelle. On la contourne soit avec plus de privilèges (SYSTEM), soit en exécutant l'appel **dans** le navigateur.
- Cet article couvre l'ancienne voie. Le suivant couvre Edge, où cette voie s'est cassée.

---

## Le vocabulaire, en 30 secondes

| Terme | Ce qu'il faut en retenir |
|---|---|
| **DPAPI** | API Windows (`CryptProtectData` / `CryptUnprotectData`) qui chiffre des données avec les secrets de l'utilisateur (ou de la machine). Tout code tournant sous le même utilisateur peut l'appeler : c'est la base de l'ancien modèle. |
| **AES-CBC / AES-GCM** | CBC = ancien mode (v10/v11), IV fixe, padding PKCS#7. GCM = mode authentifié (v20), nonce de 12 octets + tag de 16 : si le tag ne colle pas, le déchiffrement est faux, pas juste illisible. |
| **BSTR** | Type de chaîne COM : un pointeur vers le buffer, avec la longueur stockée juste avant. Il peut porter des octets binaires (d'où `SysAllocStringByteLen`). |
| **COM / CLSID / IID** | Un objet COM s'active par son CLSID (la classe) et rend un pointeur d'interface identifié par un IID. Deux navigateurs peuvent partager la même interface avec des CLSID différents. |
| **vtable** | Table de pointeurs de fonctions d'un objet COM. Chaque méthode est à un index fixe ; ce n'est pas documenté, donc on l'inspecte (typelib, debugger). |
| **PEB** | Structure du processus qui contient, entre autres, le chemin de l'exécutable et la ligne de commande. Lisible en userland, souvent utilisé pour lister les processus. |
| **ABE** | App-Bound Encryption : la clé maîtresse n'est plus déchiffrable directement, il faut passer par un service COM qui valide l'appelant. |

---

## 0. Prérequis du labo

| Élément | Version testée |
|---|---|
| OS | Windows 11 (VM) |
| Chrome | 144.x |
| Edge | 158.0.4370.45 |
| Brave | selon install |
| Outils | PowerShell, `sqlite3`, Go 1.24, Python 3 |

Tout ce qui suit se fait **en contexte utilisateur**, sauf mention explicite. C'est important : si une étape exige l'admin, l'article le dit.

---

## 1. Où le navigateur cache ses secrets

Un profil Chromium contient plusieurs bases SQLite :

```
%LOCALAPPDATA%\Google\Chrome\User Data\Default\
├── Network\Cookies -> table cookies (host_key, name, encrypted_value)
├── Login Data -> table logins (origin_url, username_value, password_value)
├── Web Data -> cartes bancaires, autofill
└── ...
%LOCALAPPDATA%\Google\Chrome\User Data\Local State -> clé maîtresse (JSON)
```

Deux choses à retenir :

1. Le **chiffrement des valeurs** est dans les bases (colonnes `encrypted_value`, `password_value`).
2. La **clé** qui déchiffre est dans `Local State`, sous `os_crypt`.

Firefox est à part : `logins.json` + `key4.db` (NSS), et les cookies ne sont pas chiffrés de la même façon.

---

## 2. v10 / v11 : l'époque bénie de DPAPI

Avant Chrome 127, `Local State` contient :

```json
"os_crypt": {
 "encrypted_key": "RFBBUEkBAAAA0Iyd3wEV0R…"
}
```

- La chaîne est en base64 et commence par `DPAPI` (en clair après décodage).
- On retire ces 5 octets, puis on appelle `CryptUnprotectData` : DPAPI rend une clé AES de 32 octets (Chrome 80+) protégée par les identifiants de **l'utilisateur connecté**.

Déchiffrement d'une valeur `v10`/`v11` :

```python
# blob = encrypted_value
assert blob[:3] in (b"v10", b"v11")
iv, ct = b" " * 16, blob[3:] # IV fixe : 16 espaces
plain = AES.new(key, AES.MODE_CBC, iv).decrypt(ct)
plain = plain[:-plain[-1]] # padding PKCS#7
```

> **Note IV.** L'IV de 16 espaces (`b" " * 16`) est celui qu'utilise Chromium. Certaines implémentations tierces utilisent 16 octets nuls (`b"\x00" * 16`) : si le déchiffrement échoue, teste les deux IV avant de douter de la clé.

Détail qui compte : pour un **cookie**, le plaintext commence par 32 octets avant la valeur réelle. Ces 32 octets sont le SHA-256 du `host_key`. Il faut donc les retirer. Pour un **mot de passe**, il n'y a pas de préfixe : tout le plaintext est le secret.

> **Anecdote.** La première fois, j'ai déchiffré un cookie et j'ai vu du binaire incompréhensible avant la valeur. J'ai d'abord cru à un mauvais de la clé ou à un mauvais IV, et j'ai re-testé dix variantes. En comparant plusieurs cookies du même site, les 32 premiers octets étaient identiques, et pour deux hosts différents ils changeaient : c'était bien le hash du host, pas du padding aléatoire ni un IV. Depuis, je vérifie toujours ce préfixe avant de conclure qu'un déchiffrement est faux.

C'est cette étape qui a rendu les infostealers triviaux pendant des années : un simple processus au même niveau de privilège pouvait tout lire.

---

## 3. Firefox : le cousin NSS

Firefox stocke les mots de passe dans `logins.json`, chiffrés avec une clé NSS dans `key4.db`. Les cookies, eux, sont en clair dans `cookies.sqlite`.

La démarche est classique : récupérer `key4.db` + `logins.json`, retrouver la clé NSS (master password éventuel), déchiffrer. C'est un autre sujet, mais garde-le en tête pour le tableau de fin.

---

## 4. L'ABE : Chrome 127 ferme la porte

Google introduit l'**App-Bound Encryption** : la clé n'est plus protégée seulement par toi, mais par un service qui vérifie l'identité de l'appelant.

Le blob dans `Local State` change de forme :

```
os_crypt.app_bound_encrypted_key = "APPB" + base64( DPAPI_SYSTEM( DPAPI_USER( validation_data || clé ) ) )
```

L'ordre se lit de l'extérieur vers l'intérieur : quand le service reçoit le blob, il défait d'abord la couche machine/SYSTEM, puis impersonne l'appelant pour défaire la couche utilisateur. Ne l'inverse pas dans ton code : SYSTEM d'abord, user ensuite.

Lecture de la chaîne, en pratique :

1. base64-décoder la valeur ;
2. vérifier le préfixe `APPB` et le retirer ;
3. envoyer le reste à `IElevator::DecryptData(BSTR in, BSTR* out, DWORD* last_error)`.

Le service d'élévation (`elevation_service.exe`, souvent en SYSTEM) fait alors :
- une première DPAPI (contexte machine/SYSTEM) ;
- une seconde DPAPI (contexte utilisateur, par impersonation) ;
- puis il **valide** que le chemin de l'appelant est bien celui du navigateur (`MaybeTrimProcessPath`, cf. `chrome/elevation_service/caller_validation.cc`).

Si la validation échoue : `0x8004B016` (`kValidationDidNotPass`) ou `E_NOINTERFACE` selon l'étape.

---

## 5. Trois façons de forcer la porte

Trois familles, dans l'ordre historique.

### 5.a Plus de privilèges : SYSTEM

Puisque l'outer DPAPI est machine-scope, un token SYSTEM suffit à déballer la clé. En pentest autorisé : tâche planifiée ou service qui relance un helper en SYSTEM. C'est bruyant (nouveau process, service, tâche), mais déterministe.

### 5.b Le binaire dans l'arborescence du navigateur

La validation compare des chemins normalisés. En copiant **ton propre binaire** (l'outil qui fait l'appel COM, pas `chrome.exe`) dans `...\Google\Chrome\Temp\` (ou équivalent), le chemin normalisé correspond à celui du navigateur : `MaybeTrimProcessPath` retire le nom de l'exe et le composant `Temp`, donc on retombe sur la racine d'installation attendue, et `DecryptData` accepte. C'est ce qui a marché pour Chrome dans mon labo.

```text
[+] co_create ok
[+] decrypt ok
[+] slot 5
[+] key_len 32
```

### 5.c Les slots de vtable par navigateur

L'interface COM n'est pas la même partout. Les index utiles de `DecryptData` :

| Navigateur | CLSID du service | IID principal | Slot |
|---|---|---|---|
| Chrome | `{708860E0-F641-4611-8895-7D867DD3675B}` | v2 `{1BF5208B-295F-4992-B5F4-3A9BB6494838}` | 5 |
| Edge | `{1FCBE96C-1697-43AF-9140-2897C7C69767}` | IElevator3Edge `{12B23868-6DCD-4D1A-AD4C-65B0285201FC}` | 8 |
| Brave | `{576B31AF-6369-4B6B-8560-E4B203A97A8B}` | `{F396861E-0C8E-4C71-8256-2FAE6D759C9E}` | 5 |

Piège classique : lire la vtable **via le pointeur** de vtable. `*(*[N]uintptr)(obj)` donne le pointeur, pas la table : un cran de décalage et on appelle `EncryptData` au lieu de `DecryptData` (crash `0xc0000005`).

> **Anecdote.** C'est exactement le bug qui m'a coûté une nuit. Le crash arrivait au même endroit, j'avais vérifié le CLSID, l'IID, l'alignement de la pile… et le problème était un déréférencement manquant. Depuis je logue `vt[slot]` (l'adresse résolue) avant chaque appel, on voit tout de suite si on tape à côté.

Appel générique en Go :

```go
vt := *(**[16]uintptr)(obj) // d'abord le pointeur de vtable
hr, _, _ := syscall.SyscallN(vt[slot],
 uintptr(obj), uintptr(inBstr), uintptr(unsafe.Pointer(&outBstr)), uintptr(unsafe.Pointer(&lastErr)))
```

---

## 6. Par navigateur

| Navigateur | Cookies | Logins | Clé ABE | Remarques |
|---|---|---|---|---|
| Chrome | v20 | v20 | IElevator v2, slot 5 | Copie dans `Chrome\Temp\` suffit ; en non-admin c'est bloqué |
| Edge | v20 | v20 | IElevator3Edge, slot 8 | Validation plus stricte : l'injection devient nécessaire (article suivant) |
| Brave | v20 | v20 | IElevator Brave, slot 5 | Même famille que Chrome |
| Firefox | clair (`cookies.sqlite`) | NSS (`key4.db`) | n/a | `key4.db` + master password |
| Opera/Vivaldi | v20 | v20 | service propre | Non couverts par mon outillage actuel |

---

## 7. Pourquoi Edge a tout cassé

Sur Edge 158, avec le binaire posé dans `Edge\Temp\`, dans `Edge\Application\<version>\`, et même avec le CLSID et l'IID corrects :

```text
CoCreateInstance ok
DecryptData -> 0x8004B016 (last_error=5)
```

`last_error=5` = accès refusé. Le chemin de l'appelant n'est plus jugé légitime, même copié dans l'arborescence. C'est là que l'ancienne technique s'arrête pour Edge, et c'est le sujet du prochain article : exécuter l'appel **à l'intérieur** d'un vrai `msedge.exe`.

> **Anecdote.** J'ai refusé d'y croire pendant un moment : j'ai re-copié le binaire dans `Edge\Temp\`, dans `Edge\Application\158.0.4370.45\`, j'ai essayé les quatre IIDs de la famille, j'ai même testé depuis `Chrome\Temp\` « pour voir ». Toujours `0x8004B016`. Le déclic est venu de l'article de référence (52pojie / xaitax) qui disait en substance : Edge vérifie l'appelant, pas seulement le dossier. À partir de là, la seule voie propre était l'injection.

---

## 8. Dépannage

| Symptôme | Cause probable | Correctif |
|---|---|---|
| `0xA007` / `0x8004A007` | validation de chemin échouée | exécuter depuis l'arborescence du navigateur, ou depuis le navigateur |
| `0x8004B016` | validation de l'appelant | même chose ; Edge exige l'injection |
| `E_NOINTERFACE` | mauvais IID pour la version | dumper la typelib de `elevation_service.exe`, tester plusieurs IIDs |
| Crash `0xc0000005` | vtable lue à l'envers | déréférencer le pointeur de vtable |
| Clé vide pour Chrome non-admin | copie dans `Program Files` refusée | contexte admin, ou injection dans `chrome.exe` |

---

## 9. Ce que j'en retiens

- DPAPI n'a jamais été une barrière contre du code tournant sous le même utilisateur.
- L'ABE déplace le curseur : il faut désormais soit plus de privilèges, soit une injection de code.
- La validation par chemin est un choix assumé de Google (documenté comme non-goal face à un attaquant déterminé).
- Le vrai signal de détection, pour un défenseur, n'est pas l'appel `DecryptData` : c'est le chemin d'injection et l'élévation.

Et la question qui m'a amené au prochain article : quand le navigateur refuse même de vous parler alors que vous êtes dans son propre dossier, est-ce qu'on monte en privilèges, ou est-ce qu'on entre dans le processus ? Ma réponse a été : les deux, mais pas pour les mêmes navigateurs.

La suite : *Edge a dit non : injecter une DLL dans msedge.exe pour récupérer sa clé App-Bound*.

---

## Références

- Google Security Blog, [*Improving the security of Chrome cookies on Windows*](https://security.googleblog.com/2024/07/improving-security-of-chrome-cookies-on.html), juillet 2024.

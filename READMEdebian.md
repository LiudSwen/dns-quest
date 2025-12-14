# Quête DNS — Debian (Bind9)

Cette quête consiste à déployer un serveur DNS sous Debian Server pour permettre la résolution de noms (directe et inverse) sur un réseau local.

## Ce qui était demandé
- Installer le rôle **DNS Server**
- Créer une zone DNS directe : **wilders.lan**
- Créer une zone DNS indirecte (reverse lookup)
- Créer un enregistrement **A** et un **CNAME** pour le serveur DNS (ex : `dns.wilders.lan`)
- Vérifier depuis un client :
  - ping vers les **2 noms** du serveur
  - `nslookup` vers le serveur DNS

## Captures (dans `/resources/debian`)

### 1) Configuration des options Bind9
![Rôle DNS](ressources/debian/01-bind-options-config.png)

### 2) Vérification de la zone directe `wilders.lan`
![Zone directe](ressources/debian/02-checkzone-forward-ok.png.png)

### 3) Résolution directe (enregistrement A)
![Zone indirecte](ressources/debian/03-dig-A-ok.png)

### 4) Résolution de l’alias (CNAME)
![A et CNAME](ressources/debian/04-dig-cname-ok.png)

### 5) Résolution inverse (PTR)
![Tests client](ressources/debian/05-dig-ptr-ok.png)

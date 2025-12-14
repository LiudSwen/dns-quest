# Quête DNS — Windows Server

Cette quête consiste à déployer un serveur DNS sous Windows Server pour permettre la résolution de noms (directe et inverse) sur un réseau local.

## Ce qui était demandé
- Installer le rôle **DNS Server**
- Créer une zone DNS directe : **wilders.lan**
- Créer une zone DNS indirecte (reverse lookup)
- Créer un enregistrement **A** et un **CNAME** pour le serveur DNS (ex : `dns.wilders.lan`)
- Vérifier depuis un client :
  - ping vers les **2 noms** du serveur
  - `nslookup` vers le serveur DNS

## Captures (dans `/resources/windows`)

### 1) Rôle DNS installé
![Rôle DNS](ressources/windows/01-dns-role-installed.png)

### 2) Zone directe `wilders.lan`
![Zone directe](ressources/windows/02-dns-forward-zone.png)

### 3) Zone indirecte (reverse lookup)
![Zone indirecte](ressources/windows/03-dns-reverse-zone.png)

### 4) Enregistrements A + CNAME dans `wilders.lan`
![A et CNAME](ressources/windows/04-dns-records.png)

### 5) Tests côté client (ping + nslookup)
![Tests client](ressources/windows/05-client-dns-tests.png)

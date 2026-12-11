# Administration de deux hôtes ESXi : DNS, permissions, snapshots et transfert de VM

Laboratoire d'administration de deux hôtes VMware ESXi 8.0 autonomes, puis de leur intégration à vCenter. Il couvre l'accès par nom DNS, la délégation de droits au moindre privilège, le cycle de vie des snapshots et le déplacement manuel d'une machine virtuelle d'un hôte à l'autre par SSH, sans stockage partagé.

## Objectifs

- Configurer le réseau de management des deux hôtes et identifier le port VMkernel et le port group associés.
- Fournir une résolution directe et inverse avec un serveur DNS BIND9 interne (`lab.local`).
- Créer un compte technicien et un compte client avec des rôles personnalisés.
- Créer, parcourir, restaurer et supprimer des snapshots.
- Copier les fichiers d'une VM par `scp` et l'enregistrer sur l'hôte de destination.
- Ajouter les hôtes à vCenter et recréer la délégation de droits dans son propre modèle d'autorisations.

## Prérequis

- Une station VMware Workstation (ou équivalent) avec un réseau NAT, ici `VMnet8` en `192.168.73.0/24`.
- Deux machines virtuelles ESXi 8.0.3 (4 Gio de mémoire chacune) avec un datastore local.
- Un serveur DNS BIND9 (conteneur Docker) joignable depuis l'ensemble du réseau.
- Une VM Debian 12 (DietPi) servant de machine cliente, avec VMware Tools (`open-vm-tools`) et un petit service web.
- Une appliance vCenter Server Appliance 8.0.3 pour la partie finale. L'hôte ESXi gratuit ne peut pas être géré par vCenter : le laboratoire utilise le mode d'évaluation.
- Un poste d'administration Windows avec PowerShell, un navigateur et un client SSH.

## Architecture

![Topologie du laboratoire](images/001-topologie.png)

| Élément | Nom DNS | Adresse | Rôle |
|---|---|---|---|
| Poste d'administration | n/a | 192.168.73.1 | Gestion, tests |
| Passerelle NAT | n/a | 192.168.73.2 | Accès Internet |
| dns01 | dns01.lab.local | 192.168.73.163 | Serveur DNS BIND9 |
| vCenter | vcenter.lab.local | 192.168.73.13 | VCSA 8.0.3 |
| esxi01 | esxi01.lab.local | 192.168.73.11 | Hôte source |
| esxi02 | esxi02.lab.local | 192.168.73.12 | Hôte de destination |
| client01 | client01.lab.local | 192.168.73.101 | VM du client |

## 1. Réseau de management des hôtes

Chaque hôte reçoit une adresse IPv4 statique, un masque, une passerelle, un serveur DNS et un nom d'hôte unique. L'écran de la console DCUI indique l'URL de gestion de chaque hôte.

![Console de esxi01](images/002-esxi01-console.png)

![Console de esxi02](images/003-esxi02-console.png)

Le port VMkernel de management est `vmk0`. Il est rattaché au port group **Management Network**, lui-même porté par le commutateur standard `vSwitch0` et l'adaptateur physique `vmnic0`. Le VLAN ID du port group reste à 0.

![Management Network sur esxi01](images/004-esxi01-management-network.png)

![Management Network sur esxi02](images/005-esxi02-management-network.png)

Le laboratoire ne dispose pas de commutateur physique : tout transite par `VMnet8`, d'où l'absence de VLAN. En production, le management serait placé dans un VLAN dédié (par exemple le VLAN 10) défini sur le port group Management Network, avec un lien trunk vers le commutateur physique et les VM des clients dans d'autres VLAN.

Depuis le poste d'administration, les deux adresses répondent au ping et les interfaces HTTPS (ESXi Host Client) s'ouvrent.

![Ping des deux hôtes](images/006-ping-hotes.png)

![Host Client esxi01](images/007-login-esxi01.png)

![Host Client esxi02](images/008-login-esxi02.png)

## 2. DNS interne

### Serveur BIND9

Le serveur DNS tourne dans un conteneur Docker (image `ubuntu/bind9`), sur les ports 53 en UDP et en TCP. Sa configuration est montée depuis un dossier local (`~/bind`).

![Lancement du conteneur BIND9](images/010-bind-conteneur.png)

`named.conf` déclare deux zones maîtres : `lab.local` et la zone inverse `73.168.192.in-addr.arpa`. Les requêtes récursives sont limitées au réseau `192.168.73.0/24` et transmises à la passerelle NAT (`192.168.73.2`).

La zone directe contient les enregistrements A de `dns01`, `esxi01`, `esxi02`, `vcenter` et `client01`. La zone inverse contient les PTR de `dns01` et des deux hôtes ESXi.

![Fichiers de zone et named.conf](images/009-bind-zones.png)

### Utilisation du serveur par le poste d'administration

Le serveur DNS préféré de la carte `VMnet8` du poste d'administration est réglé sur `192.168.73.163`.

![DNS de la carte VMnet8](images/012-dns-carte-vmnet8.png)

### Validation

`nslookup` interroge explicitement `dns01` : résolution directe des trois noms, puis résolution inverse des deux hôtes.

![Résolution directe et inverse](images/011-nslookup-ip.png)

![Résolution des hôtes](images/013-nslookup-noms.png)

L'accès aux interfaces se fait ensuite par nom. Le navigateur signale un certificat non approuvé (`ERR_CERT_AUTHORITY_INVALID`), ce qui est attendu avec les certificats auto-signés d'ESXi et ne traduit pas un problème de DNS.

![Alerte de certificat sur esxi02.lab.local](images/014-certificat-esxi02.png)

![Alerte de certificat sur esxi01.lab.local](images/015-certificat-esxi01.png)

### Service de la VM client

Sur `client01`, VMware Tools (`open-vm-tools`) et un serveur `lighttpd` sont actifs.

![Services de client01](images/016-client01-services.png)

La page est atteinte par `http://client01.lab.local`.

![Page web de client01](images/017-client01-web.png)

## 3. Comptes, rôles et permissions

Deux comptes locaux sont créés sur esxi01, sans accès au shell : `tech1` et `client1`.

![Utilisateurs locaux](images/018-utilisateurs-esxi.png)

### Rôle Client-VM

Le rôle ne contient que des privilèges de la catégorie `VirtualMachine.Interact` : alimentation de la VM et interaction avec la console.

![Rôle Client-VM, catégorie Interact](images/019-role-client-vm-interact.png)

![Rôle Client-VM, catégories](images/020-role-client-vm-categorie.png)

### Rôle Technicien-N1

Le rôle reçoit la lecture système (`System` : Anonymous, View, Read), les privilèges d'interaction et d'alimentation sur les VM (PowerOn, PowerOff, Suspend, Reset, console), ainsi que la gestion de l'état (`State`), nécessaire aux snapshots. Il ne contient aucun privilège de réseau, de gestion des comptes ou de sécurité de l'hôte.

![Technicien-N1, lecture système](images/021-role-technicien-system.png)

![Technicien-N1, catégorie Interact](images/022-role-technicien-interact.png)

![Technicien-N1, privilèges d'alimentation](images/023-role-technicien-power.png)

### Attribution des permissions

| Compte | Rôle | Portée | Autorisé | Interdit |
|---|---|---|---|---|
| tech1 | Technicien-N1 | Hôte, avec propagation | Alimentation, console, snapshots | Réseau, utilisateurs, rôles |
| client1 | Client-VM (plus Read-only sur l'hôte, sans propagation) | VM `client01` | Console, alimentation | Modification de la VM, snapshots, autres VM |

![Permission de client1 sur client01](images/024-permission-client01.png)

![Permission de tech1 sur l'hôte](images/025-permission-hote-tech1.png)

### Preuve des droits

La session root est fermée, puis chaque compte ouvre sa propre session. Avec `client1`, le menu contextuel de la VM ne propose que l'alimentation et la console, les autres actions sont grisées.

![Menu restreint de client1](images/026-client1-menu-restreint.png)

Avec `tech1`, la création d'un port group `TEST` échoue pour défaut d'autorisation, ce qui confirme qu'aucun droit sur le réseau n'a été accordé.

![Échec de la création d'un port group par tech1](images/027-tech1-echec-groupe-ports.png)

| Action | root | Technicien N1 | Client VM |
|---|---|---|---|
| Voir toutes les VM | Oui | Oui | Non |
| Console et alimentation | Oui | Oui | Sa VM seulement |
| Créer ou supprimer une VM | Oui | Non | Non |
| Modifier CPU / RAM | Oui | Non | Non |
| Gérer réseau et comptes | Oui | Non | Non |
| Créer ou supprimer un snapshot | Oui | Selon le rôle | Non |

## 4. Snapshots

Un fichier témoin est créé dans `client01`.

```bash
echo "TEMOIN-ORIGINAL $(date)" > /home/toto/temoin.txt
cat /home/toto/temoin.txt
```

Le snapshot `Avant_modification` est pris sans la mémoire de la VM (seul l'état du disque compte ici : c'est plus rapide et plus léger, et un retour redémarre la VM depuis le disque), avec l'option de mise au repos du système de fichiers invité cochée, puisque VMware Tools est installé et rend l'état disque cohérent.

![Snapshot Avant_modification](images/028-snapshot-avant.png)

Le fichier est ensuite modifié, puis un second snapshot, `Apres_modification`, est pris.

![Fichier témoin modifié](images/029-temoin-modifie.png)

![Snapshot Apres_modification](images/030-snapshot-apres.png)

L'arborescence montre la relation parent-enfant : `Apres_modification` est l'enfant de `Avant_modification`, car il a été pris à partir de cet état. Chaque snapshot fige le disque courant, qui devient en lecture seule, et les écritures suivantes vont dans un disque delta. Le delta d'un snapshot dépend donc du précédent, qui dépend du disque de base. « Vous êtes ici » représente l'état courant, un delta supplémentaire au-dessus du dernier snapshot.

![Arbre des snapshots](images/031-arbre-snapshots.png)

Le retour à `Avant_modification` demande confirmation, puisque l'état non enregistré est perdu.

![Confirmation de restauration](images/032-restauration-confirmation.png)

![Restauration en cours](images/033-restauration-en-cours.png)

Le fichier témoin retrouve son contenu d'origine.

![Fichier témoin restauré](images/034-temoin-restaure.png)

La suppression des snapshots déclenche la consolidation. La VM continue de fonctionner et le navigateur de banque de données ne montre plus de disque delta.

![Snapshots supprimés](images/035-snapshots-supprimes.png)

![Fichiers de la VM après consolidation](images/036-explorateur-datastore.png)

## 5. Transfert manuel de client01 par SSH

Le transfert se fait à partir des fichiers de la VM, sans vCenter, sans stockage partagé et sans export OVF.

### Préparation

Le service SSH est activé sur les deux hôtes, et la règle de pare-feu `sshClient` est ouverte pour permettre à esxi01 de joindre esxi02.

```bash
esxcli network firewall ruleset set -r sshClient -e true
esxcli network firewall ruleset list | grep -i ssh
```

![Port 22 joignable sur les deux hôtes](images/037-test-ssh-port22.png)

![Règle de pare-feu sshClient](images/040-regle-pare-feu-ssh.png)

La VM est arrêtée proprement et ne possède plus de snapshot. Son dossier se trouve sous `/vmfs/volumes/vm/client01/` : fichier de configuration `.vmx`, descripteur `.vmdk`, disque `-flat.vmdk` (8 Gio), `.nvram` et `.vmsd`.

![Dossier de la VM sur esxi01](images/038-dossier-vm-source.png)

Sur esxi02, un dossier de destination distinct est créé dans le datastore.

```bash
mkdir /vmfs/volumes/vm/client01_moved
```

![Connexion SSH à esxi02 et création du dossier](images/039-ssh-esxi02-dossier.png)

### Copie

La copie utilise `scp` depuis esxi01 vers esxi02. Le disque `-flat.vmdk` représente l'essentiel du transfert, à environ 47 Mio/s. Le descripteur n'est jamais copié seul.

```bash
scp client01.vmx client01.vmdk client01-flat.vmdk client01.nvram client01.vmsd \
    root@esxi02.lab.local:/vmfs/volumes/vm/client01_moved/
```

![Début du transfert](images/041-scp-progression.png)

![Fin du transfert](images/042-scp-fin.png)

Les tailles sont comparées sur les deux hôtes : le fichier `-flat.vmdk` fait 8 589 934 592 octets de chaque côté.

![Fichiers sur esxi01](images/043-verification-source.png)

![Fichiers sur esxi02](images/044-verification-destination.png)

### Enregistrement et démarrage

La VM est enregistrée dans l'inventaire d'esxi02 à partir de son fichier `.vmx` (`vim-cmd solo/registervm` ou l'interface Web). `vim-cmd vmsvc/getallvms` la liste ensuite avec son chemin `client01_moved`.

![Navigateur de banque de données sur esxi02](images/045-explorateur-destination.png)

![Inventaire de esxi02](images/046-enregistrement-vm.png)

![Paramètres de la VM](images/047-modifier-parametres-vm.png)

Au premier démarrage, ESXi demande si la VM a été déplacée ou copiée. La réponse est **Je l'ai déplacé** : l'UUID et l'adresse MAC sont conservés, donc l'identité et l'adresse `.101` restent identiques, et la VM d'origine ne tourne plus. « Je l'ai copiée » aurait généré un nouvel UUID et une nouvelle MAC, utile lorsque les deux copies doivent coexister. Deux VM avec la même MAC sur le même réseau provoqueraient des conflits.

![Question déplacé ou copié](images/048-question-deplace-copie.png)

### Validation

La VM démarre sur esxi02 avec la même adresse. VMware Tools est installé et en cours d'exécution, le ping, la connexion SSH et la résolution DNS fonctionnent, et le service web répond.

![Démarrage de client01 sur esxi02](images/049-client01-demarrage.png)

![VMware Tools sur esxi02](images/050-client01-vmware-tools.png)

![Ping, SSH et nslookup](images/051-validation-reseau-dns.png)

![Service web de client01](images/052-client01-web-esxi02.png)

La copie source sur esxi01 reste éteinte, pour éviter que les deux VM démarrent en même temps sur le même réseau.

![VM source éteinte sur esxi01](images/053-source-hors-tension.png)

Après le laboratoire, le service SSH (`TSM-SSH`) est désactivé sur les deux hôtes et la règle `sshClient` est fermée.

## 6. Intégration à vCenter

### Déploiement de l'appliance

L'appliance vCenter 8.0.3 est configurée avec l'adresse statique `192.168.73.13/24`, la passerelle `192.168.73.2`, le serveur DNS `192.168.73.163`, le nom `vcenter.lab.local` et un domaine SSO `vsphere.local`.

![Console de l'appliance vCenter](images/054-vcsa-console.png)

![Assistant de configuration, étape finale](images/055-vcsa-assistant.png)

### Inventaire

Un Datacenter `LAB-ESXI` et un cluster `CLUSTER-LAB` sont créés, sans HA ni DRS. Les hôtes sont ajoutés par leur nom DNS complet (`esxi01.lab.local` et `esxi02.lab.local`), après validation du DNS direct et inverse. `client01` apparaît dans l'inventaire sous esxi02. Le bandeau jaune de licences expirées correspond au mode d'évaluation.

![Cluster CLUSTER-LAB](images/056-cluster-lab.png)

![Machines virtuelles de esxi02](images/057-vms-esxi02-vcenter.png)

### Rôle et permission dans vCenter

Les comptes, rôles et permissions locaux d'ESXi ne sont pas repris par vCenter : il faut les recréer. Le rôle `Client-VM` est créé dans vCenter avec les seuls privilèges de la catégorie Machine virtuelle : interaction avec la console, mise sous tension et mise hors tension.

![Nouveau rôle Client-VM dans vCenter](images/058-role-vcenter.png)

L'utilisateur `client1@vsphere.local` reçoit ce rôle sur la VM `client01` uniquement, sans propagation aux objets enfants.

![Permission sur client01](images/059-permission-vcenter.png)

Une session vSphere Client ouverte avec `client1` ne voit que `client01`.

![Session client1 dans vSphere Client](images/060-session-client1-vcenter.png)

## 7. Résultat final

| VM | Hôte | Nom DNS | Adresse | Compte autorisé |
|---|---|---|---|---|
| client01 | esxi02.lab.local | client01.lab.local | 192.168.73.101 | `client1` (local à esxi02 avec le rôle Client-VM sur la VM, et `client1@vsphere.local` dans vCenter) |

Pour que `client01` fonctionne sur esxi02, il a fallu enregistrer la VM dans l'inventaire, vérifier le port group `VM Network` et la sécurité du vSwitch, recréer sur esxi02 les comptes, rôles et permissions locaux, puis recréer dans vCenter le rôle, l'utilisateur SSO et la permission sur `client01`.

## Points retenus

**1. Le réseau de management doit être isolé.** Il donne le contrôle total de l'hôte (Host Client, SSH, API). Exposé aux utilisateurs ou à Internet, il ouvrirait la porte à la force brute, à l'exploitation de failles et à la prise de contrôle de toutes les VM. On l'isole dans un VLAN dédié, derrière un pare-feu, avec un accès par poste d'administration ou par VPN.

**2. Un DNS fonctionnel n'est pas un certificat approuvé.** Le DNS résout un nom vers la bonne adresse IP. Un certificat approuvé prouve l'identité du serveur, avec une signature d'une autorité reconnue. Les hôtes ESXi ont un certificat auto-signé : l'alerte du navigateur n'indique donc pas une panne de DNS.

**3. Utilisateur, rôle et permission sont trois notions distinctes.** L'utilisateur est l'identité (`tech1`, `client1`). Le rôle est un ensemble de privilèges (par exemple `Client-VM`). La permission associe un utilisateur à un rôle sur un objet, hôte ou VM. La propagation étend la permission aux objets enfants : sans elle, `client1` n'a accès qu'à ce qui lui est attribué.

**4. Un snapshot n'est pas une sauvegarde.** Il reste sur le même datastore et dépend du disque de base, avec une chaîne de disques delta : si le disque ou l'hôte est perdu, tout est perdu. Conservé longtemps, les deltas grossissent, les performances baissent et le datastore se remplit. La consolidation fusionne ensuite les deltas dans le disque de base, ce qui devient long et risqué.

**5. Le transfert manuel n'est pas un vMotion.** Le transfert manuel suppose une VM éteinte (donc une interruption), une copie complète par `scp`, un enregistrement à la main, avec un risque d'erreur et de doublon d'identité, et aucune automatisation. vMotion déplace une VM allumée, sans interruption et de façon automatisée par vCenter, mais exige vCenter, un réseau VMkernel dédié, des CPU compatibles, un stockage partagé (ou une migration de stockage) et la licence adaptée. Ajouter les hôtes à vCenter ne fournit aucun de ces prérequis.

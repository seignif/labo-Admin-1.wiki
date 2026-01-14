# Troubleshooting DNS - Situation 1

**Auteur(s)** : Noah Rogier  
**Date** : 26 novembre 2025  
**Usage des IAG** : j'ai demandé à l'ia quand mes commandes ne passaient pas pour trouver le problème

## 1. Bug Report

**Retour utilisateurs** : Des problèmes de consultation d'Internet ont été signalés par le directeur de l'entreprise. Les rapports d'intervention indiquent que le dernier changement effectué dans l'infrastructure concerne le service DNS.

Le bug est reproductible en utilisant la simulation GNS3 fournie (Situation 1). Pour cela :

1. Démarrer le logiciel GNS3 avec la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet
2. Démarrer tous les équipements : routeur, switch, serveurs (dhcp, resolver, soa, www, mail) et clients (direction, atelier)
3. Sur le serveur DHCP : lancer la commande `dhcpd -d` dans le répertoire `/etc/dhcp/`
4. Sur le serveur DNS resolver : lancer la commande `named -g` dans le répertoire `/etc/bind/`
5. Sur le serveur DNS soa : lancer la commande `named -g` dans le répertoire `/etc/bind/`

Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :

<img width="1182" height="1008" alt="image" src="https://github.com/user-attachments/assets/6a66e32d-b952-4ba8-9d40-08f22e511ab2" />

**Infrastructure** :
- Réseau : 192.168.0.0/24
- Passerelle : 192.168.0.254
- Serveur DHCP : 192.168.0.1
- Serveur DNS Resolver : 192.168.0.2
- Serveur DNS SOA : 192.168.0.3
- Serveur WWW : 192.168.0.4
- Serveur Mail : 192.168.0.5
- Clients configurés via DHCP

Pour mettre en évidence le bug, ouvrir une console sur le poste "direction" et simuler une navigation Web via un `ping www.google.com` : **Le ping échoue avec l'erreur "Temporary failure in name resolution"**.

## 2. Collecte des symptômes

Pour analyser les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

### Connectivité réseau (Couche 3)

Pour vérifier la connectivité Internet, on effectue un ping vers un hôte distant.

**Test effectué** :
```bash
ping -c 4 8.8.8.8
```

**Résultat attendu** : Réception de messages ICMP Echo Reply.

**Résultat obtenu** : La machine distante (IP 8.8.8.8) a bien répondu aux sondes Ping.
```
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=32.3 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=17.3 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=25.6 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=32.1 ms
```

**Conclusion** : Les postes clients disposent bien d'une connectivité IP. Le problème ne se situe pas au niveau réseau.

### Couche Transport

Comme nous soupçonnons que le problème se situe au niveau du DNS, on va s'assurer que les serveurs DNS répondent bien au niveau de la couche transport.

**Vérification sur le serveur resolver (192.168.0.2)** :
```bash
netstat -nltpu | grep named
```

Le processus `named` est bien à l'écoute sur le port UDP 53. Il devrait donc être joignable par les postes clients.

**Test de connectivité vers le resolver** :
```bash
ping -c 4 192.168.0.2
```

Le serveur resolver répond bien aux pings.

**Conclusion** : La couche transport semble fonctionner comme attendu. Les serveurs DNS sont accessibles.

### Couche applicative

Puisque les couches 3 et 4 semblent fonctionnelles, le problème est probablement au niveau applicatif.

#### Vérification de la configuration du client

**Vérification de la configuration réseau du client** :
```bash
ip addr show
cat /etc/resolv.conf
```

Le client a bien obtenu une adresse IP via DHCP : `192.168.0.10/24`.

Le fichier `/etc/resolv.conf` contient :
```
search woodytoys.lab
nameserver 192.168.0.2
```

Le client est configuré pour utiliser le serveur resolver (192.168.0.2) comme serveur DNS, ce qui est correct.

#### Test de résolution DNS

**Test avec nslookup** :
```bash
nslookup www.google.com
```

**Résultat obtenu** :
```
;; Got recursion not available from 192.168.0.2
Server:         192.168.0.2
Address:        192.168.0.2#53

** server can't find www.google.com: REFUSED

```
<img width="802" height="1164" alt="image" src="https://github.com/user-attachments/assets/bcc7cad1-1c34-42e9-90f2-78758ad74e4b" />
<img width="872" height="614" alt="image" src="https://github.com/user-attachments/assets/6f6d3b5c-75fd-4bfa-b085-af33765fd482" />


**Test avec dig** :
```bash
dig @192.168.0.2 www.google.com
```

**Résultat obtenu** :
```
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 53313
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available
```

**Analyse** : Le serveur DNS resolver **refuse** de répondre aux requêtes (`status: REFUSED`) et affiche le message critique : **"recursion requested but not available"**.

Cela indique que la récursion n'est pas activée ou mal configurée sur le serveur resolver.

**Vérification avec le serveur SOA** :

Pour confirmer que le problème vient bien du resolver et non du DNS en général, testons directement le serveur SOA pour le domaine local :
```bash
dig @192.168.0.3 www.woodytoys.lab
```

**Résultat** : Le serveur SOA répond correctement avec `status: NOERROR` et fournit l'adresse IP 192.168.0.4 pour "www.woodytoys.lab".

**Conclusion** : Le serveur DNS resolver refuse les requêtes de résolution récursive. Le problème se situe dans sa configuration.

#### Vérification de la configuration du serveur DNS resolver

**Examen des fichiers de configuration** :
```bash
cat /etc/bind/named.conf
```

**Contenu du fichier** :
```
options {
    directory "/var/cache/bind";
    allow-recursion {
        192.168.1.0/24;    ← ERREUR ICI !
        127.0.0.1/32;
    };
    listen-on { any; };
    listen-on-v6 { none; };
    pid-file "/var/run/named/named.pid";
    allow-transfer { none; };
    dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

zone "woodytoys.lab" IN {
    type forward;
    forwarders{192.168.0.3;};
};

zone "0.168.192.in-addr.arpa" IN {
    type forward;
    forwarders{192.168.0.3;};
};
```
<img width="820" height="576" alt="image" src="https://github.com/user-attachments/assets/520c7684-3e65-47ee-9f44-d8b7ca0ac454" />


**Problème identifié** : Dans la section `allow-recursion`, le réseau autorisé est **192.168.1.0/24**, alors que les clients sont sur le réseau **192.168.0.0/24** !


C'est pour cette raison que le serveur refuse les requêtes récursives provenant des clients.

## 3. Identification et description du problème

Faisons une synthèse des étapes de l'analyse et leurs conclusions :

1. La connectivité réseau (couche 3) et le fonctionnement au niveau de la couche transport (couche 4) sont corrects : le problème est à la couche applicative
2. Le client est correctement configuré via DHCP et pointe vers le bon serveur DNS (192.168.0.2)
3. Les tests de résolution DNS échouent avec l'erreur `REFUSED` et le message "recursion requested but not available"
4. Le serveur SOA fonctionne correctement pour les requêtes locales
5. L'analyse de la configuration du resolver révèle que la directive `allow-recursion` autorise uniquement le réseau **192.168.1.0/24**, alors que les clients sont sur le réseau **192.168.0.0/24**

**Configuration erronée dans `/etc/bind/named.conf`** :
```
allow-recursion {
    192.168.1.0/24;    ← MAUVAISE ADRESSE RÉSEAU !
    127.0.0.1/32;
};
```

Le serveur DNS resolver rejette donc toutes les requêtes récursives provenant du réseau 192.168.0.0/24, car ce réseau n'est pas dans la liste des réseaux autorisés.

## 4. Proposition de solution

Le problème peut se solutionner en remplaçant l'adresse du réseau autorisé par la bonne valeur et en redémarrant le serveur DNS.

**Correction à apporter** :

Éditer le fichier `/etc/bind/named.conf` :
```bash
nano /etc/bind/named.conf
```

Modifier la section `allow-recursion` :
```
allow-recursion {
    192.168.0.0/24;    ← Réseau corrigé
    127.0.0.1/32;
};
```
<img width="820" height="581" alt="image" src="https://github.com/user-attachments/assets/53aa8da0-a4b9-4d17-9b59-c4207848490f" />


**Vérification de la syntaxe** :
```bash
named-checkconf
```

Aucune erreur n'est retournée, la configuration est valide.

**Redémarrage du serveur DNS** :

Arrêter le processus `named` actuel (Ctrl+C) puis le relancer :
```bash
named -g
```

Le serveur redémarre et charge toutes les zones correctement.

**Vérification de la correction** :

Pour vérifier que le bug est bien corrigé, reproduisons les tests qui mettaient le problème en évidence depuis le poste "direction" :
```bash
nslookup www.google.com
```

**Résultat** :
```
Server:         192.168.0.2
Address:        192.168.0.2#53

Non-authoritative answer:
Name:   www.google.com
Address: 142.251.168.106
Name:   www.google.com
Address: 142.251.168.105
[...]
```

La résolution DNS fonctionne désormais !
 
<img width="1124" height="1064" alt="image" src="https://github.com/user-attachments/assets/f41136ba-f2a2-4309-bb09-fc9385a38797" />
<img width="762" height="381" alt="image" src="https://github.com/user-attachments/assets/fcd7a436-b372-41fe-9b3d-e9ee138b0578" />

```bash
dig @192.168.0.2 www.google.com
```

**Résultat** :
```
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 51829
;; flags: qr rd ra; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 1
```

Le statut est maintenant `NOERROR` (au lieu de `REFUSED`) et le flag `ra` (recursion available) est présent. 
```bash
ping -c 4 www.woodytoys.lab
```

**Résultat** :
```
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4: icmp_seq=1 ttl=64 time=1.56 ms
64 bytes from 192.168.0.4: icmp_seq=2 ttl=64 time=0.672 ms
64 bytes from 192.168.0.4: icmp_seq=3 ttl=64 time=0.784 ms
64 bytes from 192.168.0.4: icmp_seq=4 ttl=64 time=3.85 ms
```

La résolution du domaine local fonctionne également. 

**Conclusion** : Le bug est totalement corrigé. Les utilisateurs peuvent à nouveau consulter Internet et accéder aux services internes de l'entreprise.
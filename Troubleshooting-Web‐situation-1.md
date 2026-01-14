# Troubleshooting Web - WoodyToys

**Auteur :** Rogier Noah

**Date :** Janvier 2026  
**Cours :** Administration Réseau  
**Usage des IAG :** j'ai demandé à l'ia quand mes commandes ne passaient pas pour trouver le problème

---

## 1. Bug Report

### 1.1 Contexte

L'entreprise WoodyToys signale un dysfonctionnement sur son serveur web suite à une maintenance effectuée par un stagiaire. Le serveur héberge deux sites :
- **www.woodytoys.lab** (site principal)
- **blog.woodytoys.lab** (blog de l'entreprise)

### 1.2 Problème signalé

L'adresse **blog.woodytoys.lab** affiche le contenu du site principal (www) au lieu du blog. Les utilisateurs ne peuvent donc plus accéder au blog de l'entreprise.

### 1.3 Infrastructure

L'infrastructure analysée comprend les éléments suivants sur le réseau `192.168.0.0/24` :

| Machine | Adresse IP | Rôle |
|---------|------------|------|
| router | 192.168.0.254 | Passerelle vers Internet |
| dhcp | 192.168.0.1 | Serveur DHCP |
| resolver | 192.168.0.2 | Résolveur DNS |
| soa | 192.168.0.3 | Serveur DNS autoritaire |
| **www** | **192.168.0.4** | **Serveur Web Apache (machine concernée)** |
| mail | 192.168.0.5 | Serveur Mail |
| directeur/atelier | DHCP | Postes clients |

<img width="1204" height="1001" alt="image" src="https://github.com/user-attachments/assets/45fc1ab2-9027-42a7-aa25-2c8ba9b291ee" />

---

## 2. Collecte des symptômes

L'analyse suit une approche méthodique couche par couche du modèle OSI : couche réseau (3), couche transport (4), puis couche applicative (7).

### 2.1 Couche Réseau (Connectivité IP)

#### Test de connectivité vers le serveur web

**Commande :** `ping 192.168.0.4`

**Résultat attendu :** Réception de messages ICMP Echo Reply.

**Résultat obtenu :** Le ping fonctionne correctement avec 0% de perte de paquets.
<img width="1085" height="913" alt="image" src="https://github.com/user-attachments/assets/f9892a61-9fbc-4e2e-9e9f-85b994ea5692" />

```
root@directeur:/# ping 192.168.0.4
PING 192.168.0.4 (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4: icmp_seq=1 ttl=64 time=0.5 ms
64 bytes from 192.168.0.4: icmp_seq=2 ttl=64 time=0.4 ms
^C
--- 192.168.0.4 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss
```

**Conclusion :** La couche réseau fonctionne correctement.

### 2.2 Couche Transport (Services)

#### Vérification du serveur Apache

**Commande :** `service apache2 status`

**Résultat obtenu :** Le service Apache est actif et en cours d'exécution. Les deux sites (www-woodytoys-lab et blog-woodytoys-lab) sont activés.

<img width="694" height="596" alt="image" src="https://github.com/user-attachments/assets/90c80ec6-2d21-4325-aa57-f82fd3da61fb" />

**Conclusion :** La couche transport fonctionne correctement. Apache écoute sur le port 80.

### 2.3 Couche Applicative (HTTP/DNS)

#### Vérification de la résolution DNS

**Commande :** `dig @192.168.0.2 www.woodytoys.lab`

**Résultat obtenu :** Le résolveur DNS répond correctement :

```
;; ANSWER SECTION:
www.woodytoys.lab.      86400   IN      A       192.168.0.4
```

<img width="928" height="783" alt="image" src="https://github.com/user-attachments/assets/6fc54ad4-b64b-40b6-81cd-98855bfbc824" />

**Conclusion :** La résolution DNS fonctionne correctement. Les deux noms pointent vers le serveur web.

#### Test d'accès aux sites web

**Commande :** `links http://www.woodytoys.lab`

**Résultat obtenu :** Page affichée : "WWW - Bienvenue!" (OK)

<img width="824" height="591" alt="image" src="https://github.com/user-attachments/assets/3d41f473-c098-48a2-a11e-fa218a84b1ef" />

**Commande :** `links http://blog.woodytoys.lab`

**Résultat obtenu :** Page affichée : "WWW - Bienvenue!" (ERREUR - Devrait afficher "Blog")

<img width="833" height="571" alt="image" src="https://github.com/user-attachments/assets/16a8596b-d65f-436b-aeec-7ec73ea6d59a" />

**Conclusion :** Le bug est confirmé. L'URL blog.woodytoys.lab affiche le contenu du site www au lieu du blog.

### 2.4 Analyse Wireshark

Une capture Wireshark sur le lien entre le switch et le serveur www permet d'observer l'échange HTTP. En utilisant la fonction "Follow HTTP Stream", on peut voir :

```
GET / HTTP/1.1
Host: blog.woodytoys.lab
User-Agent: Links (2.20.2; Linux 6.8.0-88-generic x86_64; GNU C 9.2.1; text)
...

HTTP/1.1 200 OK
Date: Fri, 02 Jan 2026 08:49:58 GMT
Server: Apache/2.4.41 (Ubuntu)
Content-Type: text/html

<html>
<h1>WWW</h1>
Bienvenue!
</html>
```

<img width="1568" height="736" alt="image" src="https://github.com/user-attachments/assets/06537a63-4817-409a-85d3-2c705b68b453" />
<img width="1383" height="856" alt="image" src="https://github.com/user-attachments/assets/02bc071b-cc45-45ef-ac84-c987084859fa" />


La capture montre que malgré le header `Host: blog.woodytoys.lab`, le serveur renvoie le contenu du site www. Cela indique un problème de configuration des VirtualHosts Apache.

---

## 3. Identification et description du problème

### 3.1 Synthèse de l'analyse

| Etape d'analyse | Conclusion |
|-----------------|------------|
| Connectivité réseau (ping) | Fonctionnel |
| Service Apache | Fonctionnel |
| Résolution DNS | Fonctionnel |
| Accès à www.woodytoys.lab | Fonctionnel |
| Accès à blog.woodytoys.lab | ERREUR - Affiche www au lieu du blog |

### 3.2 Examen de la configuration Apache

L'examen des fichiers de configuration des VirtualHosts révèle l'origine du problème :

**Commande :** `cat /etc/apache2/sites-available/www-woodytoys-lab.conf`

```apache
<VirtualHost *:80>
    ServerName www.woodytoys.lab
    DocumentRoot /var/www/html/www
    ...
</VirtualHost>
```

**Commande :** `cat /etc/apache2/sites-available/blog-woodytoys-lab.conf`

```apache
<VirtualHost *:8000>    # ERREUR : Port 8000 au lieu de 80
    ServerName blog.woodytoys.lab
    DocumentRoot /var/www/html/blog
    ...
</VirtualHost>
```

<img width="1159" height="866" alt="image" src="https://github.com/user-attachments/assets/fa3cf309-a48b-431e-bed4-08797ea2924a" />

### 3.3 Explication du problème

Le VirtualHost du blog est configuré pour écouter sur le **port 8000** au lieu du **port 80** (port HTTP standard).

Lorsqu'un utilisateur accède à `http://blog.woodytoys.lab` (port 80 par défaut), Apache ne trouve aucun VirtualHost correspondant sur le port 80 avec le ServerName "blog.woodytoys.lab". Apache utilise alors le **VirtualHost par défaut** sur le port 80, qui est celui de www.woodytoys.lab.

**Cause identifiée :** Le stagiaire a modifié le port d'écoute du VirtualHost du blog de 80 à 8000, probablement par erreur lors de la maintenance.

---

## 4. Proposition de solution

### 4.1 Correction à apporter

Modifier le fichier de configuration du VirtualHost du blog :

**Commande :** `nano /etc/apache2/sites-available/blog-woodytoys-lab.conf`

Remplacer la ligne :
```apache
<VirtualHost *:8000>
```

Par :
```apache
<VirtualHost *:80>
```

Puis redémarrer Apache :
```bash
service apache2 restart
```

### 4.2 Vérification de la correction

Après la correction, le test avec la commande `links http://blog.woodytoys.lab` affiche désormais :

**Blog - Bienvenue!**

<img width="869" height="624" alt="image" src="https://github.com/user-attachments/assets/a38ef3c8-c85c-4750-9a7b-8cfef9bd45ca" />

Le site www.woodytoys.lab continue d'afficher "WWW - Bienvenue!" comme attendu.

**Le bug est corrigé.** Les utilisateurs peuvent à nouveau accéder au blog de l'entreprise.

---

## 5. Conclusion

Ce troubleshooting a permis d'identifier et de corriger un problème de configuration Apache sur le serveur web de WoodyToys. L'erreur provenait d'une modification incorrecte du port d'écoute du VirtualHost du blog (8000 au lieu de 80), effectuée probablement par inadvertance lors de la dernière maintenance.

La méthodologie de troubleshooting couche par couche (réseau, transport, applicatif) a permis d'éliminer rapidement les causes potentielles et de cibler le problème au niveau de la configuration Apache. L'utilisation de Wireshark a confirmé que le serveur recevait bien les requêtes avec le bon header Host, mais renvoyait le mauvais contenu.

**Recommandation :** Mettre en place une procédure de revue des configurations après chaque maintenance, et documenter les changements effectués pour faciliter le diagnostic en cas de problème.

---
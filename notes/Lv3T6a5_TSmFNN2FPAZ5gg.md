---
title: "Compte rendu des TP R5.ROM.11 : Automatisation et virtualisation des réseaux"
---
 
# Compte rendu des TP R5.ROM.11 : Automatisation et virtualisation des réseaux
 
**Samson** · 26 novembre 2026
 
[TOC]
 
## Introduction
 
Ces TP portent sur l'automatisation d'un routeur Cisco et d'un serveur Web avec Ansible, YANG, NETCONF et RESTCONF. Les travaux utilisent les machines virtuelles de la plateforme Proxmox.
 
| Élément | Valeur |
| --- | --- |
| VM de travail | DEVASC (ub20.04.devasc.rt3.gen.houndegla), 172.18.11.26 |
| Routeur | CSR1000v (csr1000v.rt3.gen.houndegla), 172.18.11.25 |
| Serveur Web (TP2) | 192.0.2.3, interface dummy0 de la VM DEVASC |
| Identifiants du routeur | root / gtrnet |
 
## Travail préalable
 
Avant les TP, je prépare les deux machines, leur adressage, l'accès SSH et les outils.
 
### 1. Démarrage des machines virtuelles
 
1. Je me connecte à la plateforme Proxmox.
2. Je démarre `ub20.04.devasc.rt3.gen.houndegla` et `csr1000v.rt3.gen.houndegla`.
3. J'ouvre la console de chaque machine.
### 2. Plan d'adressage
 
| Machine | Interface | Adresse IPv4 | Masque | Passerelle |
| --- | --- | --- | --- | --- |
| CSR1000v | GigabitEthernet1 | 172.18.11.25 | 255.255.255.0 | 172.18.11.254 |
| DEVASC | ens18 | 172.18.11.26 | 255.255.255.0 | 172.18.11.254 |
 
### 3. Adressage du routeur
 
```text
enable
configure terminal
 interface GigabitEthernet1
  ip address 172.18.11.25 255.255.255.0
  no shutdown
  exit
 ip route 0.0.0.0 0.0.0.0 172.18.11.254
 end
```
 
`no shutdown` active l'interface. La route par défaut permet de joindre les réseaux distants.
 
**Mon constat :** la configuration relevée sur R1 (IOS XE 17.3) contient bien l'adresse `172.18.11.25 255.255.255.0` sur GigabitEthernet1 et la route par défaut vers `172.18.11.254`.
 
### 4. Compte utilisateur et service SSH
 
```text
enable
configure terminal
 hostname R1
 ip domain name houndegla.rt
 enable secret gtrnet
 crypto key generate rsa modulus 2048
 line vty 0 4
  transport input ssh
  transport output ssh
  login local
  exit
 username root privilege 15 secret gtrnet
 end
```
 
- Le nom d'hôte et le nom de domaine sont nécessaires pour générer les clés RSA, ici de 2048 bits.
- `enable secret` protège l'accès au mode privilégié.
- Sur les lignes VTY, `transport input ssh` et `transport output ssh` limitent les connexions entrantes et sortantes à SSH.
- `login local` impose l'authentification avec un compte du routeur.
- Le compte `root`, de privilège 15, dispose des droits nécessaires à l'automatisation.
**Capture 0.1** : vérification du service SSH avec `show ip ssh`.
 
**[IMAGE 1 : glisser ici le fichier 01-show-ip-ssh.jpg]**
 
**Mon constat :** SSH est activé en version 1.99. Le routeur accepte donc SSHv2 tout en restant compatible avec SSHv1 ; la commande `ip ssh version 2` permettrait de n'autoriser que SSHv2.
 
Les méthodes d'authentification sont la clé publique, le clavier interactif et le mot de passe. Les chiffrements proposés sont de type AES (GCM et CTR), avec des codes d'authentification SHA-2. Le délai d'authentification est de 120 secondes, avec 3 essais. La clé RSA affichée porte le nom `TP-self-signed-133611044`.
 
**Capture 0.1 bis** : état des interfaces avec `show ip interface brief`.
 
**[IMAGE 2 : glisser ici le fichier 02-show-ip-int-brief.jpg]**
 
**Mon constat :** l'interface GigabitEthernet1 porte l'adresse 172.18.11.25, configurée manuellement (`manual`). Son état est `up/up` : elle est active et opérationnelle. La ligne `netconf-yang`, visible au-dessus à la fin de la configuration, montre que NETCONF est déjà activé en vue du TP4.
 
**Capture 0.1 ter** : comptes locaux (secret haché masqué).
 
```text
R1#sh running-config | incl username
username admin password 0 admin
username root privilege 15 secret 9 <haché masqué>
```
 
**Mon constat :** le compte `root` a le privilège 15 et son secret est haché (type 9). Un second compte, `admin`, conserve un mot de passe faible et lisible en clair (type 0) : hors maquette, il faudrait le supprimer ou le protéger par un secret. La ligne `password admin` des lignes VTY n'est pas utilisée, puisque `login local` impose les comptes locaux.
 
### 5. Adressage de la VM DEVASC
 
```bash
ip address show
ip route
```
 
Ces commandes permettent de contrôler l'adresse de la VM et sa route par défaut.
 
**Capture 0.2** : interface `ens18` et table de routage de DEVASC.
 
**[IMAGE 3 : glisser ici le fichier 03-devasc-ip-a.png]**
 
```text
2: ens18: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether bc:24:11:ce:0f:13 brd ff:ff:ff:ff:ff:ff
    inet 172.18.11.26/24 brd 172.18.11.255 scope global ens18
       valid_lft forever preferred_lft forever
    inet6 fe80::be24:11ff:fece:f13/64 scope link
       valid_lft forever preferred_lft forever
 
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ ip r
default via 172.18.11.254 dev ens18 proto static
172.18.11.0/24 dev ens18 proto kernel scope link src 172.18.11.26
```
 
**Mon constat :** `ens18` est active avec l'adresse `172.18.11.26/24`. La route par défaut passe par `172.18.11.254` et porte la mention `static`. DEVASC et R1 sont dans le même réseau `172.18.11.0/24`, ils communiquent donc sans routage.
 
### 6. Tests de connectivité
 
Depuis DEVASC :
 
```bash
ping -c 4 172.18.11.25
ssh root@172.18.11.25
```
 
Depuis le routeur :
 
```text
ping 172.18.11.26
```
 
**Capture 0.3** : connexion SSH de DEVASC vers R1.
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ ssh root@172.18.11.25
Password:
 
R1#
```
 
**Mon constat :** la session SSH s'ouvre avec le compte `root` et arrive directement à l'invite privilégiée `R1#`, ce qui confirme le privilège 15.
 
**Capture 0.3 bis** : ping vers l'adresse du routeur depuis DEVASC.
 
```text
PING 172.18.11.25 (172.18.11.25) 56(84) bytes of data.
64 bytes from 172.18.11.25: icmp_seq=1 ttl=255 time=0.957 ms
64 bytes from 172.18.11.25: icmp_seq=2 ttl=255 time=0.270 ms
64 bytes from 172.18.11.25: icmp_seq=3 ttl=255 time=0.345 ms
64 bytes from 172.18.11.25: icmp_seq=4 ttl=255 time=0.259 ms
 
--- 172.18.11.25 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3043ms
rtt min/avg/max/mdev = 0.259/0.457/0.957/0.290 ms
```
 
**Mon constat :** les 4 paquets reçoivent une réponse (0 % de perte), avec un temps moyen de 0,457 ms. La connectivité entre DEVASC et R1 est validée.
 
**Capture 0.3 ter** : ping depuis R1 vers la VM DEVASC.
 
```text
R1#ping 172.18.11.26
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 172.18.11.26, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
```
 
**Mon constat :** les cinq paquets reçoivent une réponse (100 %), avec un temps aller-retour de 1 ms. La capture suivante montre aussi une connexion SSH de DEVASC vers R1, puis un ping dans l'autre sens : 3 paquets envoyés, 3 reçus, aucune perte. La communication fonctionne donc dans les deux sens.
 
**[IMAGE 4 : glisser ici le fichier 04-ssh-ping.png]**
 
### 7. Vérification des outils
 
```bash
ansible --version
python3 --version
pip3 list --format=columns | grep -E "ncclient|requests"
pyang -v
which sshpass
```
 
Postman doit aussi être installé pour le TP5. Un accès Internet est nécessaire pour installer Apache (TP2) et télécharger le modèle YANG (TP3).
 
**Capture 0.4** : versions des outils (extrait).
 
```text
ansible 2.9.9
Python 3.8.2
ncclient                     0.6.7
requests                     2.22.0
pyang 2.2.1
/usr/bin/sshpass
```
 
**Mon constat :** Ansible, Python, les bibliothèques `ncclient` et `requests`, `pyang` et `sshpass` sont installés. Les outils en ligne de commande nécessaires aux TP sont disponibles.
 
## TP1 : Ansible, sauvegarde et configuration du CSR1000v
 
L'objectif est de sauvegarder la configuration du routeur puis de lui ajouter un adressage IPv6, sans saisir les commandes à la main.
 
### Configuration d'Ansible
 
J'ouvre `~/labs/devnet-src/ansible` dans VS Code, puis je me place dans le dossier du TP :
 
```bash
cd ~/labs/devnet-src/ansible/ansible-csr1000v
```
 
Dans le dossier `ansible-csr1000v`, je renseigne l'inventaire `hosts` :
 
```ini
# Enter the hosts or devices for Ansible playbooks
CSR1kv ansible_user=root ansible_password=gtrnet ansible_host=172.18.11.25
```
 
J'indique ensuite à Ansible d'utiliser cet inventaire dans `ansible.cfg` :
 
```ini
# config file for ansible-csr1000v
[defaults]
# Utiliser le fichier hosts de ce dossier
inventory=./hosts
# Ne pas vérifier les empreintes SSH (maquette uniquement)
host_key_checking=False
retry_files_enabled=False
deprecation_warnings=False
```
 
**Capture 1.1** : `ansible --version` depuis le dossier.
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-csr1000v$ ansible --version
ansible 2.9.9
  config file = /home/devasc/labs/devnet-src/ansible/ansible-csr1000v/ansible.cfg
  configured module search path = ['/home/devasc/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /home/devasc/.local/lib/python3.8/site-packages/ansible
  executable location = /home/devasc/.local/bin/ansible
  python version = 3.8.2 (default, Apr 27 2020, 15:53:34) [GCC 9.3.0]
```
 
La ligne `config file` doit désigner le fichier local et non `/etc/ansible/ansible.cfg`.
 
**Mon constat :** la version installée est Ansible 2.9.9 (le sujet utilise la 2.9.6), dans le dossier `.local` de l'utilisateur `devasc`, avec Python 3.8.2. La ligne `config file` désigne le fichier du TP : ma configuration locale est bien prise en compte.
 
### Sauvegarde de la configuration
 
Fichier `backup_cisco_router_playbook.yaml` :
 
```yaml
---
- name: AUTOMATIC BACKUP OF RUNNING-CONFIG
  hosts: CSR1kv
  gather_facts: false
  connection: local
  tasks:
    - name: DISPLAYING THE RUNNING-CONFIG
      ios_command:
        commands:
          - show running-config
      register: config
 
    - name: SAVE OUTPUT TO ./backup/
      copy:
        content: "{{ config.stdout[0] }}"
        dest: "backup/show_run_{{ inventory_hostname }}.txt"
```
 
```bash
mkdir backup
ansible-playbook backup_cisco_router_playbook.yaml
cat backup/show_run_CSR1kv.txt
```
 
**Capture 1.2** : exécution du playbook de sauvegarde (nouvelle exécution).
 
```text
PLAY [AUTOMATIC BACKUP OF RUNNING-CONFIG] **************************************
 
TASK [DISPLAYING THE RUNNING-CONFIG] *******************************************
ok: [CSR1kv]
 
TASK [SAVE OUTPUT TO ./backup/] ************************************************
changed: [CSR1kv]
 
PLAY RECAP *********************************************************************
CSR1kv                     : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```
 
Au premier lancement, le sujet attend `ok=2 changed=1 failed=0`. `changed` correspond à la création du fichier local, le routeur n'est pas modifié.
 
**Mon constat :** les deux tâches réussissent (`ok=2`, `changed=1`, `failed=0`). Le fichier est réécrit, car son nouveau contenu diffère de la sauvegarde précédente. J'avais conservé celle-ci avant l'exécution, sous le nom `show_run_CSR1kv_avant_ipv6.txt`.
 
**Capture 1.3** : fichier `backup/show_run_CSR1kv.txt` (extrait).
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-csr1000v$ cat backup/show_run_CSR1kv.txt
Building configuration...
 
Current configuration : 6002 bytes
!
! Last configuration change at 13:11:47 UTC Wed Nov 18 2026
!
version 17.3
[...]
hostname R1
[...]
ip domain name houndegla.rt
[...]
interface GigabitEthernet1
 ip address 172.18.11.25 255.255.255.0
 negotiation auto
 no mop enabled
 no mop sysid
!
[...]
ip route 0.0.0.0 0.0.0.0 172.18.11.254
[...]
end
```
 
**Mon constat :** la sauvegarde contient la configuration complète de R1 (6002 octets, IOS XE 17.3). Le nom du fichier reprend l'alias d'inventaire `CSR1kv`, alors que le nom d'hôte est `R1`. GigabitEthernet1 ne porte ici que son adresse IPv4 : cette sauvegarde précède la configuration IPv6 et sert d'état de référence. La configuration relevée ensuite (6120 octets) contient en plus la description, les adresses IPv6 et `netconf-yang`.
 
Le fichier contient aussi les mots de passe (hachés ou en clair), il doit donc être protégé.
 
### Configuration IPv6
 
Fichier `cisco_router_ipv6_config_playbook.yaml` :
 
```yaml
---
- name: CONFIGURE IPv6 ADDRESSING
  hosts: CSR1kv
  gather_facts: false
  connection: local
  tasks:
    - name: SET IPv6 ADDRESS
      ios_config:
        parents: "interface GigabitEthernet1"
        lines:
          - description IPv6 ADDRESS
          - ipv6 address 2001:db8:acad:1::1/64
          - ipv6 address fe80::1:1 link-local
 
    - name: SHOW IPv6 INTERFACE BRIEF
      ios_command:
        commands:
          - show ipv6 interface brief
      register: output
 
    - name: SAVE OUTPUT TO ./ios_configurations/
      copy:
        content: "{{ output.stdout[0] }}"
        dest: "ios_configurations/show_run_{{ inventory_hostname }}.txt"
```
 
```bash
mkdir ios_configurations
ansible-playbook -v cisco_router_ipv6_config_playbook.yaml
cat ios_configurations/show_run_CSR1kv.txt
```
 
**Capture 1.4** : exécution du playbook IPv6 en mode `-v` (nouvelle exécution).
 
```text
Using /home/devasc/labs/devnet-src/ansible/ansible-csr1000v/ansible.cfg as config file
 
PLAY [AUTOMATIC BACKUP OF RUNNING-CONFIG] **************************************
 
TASK [SET IPv6 ADDRESS] ********************************************************
changed: [CSR1kv] => {"ansible_facts": {"discovered_interpreter_python": "/usr/bin/python3"}, "banners": {}, "changed": true, "commands": ["interface GigabitEthernet1", "ipv6 address 2001:db8:acad:1::1/64", "ipv6 address fe80::1:1 link-local"], "updates": ["interface GigabitEthernet1", "ipv6 address 2001:db8:acad:1::1/64", "ipv6 address fe80::1:1 link-local"]}
 
TASK [SHOW IPv6 INTERFACE BRIEF] ***********************************************
ok: [CSR1kv] => {"changed": false, "stdout": ["GigabitEthernet1       [up/up]\n    FE80::1:1\n    2001:DB8:ACAD:1::1"], "stdout_lines": [["GigabitEthernet1       [up/up]", "    FE80::1:1", "    2001:DB8:ACAD:1::1"]]}
 
TASK [SAVE OUTPUT ./ios_configurations/] ***************************************
ok: [CSR1kv] => {"changed": false, "checksum": "60784fbaae4bd825b7d4f121c450effe529b553c", "dest": "ios_configurations/show_run_CSR1kv.txt", "gid": 900, "group": "devasc", "mode": "0664", "owner": "devasc", "path": "ios_configurations/show_run_CSR1kv.txt", "size": 67, "state": "file", "uid": 900}
 
PLAY RECAP *********************************************************************
CSR1kv                     : ok=3    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```
 
Le sujet attend `ok=3 changed=2 failed=0` au premier lancement. La liste `commands` montre les lignes réellement envoyées au routeur.
 
**Mon constat :** l'exécution réussit (`ok=3`, `changed=1`, `failed=0`). Les deux commandes d'adressage IPv6 sont renvoyées alors que les adresses étaient déjà configurées. L'explication probable est la casse : le playbook les écrit en minuscules et la configuration les affiche en majuscules, or `ios_config` compare le texte des lignes. Le fichier de sortie, identique, n'est pas modifié. Le nom du play est resté celui de la sauvegarde ; il serait plus clair de le nommer `CONFIGURE IPv6 ADDRESSING`.
 
**Capture 1.5** : fichier `ios_configurations/show_run_CSR1kv.txt`.
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-csr1000v$ cat ios_configurations/show_run_CSR1kv.txt
GigabitEthernet1       [up/up]
    FE80::1:1
    2001:DB8:ACAD:1::1
```
 
**Mon constat :** GigabitEthernet1 est `up/up` avec l'adresse link-local `FE80::1:1` et l'adresse globale `2001:DB8:ACAD:1::1`, conformément au résultat attendu. Malgré son nom, ce fichier contient la sortie de `show ipv6 interface brief` : le nom est celui défini par `dest` dans mon playbook.
 
**Vérification sur le routeur** : extrait de `show running-config`.
 
```text
interface GigabitEthernet1
 description IPv6 ADDRESS
 ip address 172.18.11.25 255.255.255.0
 negotiation auto
 ipv6 address FE80::1:1 link-local
 ipv6 address 2001:DB8:ACAD:1::1/64
 no mop enabled
 no mop sysid
```
 
**Mon constat :** la description `IPv6 ADDRESS`, l'adresse link-local `FE80::1:1` et l'adresse globale `2001:DB8:ACAD:1::1/64` prévues par le playbook sont présentes. L'adresse IPv4 est conservée.
 
### Ce que ce TP m'a appris
 
- L'inventaire et `ansible.cfg` définissent les équipements visés et le comportement d'Ansible.
- Un playbook YAML enchaîne des tâches. `register` récupère une sortie et `copy` l'enregistre.
- `ios_command` sert à consulter, `ios_config` à modifier la configuration.
## TP2 : Ansible, installation d'un serveur Web
 
L'objectif est d'installer Apache avec Ansible puis de le faire écouter sur le port 8081.
 
### Préparation
 
```bash
sudo systemctl start ssh
ip addr show dummy0
```
 
**Capture 2.0** : adresses de l'interface `dummy0`.
 
```text
3: dummy0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default qlen 1000
    inet 192.0.2.1/32 scope global dummy0
    inet 192.0.2.2/32 scope global dummy0
    inet 192.0.2.3/32 scope global dummy0
    inet 192.0.2.4/32 scope global dummy0
    inet 192.0.2.5/32 scope global dummy0
```
 
**Mon constat :** `dummy0` porte les adresses `192.0.2.1` à `192.0.2.5` en /32. L'adresse `192.0.2.3`, utilisée pour le serveur Web, est bien présente.
 
Je me place ensuite dans le dossier du TP :
 
```bash
cd ~/labs/devnet-src/ansible/ansible-apache
```
 
Dans le dossier `ansible-apache`, fichier `hosts` :
 
```ini
[webservers]
192.0.2.3 ansible_ssh_user=devasc ansible_ssh_pass=Cisco123!
```
 
Fichier `ansible.cfg` :
 
```ini
[defaults]
inventory=./hosts
host_key_checking=False
retry_files_enabled=False
```
 
### Test de communication
 
```bash
ansible webservers -m ping
ansible webservers -m command -a "/bin/echo hello world"
```
 
**Capture 2.1** : résultat des deux commandes.
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ ansible webservers -m ping
192.0.2.3 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
 
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ ansible webservers -m command -a "/bin/echo hello world"
192.0.2.3 | CHANGED | rc=0 >>
hello world
```
 
La réponse `pong` valide la connexion SSH et la présence de Python sur la cible. Ce n'est pas un ping ICMP.
 
**Mon constat :** la cible répond `pong` et Ansible y détecte `/usr/bin/python3`. La commande `echo` renvoie `hello world` avec le code retour 0. L'état `CHANGED` est normal : le module `command` signale un changement même si la commande ne modifie rien.
 
Fichier `test_apache_playbook.yaml`, lancé avec `ansible-playbook -v` :
 
```yaml
---
- hosts: webservers
  tasks:
    - name: run echo command
      command: /bin/echo hello world
```
 
**Capture 2.2** : exécution du playbook de test.
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ ansible-playbook -v test_apache_playbook.yaml
Using /home/devasc/labs/devnet-src/ansible/ansible-apache/ansible.cfg as config file
 
PLAY [webservers] **************************************************************
 
TASK [Gathering Facts] *********************************************************
ok: [192.0.2.3]
 
TASK [run echo command] ********************************************************
changed: [192.0.2.3] => {"changed": true, "cmd": ["/bin/echo", "hello", "world"], "delta": "0:00:00.005752", "end": "2026-11-26 14:47:15.700654", "rc": 0, "start": "2026-11-26 14:47:15.694902", "stderr": "", "stderr_lines": [], "stdout": "hello world", "stdout_lines": ["hello world"]}
 
PLAY RECAP *********************************************************************
192.0.2.3                  : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```
 
**Mon constat :** les deux tâches réussissent (`ok=2`, `changed=1`, `failed=0`) : la collecte des informations, puis la commande `echo`, dont la sortie `stdout` vaut `hello world`. Le mode `-v` affiche le détail de l'exécution.
 
### Installation d'Apache
 
Fichier `install_apache_playbook.yaml` :
 
```yaml
---
- hosts: webservers
  become: yes
  tasks:
    - name: INSTALL APACHE2
      apt: name=apache2 update_cache=yes state=latest
 
    - name: ENABLED MOD_REWRITE
      apache2_module: name=rewrite state=present
      notify:
        - RESTART APACHE2
 
  handlers:
    - name: RESTART APACHE2
      service: name=apache2 state=restarted
```
 
```bash
ansible-playbook -v install_apache_playbook.yaml
sudo systemctl status apache2
```
 
**Capture 2.3** : exécution du playbook et état du service.
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ ansible-playbook -v install_apache_playbook.yaml
Using /home/devasc/labs/devnet-src/ansible/ansible-apache/ansible.cfg as config file
 
PLAY [webservers] **************************************************************
 
TASK [Gathering Facts] *********************************************************
ok: [192.0.2.3]
 
TASK [INSTALL APACHE2] *********************************************************
ok: [192.0.2.3] => {"cache_update_time": 1795703512, "cache_updated": true, "changed": false}
 
TASK [ENABLED MOD_REWRITE] *****************************************************
ok: [192.0.2.3] => {"changed": false, "result": "Module rewrite enabled"}
 
PLAY RECAP *********************************************************************
192.0.2.3                  : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ sudo systemctl status apache2
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled; v>
     Active: active (running) since Wed 2026-11-18 14:54:56 UTC; 1 w>
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 26712 ExecReload=/usr/sbin/apachectl graceful (code=exi>
   Main PID: 11577 (apache2)
      Tasks: 55 (limit: 4627)
     Memory: 8.3M
     CGroup: /system.slice/apache2.service
             ├─11577 /usr/sbin/apache2 -k start
             ├─26716 /usr/sbin/apache2 -k start
             └─26717 /usr/sbin/apache2 -k start
[...]
Nov 26 00:00:49 labvm systemd[1]: Reloading The Apache HTTP Server.
Nov 26 00:00:49 labvm systemd[1]: Reloaded The Apache HTTP Server.
```
 
`become: yes` donne les droits sudo. Le handler ne s'exécute que si une tâche qui le notifie a provoqué un changement.
 
**Mon constat :** le playbook se termine sans erreur (`ok=3`, `changed=0`, `failed=0`). Apache était déjà installé et le module `rewrite` déjà activé : Ansible n'a donc rien modifié et le handler n'a pas redémarré le service. La liste des paquets a toutefois été actualisée (`cache_updated: true`).
 
Le service est `enabled` et `active (running)` depuis le 18 novembre 2026. Les rechargements journaliers vers minuit correspondent vraisemblablement à la rotation des journaux.
 
### Changement du port d'écoute
 
Au moment de mon relevé, les deux fichiers étaient déjà configurés sur le port 8081 ; je n'ai donc pas de capture de l'état initial sur le port 80.
 
Fichier `install_apache_options_playbook.yaml` :
 
```yaml
---
- hosts: webservers
  become: yes
  tasks:
    - name: INSTALL APACHE2
      apt: name=apache2 update_cache=yes state=latest
 
    - name: ENABLED MOD_REWRITE
      apache2_module: name=rewrite state=present
      notify:
        - RESTART APACHE2
 
    - name: APACHE2 LISTEN ON PORT 8081
      lineinfile:
        dest: /etc/apache2/ports.conf
        regexp: '^Listen 80'
        line: 'Listen 8081'
        state: present
      notify:
        - RESTART APACHE2
 
    - name: APACHE2 VIRTUALHOST ON PORT 8081
      lineinfile:
        dest: /etc/apache2/sites-available/000-default.conf
        regexp: '^<VirtualHost \*:80>'
        line: '<VirtualHost *:8081>'
        state: present
      notify:
        - RESTART APACHE2
 
  handlers:
    - name: RESTART APACHE2
      service: name=apache2 state=restarted
```
 
```bash
ansible-playbook install_apache_options_playbook.yaml
cat /etc/apache2/ports.conf
cat /etc/apache2/sites-available/000-default.conf
```
 
**Capture 2.5** : les deux fichiers de configuration (extrait pour le second).
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ cat /etc/apache2/ports.conf
# If you just change the port or add more ports here, you will likely also
# have to change the VirtualHost statement in
# /etc/apache2/sites-enabled/000-default.conf
 
Listen 8081
 
<IfModule ssl_module>
	Listen 443
</IfModule>
 
<IfModule mod_gnutls.c>
	Listen 443
</IfModule>
```
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ cat /etc/apache2/sites-available/000-default.conf
<VirtualHost *:8081>
[...]
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html
[...]
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
[...]
</VirtualHost>
```
 
**Capture 2.5 bis** : exécution de `install_apache_options_playbook.yaml`.
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-apache$ ansible-playbook -v install_apache_options_playbook.yaml
Using /home/devasc/labs/devnet-src/ansible/ansible-apache/ansible.cfg as config file
 
PLAY [webservers] **************************************************************
 
TASK [Gathering Facts] *********************************************************
ok: [192.0.2.3]
 
TASK [INSTALL APACHE2] *********************************************************
ok: [192.0.2.3] => {"cache_update_time": 1795704542, "cache_updated": true, "changed": false}
 
TASK [ENABLED MOD_REWRITE] *****************************************************
ok: [192.0.2.3] => {"changed": false, "result": "Module rewrite enabled"}
 
TASK [APACHE2 LISTEN ON PORT 8081] *********************************************
ok: [192.0.2.3] => {"backup": "", "changed": false, "msg": ""}
 
TASK [APACHE2 VIRTUALHOST ON PORT 8081] ****************************************
ok: [192.0.2.3] => {"backup": "", "changed": false, "msg": ""}
 
PLAY RECAP *********************************************************************
192.0.2.3                  : ok=5    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```
 
**Mon constat :** les cinq tâches réussissent sans modification (`ok=5`, `changed=0`, `failed=0`). Les fichiers étaient déjà dans l'état demandé, `lineinfile` ne les a donc pas réécrits et le handler n'a pas redémarré Apache. Cela illustre l'idempotence d'Ansible.
 
Les tâches de port doivent apparaître `changed` au premier lancement, puis `ok` ensuite. C'est l'idempotence d'Ansible.
 
**Mon constat :** `ports.conf` contient `Listen 8081` et l'hôte virtuel est déclaré en `*:8081`. Les deux lignes visées par le playbook ont donc bien la valeur attendue. Les directives du port 443 sont inchangées.
 
**Capture 2.6** : réponse du serveur sur `http://192.0.2.3:8081`.
 
```text
devasc@labvm:~$ curl -I http://192.0.2.3:8081
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 14:57:50 GMT
Server: Apache/2.4.41 (Ubuntu)
Last-Modified: Wed, 18 Nov 2026 14:34:38 GMT
ETag: "2aa6-6608de9217860"
Accept-Ranges: bytes
Content-Length: 10918
Vary: Accept-Encoding
Content-Type: text/html
```
 
**Mon constat :** Apache 2.4.41 répond `200 OK` sur le port 8081 et annonce une page HTML de 10 918 octets. Le changement de port est donc fonctionnel.
 
**Capture 2.7** : page affichée par le navigateur de DEVASC à l'adresse `192.0.2.3:8081`.
 
**[IMAGE 5 : glisser ici le fichier 05-apache-8081.png]**
 
**Mon constat :** le navigateur affiche la page par défaut d'Apache2 sous Ubuntu (« It works! ») sur le port 8081, ce qui confirme visuellement le résultat de `curl`. La mention « Not secure » est cohérente avec un accès en HTTP, sans chiffrement.
 
### Ce que ce TP m'a appris
 
- Un même playbook peut installer et configurer un groupe de serveurs.
- `become` élève les droits et un handler redémarre le service seulement après un changement.
- `lineinfile` modifie une ligne précise d'un fichier, repérée par une expression régulière.
## TP3 : modèles YANG avec pyang
 
L'objectif est de rendre lisible le modèle `ietf-interfaces` et d'en identifier les éléments. YANG modélise les données, NETCONF et RESTCONF les transportent.
 
```bash
cd ~/labs/devnet-src
mkdir pyang
cd pyang
wget https://raw.githubusercontent.com/YangModels/yang/master/vendor/cisco/xe/1693/ietf-interfaces.yang
pyang -v
pyang -f tree ietf-interfaces.yang
```
 
**Capture 3.1** : téléchargement du modèle et version de pyang.
 
```text
devasc@labvm:~/labs/devnet-src/pyang$ [ -f ietf-interfaces.yang ] || wget https://raw.githubusercontent.com/YangModels/yang/master/vendor/cisco/xe/1693/ietf-interfaces.yang
[...]
HTTP request sent, awaiting response... 200 OK
Length: 24248 (24K) [text/plain]
Saving to: ‘ietf-interfaces.yang’
[...]
2026-11-26 16:28:39 (5.14 MB/s) - ‘ietf-interfaces.yang’ saved [24248/24248]
 
devasc@labvm:~/labs/devnet-src/pyang$ ls -l
total 24
-rw-rw-r-- 1 devasc devasc 24248 Nov 26 16:28 ietf-interfaces.yang
devasc@labvm:~/labs/devnet-src/pyang$ pyang -v
pyang 2.2.1
```
 
**Mon constat :** le modèle est téléchargé (code 200, 24 248 octets) dans le dossier de travail, et pyang 2.2.1 est disponible.
 
**Capture 3.2** : arborescence produite par pyang.
 
```text
devasc@labvm:~/labs/devnet-src/pyang$ pyang -f tree ietf-interfaces.yang
ietf-interfaces.yang:6: error: module "ietf-yang-types" not found in search path
module: ietf-interfaces
  +--rw interfaces
  |  +--rw interface* [name]
  |     +--rw name                        string
  |     +--rw description?                string
  |     +--rw type                        identityref
  |     +--rw enabled?                    boolean
  |     +--rw link-up-down-trap-enable?   enumeration {if-mib}?
  +--ro interfaces-state
     +--ro interface* [name]
        +--ro name               string
        +--ro type               identityref
        +--ro admin-status       enumeration {if-mib}?
        +--ro oper-status        enumeration
        +--ro last-change?       yang:date-and-time
        +--ro if-index           int32 {if-mib}?
        +--ro phys-address?      yang:phys-address
        +--ro higher-layer-if*   interface-state-ref
        +--ro lower-layer-if*    interface-state-ref
        +--ro speed?             yang:gauge64
        +--ro statistics
           +--ro discontinuity-time    yang:date-and-time
           +--ro in-octets?            yang:counter64
           +--ro in-unicast-pkts?      yang:counter64
           +--ro in-broadcast-pkts?    yang:counter64
           +--ro in-multicast-pkts?    yang:counter64
           +--ro in-discards?          yang:counter32
           +--ro in-errors?            yang:counter32
           +--ro in-unknown-protos?    yang:counter32
           +--ro out-octets?           yang:counter64
           +--ro out-unicast-pkts?     yang:counter64
           +--ro out-broadcast-pkts?   yang:counter64
           +--ro out-multicast-pkts?   yang:counter64
           +--ro out-discards?         yang:counter32
           +--ro out-errors?           yang:counter32
```
 
Le message `module "ietf-yang-types" not found` signale une dépendance absente du dossier. Télécharger ce module au même endroit permet à pyang de la résoudre.
 
**Mon constat :** pyang affiche l'arborescence malgré l'erreur sur `ietf-yang-types`. Le module comporte deux branches : `interfaces`, en lecture et écriture (`rw`), pour la configuration, et `interfaces-state`, en lecture seule (`ro`), pour l'état et les statistiques. `interface*` est une liste dont la clé est `name`, `?` marque un nœud facultatif et `{if-mib}?` un nœud lié à une fonctionnalité. C'est la branche `interfaces` que j'ai interrogée avec NETCONF et RESTCONF. Les adresses IP n'apparaissent pas dans cet arbre : dans les réponses obtenues, elles proviennent du modèle `ietf-ip`.
 
| Notation | Signification |
| --- | --- |
| `rw` | Donnée de configuration, en lecture et écriture |
| `ro` | Donnée d'état, en lecture seule |
| `?` | Nœud facultatif |
| `*` | Liste ou leaf-list |
| `[name]` | Clé qui identifie chaque élément de la liste |
 
Le conteneur `interfaces` porte la configuration (nom, description, type, activation). La branche `interfaces-state` porte l'état et les statistiques. L'arborescence est bien plus rapide à lire que le fichier YANG brut.
 
### Ce que ce TP m'a appris
 
- YANG décrit la structure et le type des données, mais ne les transporte pas.
- La vue `tree` de pyang permet de repérer vite un nœud, par exemple la feuille `enabled`.
- Il existe des modèles constructeur (Cisco native) et des modèles communs (IETF, OpenConfig).
## TP4 : NETCONF
 
L'objectif est de lire et modifier la configuration du routeur avec NETCONF, qui utilise SSH (port 830), des données XML et des modèles YANG.
 
### Session NETCONF manuelle
 
J'ai réalisé cette session après le script ncclient et le playbook décrits plus bas : Loopback1 apparaît donc déjà dans la réponse.
 
```text
show platform software yang-management process
configure terminal
 netconf-yang
```
 
```bash
ssh root@172.18.11.25 -p 830 -s netconf
```
 
**Capture 4.1** : démons NETCONF/YANG sur R1.
 
```text
R1#show platform software yang-management process
confd            : Running
nesd             : Running
syncfd           : Running
ncsshd           : Running
dmiauthd         : Running
nginx            : Running
ndbmand          : Running
pubd             : Running
```
 
Extrait du message `hello` envoyé par le routeur (quelques capacités et la fin) :
 
```xml
[...]
<capability>urn:ietf:params:xml:ns:netconf:base:1.0?module=ietf-netconf&amp;revision=2011-06-01&amp;features=writable-running,rollback-on-error,validate,xpath</capability>
[...]
<capability>urn:ietf:params:xml:ns:yang:ietf-interfaces?module=ietf-interfaces&amp;revision=2014-05-08&amp;features=pre-provisioning,if-mib,arbitrary-names&amp;deviations=cisco-xe-ietf-ip-deviation</capability>
<capability>urn:ietf:params:xml:ns:yang:ietf-ip?module=ietf-ip&amp;revision=2014-06-16&amp;features=ipv6-privacy-autoconf,ipv4-non-contiguous-netmasks&amp;deviations=cisco-xe-ietf-ip-deviation</capability>
[...]
</capabilities>
<session-id>43</session-id></hello>]]>]]>
```
 
**Mon constat :** tous les démons affichés sont `Running`, dont `ncsshd`, le serveur SSH de NETCONF, et `nginx`, qui servira au TP5. À l'ouverture de la session, le routeur annonce ses capacités : les opérations supportées (`writable-running`, qui permet de modifier directement la configuration active, `rollback-on-error`, `validate`, `xpath`) et les modèles YANG avec leur révision. Les modèles IETF `ietf-interfaces` et `ietf-ip` sont accompagnés d'une déviation Cisco, c'est-à-dire d'écarts déclarés par rapport au modèle standard. Le message se termine par `session-id` 43 et le délimiteur `]]>]]>`.
 
Après le `hello` du routeur, j'envoie mon propre `hello`, la requête d'interfaces puis la fermeture :
 
```xml
<hello xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <capabilities>
    <capability>urn:ietf:params:netconf:base:1.0</capability>
  </capabilities>
</hello>
]]>]]>
 
<rpc message-id="103" xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <get>
    <filter>
      <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces"/>
    </filter>
  </get>
</rpc>
]]>]]>
 
<rpc message-id="9999999" xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <close-session/>
</rpc>
]]>]]>
```
 
**Capture 4.2** : sessions NETCONF vues depuis R1, pendant que ma session est ouverte.
 
```text
R1#show netconf-yang sessions
R: Global-lock on running datastore
C: Global-lock on candidate datastore
S: Global-lock on startup datastore
 
Number of sessions : 1
 
session-id  transport    username             source-host            global-lock
--------------------------------------------------------------------------------
43          netconf-ssh  root                 172.18.11.26           None
```
 
La réponse `rpc-reply` reprend le `message-id` de la requête, ce qui permet d'associer les deux.
 
**Mon constat :** le routeur voit une seule session, numéro 43, soit le `session-id` reçu dans son `hello`. Elle utilise `netconf-ssh`, avec l'utilisateur `root`, depuis la VM DEVASC (172.18.11.26), et ne pose aucun verrou global.
 
Réponse à la requête sur les interfaces (reçue sur une seule ligne, remise en forme ici) :
 
```xml
<rpc-reply xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" message-id="103">
  <data>
    <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
      <interface>
        <name>GigabitEthernet1</name>
        <description>IPv6 ADDRESS</description>
        <type xmlns:ianaift="urn:ietf:params:xml:ns:yang:iana-if-type">ianaift:ethernetCsmacd</type>
        <enabled>true</enabled>
        <ipv4 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip">
          <address>
            <ip>172.18.11.25</ip>
            <netmask>255.255.255.0</netmask>
          </address>
        </ipv4>
        <ipv6 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip">
          <address>
            <ip>2001:db8:acad:1::1</ip>
            <prefix-length>64</prefix-length>
          </address>
          <address>
            <ip>2001:db8:acad:1::1</ip>
            <prefix-length>64</prefix-length>
          </address>
        </ipv6>
      </interface>
      <interface>
        <name>Loopback1</name>
        <description>My first NETCONF loopback</description>
        <type xmlns:ianaift="urn:ietf:params:xml:ns:yang:iana-if-type">ianaift:softwareLoopback</type>
        <enabled>true</enabled>
        <ipv4 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip">
          <address>
            <ip>10.1.1.1</ip>
            <netmask>255.255.255.0</netmask>
          </address>
        </ipv4>
        <ipv6 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip"></ipv6>
      </interface>
    </interfaces>
  </data>
</rpc-reply>]]>]]>
```
 
Fermeture de la session :
 
```xml
<rpc-reply xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" message-id="9999999"><ok/></rpc-reply>]]>]]>
```
 
La réponse `103` contient les deux interfaces, GigabitEthernet1 et Loopback1, avec les mêmes données que le fichier produit par le playbook Ansible. La demande de fermeture reçoit `<ok/>`.
 
### Script ncclient
 
Je vérifie la présence de ncclient et je crée le dossier de travail :
 
```bash
pip3 list --format=columns | grep ncclient
mkdir -p ~/labs/devnet-src/netconf
cd ~/labs/devnet-src/netconf
```
 
Fichier `ncclient-netconf.py` :
 
```python
import xml.dom.minidom
from ncclient import manager
 
m = manager.connect(
    host="172.18.11.25",
    port=830,
    username="root",
    password="gtrnet",
    hostkey_verify=False
)
 
'''
print("#Supported Capabilities (YANG models):")
for capability in m.server_capabilities:
    print(capability)
'''
 
# Lecture de la configuration, filtree sur le modele natif
netconf_filter = ("subtree", """
<native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native" />
""")
 
netconf_reply = m.get_config(source="running", filter=netconf_filter)
print(xml.dom.minidom.parseString(netconf_reply.xml).toprettyxml())
 
# Nom d'hote
netconf_hostname = """
<config xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
    <native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
        <hostname>R1</hostname>
    </native>
</config>
"""
 
netconf_reply = m.edit_config(target="running", config=netconf_hostname)
print(xml.dom.minidom.parseString(netconf_reply.xml).toprettyxml())
 
# Creation de l'interface Loopback1
netconf_loopback = """
<config xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
    <native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
        <interface>
            <Loopback>
                <name>1</name>
                <description>My first NETCONF loopback</description>
                <ip>
                    <address>
                        <primary>
                            <address>10.1.1.1</address>
                            <mask>255.255.255.0</mask>
                        </primary>
                    </address>
                </ip>
            </Loopback>
        </interface>
    </native>
</config>
"""
 
netconf_reply = m.edit_config(target="running", config=netconf_loopback)
print(xml.dom.minidom.parseString(netconf_reply.xml).toprettyxml())
 
m.close_session()
```
 
```bash
python3 ncclient-netconf.py
```
 
**Difficulté rencontrée :** avec un filtre écrit sous la forme `<filter>...</filter>`, comme dans le sujet, `get_config` a échoué.
 
```text
ncclient.operations.rpc.RPCError: {'type': 'protocol', 'tag': 'unknown-element', 'severity': 'error', [...] <bad-element>filter</bad-element> [...] 'path': '/rpc/get-config'}
```
 
La balise `filter` était envoyée sans l'espace de noms NETCONF, et le routeur l'a refusée. La correction consiste à passer le filtre sous la forme `("subtree", ...)`, pour que ncclient ajoute l'espace de noms, et à le déclarer dans la balise `config`.
 
**Capture 4.3** : configuration reçue, filtrée sur le modèle natif (extrait abrégé, secrets non reproduits).
 
```xml
<rpc-reply xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" [...]>
  <data>
    <native xmlns="http://cisco.com/ns/yang/Cisco-IOS-XE-native">
      <version>17.3</version>
      [...]
      <hostname>R1</hostname>
      [...]
      <interface>
        <GigabitEthernet>
          <name>1</name>
          <description>IPv6 ADDRESS</description>
          <ip><address><primary>
            <address>172.18.11.25</address>
            <mask>255.255.255.0</mask>
          </primary></address></ip>
          <ipv6><address>
            <prefix-list><prefix>2001:DB8:ACAD:1::1/64</prefix></prefix-list>
            <prefix-list><prefix>2001:db8:acad:1::1/64</prefix></prefix-list>
            <link-local-address>
              <address>fe80::1:1</address>
              <link-local/>
            </link-local-address>
          </address></ipv6>
          [...]
        </GigabitEthernet>
      </interface>
      [...]
    </native>
  </data>
</rpc-reply>
```
 
**Mon constat :** la configuration arrive en XML, structurée selon le modèle YANG `Cisco-IOS-XE-native` : version 17.3, nom d'hôte, utilisateurs, route par défaut, services HTTP, interfaces et lignes vty. Loopback1 n'y figure pas, car la lecture a lieu avant sa création. J'observe deux entrées IPv6, identiques à la casse près, alors que la CLI n'en affiche qu'une. Je suppose que ce modèle compare les valeurs en tenant compte de la casse ; cela pourrait aussi expliquer le `changed=1` répété du TP1. La réponse contient également des données sensibles (condensats des secrets et mot de passe en clair) : l'accès NETCONF doit être protégé.
 
**Capture 4.4** : réponses aux deux `edit-config` (nom d'hôte, puis Loopback1).
 
```xml
<rpc-reply [...] message-id="urn:uuid:d5cd2568-2f5d-4db1-811a-7ecd2ed163e1">
  <ok/>
</rpc-reply>
 
<rpc-reply [...] message-id="urn:uuid:c0090b91-6da9-4566-a7db-d54ef2b6cc83">
  <ok/>
</rpc-reply>
```
 
Vérification sur le routeur :
 
```text
R1#show ip int br
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet1       172.18.11.25    YES manual up                    up
Loopback1              10.1.1.1        YES other  up                    up
 
R1#sh run | section int
[...]
interface Loopback1
 description My first NETCONF loopback
 ip address 10.1.1.1 255.255.255.0
interface GigabitEthernet1
 description IPv6 ADDRESS
 ip address 172.18.11.25 255.255.255.0
 negotiation auto
 ipv6 address FE80::1:1 link-local
 ipv6 address 2001:DB8:ACAD:1::1/64
 no mop enabled
 no mop sysid
```
 
**Mon constat :** le routeur répond `<ok/>` aux deux modifications. Loopback1 est créée avec l'adresse 10.1.1.1/24 et la description demandée, et elle est `up/up`. La colonne `Method` indique `other`, contre `manual` pour GigabitEthernet1, configurée en CLI. Le nom d'hôte était déjà R1 : la première modification ne change donc rien de visible. Le filtre `section int` affiche aussi des blocs `crypto pki`, car le mot « TrustPoint » contient « int » ; `show run | section interface` est plus précis.
 
Pour tester l'adresse en double, j'ajoute ce bloc au script, avant `m.close_session()` :
 
```python
netconf_loopback2 = netconf_loopback.replace(
    "<name>1</name>", "<name>2</name>").replace(
    "My first NETCONF loopback", "My second NETCONF loopback")
 
netconf_reply = m.edit_config(target="running", config=netconf_loopback2)
print(xml.dom.minidom.parseString(netconf_reply.xml).toprettyxml())
```
 
**Capture 4.5** : nouvelle exécution du script avec l'ajout de Loopback2 (fin de la sortie).
 
```text
[...]
<rpc-reply [...] message-id="urn:uuid:797101dc-3a28-4183-900e-77f895fe6650">
  <ok/>
</rpc-reply>
 
<rpc-reply [...] message-id="urn:uuid:b710a8d6-9715-484d-9f4e-ed1158862702">
  <ok/>
</rpc-reply>
 
Traceback (most recent call last):
  File "ncclient-netconf.py", line 67, in <module>
    netconf_reply = m.edit_config(target="running", config=netconf_loopback2)
  [...]
ncclient.operations.rpc.RPCError: inconsistent value: Device refused one or more commands
```
 
Vérification sur le routeur après le refus :
 
```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet1       172.18.11.25    YES manual up                    up
Loopback1              10.1.1.1        YES other  up                    up
```
 
**Mon constat :** la création de Loopback2 est refusée avec `inconsistent value: Device refused one or more commands`. Le message ne précise pas la commande en cause ; la seule valeur en conflit dans ma requête est l'adresse IP, déjà portée par Loopback1. L'exception n'étant pas interceptée, le script s'arrête avant `m.close_session()`. Lors de cette nouvelle exécution, les deux premières modifications répondent encore `<ok/>` : réappliquer une configuration déjà présente ne provoque pas d'erreur. Loopback1 figure aussi désormais dans la configuration lue au début du script.
 
Loopback2 n'apparaît pas sur le routeur : la modification a été rejetée en entier, y compris la création de l'interface et sa description, qui ne posaient pas de conflit à elles seules. Le routeur ne conserve donc pas de configuration partielle.
 
### Playbook Ansible avec NETCONF
 
J'utilise le modèle commun `ietf-interfaces`. L'opération `get` avec un filtre sur le conteneur `interfaces` cible les données de configuration. Fichier `netconf_get_interfaces.yaml`, dans `ansible-csr1000v` :
 
```yaml
---
- name: BACKUP INTERFACES WITH NETCONF
  hosts: CSR1kv
  gather_facts: false
  connection: netconf
  vars:
    ansible_port: 830
    ansible_network_os: default
  tasks:
    - name: GET ietf-interfaces
      netconf_get:
        filter: '<interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces"/>'
        display: pretty
      register: resultat
 
    - name: CREATE backup DIRECTORY
      file:
        path: backup
        state: directory
      delegate_to: localhost
 
    - name: SAVE XML FILE
      copy:
        content: "{{ resultat.output }}"
        dest: "backup/interfaces_{{ inventory_hostname }}.xml"
      delegate_to: localhost
```
 
```bash
ansible-playbook -v netconf_get_interfaces.yaml
cat backup/interfaces_CSR1kv.xml
```
 
**Capture 4.6** : exécution du playbook (sortie détaillée abrégée).
 
```text
devasc@labvm:~/labs/devnet-src/ansible/ansible-csr1000v$ ansible-playbook -v netconf_get_interfaces.yaml
Using /home/devasc/labs/devnet-src/ansible/ansible-csr1000v/ansible.cfg as config file
 
PLAY [BACKUP INTERFACES WITH NETCONF] ******************************************
 
TASK [GET ietf-interfaces] *****************************************************
ok: [CSR1kv] => {[...] "changed": false, "output": [...]}
 
TASK [CREATE backup DIRECTORY] *************************************************
ok: [CSR1kv -> localhost] => {"changed": false, [...] "path": "backup", [...]}
 
TASK [SAVE XML FILE] ***********************************************************
changed: [CSR1kv -> localhost] => {"changed": true, [...] "dest": "backup/interfaces_CSR1kv.xml", [...] "size": 1422, [...]}
 
PLAY RECAP *********************************************************************
CSR1kv                     : ok=3    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```
 
Contenu du fichier sauvegardé :
 
```xml
devasc@labvm:~/labs/devnet-src/ansible/ansible-csr1000v$ cat backup/interfaces_CSR1kv.xml
<data xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" xmlns:nc="urn:ietf:params:xml:ns:netconf:base:1.0">
  <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
    <interface>
      <name>GigabitEthernet1</name>
      <description>IPv6 ADDRESS</description>
      <type xmlns:ianaift="urn:ietf:params:xml:ns:yang:iana-if-type">ianaift:ethernetCsmacd</type>
      <enabled>true</enabled>
      <ipv4 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip">
        <address>
          <ip>172.18.11.25</ip>
          <netmask>255.255.255.0</netmask>
        </address>
      </ipv4>
      <ipv6 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip">
        <address>
          <ip>2001:db8:acad:1::1</ip>
          <prefix-length>64</prefix-length>
        </address>
        <address>
          <ip>2001:db8:acad:1::1</ip>
          <prefix-length>64</prefix-length>
        </address>
      </ipv6>
    </interface>
    <interface>
      <name>Loopback1</name>
      <description>My first NETCONF loopback</description>
      <type xmlns:ianaift="urn:ietf:params:xml:ns:yang:iana-if-type">ianaift:softwareLoopback</type>
      <enabled>true</enabled>
      <ipv4 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip">
        <address>
          <ip>10.1.1.1</ip>
          <netmask>255.255.255.0</netmask>
        </address>
      </ipv4>
      <ipv6 xmlns="urn:ietf:params:xml:ns:yang:ietf-ip"/>
    </interface>
  </interfaces>
</data>
```
 
**Mon constat :** le playbook s'exécute sans erreur (`ok=3`, `failed=0`). Le seul changement (`changed=1`) est l'écriture du fichier XML : la lecture NETCONF ne modifie pas le routeur et le dossier `backup` existait déjà. L'avertissement sur l'interpréteur Python n'a pas empêché l'exécution. Le filtre limite la réponse aux deux interfaces, GigabitEthernet1 et Loopback1, avec leur description, leur type, leur état activé et leurs adresses, sans les utilisateurs ni les secrets vus avec le modèle natif. L'adresse `2001:db8:acad:1::1` apparaît deux fois, en minuscules : cela correspond aux deux entrées, différant seulement par la casse, observées en capture 4.3. L'adresse de lien local `fe80::1:1` ne figure pas dans cette réponse.
 
### Ce que ce TP m'a appris
 
- Une session NETCONF commence par un échange de `hello`, puis utilise des messages RPC.
- `get-config` lit la configuration, `get` ajoute les données d'état et `edit-config` modifie.
- Les espaces de noms XML sont obligatoires : sans eux, le routeur rejette la requête.
- Un filtre limite la réponse aux données utiles.
- Une modification refusée (adresse en double) n'a laissé aucune configuration partielle.
- Un même routeur peut être lu avec un modèle Cisco (`Cisco-IOS-XE-native`) ou un modèle commun (`ietf-interfaces`).
- ncclient et Ansible évitent d'écrire les échanges XML à la main.
## TP5 : RESTCONF
 
L'objectif est d'interroger et de configurer le routeur par une API HTTPS, avec Postman puis Python.
 
### Activation du service
 
La configuration relevée avant ce TP contient déjà `ip http secure-server` et `ip http authentication local`, mais pas la ligne `restconf`. Il reste donc à activer RESTCONF.
 
```text
configure terminal
 restconf
 ip http secure-server
 ip http authentication local
 end
show platform software yang-management process
```
 
**Capture 5.1** : suppression de Loopback1, activation de RESTCONF et vérification.
 
```text
R1(config)# no interface Loopback1
R1(config)# restconf
R1(config)# ip http secure-server
R1(config)# ip http authentication local
R1(config)# end
R1#show platform software yang-management process
confd            : Running
nesd             : Running
syncfd           : Running
ncsshd           : Running
dmiauthd         : Running
nginx            : Running
ndbmand          : Running
pubd             : Running
 
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet1       172.18.11.25    YES manual up                    up
```
 
Le processus `nginx`, qui assure le HTTPS, doit être `Running`.
 
**Mon constat :** les démons sont tous `Running`, dont `nginx`, qui l'était déjà pendant le TP4. Loopback1 a bien été supprimée : seule GigabitEthernet1 reste dans la liste.
 
### Requêtes GET avec Postman
 
Je désactive la vérification des certificats SSL, choisis l'authentification Basic (root / gtrnet) et fixe `Accept` et `Content-Type` à `application/yang-data+json`.
 
| Requête | URL |
| --- | --- |
| Racine RESTCONF | `https://172.18.11.25/restconf/` |
| Toutes les interfaces | `https://172.18.11.25/restconf/data/ietf-interfaces:interfaces` |
| Une interface | `https://172.18.11.25/restconf/data/ietf-interfaces:interfaces/interface=GigabitEthernet1` |
 
**Difficulté rencontrée :** mon premier essai sur la racine a été refusé, avec une réponse en XML.
 
```xml
<errors xmlns="urn:ietf:params:xml:ns:yang:ietf-restconf">
    <error>
        <error-tag>access-denied</error-tag>
        <error-type>protocol</error-type>
    </error>
</errors>
```
 
**Capture 5.2** : réponse de la racine lors de l'essai suivant.
 
```json
{
    "ietf-restconf:restconf": {
        "data": {},
        "operations": {},
        "yang-library-version": "2016-06-21"
    }
}
```
 
**Mon constat :** le service RESTCONF répond d'abord `access-denied` : la demande atteint le routeur, mais elle n'est pas autorisée. La cause était l'authentification : après sa correction, la requête renvoie le code 200 OK et, en JSON, la ressource racine, avec les points d'entrée `data` et `operations` et la version `2016-06-21` de la bibliothèque YANG.
 
**Capture 5.3** : toutes les interfaces.
 
```json
{
    "ietf-interfaces:interfaces": {
        "interface": [
            {
                "name": "GigabitEthernet1",
                "description": "IPv6 ADDRESS",
                "type": "iana-if-type:ethernetCsmacd",
                "enabled": true,
                "ietf-ip:ipv4": {
                    "address": [
                        {
                            "ip": "172.18.11.25",
                            "netmask": "255.255.255.0"
                        }
                    ]
                },
                "ietf-ip:ipv6": {
                    "address": [
                        {
                            "ip": "2001:db8:acad:1::1",
                            "prefix-length": 64
                        }
                    ]
                }
            }
        ]
    }
}
```
 
Une seule interface (`.../interface=GigabitEthernet1`) :
 
```json
{
    "ietf-interfaces:interface": {
        "name": "GigabitEthernet1",
        "description": "IPv6 ADDRESS",
        "type": "iana-if-type:ethernetCsmacd",
        "enabled": true,
        "ietf-ip:ipv4": {
            "address": [
                {
                    "ip": "172.18.11.25",
                    "netmask": "255.255.255.0"
                }
            ]
        },
        "ietf-ip:ipv6": {
            "address": [
                {
                    "ip": "2001:db8:acad:1::1",
                    "prefix-length": 64
                }
            ]
        }
    }
}
```
 
En désignant l'interface par sa clé dans l'URL, la réponse ne contient que cet objet : la racine devient `ietf-interfaces:interface`, au singulier, sans liste.
 
L'adresse de GigabitEthernet1 est déjà configurée en statique (`manual`) : la configuration manuelle demandée par le sujet est donc faite. La réponse doit contenir `172.18.11.25`, ainsi que la description et les adresses IPv6 du TP1.
 
**Mon constat :** la réponse JSON suit le modèle `ietf-interfaces` et liste une seule interface, GigabitEthernet1, ce qui confirme la suppression de Loopback1. J'y retrouve la description, le type, l'état activé, l'adresse IPv4 172.18.11.25/24 et l'adresse IPv6. Celle-ci n'apparaît qu'une fois, alors que les réponses NETCONF du TP4 la montraient deux fois ; je n'ai pas vérifié la cause de cette différence.
 
### Requête PUT avec Postman
 
J'ai supprimé Loopback1, créée au TP4, avec `no interface Loopback1`. J'envoie ensuite un PUT sur `.../ietf-interfaces:interfaces/interface=Loopback1` avec ce corps :
 
```json
{
  "ietf-interfaces:interface": {
    "name": "Loopback1",
    "description": "My first RESTCONF loopback",
    "type": "iana-if-type:softwareLoopback",
    "enabled": true,
    "ietf-ip:ipv4": {
      "address": [
        { "ip": "10.1.1.1", "netmask": "255.255.255.0" }
      ]
    },
    "ietf-ip:ipv6": {}
  }
}
```
 
**Difficulté rencontrée :** mon premier PUT visait encore l'URL de GigabitEthernet1 et le routeur n'a pas reçu de corps exploitable.
 
```json
{
    "errors": {
        "error": [
            {
                "error-message": "0: end of file",
                "error-path": "/ietf-interfaces:interfaces/interface=GigabitEthernet1",
                "error-tag": "malformed-message",
                "error-type": "application"
            }
        ]
    }
}
```
 
Le message `end of file` indique que le routeur a atteint la fin du message sans y trouver de données. L'URL d'un PUT doit désigner l'interface à créer : un PUT remplace la ressource visée, et sur GigabitEthernet1 il pourrait couper l'accès au routeur.
 
**Capture 5.5** : PUT sur `interface=Loopback1`, réponse `201 Created`, puis vérification sur R1.
 
**[IMAGE 6 : glisser ici le fichier 06-postman-put-201.png]**
 
```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet1       172.18.11.25    YES manual up                    up
Loopback1              10.1.1.1        YES other  up                    up
```
 
Un code `201 Created` indique une création. Un `204 No Content` indique que la ressource existait et a été remplacée.
 
**Mon constat :** après correction de l'URL et du corps, le routeur répond `Created` : Loopback1 n'existait pas et vient d'être créée. Elle apparaît avec l'adresse 10.1.1.1, `up/up`, et la méthode `other`, comme lors de sa création par NETCONF au TP4.
 
### Script GET
 
Je crée le dossier de travail des scripts :
 
```bash
mkdir -p ~/labs/devnet-src/restconf
cd ~/labs/devnet-src/restconf
```
 
Fichier `restconf-get.py` :
 
```python
import json
import requests
 
requests.packages.urllib3.disable_warnings()
 
api_url = "https://172.18.11.25/restconf/data/ietf-interfaces:interfaces"
headers = {"Accept": "application/yang-data+json",
           "Content-Type": "application/yang-data+json"}
basicauth = ("root", "gtrnet")
 
resp = requests.get(api_url, auth=basicauth, headers=headers, verify=False)
print(resp)
print(json.dumps(resp.json(), indent=4))
```
 
```bash
python3 restconf-get.py
```
 
**Capture 5.6** : exécution de `restconf-get.py`.
 
```text
devasc@labvm:~/labs/devnet-src/restconf$ python3 restconf-get.py
<Response [200]>
{
    "ietf-interfaces:interfaces": {
        "interface": [
            {
                "name": "GigabitEthernet1",
                "description": "IPv6 ADDRESS",
                "type": "iana-if-type:ethernetCsmacd",
                "enabled": true,
                "ietf-ip:ipv4": {
                    "address": [
                        {
                            "ip": "172.18.11.25",
                            "netmask": "255.255.255.0"
                        }
                    ]
                },
                "ietf-ip:ipv6": {
                    "address": [
                        {
                            "ip": "2001:db8:acad:1::1",
                            "prefix-length": 64
                        }
                    ]
                }
            },
            {
                "name": "Loopback1",
                "description": "My first RESTCONF loopback",
                "type": "iana-if-type:softwareLoopback",
                "enabled": true,
                "ietf-ip:ipv4": {
                    "address": [
                        {
                            "ip": "10.1.1.1",
                            "netmask": "255.255.255.0"
                        }
                    ]
                },
                "ietf-ip:ipv6": {}
            }
        ]
    }
}
```
 
**Mon constat :** le script reçoit le code 200 et affiche en JSON les deux interfaces. Les données de GigabitEthernet1 sont identiques à celles obtenues avec Postman. Loopback1, créée par mon PUT, porte bien la description `My first RESTCONF loopback` et l'adresse 10.1.1.1/24.
 
### Script PUT
 
Fichier `restconf-put.py` :
 
```python
import json
import requests
 
requests.packages.urllib3.disable_warnings()
 
api_url = ("https://172.18.11.25/restconf/data/"
           "ietf-interfaces:interfaces/interface=Loopback2")
headers = {"Accept": "application/yang-data+json",
           "Content-Type": "application/yang-data+json"}
basicauth = ("root", "gtrnet")
 
yang_config = {
    "ietf-interfaces:interface": {
        "name": "Loopback2",
        "description": "My second RESTCONF loopback",
        "type": "iana-if-type:softwareLoopback",
        "enabled": True,
        "ietf-ip:ipv4": {
            "address": [{"ip": "10.2.1.1", "netmask": "255.255.255.0"}]
        },
        "ietf-ip:ipv6": {}
    }
}
 
resp = requests.put(api_url, data=json.dumps(yang_config), auth=basicauth,
                    headers=headers, verify=False)
 
if 200 <= resp.status_code <= 299:
    print("STATUS OK: {}".format(resp.status_code))
else:
    print("Error. Status code: {}\nMessage: {}".format(resp.status_code, resp.text))
```
 
```bash
python3 restconf-put.py
```
 
**Capture 5.7** : exécution de `restconf-put.py`.
 
```text
devasc@labvm:~/labs/devnet-src/restconf$ python3 restconf-put.py
STATUS OK: 201
```
 
**Mon constat :** le script obtient le code 201 : la ressource Loopback2 n'existait pas et le routeur l'a créée.
 
Vérification sur R1 :
 
```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet1       172.18.11.25    YES manual up                    up
Loopback1              10.1.1.1        YES other  up                    up
Loopback2              10.2.1.1        YES other  up                    up
```
 
Loopback2 est présente avec l'adresse 10.2.1.1, `up/up`. Le script Python a donc produit le même type de résultat que le PUT envoyé avec Postman.
 
### Ce que ce TP m'a appris
 
- RESTCONF désigne chaque ressource YANG par une URL.
- GET lit une ressource, PUT la crée ou la remplace.
- Le code HTTP indique le résultat de la demande.
- Désactiver la vérification du certificat n'est acceptable qu'en maquette.
## Conclusion
 
Ces TP présentent trois façons d'automatiser un équipement, de la commande CLI aux données structurées.
 
| Critère | Ansible par la CLI | NETCONF | RESTCONF |
| --- | --- | --- | --- |
| Transport | SSH | SSH, port 830 | HTTPS |
| Données | Commandes et texte | XML, modèles YANG | JSON ou XML, modèles YANG |
| Usage dans ces TP | Sauvegarde, IPv6, Apache | Lecture et modification par ncclient et Ansible | GET et PUT par Postman et Python |
 
La CLI est simple à prendre en main, mais ses sorties textuelles et sa gestion des erreurs limitent l'automatisation à grande échelle. NETCONF et RESTCONF apportent des données structurées. RESTCONF s'intègre facilement aux outils Web.
 
**Difficultés rencontrées :**
 
| TP | Difficulté | Cause et résolution |
| --- | --- | --- |
| TP1 | Le playbook IPv6 indique encore `changed=1` quand je le relance. | Cause probable : la différence de casse des adresses. Non vérifiée par une correction. |
| TP3 | pyang signale `ietf-yang-types` introuvable. | Dépendance absente du dossier ; l'arborescence s'affiche quand même. |
| TP4 | `get_config` renvoie `unknown-element` sur la balise `filter`. | Espace de noms manquant ; filtre passé sous la forme `("subtree", ...)` et espace de noms ajouté à `config`. |
| TP5 | La racine RESTCONF répond `access-denied`. | Authentification corrigée dans Postman. |
| TP5 | Le premier PUT renvoie `malformed-message` (`end of file`). | URL de GigabitEthernet1 et corps non reçu ; URL de Loopback1 et corps JSON renseignés. |
 
**Ce que j'en retiens :** ces TP m'ont montré comment passer d'une configuration saisie à la main à une configuration automatisée. Ansible est pratique pour répéter les mêmes tâches, tandis que NETCONF et RESTCONF permettent d'échanger des données structurées selon des modèles YANG. J'ai aussi appris à lire les messages d'erreur : un espace de noms oublié, une URL ou une authentification incorrecte suffisent à faire échouer une demande.
 
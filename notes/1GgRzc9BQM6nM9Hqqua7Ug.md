C:\Users\MBE\Downloads\19b2a7efbdd71b4c79d15d2b32fd9330e3ae7336f72d4c3fe4b612f86030663b.zip


1. Analyse statique
•	Ghidra (avec un JDK installé)
•	IDA Free (optionnel)
•	Detect It Easy (DIE)
•	PE-bear / PEview
•	Strings (Sysinternals)
•	Éditeur hexadécimal (HxD)
•	Resource Hacker
•	UPX (ligne de commande, utilisé au TP4)
2. Analyse dynamique
•	x64dbg
•	Process Monitor (Procmon)
•	Process Explorer (Sysinternals)
•	Process Hacker / System Informer
•	Autoruns
•	Regshot
•	Wireshark (avec le pilote de capture Npcap)
•	FakeNet-NG ou INetSim (simulation de services réseau)
•	Plugins x64dbg : ScyllaHide (Scylla est fourni avec x64dbg, utilisés au TP4)
3. Environnement
•	Python 3
•	Pip (installé avec Python 3) et le module pefile (pour scripter le triage)


























Étape 1 — Bilan de la récupération
Élément

Résultat

Archive

ZIP

Taille

254 360 octets

Contenu

Fichier EXE

Nom

Empreinte SHA-256 demandée

Famille attendue

DarkComet

Vérification SHA-256 du EXE

À effectuer

Étape 2 — Vérifier l'empreinte du fichier EXE
Pour éviter de décompresser un malware sur ton Windows habituel, ne l'extrais pas ici.

Utilise plutôt une machine virtuelle Windows isolée, sans réseau partagé, ou demande à ton enseignant l'environnement d'analyse prévu.

L'objectif sera de calculer l'empreinte SHA-256 du fichier EXE et de vérifier qu'elle correspond exactement à :


text
19b2a7efbdd71b4c79d15d2b32fd9330e3ae7336f72d4c3fe4b612f86030663b
Étape 3 — Compte rendu de ton TP
Tu peux déjà noter :

L'échantillon DarkComet a été récupéré sous forme d'une archive ZIP de 254 360 octets. L'inspection du contenu de l'archive a révélé un fichier exécutable Windows portant le nom correspondant à l'empreinte SHA-256 recherchée. L'empreinte du fichier exécutable reste à vérifier afin de confirmer son intégrité et son identité.

Petite question : as-tu accès à une machine virtuelle Windows pour effectuer la suite de l'analyse statique ?


![](https://g0v.hackmd.io/_uploads/rJg1FA10gXe.png)


![](https://g0v.hackmd.io/_uploads/rJmLA1RgXx.png)


![](https://g0v.hackmd.io/_uploads/Bye6e0y0eml.png)

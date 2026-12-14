MalwareBazaar est particulièrement adapté à une sélection pédagogique de samples.
Bonnes pratiques de manipulation
Avant toute analyse :
• Renommer le fichier avec une extension neutre (ex : .bin)
• Stocker le sample dans C:\Samples
• Noter immédiatement :
‣ hash SHA256
‣ source
‣ date de récupération
Étape 2 — Identification du fichier
Pour chaque échantillon :
• Relevez :
‣ Nom du fichier
‣ Taille
• Vérifiez le type réel du fichier (PE, .NET, etc.)
Outils recommandés :
• file
• Detect It Easy (DIE)
• PE-bear


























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

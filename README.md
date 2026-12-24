# Sly : Projet Msca

Jeu de survie à la troisième personne, en noir, blanc et gris. Sly, seule avec son revolver, face aux zombies et aux animaux sauvages. Le ciel, la végétation et la faune suivent le climat réel d'un lieu.

Gratuit : ni vente, ni don, ni publicité.

[Télécharger](#1-installer) · [Vidéos](https://www.youtube.com/@ProjetMsca)

![Le jeu : Sly devant des éléphants et des zombies](images/03-en-jeu.png)

Où en est le projet : le niveau d'essai est jouable, le jeu principal est en construction. Ce dépôt contient le programme prêt à lancer, ses mises à jour et ce guide. Il ne contient pas le code source.

## Sommaire

1. [Installer](#1-installer)
2. [L'écran d'accueil](#2-lécran-daccueil)
3. [Les réglages](#3-les-réglages)
4. [Jouer](#4-jouer)
5. [La pause](#5-la-pause)
6. [Le niveau d'essai et son panneau](#6-le-niveau-dessai-et-son-panneau)
7. [Les animaux](#7-les-animaux)
8. [Mettre à jour](#8-mettre-à-jour)
9. [En cas de problème](#9-en-cas-de-problème)
10. [Crédits](#10-crédits)

## 1. Installer

Il faut Windows 10 ou 11 en 64 bits et environ 550 Mo libres, archive comprise. Une connexion internet sert à lire la météo réelle.

Le jeu tient en deux archives, à cause de la taille limite de GitHub :

1. Télécharge [Projet-Msca-1.zip](https://github.com/agentia-GIT/sly/raw/main/Lanceur/Projet-Msca-1.zip) (98 Mo) et [Projet-Msca-2.zip](https://github.com/agentia-GIT/sly/raw/main/Lanceur/Projet-Msca-2.zip) (52 Mo).
2. Extrais-les **dans le même dossier**. Pour chacune : clic droit, **Extraire tout**, puis choisis le même emplacement, par exemple `C:\Jeux`.
3. Ouvre `Projet-Msca`, puis `Lanceur`, et lance `GZ.exe`.

Si `GZ.exe` manque ou s'il réclame un fichier `.dll`, les deux archives n'ont pas été extraites au même endroit.

Le programme n'est pas signé par un éditeur : Windows peut afficher un avertissement au premier lancement. Clique sur **Informations complémentaires**, puis **Exécuter quand même**, seulement si le fichier vient bien de cette page.

Garde les deux dossiers côte à côte, le second sert aux mises à jour :

```
Projet-Msca
├─ Lanceur     le jeu (GZ.exe)
└─ Update      les mises à jour à installer
```

Le jeu n'a encore été essayé que sous Linux pour cette version. Un souci sous Windows ? Dis-le dans [Issues](https://github.com/agentia-GIT/sly/issues).

## 2. L'écran d'accueil

![Écran d'accueil numéroté](images/01-accueil.png)

| N° | Rôle |
|---|---|
| 1 | Passer de l'accueil aux réglages |
| 2 | Le monde : le point noir marque le lieu tiré au hasard |
| 3 | Pays et ville |
| 4 | Jour ou nuit, température, pluie en mm et vent en km/h, en direct |
| 5 | Lancer le jeu principal. Tant qu'il n'est pas livré, le bouton tremble |
| 6 | Ouvrir le niveau d'essai, protégé par un mot de passe |
| 7 | Plein écran ou fenêtre |

## 3. Les réglages

![Écran des réglages numéroté](images/02-reglages.png)

| N° | Rôle |
|---|---|
| 1 | Ton matériel : carte graphique, processeur, disque |
| 2 | Les touches. Clique sur une touche, puis appuie sur la nouvelle |
| 3 | Les versions installées : programme, Sly, zombie, objets, végétation, animaux, palissade, terrain, sons |
| 4 | Mise à jour en ligne (pas encore active) |
| 5 | Installer une mise à jour depuis un fichier `.gzl` |
| 6 | Réglage automatique d'après ton matériel. Les petits points montrent les valeurs conseillées |
| 7 | Qualité, de 1 à 4 |
| 8 | Nombre de plantes et d'objets pour cette qualité |
| 9 | Résolution |
| 10 | Images par seconde, au maximum |
| 11 | Synchronisation avec l'écran |

Si le jeu saccade, baisse d'abord la qualité (7) : c'est elle qui change le plus de choses.

## 4. Jouer

| N° | À l'écran |
|---|---|
| 1 | Vie, sur 100 |
| 2 | Balles |
| 3 | Zombies encore debout |
| 4 | Lieu et météo |
| 5 | Viseur |
| 6 | Mini-carte |

### Les commandes

| Action | Clavier et souris | Manette Xbox |
|---|---|---|
| Se déplacer | Flèches | Stick gauche |
| Regarder, viser | Souris | Stick droit |
| Tirer | Clic gauche | RT |
| Courir | Ctrl droit | Clic du stick gauche |
| Sauter | Espace | A |
| S'accroupir | Alt Gr | B |
| Pause | Échap | Start |

Le saut change si Sly est arrêtée ou en mouvement : en courant, elle plonge et roule. Elle dégaine toute seule quand un danger approche.

### La mini-carte

<img src="images/04-mini-carte.png" width="300" alt="Mini-carte vue d'avion">

La carte tourne avec Sly : ce qui est devant elle est toujours en haut. Le trait blanc est la limite de la zone. Une croix marque une caisse de vie (+50), les balles marquent des munitions (+25). Les zombies et les animaux n'y figurent pas.

### Survivre

- Un zombie te repère à moins de 10 mètres. Une balle dans la tête suffit, sinon il en faut de 1 à 10.
- Monte sur une voiture ou un conteneur : au-dessus de 1,15 m, les zombies ne t'atteignent plus. Les grands animaux, eux, montent plus haut.
- Un vent de face te ralentit, un vent fort de côté te pousse.
- Accroupie, tu approches les animaux de plus près.

## 5. La pause

Appuie sur Échap. Tout se fige : Sly, les zombies, les animaux, la pluie, les nuages et les sons. La partie reprend exactement où elle en était.

![Écran de pause numéroté](images/05-pause.png)

| N° | Rôle |
|---|---|
| 1 | Reprendre |
| 2 | Recommencer le niveau |
| 3 | Revenir à l'accueil |
| 4 | Nombre de zombies, de 1 à 500. Le niveau se recharge |
| 5 | Replier ou déplier le panneau du niveau d'essai |

## 6. Le niveau d'essai et son panneau

C'est l'atelier du jeu : une zone de 500 m sur 500 m, relevée sur un vrai terrain et fermée par une palissade. Le panneau de droite règle tout. Mets le jeu en pause pour libérer la souris.

![Panneau du niveau d'essai](images/07-panneau.png)

| N° | Section | À quoi elle sert |
|---|---|---|
| 1 | Météo, mer et lieu | 15 temps tout prêts et un curseur pour chaque élément. Le son et le vent changent tout de suite ; **Recharger le décor** refait le ciel, la pluie et la neige |
| 2 | Carte, végétation et objets | Changer de climat (plantes et animaux suivent), aller à un bord de la zone, tout replacer au hasard |
| 3 | Vent et déplacements | Force du vent sur les personnages |
| 4 | Volumes | Ambiances et bruitages, séparément |
| 5 | Options du jeu | Zombies, qualité, vie et munitions infinies |
| 6 | Bruitages | Écouter chaque bruit |
| 7 | Ambiances | Écouter chaque ambiance |

### Tester les animaux

En haut du panneau, le banc d'essai montre les 20 animaux un par un.

![Banc d'essai des animaux numéroté](images/06-banc-animaux.png)

| N° | Rôle |
|---|---|
| 1 | L'animal en 3D, animé même en pause. Glisse pour tourner, molette pour zoomer |
| 2 | Ses mouvements : marche, course, attaque et d'autres selon l'espèce |
| 3 | Choisir l'espèce. Souligné : elle vit dans le climat de la zone |
| 4 | La faire venir devant Sly, avec le nombre et la distance choisis au-dessus |
| 5 | Donner un ordre aux animaux appelés. **Libre** leur rend leur comportement naturel |
| 6 | Reprendre le jeu pour les voir agir |
| 7 | Les rendre sans danger, ou rendre Sly invincible |
| 8 | Enlever les animaux appelés, les enlever tous, ou repeupler la zone |
| 9 | Quantité d'animaux dans la zone, de 0 à 3 fois la normale |

Un premier essai en cinq gestes :

1. Entre dans le niveau d'essai, lance la partie, puis appuie sur Échap.
2. Choisis **Lion**, puis **Course** pour voir son galop.
3. Règle **Distance** sur 30 m et clique sur **Faire venir devant Sly**.
4. Clique sur **Vie infinie**, puis sur **Attaque**.
5. Clique sur **Reprendre le jeu**.

## 7. Les animaux

![Les 20 animaux](images/08-animaux.png)

Chaque climat a ses espèces, réparties au hasard. Leur nombre suit la surface de la carte.

| Climat | Animaux |
|---|---|
| Polaire | Vipère, lemming, renard polaire, **ours blanc**, **ours brun** |
| Tempéré | Vipère, écureuil, sanglier, **ours brun** |
| Méditerranéen | Tarente, sanglier, lynx |
| Aride | Scinque, fennec |
| Tropical sec | Suricate, lycaon, **lion**, **éléphant** |
| Tropical humide | Dendrobate, **jaguar** |
| Montagnard | Salamandre, marmotte, chamois |

Seuls les cinq en gras attaquent et peuvent être tués. Une balle dans la tête compte pour trois.

| Animal | Avant d'attaquer | Balles | Dégâts par coup |
|---|---|---|---|
| Éléphant | Il déploie les oreilles et lève la trompe | 16 | 34 à 48 |
| Ours blanc | Il vient droit sur toi | 10 | 24 à 34 |
| Ours brun | Il se dresse | 8 | 18 à 30 |
| Lion | Il rampe, se fige si tu le regardes, puis bondit | 6 | 16 à 28 |
| Jaguar | Comme le lion | 5 | 16 à 26 |

Ils courent plus vite que toi, mais se fatiguent en quelques secondes. Les quinze autres fuient : terrier, tronc d'arbre, sable ou grands bonds.

![Les animaux dans le jeu](images/09-animaux-en-jeu.jpg)

## 8. Mettre à jour

Pas besoin de tout retélécharger : une mise à jour est un petit fichier `.gzl`.

1. Ouvre le dossier [`Update`](Update) de ce dépôt.
2. Télécharge les fichiers dont le numéro est plus grand que celui affiché dans tes réglages.
3. Pose-les dans ton dossier `Update`, à côté du dossier `Lanceur`, sans les renommer.
4. Lance `GZ.exe` : le jeu les vérifie et les installe tout seul.

| Fichier | Contenu |
|---|---|
| `programme-x.y.z.gzl` | Le jeu lui-même : écrans, règles, niveau |
| `animaux-x.y.z.gzl`, `vegetation-x.y.z.gzl`… | Une bibliothèque : modèles 3D, sons ou terrain |

Un fichier abîmé, modifié ou plus ancien est ignoré. Si une mise à jour du programme n'arrive pas à s'ouvrir, le jeu reprend la version livrée avec le lanceur.

Le fichier [`versions.json`](Update/versions.json) donne les versions en cours et l'empreinte SHA-256 de chaque fichier.

## 9. En cas de problème

| Problème | Solution |
|---|---|
| `GZ.exe` manque ou réclame un fichier `.dll` | Extrais les deux archives dans le même dossier |
| Windows bloque le lancement | Voir [Installer](#1-installer) |
| Le jeu saccade | Baisse la qualité, puis le nombre de zombies |
| Pas de météo | Vérifie la connexion internet |
| La mise à jour ne s'installe pas | Vérifie que `Update` est à côté de `Lanceur`, que le fichier n'a pas été renommé et que son numéro est plus grand |
| La souris reste bloquée dans le jeu | Appuie sur Échap |
| Autre chose | Décris-le dans [Issues](https://github.com/agentia-GIT/sly/issues), avec la version du programme et ta carte graphique |

## 10. Crédits

- Personnages et animations humaines : Mixamo
- Terrain et relief : IGN, BD TOPO et RGE ALTI, Licence Ouverte
- Météo : [Open-Meteo](https://open-meteo.com), CC BY 4.0
- Sons : Pixabay et Mixkit
- Moteur 3D : three.js, licence MIT. Fenêtre du lanceur : Electron, licence MIT

Les animaux, les objets et la végétation ont été créés pour ce projet.

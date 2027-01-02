# Sly : Projet Msca

Jeu de survie à la troisième personne, en noir, blanc et gris. Une seule couleur : le rouge du sang. Sly, seule avec son revolver, son fusil à pompe et sa machette, face aux zombies et aux animaux sauvages. Chaque partie se joue dans un vrai quartier, quelque part dans le monde, avec son relief, ses bâtiments et sa météo. La végétation, les animaux, les oiseaux et les insectes suivent son climat, sous un ciel de fin du monde.

Gratuit : ni vente, ni don, ni publicité.

[Télécharger](#1-installer) · [Site web](https://www.projetmsca.eu) · [Vidéos](https://www.youtube.com/@ProjetMsca)

![Le jeu : cinq zombies avancent vers Sly dans l'herbe sèche, entre une maison en ruine et une ville morte](images/03-en-jeu.png)

Où en est le projet : le jeu principal est en construction. Ce dépôt contient le programme prêt à lancer, ses mises à jour et ce guide. Il ne contient pas le code source.

## Sommaire

1. [Installer](#1-installer)
2. [L'écran d'accueil](#2-lécran-daccueil)
3. [Les réglages](#3-les-réglages)
4. [Jouer](#4-jouer)
5. [La pause](#5-la-pause)
6. [Les animaux, les oiseaux et les insectes](#6-les-animaux-les-oiseaux-et-les-insectes)
7. [Les ruines, les monuments, les ponts et les véhicules](#7-les-ruines-les-monuments-les-ponts-et-les-véhicules)
8. [Mettre à jour](#8-mettre-à-jour)
9. [En cas de problème](#9-en-cas-de-problème)
10. [Crédits](#10-crédits)

## 1. Installer

Il faut Windows 10 ou 11 en 64 bits et environ 600 Mo libres. Une connexion internet est nécessaire au premier lancement. Elle sert ensuite à charger le quartier et la météo du lieu tiré au hasard, et à chercher les mises à jour.

Un seul fichier suffit :

1. Télécharge [Projet-Msca.exe](https://github.com/agentia-GIT/sly/raw/main/Lanceur/Projet-Msca.exe) (98 Mo).
2. Double-clique dessus. Il installe le jeu pour toi seul, sans droits d'administrateur, pose un raccourci sur le bureau et dans le menu Démarrer, puis lance le jeu.
3. Au premier lancement, le jeu télécharge le reste tout seul (environ 100 Mo) : un trait noir avance en haut de la fenêtre.

Tu peux ensuite supprimer `Projet-Msca.exe`.

Le programme n'est pas signé par un éditeur : ton navigateur ou Windows peut afficher un avertissement. Clique sur **Informations complémentaires**, puis **Exécuter quand même**, seulement si le fichier vient bien de cette page.

Le jeu se trouve ici. Pour ouvrir ce dossier, copie l'adresse dans la barre de l'Explorateur :

```
%LOCALAPPDATA%\Programs\Projet-Msca
├─ Lanceur     le jeu (GZ.exe)
└─ Update      les mises à jour à installer à la main
```

Pour le retirer : **Paramètres** de Windows, **Applications**, **Projet Msca**, **Désinstaller**.

Tu avais déjà une version en archive ? Installe celle-ci, puis supprime l'ancien dossier `Projet-Msca`. Tes réglages et tes bibliothèques sont conservés.

Un souci sous Windows ? Dis-le dans [Issues](https://github.com/agentia-GIT/sly/issues).

## 2. L'écran d'accueil

![Écran d'accueil numéroté](images/01-accueil.png)

| N° | Rôle |
|---|---|
| 1 | Passer de l'accueil aux réglages |
| 2 | Le monde : le point noir marque le lieu tiré au hasard |
| 3 | Pays et ville |
| 4 | Jour ou nuit, température, pluie en mm et vent en km/h, en direct |
| 5 | Lancer le jeu principal. Tant qu'il n'est pas livré, le bouton tremble |
| 6 | Plein écran ou fenêtre. En plein écran, Sly garde la même taille : tu vois simplement plus de décor autour d'elle |
| 7 | L'écusson de Sly |

## 3. Les réglages

![Écran des réglages numéroté](images/02-reglages.png)

| N° | Rôle |
|---|---|
| 1 | Ton matériel : carte graphique, processeur, disque |
| 2 | Les touches. Clique sur une touche, puis appuie sur la nouvelle |
| 3 | Les versions installées : programme, Sly, zombie, objets, végétation, animaux, oiseaux, insectes, équipements d'énergie, monuments, passages, véhicules, palissade, terrain, sons |
| 4 | Le nuage : cherche les mises à jour sur ce dépôt et les installe toutes. Voir [Mettre à jour](#8-mettre-à-jour) |
| 5 | Installer une mise à jour depuis un fichier `.gzl` |
| 6 | Réglage automatique d'après ton matériel. Les petits points montrent les valeurs conseillées |
| 7 | Qualité, de 1 à 4 |
| 8 | Nombre de plantes et d'objets pour cette qualité |
| 9 | Résolution |
| 10 | Images par seconde, au maximum |
| 11 | Synchronisation avec l'écran |
| 12 | Le numéro de version du jeu |
| 13 | Trois liens : ce dépôt GitHub, le site web et la chaîne YouTube |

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

### Le lieu

Le lanceur tire une ville parmi 243, puis cherche autour un carré de 500 m où l'on peut circuler. Le jeu y reprend ce qui est cartographié : emprise des bâtiments, routes, voies ferrées, bois, plans d'eau et relief. Les pentes les plus raides sont adoucies pour rester praticables. Les bâtiments sont ensuite mis en ruine. Les épaves, les centrales, les monuments et les passages sont placés au hasard, en favorisant ceux du pays.

Les données ne demandent ni compte ni clé. Elles sont gardées sur ton PC, dans le dossier du jeu, pendant 60 jours et dans la limite de 150 Mo. Sans connexion, ou si le chargement dépasse 25 secondes, le jeu prend un terrain de secours livré avec lui.

Les régions peu cartographiées ont moins de bâtiments : c'est l'état des données libres, pas une panne.

Pendant le chargement, le plan du quartier se dessine trait par trait : relief, eau, bois, routes, puis bâtiments. Il bascule ensuite, les murs se lèvent, et la partie commence.

À l'horizon, les montagnes sont celles du lieu, jusqu'à 28 km.

### Le ciel et l'air

La fumée couvre le ciel, des villes mortes se découpent à l'horizon et quelques épaves brûlent encore. L'air change avec le climat et suit le vent du lieu.

| Climat | Dans l'air |
|---|---|
| Polaire | Givre, neige soufflée au ras du sol, cendre |
| Tempéré | Cendre, poussière, feuilles mortes |
| Méditerranéen | Poussière, cendre, quelques braises |
| Aride | Sable, poussière, tourbillons |
| Tropical sec | Poussière, suie, braises |
| Tropical humide | Spores, cendre, brume épaisse |
| Montagnard | Neige fine, givre, cendre, brume froide |

![Six climats, six ambiances](images/19-ambiances.jpg)

Quand le vent réel dépasse 45 km/h, il lève une tempête : de neige dans le froid, de sable dans les pays arides. On y voit moins loin.

Le nombre de particules baisse avec la qualité.

### La lumière

![Pluie, tir de nuit, fumée d'une épave et orage](images/21-image-et-casse.jpg)

- L'image va du noir profond au blanc. La seule couleur est le rouge du sang, sur les zombies et les animaux touchés, puis au sol.
- Les ombres suivent l'heure réelle du lieu. Longues le matin et le soir, courtes à midi, elles s'effacent sous un ciel couvert et reviennent la nuit quand la lune est assez pleine. Celles des nuages glissent sur le sol.
- La brume a une vraie épaisseur, plus dense près du sol. La fumée des incendies proches aussi.
- L'eau a des vagues, de l'écume au bord et des reflets de soleil. L'écorce mouillée fonce et brille.
- La pluie et la neige tombent en gouttes et en flocons, avec leurs éclaboussures au sol.
- Les tirs, les incendies et les éclairs éclairent vraiment le décor, et les obstacles font de l'ombre.
- Quand il pleut dans le lieu réel, la terre fonce, des flaques se forment et tout s'y reflète.
- En course et en plongeon, les bords de l'image filent légèrement. Sly reste nette.
- Les transformateurs, les pylônes et les feux abîmés crachent des étincelles quand tu passes près d'eux.
- Si le jeu passe sous 45 images par seconde, il retire de lui-même les effets les plus lourds.

### Les commandes

| Action | Clavier et souris | Manette Xbox |
|---|---|---|
| Se déplacer | Flèches | Stick gauche |
| Regarder, viser | Souris | Stick droit |
| Tirer, frapper | Clic gauche | RT |
| Changer d'arme | Molette de la souris | Y |
| Recharger le fusil | R, ou tout seul après un moment | X |
| Courir | Ctrl droit | Clic du stick gauche |
| Sauter | Espace | A |
| S'accroupir | Alt Gr | B |
| Pause | Échap | Start |

Le saut change si Sly est arrêtée ou en mouvement : en courant, elle plonge et roule. Elle dégaine toute seule quand un danger approche.

![Sly, sa casquette, sa queue de cheval et son fusil dans le dos](images/26-sly.jpg)

### Marcher, monter, grimper

![Sly pose les mains à plat sur le toit, se hisse, passe la jambe, puis se relève](images/23-grimper.jpg)

Il n'y a aucune touche à retenir : avance vers l'objet.

| Hauteur | Ce que fait Sly |
|---|---|
| Une marche, un trottoir | Elle passe sans ralentir |
| Jusqu'à 1 m environ | Elle monte toute seule |
| Jusqu'à 1,50 m environ | Elle pose les mains à plat, se hisse, passe la jambe et se relève dessus |
| Plus haut | Il faut trouver un autre appui, une voiture par exemple |

Quand tu ne touches à rien, elle attend à sa façon : elle regarde autour d'elle, tape du pied, met la main sur la hanche ou rajuste sa casquette. Le moindre mouvement l'interrompt.

Elle traverse les vraies ouvertures : portes, brèches, arches, conteneurs ouverts. Elle ne passe pas à travers un mur.

### Les trois armes

![Le revolver dans son étui, tenu à deux mains, puis le fusil en main et en joue](images/20-armes.jpg)

| | Revolver | Fusil à pompe | Machette |
|---|---|---|---|
| Au départ | 50 balles | 20 cartouches, dont 6 dans le fusil | Toujours là, sans munitions |
| Zombie | Une balle dans la tête, sinon de 1 à 10 | 2 coups | 2 coups |
| Portée | 80 m | 45 m, en gerbe : plusieurs zombies peuvent être touchés d'un coup | Environ 1 m, un zombie à la fois |
| Cadence | Rapide | Une cartouche par seconde environ, le temps de pomper | Deux coups qui s'enchaînent |
| Bruit | Attire à 30 m | Attire à 34 m | N'attire personne |

Le revolver est rangé dans un étui, sur la hanche droite. Le fusil est à l'épaule gauche quand Sly ne s'en sert pas. Les six barrettes du cartouche montrent ce qu'il reste dans le fusil, le petit chiffre la réserve. Elle recharge cartouche par cartouche. Tu peux tirer sans attendre la fin. Un zombie abattu est projeté en arrière avant de tomber, plus loin au fusil qu'au revolver.

![La machette à la ceinture, en main, puis plantée dans un zombie](images/27-machette.jpg)

La machette arrive avec la version 30.1. Elle est dans un étui de cuir, sur la hanche gauche. La molette passe du revolver au fusil, puis à la machette. Quand il ne reste plus une balle ni une cartouche, un clic suffit : Sly la sort toute seule.

- Vise à peu près : elle se tourne vers le zombie le plus proche et fait le pas qui manque.
- La lame se plante dans le corps et s'arrête. Le zombie recule d'un pas, et son attaque est coupée. Sly ressort la lame et peut enchaîner.
- Si tu cliques trop tôt, le coup part dès qu'il peut.
- Elle ne fait rien aux animaux ni aux objets pour l'instant.

Au casque, tu entends d'où viennent les zombies : devant, derrière ou sur le côté. Un grognement étouffé vient de derrière un mur.

### Ce qui te blesse aussi

![Le feu, un arc électrique et une tempête](images/25-dangers.jpg)

| Danger | Ce qu'il fait | Comment l'éviter |
|---|---|---|
| Le feu | Plus tu es près, plus tu perds de vie. Au cœur des flammes, tu tiens moins de 4 secondes. Tu brûles encore un court moment en sortant | Reste à 3 mètres |
| L'arc électrique | Il saute d'un transformateur ou d'un pylône abîmé, jusqu'à 2,4 m, plus loin sous la pluie | Contourne ce qui crache des étincelles |
| La fumée | Elle étouffe lentement | Passe du côté du vent |
| La chute | Sans mal jusqu'à 2,60 m. À 5 m, un tiers de ta vie | Descends par étapes |

Un pictogramme apparaît près de la vie : flamme, éclair ou fumée.

### Casser le décor

Les balles et les cartouches font sauter des éclats et de la poussière là où elles touchent. Seize objets légers se brisent en morceaux : palettes, fûts, cabines, abribus, bancs, barrières en béton, réfrigérateurs… Il faut de 2 à 6 balles selon la matière. Un objet brisé ne protège plus. Tout est réparé quand tu recommences le niveau.

### La mini-carte

<img src="images/04-mini-carte.png" width="300" alt="Mini-carte vue d'avion">

La carte tourne avec Sly : ce qui est devant elle est toujours en haut. Le trait blanc est la limite de la zone. Une croix marque une caisse de vie (+50), les balles marquent des munitions (+25 balles et +6 cartouches). Les zombies et les animaux n'y figurent pas.

### Les zombies

![Un zombie de près, un groupe de nuit, une horde sous l'orage, des cheveux qui cachent un visage](images/22-zombies.jpg)

Aucun ne ressemble au suivant. Certains ont une chemise en lambeaux, les côtes à nu, un bras arraché ou des cheveux qui cachent le visage. Leur mâchoire pend, leur tête tressaute, et tes balles laissent des plaies rouges là où elles touchent. La nuit, leurs yeux luisent de loin.

- Un zombie te voit à moins de 10 mètres. Il crie, puis il vient.
- Un coup de feu s'entend à 30 mètres, 34 pour le fusil. Ceux qui l'entendent se tournent et marchent vers le bruit pendant une dizaine de secondes. Tire, puis change de place.

### Survivre

- Au revolver, une balle dans la tête suffit, sinon il en faut de 1 à 10. Au fusil ou à la machette, deux coups.
- Garde la machette pour un zombie isolé : elle ne fait pas de bruit, donc les autres ne viennent pas.
- Grimpe sur une voiture : au-dessus de 1,15 m, les zombies ne t'atteignent plus. Les grands animaux, eux, montent plus haut.
- Un vent de face te ralentit, un vent fort de côté te pousse.
- Les bâtiments en ruine s'ouvrent par une porte ou une brèche. On peut aussi tirer par les fenêtres.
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

## 6. Les animaux, les oiseaux et les insectes

![Les 20 animaux](images/06-animaux.png)

Eux aussi ont souffert : les flancs sont creux, les côtes se voient, le poil manque par plaques et la boue sèche sur les pattes. La pluie trempe leur pelage. La nuit, leurs yeux renvoient la lumière.

Chaque climat a ses espèces, réparties au hasard. Leur nombre suit la surface de la carte. Chacune a son allure, reprise d'études sur les vrais animaux : au pas, une patte arrière se pose, puis la patte avant du même côté. L'éléphant garde toujours un pied au sol, même pressé. L'ours pose toute la plante du pied et se dandine. L'écureuil bondit des deux pattes arrière.

| Climat | Animaux |
|---|---|
| Polaire | Vipère, lemming, renard polaire, **ours blanc**, **ours brun** |
| Tempéré | Vipère, écureuil, sanglier, **ours brun** |
| Méditerranéen | Tarente, sanglier, lynx |
| Aride | Scinque, fennec |
| Tropical sec | Suricate, lycaon, **lion**, **éléphant** |
| Tropical humide | Dendrobate, **jaguar** |
| Montagnard | Salamandre, marmotte, chamois |

Seuls les cinq en gras attaquent et peuvent être tués. Une balle dans la tête compte pour trois, une cartouche bien placée aussi.

| Animal | Avant d'attaquer | Balles | Dégâts par coup |
|---|---|---|---|
| Éléphant | Il déploie les oreilles et lève la trompe | 16 | 34 à 48 |
| Ours blanc | Il vient droit sur toi | 10 | 24 à 34 |
| Ours brun | Il se dresse | 8 | 18 à 30 |
| Lion | Il rampe, se fige si tu le regardes, puis bondit | 6 | 16 à 28 |
| Jaguar | Comme le lion | 5 | 16 à 26 |

Chacun a plusieurs attaques : coup de patte, frappe dressé sur les pattes arrière et morsure pour les félins et les ours ; coup de défenses, piétinement et coup de trompe pour l'éléphant. Blessé, l'animal boite et ralentit.

![Une foulée du lion, de l'ours brun, de l'éléphant, du chamois, de l'écureuil et du renard polaire](images/08-mouvements.jpg)

Ils courent plus vite que toi, mais se fatiguent en quelques secondes. Les quinze autres fuient : terrier, tronc d'arbre, sable ou grands bonds.

![Les animaux dans le jeu](images/07-animaux-en-jeu.jpg)

### Les oiseaux

Il y en a 50. Ceux du pays viennent en premier, puis ceux du même continent, et le climat compte aussi. Ils marchent, se perchent, planent ou volent en bande. Ils s'envolent si tu approches trop ou si tu tires. Ils ne font aucun dégât et les balles ne les touchent pas.

![Les 50 oiseaux](images/17-oiseaux.jpg)

### Les insectes

Il y en a 50 aussi, choisis de la même façon : papillons, fourmis en file, cigales sur les troncs, lucioles la nuit, mouches autour des zombies tombés. Il n'y en a presque pas dans le froid. Accroupis-toi pour les voir de près.

![Les 50 insectes](images/18-insectes.jpg)

## 7. Les ruines, les monuments, les ponts et les véhicules

Plus personne n'entretient les bâtiments : murs percés, toits crevés, enduit tombé, gravats et tags laissés par les survivants. Aux façades pendent des volets, des gouttières, des câbles et des balcons tordus. Les dégâts changent à chaque partie. La brique, la pierre, le béton et la rouille viennent de vraies photos de matières. Depuis la version 28, il y a deux fois plus d'objets sur la carte.

![Bâtiments en ruine](images/09-ruines.jpg)

### Les sols et les roches

En version 30, le sol n'est plus dessiné en carrés ni en lignes droites. La terre, l'herbe sèche, les feuilles mortes, les cailloux et la boue se mélangent comme dans la nature. Les routes s'émiettent sur les bords, se fissurent et se couvrent de terre. Les lacs et les rivières ont une berge de boue et de galets. Les cailloux, les gravats et les rochers viennent de vraies roches numérisées.

### Les plantes

Les 92 arbres et arbustes ont été refaits en version 29 : des branches qui poussent comme sur un vrai arbre, des rameaux et une écorce tirés de vraies photos. Le feuillage laisse passer la lumière et bouge avec le vent du lieu. Au sol, l'herbe sèche se couche sous le vent et sous les pas de Sly.

![Un lac bordé de boue, des rochers dans l'herbe, un désert craquelé et une plaine sous la neige](images/24-nature.jpg)

### Les monuments

Chaque zone compte au moins un monument, visible dès le départ dans la plupart des cas. Le premier vient presque toujours du pays où tu te trouves : chacun des 198 pays du jeu en a au moins un, et certains modèles servent à plusieurs pays. Tu peux entrer dans ceux qui sont ouverts et monter leurs marches.

![Quatre monuments dans le jeu](images/11-monuments-en-jeu.jpg)

Il y en a 100. Ce sont des interprétations réduites et simplifiées, pas des copies.

![Les 100 monuments et leurs pays](images/12-monuments.jpg)

### Les ponts, les barrages et les autres passages

Il en existe 50 : ponts, viaducs, barrages, écluses, tunnels, gués, bacs, passerelles, poste-frontière. Eux aussi suivent le pays, et chacun des 198 pays en a au moins un. Quand le quartier a une rivière, l'ouvrage est posé en travers ; sinon, il se trouve dans un creux du terrain ou au bord d'une route.

![Quatre passages dans le jeu](images/15-passages-en-jeu.jpg)

Tu peux monter sur la plupart de ceux qui ont une rampe. Beaucoup sont coupés au milieu.

![Les 50 passages et leurs pays](images/16-passages.jpg)

### Les équipements d'énergie

De grandes installations à l'abandon servent de repères de loin. Il en existe 39, choisies selon le pays : celles qui vont au bord de l'eau, près d'une route ou en plein champ sont placées en conséquence.

![Les 39 équipements d'énergie et leur pays](images/10-energies.jpg)

### Les véhicules

Les 50 véhicules vont de 1990 à 2026. Tu croises surtout ceux de la région : camions décorés au Pakistan, bus à étage au Royaume-Uni. Les modèles sont génériques, sans marque. Leur tôle est enfoncée et froissée.

![Quatre véhicules à l'abandon dans le jeu](images/13-vehicules-en-jeu.jpg)

![Les 50 véhicules, leur pays et leur année](images/14-vehicules.jpg)

## 8. Mettre à jour

Quand une nouveauté est disponible, un point noir apparaît sur l'onglet des réglages et sur le nuage. Clique sur le nuage. Le jeu cherche les nouveautés sur ce dépôt, télécharge ce qui est plus récent que ta version, le vérifie et l'installe. Un anneau autour du nuage et un trait en haut de la fenêtre montrent l'avancement. Si la connexion se coupe, le jeu réessaie, puis reprend là où il s'était arrêté.

| Le nuage devient | Signification |
|---|---|
| Une flèche qui tourne | Le jeu a été mis à jour, il redémarre tout seul |
| Une coche | Des bibliothèques ont été mises à jour |
| Un signe égal | Tu as déjà la dernière version |
| Un nuage barré | GitHub ne répond pas. Vérifie ta connexion et réessaie |
| Un cadenas | Un fichier est abîmé ou modifié : il a été refusé |
| Une croix | L'installation a échoué. Vérifie la place libre sur ton disque |

Le nuage fonctionne à partir de la version 23.4. Si ta version est plus ancienne, ou si une mise à jour reste bloquée, installe simplement [Projet-Msca.exe](#1-installer) par-dessus : il remet tout en ordre.

### À la main

1. Ouvre le dossier [`Update`](Update) de ce dépôt.
2. Télécharge les fichiers dont le numéro est plus grand que celui affiché dans tes réglages.
3. Dans les réglages, clique sur le dossier (5) et choisis-les. Tu peux aussi les poser dans ton dossier `Update`, sans les renommer, puis relancer le jeu.

| Fichier | Contenu |
|---|---|
| `programme-x.y.z.gzl` | Le jeu lui-même : écrans, règles, niveau |
| `0-programme-x.y.z.gzl` | Le même, réservé au nuage : il débloque les versions 25.1 et antérieures. Inutile à la main |
| `animaux-x.y.z.gzl`, `oiseaux-x.y.z.gzl`… | Une bibliothèque : modèles 3D, sons ou terrain |

Un fichier abîmé, modifié ou plus ancien est ignoré. Si une mise à jour du programme n'arrive pas à s'ouvrir trois fois de suite, le jeu reprend la version installée au départ. Un nouveau clic sur le nuage la réessaie.

Le fichier [`versions.json`](Update/versions.json) donne les versions en cours et l'empreinte SHA-256 de chaque fichier.

## 9. En cas de problème

| Problème | Solution |
|---|---|
| Une erreur ou un fichier `.dll` manquant au lancement | Relance `Projet-Msca.exe` : il répare l'installation |
| Le téléchargement du premier lancement s'arrête | Vérifie la connexion internet, puis clique sur le nuage dans les réglages |
| Windows bloque le lancement | Voir [Installer](#1-installer) |
| Le jeu saccade | Baisse la qualité, puis la résolution, puis le nombre de zombies |
| Pas de météo | Vérifie la connexion internet |
| Toujours le même terrain | Le quartier n'a pas pu être chargé : vérifie la connexion internet, puis relance une partie |
| Le nuage reste barré | Vérifie la connexion internet, ou fais la mise à jour [à la main](#à-la-main) |
| Le jeu reste sur la même version après chaque mise à jour | Installe [Projet-Msca.exe](#1-installer) par-dessus |
| La mise à jour à la main ne s'installe pas | Vérifie que le fichier n'a pas été renommé et que son numéro est plus grand |
| La souris reste bloquée dans le jeu | Appuie sur Échap |
| Le curseur de Windows reste visible en jeu | Installe la version 25.2 ou plus récente, puis clique une fois dans le jeu |
| Autre chose | Décris-le dans [Issues](https://github.com/agentia-GIT/sly/issues), avec la version du programme et ta carte graphique |

## 10. Crédits

- Corps et visage de Sly : MakeHuman (CC0). Zombies, habits et animations humaines : Mixamo
- Rues et bâtiments : [© les contributeurs d'OpenStreetMap](https://www.openstreetmap.org/copyright), [© OpenMapTiles](https://openmaptiles.org), tuiles servies par [OpenFreeMap](https://openfreemap.org)
- Relief : [Mapterhorn](https://mapterhorn.com/attribution)
- Terrain de secours : IGN, BD TOPO et RGE ALTI, Licence Ouverte
- Météo : [Open-Meteo](https://open-meteo.com), CC BY 4.0
- Écorces, sols, roches et matières : [ambientCG](https://ambientcg.com) et [Poly Haven](https://polyhaven.com), CC0
- Rameaux et feuilles : [EZ-Tree](https://github.com/dgreenheck/ez-tree), © 2024 Daniel Greenheck, licence MIT
- Sons : Pixabay et Mixkit
- Moteur 3D : three.js, licence MIT. Finition des objets, des véhicules, des monuments et des animaux : Blender, logiciel libre. Fenêtre du lanceur : Electron, licence MIT. Installateur : NSIS et 7-Zip

Les animaux, les oiseaux, les insectes, les objets, les véhicules, les monuments, les passages, les ruines, les centrales et la végétation ont été créés pour ce projet. Lettrage des tags : Permanent Marker, Saira Stencil One et Staatliches, polices libres.

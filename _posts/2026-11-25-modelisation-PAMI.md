---
title: "Modélisation des PAMI"
description: "Les chevaliers de la CDR 2027 prennent forme"
categories: [news, robotique]
---

Dans le cadre de la Coupe de France de Robotique 2027, j'ai modélisé un prototype pour les Petits Actionneurs Mobiles Indépendants (PAMI), homologable selon les nouvelles réglementations.

## Cahier des charges

| Type de contrainte | Point concerné | Contrainte |
|--------------------|-----------------|------------|
| Physique | Hauteur | 150mm < Hauteur < 175mm |
| Physique | Périmètre (non-déployé) | diamètre > 80mm et périmètre inférieur à 600 mm |
| Physique | Périmètre (déployé) | inférieur à 700mm |
| Physique | Poids | < 1.5kg |
| Homologation | Châssis | Le châssis des PAMI doit posséder un espace de 30 mm × 30 mm afin d'accueillir l'autocollant d'homologation |
| Jeu | Départ | Doivent tenir entièrement dans la zone de départ |
| Jeu | Placement | Les PAMI ne doivent pas être empilés sur la zone de départ (tous au sol) |
| Déplacement | Hauteur max | < 350mm d'altitude |
| Stratégie | Timer | Les PAMI ne doivent pas s'activer avant la 85ème seconde du match |

Pour la modélisation, seules les contraintes physiques sont importantes.

| Point concerné | Contrainte |
|-----------------|------------|
| Hauteur | 150mm < Hauteur < 175mm |
| Périmètre (non-déployé) | diamètre > 80mm et périmètre inférieur à 600 mm |
| Périmètre (déployé) | inférieur à 700mm |
| Poids | < 1.5kg |
| Châssis | Le châssis des PAMI doit posséder un espace de 30 mm × 30 mm afin d'accueillir l'autocollant d'homologation |

## Modélisation PAMI V1.0

Mon objectif principal était de partir des éléments obligatoires et de leur positionnement global dans le PAMI afin de décider d'une structure globale. Un autre objectif était de tirer avantage de la taille généreuse de ces nouveaux PAMI afin de créer des espaces assez larges pour le passage des câbles et faciliter l'assemblage ainsi que le travail électronique sur le PAMI monté.

J'ai donc découpé le PAMI en trois étages.

### Étage 1 - Déplacement et repérage

Le premier étage du PAMI est dédié au placement des roues, des moteurs pas à pas et du télémètre à ultrasons pour la détection d'obstacles. Un espace pour un servomoteur est prévu à l'arrière afin de prendre en compte le design préliminaire du canon imaginé par les membres actionneurs de l'équipe PAMI.

La base inférieure du châssis est conçue comme une plaque d'acrylique de dimensions 90 × 92 mm. Le support du télémètre à ultrasons agit comme pare-chocs.

{: .note}
>Au vu des actions des PAMI impliquant des contacts avec les PAMI adverses, j'ai choisi de positionner le télémètre à ultrasons de la manière la moins proéminente possible.

J'ai aussi modélisé deux colonnes qui serviront de points de fixation pour les étages supérieurs. Elles prolongent le pare-chocs et fixent les plaques des moteurs.

{% include modele3d.html src="/assets/models/Assemblage_PAMI_1-3.glb" titre="PAMI étage 1" %}

### Étage 2 - Carte électronique et actionneur

Afin de faciliter l'accès à la carte, j'ai voulu la placer en hauteur dans une zone accessible ; j'ai donc choisi l'avant. Les parois intermédiaires servent de socle pour le servomoteur de l'actionneur latéral (l'épée), et la batterie possède son espace à l'arrière qui sera complété au dernier étage. Le reste est laissé creux afin de permettre le passage des câbles des différents composants et de pouvoir les relier à la carte.

### Étage 3 - Capot, toit, tirette et BAU

Le troisième et dernier étage est principalement vide, car il ne sert qu'à élever le PAMI jusqu'à 150 mm obligatoires. Il est constitué d'entretoises fixées à une plaque sur laquelle sont prévus des trous pour le bouton d'arrêt d'urgence (BAU), le support du détecteur magnétique de la tirette et un passage pour la batterie.

J'ai aussi voulu ajouter un capot afin de pouvoir ouvrir l'avant et accéder à la carte électronique tout en ne la laissant pas exposée pendant le match.

{% include modele3d.html src="/assets/models/Assemblage-PAM_v1.glb" titre="PAMI V1.0" %}

## Modélisation PAMI V2.0

Après avoir partagé ma modélisation auprès des responsables du Makerspace (merci à eux), plusieurs points ont été évoqués :
- Le haut n'est pas assez large et pourrait être décompté du périmètre ; il est aussi trop ouvert.
- Le capot n'est pas pratique tel-quel.

J'ai donc revu ces deux points afin de corriger ces problèmes.

### Modifications de l'étage 2

Le toit de l'étage 2 est maintenant étendu sur tout le PAMI, tout en laissant suffisamment de place pour passer les câbles. Les fixations du capot se trouvent maintenant en bas et le capot lui-même est devenu une plaque droite, plus simple à découper qu'à imprimer courbe.

{% include modele3d.html src="/assets/models/Assemblage_PAMI_2-3.glb" titre="PAMI V2.0 étage 2" %}

### Modification de l'étage 3

L'étage 3 s'est aussi étendu sur toute la surface du PAMI maintenu par des entretoises. Un trou pour le verrou du capot a aussi été ajouté.

{% include modele3d.html src="/assets/models/Assemblage-PAMI_v2.glb" titre="PAMI V2.0 complet" %}
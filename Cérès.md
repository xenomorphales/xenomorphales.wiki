# Spécifications du projet Cérès

## Spécifications mécaniques

### Base roulante

- Diamètre de roue : 8 cm
- Couple moteur : 6 kg.cm

## Spécifications électroniques

## Spécifications micro-informatique

# Systèmes embarqués

## Positionnement

Le positionnement sur la table de Cérès sera réalisé par une simple odométrie, à l'aide des deux encodeurs incrémentaux embarqués. Dans le cas où le système de stratégie atteste l'inexactitude du positionnement dû à une divergence ou à un éventuel accident, le positionnement actuel de Cérès pourra être rectifié selon les informations données par BigBrother.

De plus, afin de limiter la divergence du système de positionnement (ou après une rectification de la position à l'aide de BigBrother qui a une précision approximative), le système de stratégie pourra, à sa guise, rectifier la position actuelle de Cérès. Cela sera généralement fait en calant Cérès contre une paroi fixe (à l'aide des fins de course) donnant ainsi un angle et une position sur un axe exactes.

## Détection

Le système de détection de Cérès utilisera les différents GP2 embarqués. Les GP2 seront utilisés en simple capteurs de présence et non de distance dû à leur précision relativement affectée par l'environnement ambiant. Pour ce faire, un seuil de tension devra être déterminé pour dire si, selon la tension mesurée à la sortie du GP2, un obstacle se trouve sur la trajectoire du dit GP2 ou non.

# Tests

[Test de traction](https://github.com/astralien3000/projet2016/wiki/Test-Traction)
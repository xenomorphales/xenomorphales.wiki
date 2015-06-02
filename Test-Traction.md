## Principe

Ce test a pour but de déterminer la force de traction requise pour faire bouger un robot poussant des éléments de jeu.

Voici un schéma décrivant le principe du test : 

![test_traction](http://astralien3000.github.io/projet2016/doc/test/test_traction.svg)

Le robot, privé de ses roues et ne reposant que sur ses patins, poussant un ou plusieurs éléments de jeu, est tiré par un fil, relié à un poids. La valeur de la masse qui permet au robot de se mouvoir et de pousser les éléments de jeu permet de déterminer la force nécessaire aux moteurs du robot pour pousser ces éléments.

Si `g` est l'accélération de la gravité. On a le lien entre la masse `m` mesurée et la force de traction : 
`F = m * g`

Si l'on considère que le robot a 2 roues, de rayon `r`, le couple requis pour le moteur est : 
`C = F * r / 2`

## Résultats

Nous avons réalisé ce test pour Cérès afin de choisir le moteur le plus rapide possible, qui soit capable de fournir un couple suffisant pour propulser Cérès et pousser n'importe quel élément de jeu.

### Mesures

Le robot a été lesté, et l'élément de jeu choisi a une surface de contact avec le sol et un poids surdimentionné par rapport aux élément réellement rencontrés à la coupe.

![](https://camo.githubusercontent.com/1932838f7a406f02abe3406f6290babd865947e1/687474703a2f2f6936322e74696e797069632e636f6d2f327976337279722e6a7067)

Les poids sont des batteries usagées, pesées par la suite : 

![](https://camo.githubusercontent.com/8321987821ba7bcc54e3ff3aa356675872a1ac52/687474703a2f2f6935382e74696e797069632e636f6d2f31307a746971662e6a7067)

![](https://camo.githubusercontent.com/01cbbe82696103bcba54a159ce62e23feb77b451/687474703a2f2f6935382e74696e797069632e636f6d2f3334376561676a2e6a7067)

### Calculs

En supposant qu'on aura une roue de 8 cm de diamètre : 
- m = 2.955 kg
- d = 8 cm
- r = d/2 = 4 cm

- Ctotal = m * r = 11.82 kg.cm
- Cmoteur = Ctotal / 2 = 5.91 kg.cm

En N.cm :
- g = 9.81 N/kg
- Cmoteur = 57,879 N.cm
Bienvenue dans le guide de montage de laboîte maker !
Ce tutoriel est composé de plusieurs étapes regroupées en deux sections :
* Une section **« assemblage »** regroupant les étapes de fabrication et de connexions électroniques 
* Une section **« code »** reprenant les étapes nécessaires à la programmation du microcontrôleur

## Assemblage
1. La première étape consiste à souder le connecteur 5 broches sécables sur un des modules « 4 matrices de LEDs » comme suit : (cette étape permet de pouvoir chaîner les deux modules et ne sera pas nécessaire si vous disposez d’un seul module)
2. Vous pouvez ensuite insérer le/les modules « 4 matrices de LEDs » dans le boîtier imprimé en 3D en vérifiant que les connecteurs extérieurs passent par les trous sur le côté (si vous disposez de deux modules « 4 matrices de LEDs », le module où vous avez soudé le connecteur doit se trouver en haut)
3. Connectez ensuite le microcontrôleur avec le/les matrices de LEDs comme suit :

Module « 4 matrices de LEDs »  |  Microcontrôleur
--|--
`VCC`  |  `USB`
`GND`  |  `GND`
`DIN`  |  `MOSI`
`CLK`  |  `SCK`
`CS`   |  `A5`

Notez que vous devez connecter le module « 4 matrices de LEDs » du haut à celui du bas (si vous disposez de deux modules)

1. Placer la plaque de PMMA découpée au laser sur le boîtier imprimé en 3D
1. Enfin, branchez le port USB du microcontrôleur à votre ordinateur et passez à la section « code »

# Code
1. Suivez le [tutoriel](https://github.com/laboiteproject/lenuage/wiki/Guide) création de compte sur https://lenuage.io/
2. 

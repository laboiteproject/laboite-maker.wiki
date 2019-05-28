Bienvenue dans le guide de montage de laboîte maker !
Ce tutoriel est composé de plusieurs étapes regroupées en deux sections :
* Une section **« assemblage »** regroupant les étapes de fabrication et de connexions électroniques 
* Une section **« code »** reprenant les étapes nécessaires à la programmation du microcontrôleur

## Assemblage
1. La première étape consiste à souder le connecteur « 5 broches sécable » sur un des modules « 4 matrices de LEDs » comme suit : (cette étape permet de pouvoir chaîner les deux modules et ne sera pas nécessaire si vous disposez d’un seul module)
2. Vous pouvez ensuite insérer le/les modules « 4 matrices de LEDs » dans le boîtier imprimé en 3D en vérifiant que les connecteurs extérieurs passent par les trous sur le côté (si vous disposez de deux modules « 4 matrices de LEDs », le module où vous avez soudé le connecteur doit se trouver en haut)
3. Connectez ensuite le microcontrôleur avec le/les matrices de LEDs comme suit :

Module « 4 matrices de LEDs »  |  Microcontrôleur
--|--
`VCC`  |  `USB`
`GND`  |  `GND`
`DIN`  |  `MOSI`
`CLK`  |  `SCK`
`CS`   |  `4`

![Connexions entre le microcontrôleur et le(s) module(s) « 4 matrices de LEDs »](https://github.com/laboiteproject/laboite-maker/raw/master/images/laboite_maker_bb.svg)

Notez que vous devez connecter le module « 4 matrices de LEDs » du haut à celui du bas (si vous disposez de deux modules)

4. Placer la plaque de PMMA découpée au laser sur le boîtier imprimé en 3D
5. Enfin, branchez le port USB du microcontrôleur à votre ordinateur et passez à la section « code »

# Code
1. Suivez le [tutoriel](https://github.com/laboiteproject/lenuage/wiki/Guide) de création de compte sur https://lenuage.io/. Ce site permet permet la configuration de votre boîtes et des informations qui seront affichées par celle-ci.
2. Télécharger les bibliothèques Arduino nécessaires au bon fonctionnement de votre boîte en utilisant le « Gestionnaire de bibliothèque » du logiciel Arduino

![](https://github.com/laboiteproject/laboite-maker/raw/master/images/install_library.gif)

(ou en cliquant sur les liens ci-dessous) :
   * [laboîte maker Library](https://github.com/laboiteproject/laboite-maker/archive/master.zip): librairie principale à déziper dans le répertoire `/libraries` de votre logiciel Arduino
   * [ArduinoJson Library v5](https://github.com/bblanchon/ArduinoJson/tree/5.x): librairie de _parsing JSON_
   * [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library): librairie graphique  
   * X Window System bitmap font: police de caractère personnalisée (à placer dans le répertoire `/Fonts` de la librairie Adafruit GFX)
   * [Max72xxPanel Library](https://github.com/markruys/arduino-Max72xxPanel): librairie graphique spécifique aux modules « 4 matrices de LEDs »
3. Téléversez le programme [laboiteMaker.ino](https://github.com/laboiteproject/laboite-maker/blob/master/examples/laboiteMaker/laboiteMaker.ino) et attendez que votre boîte démarre
4. Une fois démarrer, vous devez utiliser le "Moniteur Série" du logiciel Arduino pour configurer votre boîte (**moniteur série : 115200 baud, Pas de retour à la ligne**) :
- Pour configurer votre wifi, tapez le nom de votre réseau suivi de '/' suivi du mot de passe de votre réseau
- Pour configurer votre clé d'API, copiez-collez la suite de caractères du site [lenuage.io](https://lenuage.io/boites/) correspondant à la clé d'API de votre boîte (Ces actions doivent être menées pendant que le logo Wifi de votre boîte clignote au démarrage)
5. Prenez un thé 🍵, vous le méritez bien!
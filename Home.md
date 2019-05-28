Bienvenue sur le wiki laboîte maker !
Pour consulter directement le guide de montage, les instructions se trouvent [ici](assembly-instructions). Il existe également [une version .pdf du guide](https://github.com/laboiteproject/laboite-maker/raw/master/guide_laboite_v0.4.pdf). Si vous souhaitez en savoir plus sur le kit, c'est en dessous que ça se passe. 

La boîte maker se présente sous la forme d'un kit à monter soi-même composé de :

## Un microcontrôleur Adafruit HUZZAH32 (ou équivalent)
<img src="https://raw.githubusercontent.com/laboiteproject/laboite-maker/master/images/esp.png" width="62">

Ce microcontrôleur est le cerveau de laboîte, il récupère depuis [lenuage.io](http://lenuage.io/) les informations à afficher puis transmet ces données aux matrices de LED. Les modèles de microcontrôleur compatibles sont les suivants :

Microcontrôleur  | Prix | Testé
--|--|--
[Adafruit HUZZAH32 – ESP32 Feather Board](https://www.adafruit.com/product/3405) | ~24€ | ✅
[SparkFun ESP32 Thing](https://www.sparkfun.com/products/13907) | ~24€ | ✅
[NodeMCU ESP32](https://www.gotronic.fr/art-module-nodemcu-esp32-28407.htm) | ~12€ | ⛔️
[LOLIN D32](https://www.aliexpress.com/store/product/WEMOS-LOLIN32-V1-0-0-wifi-bluetooth-board-based-ESP-32-4MB-FLASH/1331105_32808551116.html) | ~6€ | ✅

## Matrices de LED
<img src="https://raw.githubusercontent.com/laboiteproject/laboite-maker/master/images/matrix.png" width="360">

Les matrices de LEDs permettent l'affichage des informations envoyées par le microcontrôleur. Chacune des 8 matrices est constituée de 64 LED pilotées par un circuit intégré appelé MAX7219. L'écran formé par ces 8 matrices comptera donc 512 LED pilotables individuellement et la luminosité de l'écran pourra être ajusté (16 niveaux de luminosité).

Microcontrôleur  | Prix | Testé
--|--|--
[MAX7219 Dot Matrix Module Microcontroller 4 In One Display with 5P Line 4 in 1 Red](https://fr.aliexpress.com/item/MAX7219-Dot-Matrix-Module-For-Arduino-Microcontroller-4-In-One-Display-with-5P-Line/32789160918.html?spm=a2g0s.9042311.0.0.40696c37VE3oTG) | 2×4€ | ✅
[MAX7219 Dot Matrix Module Microcontroller 4 In One Display with 5P Line 4 in 1 Green](https://fr.aliexpress.com/item/MAX7219-Dot-Matrix-Module-For-Arduino-Microcontroller-4-In-One-Display-with-5P-Line/32789160918.html?spm=a2g0s.9042311.0.0.40696c37VE3oTG) | 2×4€ | ✅

## Boîtier imprimé en 3D
<img src="https://raw.githubusercontent.com/laboiteproject/laboite-maker/master/images/enclosure.png" width="390">

L'écran de laboîte sera encadré par un boitier imprimé en 3D permettant de donner une rigidité à l'ensemble. Deux ouvertures sont présentes sur le côté pour laisser passer les fils des matrices et deux encoches sont présentes sur la face avant pour fixer le protège écran en PMMA. Les fichiers pour la fabrication se trouvent [ici](https://www.youmagine.com/designs/laboite-maker).

## Protège écran en PMMA
<img src="https://raw.githubusercontent.com/laboiteproject/laboite-maker/master/images/pmma.png" width="352">

L'écran de laboîte sera protégé par une pièce de PMMA découpée au laser et viendra s'enficher sur le boitier imprimé en 3D. Les fichiers pour la fabrication se trouvent [ici](https://www.youmagine.com/designs/laboite-maker).
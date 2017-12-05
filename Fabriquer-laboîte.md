# Matériel nécessaire
## Electronique
Voici la liste du matériel électronique nécessaire pour fabriquer votre boîte
* 1 x [Un module NodeMCU V3](https://fr.aliexpress.com/item/V2-4M-4FLASH-NodeMcu-Lua-WIFI-Networking-development-board-Based-ESP8266/32647690484.html?spm=a2g0w.search0104.3.17.mm7m5A&ws_ab_test=searchweb0_0,searchweb201602_1_10152_10065_10151_10344_10068_10345_10342_10343_10340_10341_10541_10562_10084_10083_10305_10304_10307_10306_10177_10302_10539_10312_10059_10313_10314_10184_10534_10533_100031_10103_10594_10557_10596_10595_10142_10107,searchweb201603_25,ppcSwitch_5&btsid=2d19ec4e-8572-45eb-89d3-b1ded1d99760&algo_expid=461be88b-0285-458d-8152-ee6c72a80bcb-2&algo_pvid=461be88b-0285-458d-8152-ee6c72a80bcb&rmStoreLevelAB=4)

![NodeMCU](https://cdn3.bigcommerce.com/s-vt19phz/products/2295/images/6250/NodeMCU_v2_Lua_based_ESP8266_development_kit_from_Tronixlabs_Australia_1__27558.1429861057.220.220.jpg?c=2)

* 2 x [Matrice de leds 4 x 8 x 8](https://fr.aliexpress.com/item/MAX7219-LED-Microcontr-leur-4-En-1-Affichage-Avec-5-P-Ligne-Dot-matrice-Module-de/32672670896.html?spm=a2g0w.search0104.3.18.oJak6L&ws_ab_test=searchweb0_0%2Csearchweb201602_1_10152_10065_10151_10344_10068_10345_10342_10343_10340_10341_10541_10562_10084_10083_10305_10304_10307_10306_10177_10302_10539_10312_10059_10313_10314_10184_10534_10533_100031_10103_10594_10557_10596_10595_10142_10107%2Csearchweb201603_25%2CppcSwitch_5&btsid=c9481431-ed9d-4aa2-ac69-c6929f8447ad&algo_expid=d938f2cd-f485-48dc-8bfc-b52f354ccc0f-2&algo_pvid=d938f2cd-f485-48dc-8bfc-b52f354ccc0f&rmStoreLevelAB=4)

![Leds](https://ae01.alicdn.com/kf/HTB1f2mJb8DH8KJjy1zeq6xjepXaz.jpg_220x220.jpg)

C'est tout !

## Pièces imprimées

TODO

# Branchement électronique

NodeMCU <=> Matrice LED

Vin <=> VCC

GND <=> GND

D7 <=> DIN

D8 <=> CS

D5 <=> CLK


![Shéma électronique](https://raw.githubusercontent.com/laboiteproject/laboite-maker/master/images/laboite_bb_1.png)


# Configuration du NodeMCU
La carte NodeMCU peut fonctionner de la même manière qu'un Arduino classique. Vous allez donc utiliser l'environnement de développement d'Arduino pour charger le firmware laboite sur la carte NodeMCU.

Pour cela, il faut : 

* Installer [l'environnement de développement d'Arduino (IDE)](https://www.arduino.cc/en/main/software)
* Installer [les driver de la carte NodeMCU sur l'IDE Arduino](http://www.instructables.com/id/Quick-Start-to-Nodemcu-ESP8266-on-Arduino-IDE/)

Si le programme **Blink** (*Fichier - Exemples - 01.Basics - Blink*) fonctionne sur votre NodeMCU, vous êtes prêt à configurer votre NodeMCU pour laboite.

## Chargement du micrologiciel

Commencez par télécharger 3 fichiers zip :

* [Programme principal de laboite](https://github.com/jlebunetel/ESP8266LenuageCore/archive/master.zip)
* [Programme permettant de gérer l'affichage de laboite](https://github.com/jlebunetel/ESP8266LaboiteScreen/archive/master.zip)
* [Programme permettant de gérer un affichage LED](https://github.com/jlebunetel/ESP8266LaboiteMAX72XX/archive/master.zip)

Il faut maintenant importer les bibliothèques téléchargées dans l'environnement de développement Arduino : 

* Menu *Croquis - Inclure une bibliothèque - Ajouter la bibliothèque .zip ...*
* Pointez vers l'un des fichiers zip téléchargé
* Répétez l'opération pour les deux autres fichiers

TODO : Installation de la bibliothèque WifiManager

TODO : Installation de la bibliothèque ArduinoJSON

Si tout c'est bien passé, un menu a été créé : *Fichier - Exemples - ESP8266LanguageCore-master*

![Screen1](https://raw.githubusercontent.com/laboiteproject/laboite-maker/master/images/load_sample.png)

## Récupérer une clé d'API
Il faut maintenant configurer le firmware avec un clé d'API. Si vous n'avez pas encore de clé API, vous pouvez en récupérer une en vous créant un compte laboite :

* Rendez-vous sur le site de configuratio de [laboite](http://dev.laboite.pro/)
* Créer un compte
* Lorsque vous êtes connectés, cliquez sur le lien [Mes boîtes](http://dev.laboite.pro/boites/)
* Bouton *Ajouter boîte*
* Copier l'url pour obtenir la clé

![API](https://raw.githubusercontent.com/laboiteproject/laboite-maker/master/images/api_key1.png)

## Configuration du firmware

Dans le firmware, entrez la clé d'API à la ligne : *"c970114b-3535-4675-a6c4-6395247942b9",   // api key* : 

    Lenuage lenuage(
      "http://dev.laboite.pro",                 // server url
      "c970114b-3535-4675-a6c4-6395247942b9",   // api key
      // the server ssl fingerprint is needed for a HTTPS connection
      // get it using the following command in a terminal:
      // echo | openssl s_client -connect redgick.com:443 |& openssl x509 -fingerprint -noout
      "09:02:E4:52:CA:EE:45:EB:EC:93:4B:46:91:63:87:62:81:BC:93:78"
    );
    
## Connexion à laboîte et connexion de laboite au WIFI

Lorsque le NodeMCU démarre, il tente de se connecter à un réseau WIFI. S'il n'y parvient pas (ce qui est le cas au premier démarrage), il démarre alors en mode **captif**. C'est à dire qu'une page WEB d'information sera chargée à la connexion.

* Démarrer le NodeMCU
* Avec une autre machine (ordinateur ou téléphone), se connecter au réseau WIFI (SSID) **laboite**
* Ouvrez un navigateur, la page suivante doit s'afficher

![SSID](https://raw.githubusercontent.com/laboiteproject/laboite-maker/master/images/ssid.png)

* Cliquer sur le bouton **Configure WIFI**

* Choisissez votre réseau WIFI et entrez le mot de passe
* Cliquez sur le bouton **Save**, le NodeMCU redémarre

Si le SSID **laboite** n'apparaît plus, BRAVO ! Le WIFI est bien configuré, votre boîte est à présent fonctionnelle !

# Configuration de laboîte en ligne

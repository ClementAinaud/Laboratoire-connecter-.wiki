# **Manuel de construction d'un Laboratoire Connecté**

![](https://www.digitalcorner-wavestone.com/wp-content/uploads/2014/05/Fotolia_52406568_Subscription_Monthly_XXL.jpg)

 ## **Liste des outils**

Matériel :
 
-	1 Raspberry
-	1 carte SD 
-	1 carte micro SD 
-	10 Arduino Uno
-	10 boîtier pour Arduino
-	1 fer à souder avec une éponge humidifiée à chaque utilisation
-	1 bobine de fil d’étain
-	8 capteurs thermiques Adafruit MCP9808 de précision I2C
-	2 capteurs thermiques Adafruit MAX31865
-	2 Sonde RTD PT100
-	52 câbles jumper mâle/femelle
-	1 câble ethernet (raspberry)
-	1 câble USB 2.0 micro B avec prise électrique

Logiciel :

-	SD card formatter
-	Arduino

Fichier :

-	Noobs_v2_4_5.zip
-	Adafruit_MCP9808_Library-master.zip
-	Adafruit_MAX31865-master.zip

## **Partie Électronique**
### **Installation d’un capteur Thermique de type MCP9808 Breakout Board**

(sources : http://adafru.it/1782)

Lorsque vous sortez le capteur de l’emballage, vous remarquerez qu’il est composé de deux parties. Une petite carte électronique et une rangée de 8 broches.

![](https://www.cjoint.com/doc/18_02/HBpjX1FmzJu_image25.jpg)

Tout d’abord nous allons devoir souder la rangée de broche sur le côté le plus court à l’aide d’un fer à souder afin de connecter le capteur sur une carte Arduino (J’ai utilisé la version uno genuino). Lorsque vous avez allumé le fer et laissez chauffer celui-ci vous allez pouvoir souder chaque patte, les morceaux de soudure doivent former un jolie cône recouvrant la totalité du trou. Pour plus de détail sur la soudure, regardez ce lien : http://www.interface-z.fr/conseils/soudure3.htm. 

Après la soudure Vérifier que les liaisons des broches fonctionnent à l’aide d’un multimètre. Placé le câble noir sur le port com et le câble rouge sur le port ohm (CHzVΩ).

![](https://www.cjoint.com/doc/18_02/HBpj0HUMtRu_image26.jpg)

Réglez le multimètre sur le symbole ![](https://www.cjoint.com/doc/18_02/HBpj2SkaSVu_image27.png) et appuyez sur le bouton rouge select pour déclencher un signal sonore lors de l’utilisation.  
Placez l'une des pointes des câbles du multimètre (n’importe lequel) sur l'extrémité de la soudure et l’autre pointe sur le bout de la broche opposé à la soudure. 

![](https://www.cjoint.com/doc/18_02/HBpj6WavwPu_image28.jpg)

Si un signal sonore retente de votre multimètre, c’est que la broche fonctionne et que vous pouvez la connecter à votre Arduino. 
Une fois les broches testées, suivez le branchement de cette image.

![](https://www.cjoint.com/doc/18_02/HBpkaPcNJQu_image28.png)

•	Création d’un lien entre « power 3.5V » et « Vdd »

•	Création d’un lien entre « digital Gnd » (partie digital) et le « Gnd » du capteur

•	Création d’un lien entre « analog in  A5 » et « SCL »

•	Création d’un lien entre « analog in A4 » et « SDA »

Pas d’inquiétude, vous n’êtes pas obligé de brancher le capteur sur une platine d’expérimentation, vous pouvez faire directement sur la carte secondaire.

![](https://www.cjoint.com/doc/18_02/HBponDvV40u_image37.png)

Après, nous devons programmer la carte Arduino avec le logiciel "Arduino" que vous allez installer sur le site officiel de Arduino depuis ce lien : https://www.arduino.cc/en/Main/Software
Prenez le lien qui correspond à votre système d’exploitation, et après avoir téléchargé votre fichier, exécutez-le pour installer le logiciel. 
Une fois Arduino installé, aller sur https://learn.adafruit.com/adafruit-mcp9808-precision-i2c-temperature-sensor-guide/arduino-code pour télécharger le fichier en langage C qui se trouve sur le rectangle vert « download adafruit MCP9808 library ». **_(disponible dans la partie code de Github)_**

![](https://www.cjoint.com/doc/18_02/HBtm5iEGATu_Image38.PNG)

Renommez le dossier non compressé Adafruit_MCP9808 et vérifiez que le dossier Adafruit_MCP9808 contient Adafruit_MCP9808.cpp et Adafruit_MCP9808.h
Placez le dossier de la bibliothèque Adafruit_MCP9808 dans votre dossier arduinosketchfolder / libraries / qui se situe dans le le disque C du PC .

Téléversez le programme en utilisant un câble USB d’imprimante sur l’ordinateur possédant Arduino et pour finir, insérer la carte Arduino dans le Raspberry pi avec le serveur Node-RED.

![](https://www.cjoint.com/doc/18_02/HBpkesfdHXu_image29.PNG)

Vous devrez avoir la possibilité de faire apparaître votre capteur sous forme graphique à partir de votre serveur quand vous l'aurez installé.

**Installation d’un capteur MAX31865 PT100 Amplifier**

(sources : http://adafru.it/3328)

Le sachet renferme une autre carte électronique un peu plus grande que la précédente, deux borniers à deux broches et une rangée de 8 broches.

![](https://www.cjoint.com/doc/18_02/HBpkhMWqfXu_image30.png)

Ce capteur est légèrement différent du précèdent, mais la soudure des broches et le test avec le multimètre sont identique.

La connexion entre la carte et le capteur elle est différente. Regarder l’image ci-dessous :

![](https://www.cjoint.com/doc/18_02/HBpkm4YU3hu_image31.png)

•	Création d’un lien entre « power 5V » et « UIN »

•	Création d’un lien entre « power GND » sur la carte Arduino (celui du bas) et « GND » du capteur

•	Création d’un lien entre « digital 13 » et « CKL »

•	Création d’un lien entre « digital 12 » et « SDO »

•	Création d’un lien entre « digital 11 » et « SDI » 

•	Création d’un lien entre « digital 10 » et « CS »

Pour brancher le capteur RTD, vous devez d’abord mesurer la valeur en ohm entre chaque file. Si vous trouvez une valeur de 102 ohm, c’est que les deux files ne peuvent pas être sur le même bornier et doivent être séparés. Si vous trouvez une valeur d’environ 2 ohm, c’est que les deux câbles peuvent-être mis sur le même bornier.

![](https://www.cjoint.com/doc/18_02/HBpkqs72fSu_image32.jpg)

Une fois les câbles bloqués dans le bornier à l’aide d’un tournevis, vous devrez connecter la carte à l’ordinateur pour y insérer un programme que vous trouverez sur ce site :  
Sans platine d’expérimentation, votre capteur ressemble à ceci :

![](https://www.cjoint.com/doc/18_02/HBpksVOwwbu_image33.jpg)

N’oubliez pas de modifier votre code en C car celui que vous avez connecté et adapté pour un capteur RTD sur 3 files et non 4.
Modifier la partie « Ratio /= » en lui mettant à la suite une valeur de : « 32768 » ainsi que « max.begin » avec l’option : « (MAX31865_4WIRES) »
Une fois le code modifié, téléverser-le ! **_(Disponible dans la partie Code de Github)_**

Le capteur devrait être actif, vous devez le tester dans la partie « moniteur serie »

![](https://www.google.fr/search?q=blink+serial+monitor&client=opera&hs=rjy&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjsxfCU2afZAhVBIVAKHVHICr0Q_AUIDCgD&biw=1229&bih=603#imgrc=jlHWv6J1o51YBM:)


Une fois les capteurs installés, vous pouvez créer des boîtiers afin de rendre l’utilisation des capteurs plus pratique. Commencez par télécharger des fichiers pour créer des boîtes Arduino uno (https://www.thingiverse.com/thing:994827) sur le site « Thingiverse » qui seront compatibles sur le logiciel « Cura ». 

![](https://www.cjoint.com/doc/18_02/HBtoddjjiCu_image39.PNG)

Un fois sur Cura, lancez le fichier «.stl » est-il vous sortira un fichier en «.gcode ». 

Ensuite, choisissez une bobine d’acide polylactique de la couleur que vous souhaitez et lancez l’imprimante depuis Cura. 

![](https://www.cjoint.com/doc/18_02/HBto6FFZEMu_image40.jpg)


## **Première Partie Réseau**
### **Installation d’un Raspberry (pi 3)**
**Étape 1 : Préparation de la carte SD du Raspberry**

(Sources : https://www.youtube.com/watch?v=Gd1-YkvtVVs)

Avant d’installer des fichiers sur votre carte SD, il faut être sûre qu’elle ne contienne aucun autre élément de l’ancien propriétaire. Pour cela, vous devez formater la carte SD avec le logiciel « SD card formatter ».
Tout d’abord, télécharger-le sur le site « SD Association » : https://www.sdcard.org. Allez dans Downloads/SD Card Formatter/SD memory card Formatter for Windows Download (si vous êtes sur Windows).

![](https://www.cjoint.com/doc/18_02/HBootZIedZu_image1.png)

Descendez en bas de la page et acceptez les conditions de la licence pour lancer le téléchargement du fichier et installer SD Card Formatter.

![](https://www.cjoint.com/doc/18_02/HBooyKuceWu_image2.png)

Recherchez le fichier en .exe dans vos téléchargements, activez-le et appuyer sur « next » jusqu'à la fin d’installation

![](https://www.cjoint.com/doc/18_02/HBooEimEK8u_image3.png)

Ensuite, insérez votre care micro SD dans votre carte SD, puis dans votre ordinateur. Le nom du périphérique où est placé votre carte, apparaitra en bas à droite de votre écran.

![](https://www.cjoint.com/doc/18_02/HBooI1DaA8u_image4.jpg)
![](https://www.cjoint.com/doc/18_02/HBooK0EIpdu_image5.jpg)
![](https://www.cjoint.com/doc/18_02/HBooMaPgxBu_image6.jpg)

Si votre ordinateur ne contient aucun port SD, vous pouvez toujours utiliser un adaptateur SD, passant par les ports USB. 

![](https://www.cjoint.com/doc/18_02/HBooPz6aSru_image7.jpg)

Lancez le formatage de votre carte SD, en sélectionnant le nom de votre SD, en choisissant le périphérique de celle-ci et l’option « quick format ».

![](https://www.cjoint.com/doc/18_02/HBooSevJ5Ku_image8.PNG)

Nous allons installer « Noobs » qui est un document permettant l’installation un système d’exploitation Raspbian. Le document est présent sur ce site : https://www.raspberrypi.org/downloads/noobs/
Téléchargez votre document « Noobs » en choisissant l’option « ZIP».

![](https://www.cjoint.com/doc/18_02/HBwmwXQZ3Du_image9.png)

Ensuite, allez dans le document des téléchargements et ouvrez Noobs avec l’explorateur Windows.

![](https://www.cjoint.com/doc/18_02/HBooYqNwhcu_image10.png)

Vous pouvez remarquer un onglet rose nommé « Outils de dossier compressé Extraction ». Cliquez dessus et sélectionnez « Extraire tout ».

![](https://www.cjoint.com/doc/18_02/HBoo1W0xIzu_image11.png)

Donnez un nom à votre fichier, appuyez sur extraire et laissez le chargement de l’extraction se faire.

![](https://www.cjoint.com/doc/18_02/HBoo4x8Bwwu_image12.png)

Après l’extraction, vous verrez une nouvelle fenêtre de « l’explorateur Windows » apparaître. Copiez le contenu et collez-le dans la carte SD. 

![](https://www.cjoint.com/doc/18_02/HBoo75UdkBu_image13.png)
![](https://www.cjoint.com/doc/18_02/HBopaSAc4au_image14.png)

**Étape 2 : Installation de Raspbian sur Raspberry**

Retirez votre carte SD de l’ordinateur ainsi que votre micro SD dans la carte SD pour l’insérer dans le port micro SD, ce situant en dessous du Raspberry.

![](https://www.cjoint.com/doc/18_02/HBopfUPbB0u_image15.jpg)
![](https://www.cjoint.com/doc/18_02/HBophHvws5u_image16.jpg)

Alimentez le Raspberry sur un port USB, Branchez le port Vidéo sur un écran, un clavier et une souri, patientez un petit peu lors du démarrage de la machine. 
Il est possible que l’image clignote durant l’installation mais pas d’affolement, ce n’est que temporaire. Commencez la configuration en sélectionnant la langue et en sélectionnant l’icône de Raspbian.

![](https://www.cjoint.com/doc/18_02/HBopjftrVhu_image17.jpg)

Ensuite, lancez l’installation en cliquant sur l’icône en forme disque "installer". Vous allez devoir attendre un petit moment pour que le téléchargement nécessaire au bon fonctionnement de votre système d’exploitation soit fait. 
Une fois le téléchargement terminé, vous allez probablement tomber sur cette image.

![](https://www.cjoint.com/doc/18_02/HBopkFepHMu_image18.jpg)

Appuyez sur ok et vous allez pouvoir utiliser votre système d’exploitation Raspbian sur votre Raspberry.

![](https://www.cjoint.com/doc/18_02/HBopp6HJs3u_image19.jpg)

Installation de node-red
(Source : https://www.digitalocean.com/community/tutorials/how-to-connect-your-internet-of-things-with-node-red-on-ubuntu-16-04, https://rpidomotique.wordpress.com/2016/01/22/installing-nodejs-npm/)

Introduction
Node-RED est un panneau de commandes pour l’ « Internet of Things »,
un outil visuel qui vous aide à connecter vos applications, sites web, et matériels ensembles pour faire des choses nouvelles et utiles.
Le plus souvent comparé à  IFTTT ou au récent Yahoo Pipes, Node-RED possède une interface beaucoup plus puissante et flexible, et une large communauté Open Source qui créée des nodes pour interagir avec une grande variété  d’applications et de services.

Étape 1 : Installation d’un serveur Node-Red

Avant de commencer, vous devez ouvrir un terminal. Deux choix s’offrent à vous, soit vous tapez « terminal » dans la barre de recherche de l’explorateur de fichier (logo framboise) en suivant le chemin « Accessoires/LXTerminale » où alors vous cliquez tout simplement sur l’icône du terminal, en haut à gauche, que Raspbian a mis exprès pour vous faciliter son accès. 

`Si vous voyez cette couleur de fond, c’est que vous devez le copier dans le terminal`

![](https://www.cjoint.com/doc/18_02/HBopwqqIanu_image20.png)

Créez un script que vous allez nommer à l’aide de la commande
`nano nomduscript.sh`

Ensuite, copiez le script suivant dans le terminal :

`if [`

 `"$EUID"`

 `-ne 0 ]`
		
                then echo "Must be root"

		exit

	Fi
	

	if [ $# -lt 2 ];
		then echo "You need to pass a password and a name!"
		echo "Usage:"
		echo "sudo  yourChosenPassword apName"
		exit
	Fi
	

	APPASS=""
	APSSID=""
	

	apt-get -y update
	apt-get -y dist-upgrade
	apt-get -y upgrade
	

	apt-get -y install hostapd
	

	cat > /etc/hostapd/hostapd.conf <<EOF
	interface=wlan0
        driver=nl80211
	ssid=$APSSID
	hw_mode=g
	channel=7
	wmm_enabled=0
	macaddr_acl=0
	auth_algs=1
	wpa=2
	ignore_broadcast_ssid=0
	wpa_passphrase=$APPASS
	wpa_key_mgmt=WPA-PSK
	wpa_pairwise=TKIP
	rsn_pairwise=CCMP
	EOF
	

	sed -i -- 's/#DAEMON_CONF=""/DAEMON_CONF="\/etc\/hostapd\/hostapd.conf"/g' /etc/default/hostapd
	

	apt-get -y install dnsmasq
	

	cat >> /etc/dhcpcd.conf <<EOF
	interface wlan0
	static ip_address=192.168.1.1/24
	static routers=192.168.1.1
	static domain_name_servers=8.8.8.8 #Google DNS
	EOF
	

	cat > /etc/dnsmasq.conf <<EOF
	interface=wlan0
	domain-needed
	bogus-priv
	dhcp-range=192.168.1.8,192.168.1.250,12h
	EOF
	

	cat > /etc/sysctl.conf <<EOF
	net.ipv4.ip_forward=1
	EOF
	

	

	apt -y install ntp
	

	cat >> /etc/ntp.conf <<EOF
	server ntp.univ-paris-diderot.fr iburst
	EOF
	

	service ntp restart`
	Date
	

	su pi -c "bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)"
	sudo systemctl enable nodered.service


Quittez et sauvez à l’aide de la commande ctrl+x


Puis, validez le script à l’aide de la commande ci-dessous.
`chmod +x nomduscript.sh`

Lorsque vous mettez un mot de passe et un nom au point d’accès, vous devez éviter les accents.
`./nomduscript.sh motdepasse nomdupointd’accès`

Laissez le téléchargement se faire.
Après le téléchargement, faites un 
`reboot`

Ensuite, tapez 
`Ifconfig`

![](https://www.cjoint.com/doc/18_02/HBpjyONBKpu_image21.png)

Vous verrez apparaître une adresse ip qui vous aidera à vous connecter sur votre seveur Node-RED (eth0 si vous êtes connecté par câble ethernet et wlan0 si vous êtes en wifi).

Laissez allumer le Raspberry et démarrez un autre ordinateur. Vous verrez apparaître dans les paramètres réseau et internet, un réseau avec le nomdupointd’accès (pour moi : labonecte). Cliquez dessus et tapez le motdepasse du point d’accès que vous avez créé dans le script.

![](https://www.cjoint.com/doc/18_02/HBpjBJU01gu_image22.png)


Maintenant, ouvrez une page de votre navigateur internet et écrivez l’adresse ip de votre Raspberry, suivi de deux points et du numéro de port utiliser pour Node-Red (1880 par défaut)

![](https://www.cjoint.com/doc/18_02/HBpjEuCYVMu_image23.png)

Vous devriez voir apparaître dans la fenêtre une page similaire à celle-ci

![](https://www.cjoint.com/doc/18_02/HBpjFWgSG1u_image24.png)

Votre serveur Node-RED est prêt à être utilisé tant que vous êtes connectez sur le point d’accès et que le Raspberry est alimenté, allumé et connecté sur internet. 

## **Partie Programmation**

La première chose à faire est d’installer le Dashboard Node-Red qui va contenir tous nos outils graphiques pour représenter notre valeur (Gauge, courbes) Pour cela rien de plus simple, dirigez-vous en haut à droite dans les paramètres … …. « Install nodes » puis écrire « Dashboard dans la barre de recherche » Vous installerez ce nœud ci : 

![](https://www.cjoint.com/doc/18_02/HBupSzhYPSu_image41.png)

Nous voilà donc avec nos outils graphiques.

Première étape, nous allons aller récupérer la valeur qui est envoyée par notre capteur de température. Pour cela on va devoir sélectionner le port correspondant à notre Arduino. On va donc sélectionner le nœud serial : 

![](https://www.cjoint.com/doc/18_02/HBvmNZke7Uu_image42.png)

Double-clique sur votre nœud, sur le stylo puis sur la loupe et si votre Arduino/ Raspberry zéro W est connecté, il devrait y avoir un port de connecter.

![](https://www.cjoint.com/doc/18_02/HBvmS3OKAyu_image43.png)
![](https://www.cjoint.com/doc/18_02/HBvmTWiTROu_image44.png)

Faites attention a sélection la bonne valeur de BAUD : 

![](https://www.cjoint.com/doc/18_02/HBvmWFTpMLu_image45.png)

Cette valeur sert de fréquence pour communiquer avec le capteur, elle devra être identique à celle écrite dans le code de l’Arduino

Si votre Node-Red affiche « connected » avec un carré vert c’est que votre capteur est reconnu.

-Troisièmement, Analyser les données reçues et traduisez-les en graphes ou gauges
Notre capteur nous renvoie donc une valeur en String donc entre « ».
Par exemple  le chiffre de la température : « 25 .01 ».

À tout moment dans votre code, pour savoir si vous avez un problème, vous pouvez relier un nœud debug à votre capteur pour savoir ce qu’il renvoie :

![](https://www.cjoint.com/doc/18_02/HBvneVGkELu_image46.png)
![](https://www.cjoint.com/doc/18_02/HBvngfbJaLu_image47.png)

Il est possible que votre capteur renvoie une phrase du type : « temp = 25.02 » et donc impossible de transmettre cette valeur dans un graphe.
2 solutions s’offrent à vous :
- soit il faut modifier le code de l’Arduino en supprimant les println inutiles, 
- soit créer une fonction java script.split() via un nœud fonction qui gardera uniquement le chiffre 

![](https://www.cjoint.com/doc/18_02/HBvnikkERAu_image48.png)
25.02. 

Cette fonction coupera le message reçu au « = ». À vous de faire en fonction du message reçu et splitter au bon endroit. (La commande msg.payload.split() peu se répéter autant de fois que voulu.

Nous avons donc à présent un chiffre renvoyer par notre capteur. 

Maintenant, saisissez le nœud gauge : 

![](https://www.cjoint.com/doc/18_02/HBvnkIsEWWu_image49.png)

Définissez les paramètres souhaités (le nom, les valeurs maximales et minimales, les couleurs…) 

![](https://www.cjoint.com/doc/18_02/HBvnoeWJWHu_image50.png)

À présent vous n’avez plus qu’à relier votre port à votre gauge : 

![](https://www.cjoint.com/doc/18_02/HBvnpXEcMVu_image51.png)

Et admirer le resultat dans le dashboard : 

![](https://www.cjoint.com/doc/18_02/HBvnrlSPx1u_image52.png)

Quelques mots sur le Dashboard : Il est très intuitif et facile à mettre en place, toutes les modifications s’effectuent dans cet onglet : 
Trois fenêtres sont disponibles permettant une modification basique du Dashboard 

![](https://www.cjoint.com/doc/18_02/HBvnt0nIuiu_image53.png)

Fonctionnalités supplémentaires : 
Si vous travaillez sur des capteurs de températures et que vous voulez générer une alerte si la température dépasse un certain seuil, voici comment faire.
Entre votre nœud sérial et votre nœud gauge, glissez un nœud fonction comme ceci :

![](https://www.cjoint.com/doc/18_02/HBvnwl7wH3u_image54.png)


Dans cette fonction, vous allez programmer un envoi de message si la température est supérieure à 30°C
Le code est le suivant :

![](https://www.cjoint.com/doc/18_02/HBvnypAsuOu_image55.png)

Explication du code : Premièrement on met une deuxième sortie (Outputs). Les 2 sorties seront liées à la condition de notre If/else 
Le If renvoie le message «  il fait trop chaud dans la pièce » si le chiffre renvoyé par le capteur est supérieur à 30 ,  sinon il ne renvoie rien .
Le Else renvoie notre msg.payload soit la valeur renvoyée par le capteur 
On a donc ceci : 

![](https://www.cjoint.com/doc/18_02/HBvnzVKwG1u_image56.png)

Le nœud show dialogue affiche un pop-up sur votre écran avec le message que vous avez choisi dans la fonction. Bien sûr, il est personnalisable.
Quant au nœud Delay (1msg/30sec), il permet d’afficher ce pop-up une fois toutes les 30 secondes si la température reste au-dessus de 30 °C, cela évite de se faire spam toutes les secondes quand la température est trop haute.

## **Deuxième Partie Réseau** 

(Sources : https://randomnerdtutorials.com/node-red-with-raspberry-pi-camera-take-photos/, https://rpidomotique.wordpress.com/2016/01/22/installing-nodejs-npm/)

Ouvrez votre terminal et allumez votre caméra à l’aide de la commande :
`raspistill -t 0 `

 Si la commande ne marche pas, tapez :
`sudo raspi-config`

Entrez dans « Interfacing options »

![](https://www.cjoint.com/doc/18_02/HBpkwKHnmvu_image34.png)

« Camera » et activé-la !

![](https://www.cjoint.com/doc/18_02/HBpkyN8gFFu_image35.png)

Ecrivez de nouveau 
`raspistill -t 0`

Pour installer votre caméra Raspberry sur Node-Red, utilsez ceci : 
`sudo npm install -g node-red-contrib-camerapi`

Pour faire un répertoire des photos situées dans le serveur Node-Red
`nano .node-red/settings.js`

Inserez dans le script entre "//that should be served at http://localhost:1880" et "//The maximum size of HTTP request that will be accepted by the runtime api.":
`httpStatic: '/home/pi/Images/',`

![](https://www.cjoint.com/doc/18_02/HBpkKsHJG0u_image36-2-.PNG)

Arrêtez votre serveur node-red
`node-red-stop`

Et redémarrez-le
`node-red-start`

Pour faire une vidéo, utilisez
`raspivid -o nomdelavidéo.h264`

Vous venez de créer une vidéo de 5 secondes

Vous pouvez allonger le temps de la vidéo en utilisant
`raspvid -o nomdelavidéo.h264 -t 10000`

Vous avez une vidéo de 10 secondes, mais vous pouvez faire plus ou moins de temps en modifiant la valeur de -t (-t = 1 = 1 milliseconde).

## **Deuxième Partie Programmation**

### **Prendre des photos avec une caméra sur le Raspberry pi**

**Étape 1 : Installation du node Camera-pi**

Pour prendre des photos avec une caméra branchée sur notre Raspberry pi, on doit installer un node qui n’est pas fourni dans les Node-RED de base. Pour cela, dirigez-vous en haut  à droite dans les paramètres, manage palette Install, puis écrire dans la barre de recherche « Camera-pi  » Vous installerez ce nœud ci :

![](https://www.cjoint.com/doc/18_02/HBwo7ggj4Nu_image57.png)

Vous devriez donc avoir le nœud caméra-pi dans votre palette à présent : 

![](https://www.cjoint.com/doc/18_02/HBwpa73LApu_image58.png)

**Étape 2 : La programmation Node-RED **

Avec le nœud camera pi vous allez ajouter un nœud Template comme ceci :

![](https://www.cjoint.com/doc/18_02/HBwpfzE1npu_image59.png)

Nous allons d’abord nous occuper de ce nœud Template :
Un nœud Template contient du code (JavaScript/HTHM …) Dans notre nœud nous allons programmer l’interface qui affichera la photo ainsi qu’un bouton pour la prise de photos. 

Le code se situe dans le Git Hub Lab513 / Lab. io / NodeRedCode / Camera / Codes prises de photos 

Copiez-le dans le Template, vous devriez avoir ceci : 

![](https://www.cjoint.com/doc/18_02/HBwpiiyiewu_image60.png)

Deuxièmement : Le nœud camera-pi 
Ce nœud sert à stocker la photo dans notre Raspberry, il est donc important de spécifier le bon chemin de vos fichiers de votre Raspberry.

Le nœud ce configure comme ceci : 

![](https://www.cjoint.com/doc/18_02/HBwpkQUUTiu_image61.png)

Il est important de modifier les cases suivantes :

-	File mode doit être en File mode

-	Vous devez donner le même nom à votre fichier que celui que vous lui avez donné dans le code présent dans le Template et inversement 

-	File default path --> no 

-	File Path, le chemin que vous lui avez donné précédemment dans l’installation de votre camera sur le Raspberry 


Petite astuce : Selon la langue avec laquelle vous avez installé votre Raspberry, le chemin absolu sera différents veuillez a donc bien vérifier le nom de vos dossiers. 
Le nom de votre fichier est aussi important.

Si vous lancez votre Dashboard vous devriez avoir ceci :

![](https://www.cjoint.com/doc/18_02/HBwpnHpHbVu_image62.png)








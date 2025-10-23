# Write Up Embedded Security Project
## Introduction 
Le but du projet est de récupérer le hash et le salt  d’un message qui est caché dans le firmware dans la Carte Arduino Uno. Pour cela, nous avons deux angles d’attaque :  le Simple Power Analysis, où l’on va analyser les trames de puissance du firmware de la carte : cela va nous donner une information sur le temps mis pour vérifier le message caché, plus le temps est long, plus les caractères entrés sont corrects. Deuxièmement, on peut réaliser une Voltage Fault Injection, , qui consiste à injecter une faute d’alimentation (réduire l’alimentation par exemple) pour passer une étape importante (bypasser l’authentification). J'ai choisi de réaliser une attaque par fault injection car cette notion avait été vu en TP mais je n'avais pas eu le temps d'aller au bout de la séance. J'avais eu le temps d'aller le plus loin possible de la séance sur le Simple Power Analysis et avait mieux compris cette notion.
## Séance 1 
La première étape consiste à uploader le firmware sur l’Arduino. Pour cela, il a fallu ajouter au Path Système les fichiers bin et etc avrdude. Il faut ensuite télécharger le fichier firmware secure_sketch_v20251001.0.elf et taper la commande suivante dans le terminal en se plaçant à l’endroit où est enregistré le fichier .elf : 
avrdude -v -p atmega328p -c arduino -P COM3 -b 115200 -Uflash:w:firmware.elf 
Cette commande signifie qu’on veut lancer avrdude, cibler la puce ATMega32, puis on écrit le fichier fourni dans la mémoire Flash de l’Arduino. Il a fallu ensuite communiquer avec la carte , j’ai premièrement cherché à communiquer par liaison série UART (pins PD0 et PD1 sur l'Arduino)  et ouvrir l'interface série sur ordinateur. Par l'intermédiaire de Putty, en fixant un baud rate de 115200 (j'ai initialement testé 9600 mais il n'était pas adapté), nous nous sommes finalement aperçu que cette voie de communication n'était pas utilisable (Welcome to the wault : "This is not the main entrance").
Nous avons ensuite utilisé décider d'utiliser un connecteur USB TTL , ce module permet la communication de données en connectant l'interface USB de l'ordinateur avec le microcontrôleur de l'Arduino. Nous avons donc connecté les pins 16 et 17 (définis comme pin 10 : RX/ pin 11 : TX dans le code sur l'Arduino) du microcontrôleur de l'Arduino ATMega que nous avons relié aux pins RX et TX du CH340. Cela s'affiche ensuite : "No input. Enter password:", puis ACCESS DENIED lorsque nous tentons d'insérer un caractère.  Nous savons donc désormais que nous pourrons communiquer avec la ChipWhisperer et nous devons maintenant déterminer quels sont les pins qui correspondent aux pins RX et TX sur la CW. 

## Séance 2
J'ai donc commencé par réaliser l'attack Tree qui va permettre de structurer et d'organiser les attaques mises en place jusque là et le plan d'attaque actuellement mis en place. L'objectif est donc d'utiliser les ports RX et TX de la Chipwhisperer. Après avoir soudé un header de 20 pins sur le jumper J3 de la CW, nous avons eu accès à la documentation de la configuration des pins du CW. 

<h3 align="center"> Figure 1 : Attack Tree</h3>

<img width="1920" height="1080" alt="Votre texte de paragraphe" src="https://github.com/user-attachments/assets/d9615e79-899e-4f13-967f-5291985b3c5d" />

On a ici les informations nécessaires pour que la CW Nano puisse communiquer avec le microcontrôleur : la pin 8 Vref permet donc de déterminer la tension à laquelle est l'Arduino et de suivre son alimentation. J'ai donc relié le Pin 2 à la masse, et les pins 10 (RX) et 12 (TX)  de la CW aux pins 16 et 17 de l'ATMega328. A partir de ce moment là, j'ai dessoudé les jumpers "measure" et "glitch" présents sur la CW pour ne pas ajouter du bruit aux mesures. Je me suis aidé des indices donnés afin d'éviter que les GPIO de la STM32 soient pilotés par la CW-Nano lors de l'interaction avec l'Arduino, je me suis rendu compte de cette erreur lorsque la LED correspondant au fonctionnement des GPIO s'est mis à clignoter en rouge. Pour cela, j'ai donc uploadé le firmware "gpio-tristate" , dont le but est de forcer tous les GPIO du STM32F à être à l'état haut, cela permettra donc de le rendre passif et et ainsi pouvoir attaquer l'Arduino.

<h3 align="center">Figure 2 : Pin Configuration Jumper J3 CW Nano</h3>

<p align="center">
  <img width="882" height="177"
       src="https://github.com/user-attachments/assets/7e262fe7-dc4c-4500-b28a-eb3a1145c39a"
       alt="Figure 2 : Pin Configuration Jumper J3 CW Nano" /><br/>
  <em>Figure 2 : Pin Configuration Jumper J3 CW Nano</em>
</p>

### Début sur Jupyter et mise en place de l'attaque

Je me ensuite suis aidé du début du code disponible sur Jupyter "Voltage_Fault_Injection", qui m'a permet de mettre en place plusieurs choses essentielles à l'attaque. Premièrement la définition de la target : _target = cw.target(scope, cw.targets.SimpleSerial2)_, ce qui est indispensable pour utiliser les méthodes (target.ser() ou target.write() dans la suite de code.). Ensuite, il a fallu définir les paramètres utilisés pour le glitch : **width** est la largeur de l'impulsion du glitch envoyé, c'est donc la fenêtre que l'on va adapter pour perturber l'alimentation, **offset** est le décalage temporel du glitch lorsque le trigger est envoyé et enfin le **repeat** qui fixe le nombre d'impulsions envoyés pendant la capture, il permet notamment d'augmenter la probabilité d'impact. Nous utilisons ici d'ailleurs un **ext_offset** car on fixe l'offset sur un trigger externe. Pour fixer ces paramètres, j'ai premièrement repris les recommandations du TP 6 et me suis renseigné sur plusieurs forums Reddit qui conseillaient : _gc.set_range("width",26,45)_ , _gc.set_range("ext_offset",1,50)_, _gc.set_range("repeat",1,5)_. Les fonctions pour enregistrer des succès ou reset nous étaient données. J'ai ensuite voulu configurer l'attaque, pour cela nous avions accès à deux fonctions : _reboot_flush()_ qui permet de reset l'Arduino via le pin "nrst", et _flush_serial()_ qui permet de vider le buffer série. Ensuite il a fallu mettre en place la logique d'attaque (que je ne détaillerai pas en entier car cela serait redondant), qui consiste à : 
<ol>
  <li> Reset l'Arduino 
  <li> Armer le scope _arm.scope_ (qui sera prêt à déclencher le trigger sur TIO4)
  <li> Envoyer un mauvais mot de passe _ser.write(b"wrongpassword\n")_
  <li> Attendre le trigger et capturer _ret = scope.capture()_
  <li> Attendre puis lire la réponse _ser.read(ser.in_waiting())_ puis la décoder
  <li> Analyser le résultat : si ret (Timeout : l'Arduino n'a pas répondu) / si "access_denied" comportement normal, et dans l'autre cas, le glitch est réussi! J'avais premièrement mis en condition "if "access_granted" in response_str", mais cela n'était pas juste car nous ne savions pas encore ce qui allait nous être affiché lorsque le glitch était réussi. La séance suivante permettra de mieux comprendre le glitch et de le mettre en place. 
</ol>
 
## Séance 3
### Mise en place du glitch
Pour mettre en place le glitch de l'alimentation, il fallait trouver un moyen de court-circuiter l'alimentation de l'Arduino pour bypasser la vérification du mot de passe. Pour cela, j'ai utilisé un transistor pMos. Voici un schéma (tiré du schematics présenté plus loin) qui permet de comprendre l'intérêt du transistor NPN : 

<h3 align="center">Figure 3 : Fonctionnement Transistor pour le Glitch</h3>

<p align="center">
  <img width="413" height="441"
       src="https://github.com/user-attachments/assets/d8700998-3cb2-4529-ba30-4c149066e869"
       alt="Figure 3 : Fonctionnement Transistor pour le Glitch" />
</p>


On a donc connecté l'émetteur à la masse, le collecteur à l'alimentation de l'Arduino (avec une résistance qui permet de ne pas provoquer directement un court circuit entre l'alimentation et la masse, elle fixe un courant maximal car on a  $I \approx \dfrac{V_{CC} - V_{CE(\text{sat})}}{R_1}$. Dans notre cas, on a V(CE) ≃ 0.2V en saturation, Vdd = 3.3V et la documentation de l'Arduino R3 nous indique que le courant maximal pour la broche 3.3V est de 50 mA. On peut donc déterminer aisément la résistance à utiliser pour un bon fonctionnement (on a R ≃ 65 Ω, donc on prendra R = 100 Ω). Donc ici, on relie la base au glitch qui est situé sur le header "GLITCH" de la CW. Cela permettra ainsi, lorsque le trigger est à l'état haut, que le glitch se déclenche et ainsi court circuiter l'alimentation, en reliant VDD à la masse par l'intermédiaire du transistor. 
Il manque une dernière étape : l'activation du trigger lorsqu'un mauvais mot de passe est envoyé. J'ai premièrement cherché à coder cela manuellement, à l'aide de forum Reddit, je pensais qu'on pouvait l'activer en le mettant à l'état haut, suivant les commandes suivantes : _scope.glitch.output = "glitch_only"_ pour indiquer qu'on réaliser un glitch sur l'alimentation et non sur la clock, _scope.glitch.trigger_source = "ext_single"_ et _scope.triggers.triggers = "tio4"_. Après plusieurs tentatives de codes différents (mettre tio4 à l'état haut dans la boucle "high_z" lors de l'insertion d'un mauvais mot de passee , je me suis rendu compte que le glitch devait être déclenché immédiatement et automatiquement après l'écriture d'un mauvais de passe. Après avoir supprimé ces paramètres, j'ai donc relié la broche tio4 'Trigger Input' à l'Arduino, par la PIN13 comme il l'était indiqué dans les indices. La connexion avec la PIN13 s'explique par le fait que dans le code du firmware de l'Arduino, lors de la vérification du mot de passe, cet PIN passe à l'état haut , ce qui permet donc de déclencher le trigger et chercher l'instant ou injecter la faute et glitcher l'alimentation. 

## Common Vulnerability Scoring System

Pour réaliser le Scoring de l'attaque, je suis allé sur le site first pour réaliser le CVSS (Common Vulnerability Scoring System). Il faut premièrement réaliser le "Base Score", pour cela :

### Base Score 

On choisit un _vecteur d'attaque_ physique, car l'attaquant doit avoir un accès physique direct à l'Arduino pour connecter la CW, câbler le transistor etc... On fixe l'_Attack Complexity_ à High car elle nécessite une base de connaissances en cybersécurité que nous avons acquis pendant 1 mois et une synchronisation parfaite du trigger avec la vérification du mot de passe, et nécessite de tester des centaine de combinaisons de paramètres. J'ai fixé le _Privileges Required_ à None car l'attaquant n'a besoin d'aucun privilège sur le système (authentification préalable) car l'attaque cible directement le firmware au niveau matériel. J'ai également mis _User Interaction_ à None car l'attaque est automatisée via le script Python (test combinaisons, envoi du mauvais mot de passe...). Le _scope_ est à l'état _Unchanged_ car la vulnérabilité affecte uniquement l'Arduino, le paramètre _Confidentiality_ est mis à High car le but du projet est de bypasser l'authentification et de divulguer totalement le hash et le salt stockés dans le firmware. L'_integrity_ est elle mise aussi mise à High, car nous avons tenté de sauter une instruction en injectant une faute, donc l'intégrité du processus de vérification est totalement compromis. En ce qui concerne l'_Avaibility_ , elle est à Low, puisque l'Arduino redémarre automatiquement après un reset et que le système reste fonctionnel entre les tentatives. 

### Temporal Score 

Pour ces paramètres, pour l'_Exploit Code Maturity_, j'ai hésité entre Proof-Of-Concept et Functional, et ai choisi _Functionnal_ car la technique peut être reproductible si on la finalise ... :), le _Remediation Level_ (la disponibilité des solutions pour corriger une vulnérabilité) est mis Workaround car aucun patch officiel n'existe pour cette vulnérabilité matérielle, pourtant plusieurs solutions de contournement sont possibles (Détection de glitchs en monitorant la tension d'alimentation avec un comparateur, vu plus loin dans les contres mesures, vérifier deux fois le mot de passe). Le _Report Confidence_ est mis à Reasonable car nous avons réalisé la majeure partie de l'attaque et sa documentation associée (Git). Le champ "Enviromental Score" n'a pas été défini. 
Nous obtenons finalement un **Base Score** de 6.0 (Medium) et un **Temporal Score** de 5.7.  
<table align="center">
  <tr>
    <td align="center">
      <img width="450" height="700"
           src="https://github.com/user-attachments/assets/f4db92fd-2b81-4555-8cbb-8ade717e34ad"
           alt="image 1" /><br/>
    </td>
    <td align="center">
      <img width="703" height="420"
           src="https://github.com/user-attachments/assets/eac739e0-e1f4-4f6a-a9a6-df10caba68e0"
           alt="image 2" /><br/>
    </td>
  </tr>
</table>

<img width="2120" height="1080" alt="embedded_schema" src="https://github.com/user-attachments/assets/db980ad9-e9f1-4e13-a3d1-3c96c3846bd7" />

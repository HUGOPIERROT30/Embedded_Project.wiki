# Write Up Embedded Security Project
## Introduction 
Le but du projet est de récupérer le hash et le salt  d’un message qui est caché dans le firmware dans la Carte Arduino Uno. Pour cela, nous avons deux angles d’attaque :  le Simple Power Analysis, où l’on va analyser les trames de puissance du firmware de la carte : cela va nous donner une information sur le temps mis pour vérifier le message caché, plus le temps est long, plus les caractères entrés sont corrects. Deuxièmement, on peut réaliser une Voltage Fault Injection, , qui consiste à injecter une faute d’alimentation (réduire l’alimentation par exemple) pour passer une étape importante (bypasser l’authentification). 
## Séance 1 
La première étape consiste à uploader le firmware sur l’Arduino. Pour cela, il a fallu ajouter au Path Système les fichiers bin et etc avrdude. Il faut ensuite télécharger le fichier firmware secure_sketch_v20251001.0.elf et taper la commande suivante dans le terminal en se plaçant à l’endroit où est enregistré le fichier .elf : 
avrdude -v -p atmega328p -c arduino -P COM3 -b 115200 -Uflash:w:firmware.elf 
Cette commande signifie qu’on veut lancer avrdude, cibler la puce ATMega32, puis on écrit le fichier fourni dans la mémoire Flash de l’Arduino. Il a fallu ensuite communiquer avec la carte , j’ai premièrement cherché à communiquer par liaison série UART avec

<img width="640" height="311" alt="image" src="https://github.com/user-attachments/assets/ad49cf30-979d-4044-a5c1-3bd6c0fed106" />

<img width="609" height="196" alt="image" src="https://github.com/user-attachments/assets/0f0b51b6-1f63-4c1d-9c3d-1a5cd1b4cb8f" />

<img width="1920" height="1080" alt="Votre texte de paragraphe" src="https://github.com/user-attachments/assets/d9615e79-899e-4f13-967f-5291985b3c5d" />

<img width="768" height="761" alt="image" src="https://github.com/user-attachments/assets/69525a78-9573-434e-b1b9-cc11c8bbbf97" />

<img width="862" height="718" alt="image" src="https://github.com/user-attachments/assets/468a3a55-69af-4ee4-bb9d-0903b8ba8258" />

<img width="1920" height="1080" alt="embedded_schema" src="https://github.com/user-attachments/assets/db980ad9-e9f1-4e13-a3d1-3c96c3846bd7" />

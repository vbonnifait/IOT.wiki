# TP2 : Installation du MQTT-Broker et NodeRED. Acquisition senseurs via MQTT.

### Réalisé par: Valentin Bonnifait, Lina Khadly, Ghofrane Bouallegue, Mouhamed Doré - FIE4

***

## Partie 1: Les ESP32s
### 1. Configuration WiFi et récupération des adresses IP
* Code esp32GetIpAddress uploadé après modification du SSID et mot de passe WiFi (iot / iotisis).
* Monitor speed réglé à 115200 bauds.
* Résultats :
  * ESP32 #1 (Button) → IP : 172.18.32.111
  * ESP32 #2 (DHT) → IP : 172.18.32.113
  * ESP32 #3 (Diode) → IP : 172.18.32.xxx
### 2. Réalisations des circuits
Les 3 circuits ont été réalisés selon les photos suivantes:

<img width="747" height="376" alt="esp32" src="https://github.com/user-attachments/assets/dfa178e0-9734-4e00-badb-0e88b5e3d112" />

### 3. Upload du code:
Après avoir mis à jour les données marquées par la balise TODO dans le code, les codes ont été uploadé dans les ESP32 (d’abord les deux ESP32 fonctionnels pendant la séance de TP puis dans celui commandant la LED dans une séance de TP du groupe 2).

## Partie 2: Le Raspberri Pi
### 1. Récupération l'Adresse IP via la commande `ip a`
<img width="745" height="452" alt="rp11" src="https://github.com/user-attachments/assets/e59c0c58-d705-4ab4-856b-5940a273c884" />

→ IP : 172.18.32.68
→ new ip: 172.18.32.41

### 2. Démarreage SSH avec la commande `service ssh start`
<img width="523" height="90" alt="rp" src="https://github.com/user-attachments/assets/44f0db34-ce1f-448a-ad72-716c0d2e4c86" />

### 3. Connection à distance sur le Raspberry Pi
* Ping de notre Raspberry Pi à partir d'un PC de salle de TP:
`ping 172.18.32.68`
* exécution du `ssh iot@172.18.32.68` 

### 4. Installation des services
* Installation de Node-RED selon la documentation fournie

<img width="1252" height="706" alt="1" src="https://github.com/user-attachments/assets/65a40ebf-b54d-4682-a0ef-3cc190ed8379" />

<img width="1252" height="715" alt="22" src="https://github.com/user-attachments/assets/b3639324-f35d-44ce-bdc2-84b2a5042e33" />

<img width="1252" height="368" alt="33" src="https://github.com/user-attachments/assets/ae6dc3de-ca80-4342-b0ce-811c739f3880" />

 → username: iot
 → password: iotisis123
 → passphrase: outfit du jour bonjour

* Installation de Mosquitto MQTT Broker avec activation de l’accès distant (sans authentification)

* Lancement de Node-RED
<img width="1257" height="592" alt="red" src="https://github.com/user-attachments/assets/a15f594d-455d-498c-860e-65b4e8e86c81" />

Après l’installation :
* Exécution de la commande : `node-red-start`
* Ouverture du navigateur à l’adresse : http://172.18.32.68:1880
* Saisie des identifiants → accès à l’interface Node-RED, prête pour les tests.
* Résultats des tests:
  * ESP32 #1 (Button)
<img width="1105" height="767" alt="esp2" src="https://github.com/user-attachments/assets/75bab1c8-f718-4976-a959-f5a1c6685912" />

  * ESP32 #2 (DHT)
<img width="1107" height="836" alt="esp1" src="https://github.com/user-attachments/assets/6f09aa51-4e8d-4bf8-9043-048d35be7738" />

  * ESP32 #3 (Diode)
<img width="284" height="376" alt="esp32" src="https://github.com/user-attachments/assets/3e5276a1-7864-4232-96a2-2a0dbc0ea7fa" />

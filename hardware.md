# Matériel nécessaire

Cette page liste le matériel recommandé pour le projet.

## Carte principale

- **Heltec ESP32 WiFi LoRa 32 (SX1262)**  
  Module radio SX1262 obligatoire pour la compatibilité Frisquet.

## Capteurs (optionnels)

- **DS18B20** (sonde extérieure)  
  Lecture locale de la température extérieure.
- **Résistance 4,7 kΩ**  
  Pull-up entre VCC et DATA pour la DS18B20.

## Câblage recommandé (DS18B20)

- **VCC** -> 3.3 V
- **GND** -> GND
- **DATA** -> GPIO 33 (par défaut)
- **Résistance 4,7 kΩ** entre VCC et DATA

## Outils utiles

- **Câble USB** pour flasher et déboguer.
- **Breadboard / Dupont** pour prototypage rapide.

## Remarques

- Le module radio SX1262 est indispensable.  
- La sonde DS18B20 est optionnelle si la température extérieure est fournie via MQTT.

# 🔌 Montage électronique et composants

## 1. Présentation du montage

Cette page présente les composants électroniques du prototype de surveillance de la fréquence cardiaque et leurs connexions avec la carte Arduino.

Le montage permet d'acquérir le signal ECG, de signaler l'état du système avec une LED et de déclencher une alarme sonore avec un buzzer.

## 2. Composants utilisés

| Composant | Rôle |
|---|---|
| Arduino Uno R4 WiFi | Acquisition des données et communication MQTT avec Node-RED. |
| Capteur ECG (sorties OUTPUT, LO+, LO−) | Acquisition du signal électrique cardiaque. |
| Électrodes ECG | Contact avec la peau, reliées au capteur. |
| LED | Signalisation lumineuse liée à la fréquence cardiaque. |
| Résistance (≈ 220 Ω) | Limitation du courant dans la LED. |
| Buzzer | Signal sonore d'alarme. |
| Bouton-poussoir | Activation ou désactivation du système. |
| Fils de connexion / breadboard | Réalisation des connexions électriques. |

> 📝 **À compléter :** références exactes du capteur ECG et du buzzer (actif ou passif).

## 3. Photo du montage

![Prototype électronique Home Trainer](https://github.com/user-attachments/assets/4a5764ce-4d2b-4296-93b4-10ac5cd85828)

*Figure 1 : Montage électronique du prototype.*

## 4. Affectation des broches Arduino

| Broche Arduino | Élément connecté | Fonction |
|---|---|---|
| A0 | Sortie analogique du capteur ECG | Lecture du signal ECG |
| D10 | LO+ du capteur ECG | Détection de l'électrode positive |
| D11 | LO− du capteur ECG | Détection de l'électrode négative |
| D8 | LED (via résistance) | Signalisation lumineuse |
| D6 | Buzzer | Alarme sonore |
| D7 | Bouton-poussoir | Activation / désactivation (`INPUT_PULLUP`) |
| 3.3 V | Alimentation du capteur ECG | Alimentation (à vérifier selon le module) |
| GND | Masse commune | Capteur, LED, buzzer, bouton |

### Schéma de câblage simplifié

```
Capteur ECG                  Arduino Uno R4 WiFi
  OUTPUT  ───────────────►   A0
  LO+     ───────────────►   D10
  LO−     ───────────────►   D11
  3.3V    ◄───────────────   3.3V
  GND     ◄───────────────   GND

LED :      D8 ──► résistance 220 Ω ──► LED (anode → cathode) ──► GND
Buzzer :   D6 ──► buzzer (+)   ·   buzzer (−) ──► GND
Bouton :   D7 ──► bouton ──► GND   (résistance pull-up interne activée)
```

## 5. Fonctionnement du montage

Le capteur ECG fournit un signal analogique lu sur l'entrée A0. Les broches LO+ et LO− permettent au programme de détecter un décrochage d'électrode.

L'Arduino traite le signal, estime la fréquence cardiaque en battements par minute (BPM) et la transmet à Node-RED par MQTT.

- La **LED** clignote selon le BPM transmis par Node-RED.
- Le **buzzer** est activé selon les conditions d'alarme (BPM < 50 ou > 120, système activé).
- Le **bouton-poussoir** active ou désactive le système.

## 6. Précautions de montage

- Vérifier toutes les connexions **avant** la mise sous tension.
- Toujours placer une **résistance en série avec la LED**.
- Le bouton est câblé entre D7 et GND : appui = niveau bas (logique inversée avec `INPUT_PULLUP`).
- **Sécurité ECG :** alimenter le montage uniquement par USB (idéalement depuis un ordinateur portable sur batterie) et ne jamais relier les électrodes à un montage branché directement sur le secteur.
- Respecter la tension d'alimentation du capteur (souvent 3,3 V) pour ne pas l'endommager.
- Fixer les câbles pour qu'ils ne gênent pas l'utilisation du Home Trainer.

## 7. Documentation complémentaire

- [Page d'accueil du projet](Home)
- [Programme Arduino et communication MQTT](Code-et-MQTT)
- [Flow et dashboard Node-RED](Node-RED)
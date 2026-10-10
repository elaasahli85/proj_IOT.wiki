# Home Trainer : surveillance de la fréquence cardiaque

**Arduino Uno R4 WiFi · Capteur ECG · MQTT · Node-RED**

![Prototype](images/prototype.jpg)

*Figure 1 : Prototype de surveillance de la fréquence cardiaque*

> **Avertissement** : ce prototype est un démonstrateur pédagogique. Ce n'est pas un dispositif médical validé.

---

## 1. Introduction

Ce projet consiste à développer un **prototype embarqué de surveillance de la fréquence cardiaque**, destiné à une future intégration dans un système de **Home Trainer**.

Le système repose sur une carte **Arduino Uno R4 WiFi**, un **capteur ECG**, un **bouton physique**, une **LED** et un **buzzer**. Les données sont transmises par **MQTT** et visualisées sur **Node-RED**.

### Fonctionnalités principales

| Fonctionnalité | Description |
|---|---|
| Acquisition ECG | Lecture du signal et estimation de la fréquence cardiaque (BPM) |
| Transmission MQTT | Envoi des données vers Node-RED |
| Visualisation | Graphique de l'évolution du BPM |
| Bouton physique | Activation / désactivation du système |
| LED | Clignotement selon le BPM, commandé depuis Node-RED |
| Alarme sonore | Buzzer si BPM < 50 ou BPM > 120, système activé |

---

## 2. Aperçu du projet

| Étape | Rôle | Description |
|---|---|---|
| 1 | Acquisition et traitement | Arduino lit l'ECG, estime le BPM et surveille le bouton |
| 2 | Communication | MQTT échange données et commandes |
| 3 | Supervision | Node-RED affiche les mesures et transmet les commandes |

### Architecture générale

```
 Capteur ECG ──► ┌──────────────┐  publie BPM + état  ┌─────────────┐      ┌────────────────┐
 Bouton ───────► │   Arduino    │ ──────────────────► │ Broker MQTT │ ───► │ Node-RED       │
                 │ Uno R4 WiFi  │ ◄────────────────── │             │ ◄─── │ (dashboard)    │
 LED ◄────────── │              │  commandes LED/buzzer└─────────────┘      └────────────────┘
 Buzzer ◄─────── └──────────────┘
```

### Fonctionnement général

1. Le capteur ECG fournit un signal analogique lu par Arduino.
2. Le programme détecte les battements et calcule le BPM.
3. La valeur est publiée via MQTT et affichée sur le dashboard Node-RED.
4. Le bouton physique active ou désactive le système.
5. Si le système est activé et que le BPM sort des seuils, Node-RED envoie une commande MQTT qui déclenche le buzzer.
6. La LED clignote selon le BPM transmis par Node-RED.

### Logique d'alarme

| Condition | Système activé | Système désactivé |
|---|---|---|
| BPM < 50 | Alarme | Aucune |
| 50 ≤ BPM ≤ 120 | Normal | Normal |
| BPM > 120 | Alarme | Aucune |

---

## 3. Navigation dans la documentation

- Montage électronique : composants, câblage, schéma électrique
- Programme Arduino : acquisition ECG, calcul du BPM, actionneurs
- Communication MQTT : topics et échanges Arduino / Node-RED
- Dashboard Node-RED : flow, graphique, alarmes
- Tests et résultats : vérification des fonctionnalités
- Intégration et perspectives : adaptation au Home Trainer global, limites, améliorations

---

## 4. Matériel et technologies

| Composant | Rôle |
|---|---|
| Arduino Uno R4 WiFi | Microcontrôleur avec Wi-Fi intégré |
| Capteur ECG | Acquisition du signal cardiaque |
| Bouton physique | Activation / désactivation |
| LED | Indicateur visuel du rythme |
| Buzzer | Alarme sonore |

| Technologie | Usage |
|---|---|
| Wi-Fi / MQTT | Communication réseau |
| Node-RED | Traitement et dashboard |
| PlatformIO | Développement et déploiement du firmware |

---

## 5. Objectif du projet

Réaliser un module **fonctionnel, documenté et reproductible**, pouvant servir de base à l'intégration dans le projet global de Home Trainer.
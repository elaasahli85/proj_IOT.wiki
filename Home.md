# ❤️ Home Trainer : surveillance de la fréquence cardiaque

**Module embarqué de surveillance cardiaque : Arduino Uno R4 WiFi, capteur ECG, MQTT et Node-RED.**

![Présentation générale du projet Home Trainer](https://raw.githubusercontent.com/elaasahli85/proj_IOT/main/presentation.jpg)

*Figure 1 : Présentation générale du projet Home Trainer.*

> ⚠️ **Avertissement** : ce prototype est un démonstrateur pédagogique. Ce n'est pas un dispositif médical validé.

---

## 🎯 1. Présentation du projet

Ce projet consiste à développer un prototype de surveillance de la fréquence cardiaque destiné à être intégré, à terme, au projet global de Home Trainer.

Le système repose sur une carte **Arduino Uno R4 WiFi**, un **capteur ECG**, un **bouton physique**, une **LED** et un **buzzer**. Les données sont transmises via **MQTT**, puis visualisées sur une interface **Node-RED**.

Le prototype permet de suivre l'évolution de la fréquence cardiaque, d'activer ou désactiver le système avec le bouton, de commander une LED depuis le dashboard et de déclencher une alarme sonore lorsque les seuils sont dépassés et que le système est activé.

![Prototype électronique Home Trainer](https://github.com/user-attachments/assets/4a5764ce-4d2b-4296-93b4-10ac5cd85828)

*Figure 2 : Vue générale du prototype électronique réalisé.*

---

## ⚙️ 2. Fonctionnalités principales

| Fonctionnalité | Description |
|---|---|
| ❤️ Acquisition | Lecture du signal ECG et estimation de la fréquence cardiaque en BPM. |
| 📊 Visualisation | Affichage des mesures sous forme de graphique dans Node-RED. |
| 🎛️ Commande du système | Activation ou désactivation à l'aide du dashboard ou du bouton physique. |
| 💡 Signalisation lumineuse | LED dont le rythme de clignotement suit le BPM. |
| 🔊 Alarme sonore | Buzzer si BPM < 50 ou BPM > 120, lorsque le système est activé. |
| 📡 Communication | Échange de données et de commandes entre Arduino et Node-RED via MQTT. |

### Logique d'alarme

| Condition | Système activé | Système désactivé |
|---|---|---|
| BPM < 50 | 🔔 Alarme | 🔕 Aucune |
| 50 ≤ BPM ≤ 120 | ✅ Normal | ✅ Normal |
| BPM > 120 | 🔔 Alarme | 🔕 Aucune |

---

## 🧩 3. Architecture générale

Le système s'organise en trois parties :

1. **Acquisition et traitement embarqué :** Arduino acquiert le signal ECG, estime le BPM et détecte les appuis sur le bouton.
2. **Communication :** MQTT transfère les mesures et les commandes entre la carte et l'interface de supervision.
3. **Supervision et commande :** Node-RED affiche les données, gère l'état du système et déclenche l'alarme.

```
Capteur ECG ──►┌──────────────┐  BPM + état   ┌─────────────┐      ┌───────────┐
Bouton ───────►│   Arduino    │ ────────────► │ Broker MQTT │ ───► │ Node-RED  │
               │ Uno R4 WiFi  │ ◄──────────── │             │ ◄─── │ Dashboard │
LED ◄──────────│              │ LED / buzzer  └─────────────┘      └───────────┘
Buzzer ◄───────└──────────────┘
```

---

## 📚 4. Documentation technique

- [🔌 Montage électronique et composants](Montage-electronique)
- [💻 Programme Arduino et communication MQTT](Code-et-MQTT)
- [📊 Flow et dashboard Node-RED](Node-RED)
- [🧪 Tests et résultats](Tests-et-resultats)
- [🚀 Intégration au Home Trainer et perspectives](Integration-et-perspectives)

---

## 🛠️ 5. Technologies utilisées

- **Carte embarquée :** Arduino Uno R4 WiFi
- **Capteur :** module ECG
- **Entrée :** bouton physique
- **Actionneurs :** LED et buzzer
- **Communication :** Wi-Fi et MQTT
- **Supervision :** Node-RED
- **Développement :** PlatformIO

---

## 🎓 6. Objectif pédagogique

Ce projet met en pratique le prototypage embarqué, l'acquisition de données physiologiques, la communication entre systèmes et la supervision à distance.

---

## ⚠️ 7. Limites du prototype

Ce système est un démonstrateur expérimental réalisé dans un cadre pédagogique. La qualité des mesures dépend du capteur, du bruit présent dans le signal et de l'algorithme d'estimation du BPM.

Les seuils de 50 et 120 BPM sont des paramètres configurés pour le prototype et ne constituent pas des critères médicaux universels.

Ce dispositif n'est pas un appareil médical validé et ne doit pas être utilisé pour établir un diagnostic ou assurer une surveillance clinique.

---

*Projet pédagogique réalisé dans le cadre du cycle ingénieur ISIS.*
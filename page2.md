# 🔌 Montage électronique

*Home Trainer : surveillance de la fréquence cardiaque*

---

## 🎯 1. Vue d'ensemble

Le montage électronique constitue la partie matérielle du système. Il associe un **capteur ECG**, une carte **Arduino Uno R4 WiFi** et des composants de signalisation (LED, buzzer, bouton) afin de mesurer la fréquence cardiaque et de réagir aux conditions définies dans le programme.

Les données mesurées sont transmises à **Node-RED via MQTT**, ce qui permet leur visualisation et la commande du système.

---

## 🧰 2. Les composants du prototype

| Composant | Fonction dans le système |
|:--|:--|
| 🖥️ **Arduino Uno R4 WiFi** | Acquisition et traitement des données, communication MQTT. |
| ❤️ **Capteur ECG** (OUTPUT, LO+, LO−) | Acquisition du signal électrique cardiaque. |
| 🩹 **Électrodes ECG** | Contact avec la peau, reliées au capteur. |
| 💡 **LED** + résistance (≈ 220 Ω) | Signalisation lumineuse liée à la fréquence cardiaque. |
| 🔊 **Buzzer** | Signal sonore lorsque les conditions d'alarme sont réunies. |
| 🔘 **Bouton-poussoir** | Activation ou désactivation du système. |
| 🔗 **Fils de connexion / breadboard** | Liaison électrique entre les composants. |

> 📝 **Références matériel :** capteur ECG (modèle à préciser), buzzer (actif ou passif, à préciser).

---

## 📸 3. Photo du montage

![Prototype électronique Home Trainer](https://github.com/user-attachments/assets/4a5764ce-4d2b-4296-93b4-10ac5cd85828)

*Figure 1 : Vue générale du prototype électronique.*

---

## 🔌 4. Connexions et affectation des broches

| Broche | Composant | Rôle |
|:--:|:--|:--|
| `A0` | Capteur ECG (OUTPUT) | Lecture du signal analogique |
| `D10` | `LO+` du capteur ECG | Surveillance de l'électrode positive |
| `D11` | `LO−` du capteur ECG | Surveillance de l'électrode négative |
| `D8` | LED (via résistance) | Signalisation lumineuse |
| `D6` | Buzzer | Alarme sonore |
| `D7` | Bouton-poussoir | Détection de l'appui (`INPUT_PULLUP`) |
| `3.3V` | Alimentation du capteur ECG | À vérifier selon le module |
| `GND` | Masse commune | Capteur, LED, buzzer, bouton |

### Schéma de câblage simplifié

```
Capteur ECG                  Arduino Uno R4 WiFi
  OUTPUT  ───────────────►   A0
  LO+     ───────────────►   D10
  LO−     ───────────────►   D11
  3.3V    ◄───────────────   3.3V
  GND     ◄───────────────   GND

LED     :  D8 ──► résistance 220 Ω ──► LED (anode → cathode) ──► GND
Buzzer  :  D6 ──► buzzer (+)   ·   buzzer (−) ──► GND
Bouton  :  D7 ──► bouton ──► GND   (pull-up interne activée)
```

*Figure 2 : Schéma de câblage simplifié du montage.*

---

## ⚙️ 5. Comment fonctionne le montage ?

1. **❤️ Acquisition du signal ECG :** le capteur fournit un signal analogique lu sur `A0`. Les broches `LO+` et `LO−` permettent de détecter un décrochage d'électrode.
2. **📊 Traitement et transmission :** l'Arduino estime la fréquence cardiaque en BPM et la transmet à Node-RED via MQTT.
3. **💡 Signalisation lumineuse :** la LED clignote selon le BPM transmis par Node-RED.
4. **🔊 Alarme :** le buzzer est déclenché si le BPM est inférieur à 50 ou supérieur à 120, lorsque le système est activé.
5. **🎛️ Commande physique :** un appui sur le bouton-poussoir active ou désactive le système, et l'événement est transmis à Node-RED.

---

## 🛡️ 6. Précautions de montage

- Vérifier le câblage **avant** chaque mise sous tension.
- Toujours placer une **résistance en série avec la LED**.
- Le bouton est câblé entre `D7` et `GND` : un appui donne un niveau bas (logique inversée avec `INPUT_PULLUP`).
- **Sécurité ECG :** alimenter le montage uniquement par USB (idéalement depuis un ordinateur portable sur batterie), jamais par un montage relié directement au secteur.
- Respecter la tension d'alimentation du capteur (souvent 3,3 V).
- Fixer les câbles pour qu'ils ne gênent pas les mouvements pendant l'utilisation du Home Trainer.
- Ce prototype n'est **pas** un dispositif médical validé.

---

## 📚 7. Pour aller plus loin

| Page | Contenu |
|:--|:--|
| 🏠 [Accueil](Home) | Présentation générale du projet |
| 💻 [Programme Arduino et MQTT](Code-et-MQTT) | Code embarqué et communication |
| 📊 [Flow et dashboard Node-RED](Node-RED) | Supervision et gestion des alarmes |
| 🧪 [Tests et résultats](Tests-et-resultats) | Vérification du fonctionnement |
| 🚀 [Intégration et perspectives](Integration-et-perspectives) | Limites et améliorations possibles |

---

*Projet pédagogique : cycle ingénieur ISIS*
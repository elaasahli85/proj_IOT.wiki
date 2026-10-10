`<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>❤️ Home Trainer — Surveillance de la fréquence cardiaque</span></h1><p><strong><span>Un prototype embarqué associant Arduino, ECG, MQTT et Node-RED.</span></strong></p><p><span>&lt;!-- Remplacer le chemin ci-dessous par le lien réel de ta photo --&gt;</span></p><p><br></p><h2><span>🎯 Présentation du projet</span></h2><p><span>Ce projet vise à développer un module de surveillance de la fréquence cardiaque pouvant être intégré à un système de Home Trainer.</span></p><p><span>Le prototype acquiert un signal ECG, estime la fréquence cardiaque, transmet les données par MQTT et les visualise sur un dashboard Node-RED. Il permet également de commander une LED et de déclencher une alarme sonore selon les conditions configurées.</span></p><h2><span>⚙️ Fonctionnalités</span></h2>
Fonctionnalité | Description
-- | --
❤️ Mesure | Acquisition du signal ECG et estimation du BPM
📈 Visualisation | Graphique de fréquence cardiaque sur Node-RED
🔘 Commande | Prise en compte du bouton physique
💡 Signalisation | LED clignotant selon le BPM
🔔 Alarme | Buzzer commandé selon les seuils et l'état du système
📡 Communication | Échanges via MQTT

<h2><span>🧩 Architecture du système</span></h2><p><span>Insérer ici le schéma général du projet.</span></p><h2><span>📚 Documentation</span></h2><ul><li><p><a href="https://chatgpt.com/c/Montage-electronique"><span>Montage électronique et composants</span></a></p></li><li><p><a href="https://chatgpt.com/c/Code-et-MQTT"><span>Programme Arduino et communication MQTT</span></a></p></li><li><p><a href="https://chatgpt.com/c/Node-RED"><span>Flow et dashboard Node-RED</span></a></p></li><li><p><a href="https://chatgpt.com/c/Tests-et-resultats"><span>Tests et résultats</span></a></p></li><li><p><a href="https://chatgpt.com/c/Integration-et-perspectives"><span>Intégration, limites et perspectives</span></a></p></li></ul><h2><span>🛠️ Technologies utilisées</span></h2><p><span>Arduino Uno R4 WiFi · ECG · MQTT · Node-RED · PlatformIO</span></p><div><hr></div><p><em><span>Projet pédagogique — module destiné à une éventuelle intégration dans le Home Trainer global.</span></em></p></body></html><!--EndFragment-->
</body>
</html># ❤️ Home Trainer — Surveillance de la fréquence cardiaque

**Un prototype embarqué associant Arduino, ECG, MQTT et Node-RED.**

<!-- Remplacer le chemin ci-dessous par le lien réel de ta photo -->
![Prototype complet du projet](images/prototype.jpg)

## 🎯 Présentation du projet

Ce projet vise à développer un module de surveillance de la fréquence cardiaque pouvant être intégré à un système de Home Trainer.

Le prototype acquiert un signal ECG, estime la fréquence cardiaque, transmet les données par MQTT et les visualise sur un dashboard Node-RED. Il permet également de commander une LED et de déclencher une alarme sonore selon les conditions configurées.

## ⚙️ Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| ❤️ Mesure | Acquisition du signal ECG et estimation du BPM |
| 📈 Visualisation | Graphique de fréquence cardiaque sur Node-RED |
| 🔘 Commande | Prise en compte du bouton physique |
| 💡 Signalisation | LED clignotant selon le BPM |
| 🔔 Alarme | Buzzer commandé selon les seuils et l'état du système |
| 📡 Communication | Échanges via MQTT |

## 🧩 Architecture du système

Insérer ici le schéma général du projet.

## 📚 Documentation

- [[Montage électronique et composants](https://chatgpt.com/c/Montage-electronique)](Montage-electronique)
- [[Programme Arduino et communication MQTT](https://chatgpt.com/c/Code-et-MQTT)](Code-et-MQTT)
- [[Flow et dashboard Node-RED](https://chatgpt.com/c/Node-RED)](Node-RED)
- [[Tests et résultats](https://chatgpt.com/c/Tests-et-resultats)](Tests-et-resultats)
- [[Intégration, limites et perspectives](https://chatgpt.com/c/Integration-et-perspectives)](Integration-et-perspectives)

## 🛠️ Technologies utilisées

Arduino Uno R4 WiFi · ECG · MQTT · Node-RED · PlatformIO

---

*Projet pédagogique — module destiné à une éventuelle intégration dans le Home Trainer global.*`
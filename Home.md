<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>❤️ Home Trainer — Surveillance de la fréquence cardiaque</span></h1><p><strong><span>Développement d'un module embarqué utilisant Arduino, un capteur ECG, MQTT et Node-RED.</span></strong></p><p><br></p><p><em><span>Figure 1 — Présentation générale du projet Home Trainer.</span></em></p><div><hr></div><h2><span>🎯 1. Présentation du projet</span></h2><p><span>Ce projet consiste à développer un prototype de surveillance de la fréquence cardiaque destiné à être intégré, à terme, au projet global de Home Trainer.</span></p><p><span>Le système repose sur une carte Arduino, un capteur ECG et plusieurs actionneurs. Les données acquises sont transmises via le protocole MQTT, puis visualisées sur une interface de supervision réalisée avec Node-RED.</span></p><p><span>Le prototype permet de suivre l'évolution de la fréquence cardiaque, d'interagir avec le système à l'aide d'un bouton physique, de commander une LED depuis le dashboard et de déclencher une alarme sonore lorsque les seuils définis sont dépassés et que le système est activé.</span></p><p><br></p><p><em><span>Figure 2 — Vue générale du prototype électronique réalisé.</span></em></p><div><hr></div><h2><span>⚙️ 2. Fonctionnalités principales</span></h2>
Fonctionnalité | Description
-- | --
❤️ Acquisition | Lecture du signal ECG et estimation de la fréquence cardiaque en BPM.
📊 Visualisation | Affichage des mesures sous forme de graphique dans Node-RED.
🎛️ Commande du système | Activation ou désactivation à l'aide du dashboard ou du bouton physique.
💡 Signalisation lumineuse | Commande d'une LED dont le rythme de clignotement dépend du BPM.
🔊 Alarme sonore | Activation du buzzer lorsque la fréquence cardiaque est inférieure à 50 BPM ou supérieure à 120 BPM, si le système est activé.
📡 Communication | Échange de données et de commandes entre Arduino et Node-RED via MQTT.

<div><hr></div><h2><span>🧩 3. Architecture générale</span></h2><p><span>Le système s'organise autour de trois parties complémentaires :</span></p><ol start="1"><li><p><strong><span>Acquisition et traitement embarqué :</span></strong><span> Arduino acquiert le signal ECG, estime la fréquence cardiaque et détecte les appuis sur le bouton physique.</span></p></li><li><p><strong><span>Communication :</span></strong><span> MQTT assure le transfert des mesures et des commandes entre la carte et l'interface de supervision.</span></p></li><li><p><strong><span>Supervision et commande :</span></strong><span> Node-RED affiche les données, gère l'état du système et participe à la logique de déclenchement de l'alarme.</span></p></li></ol><div><hr></div><h2><span>📚 4. Documentation technique</span></h2><p><span>Les pages suivantes présentent les différents éléments du projet et leur mise en œuvre.</span></p><ul><li><p><a href="https://chatgpt.com/c/Montage-electronique"><span>🔌 Montage électronique et composants</span></a></p></li><li><p><a href="https://chatgpt.com/c/Code-et-MQTT"><span>💻 Programme Arduino et communication MQTT</span></a></p></li><li><p><a href="https://chatgpt.com/c/Node-RED"><span>📊 Flow et dashboard Node-RED</span></a></p></li><li><p><a href="https://chatgpt.com/c/Tests-et-resultats"><span>🧪 Tests et résultats</span></a></p></li><li><p><a href="https://chatgpt.com/c/Integration-et-perspectives"><span>🚀 Intégration au Home Trainer et perspectives</span></a></p></li></ul><div><hr></div><h2><span>🛠️ 5. Technologies utilisées</span></h2><ul><li><p><strong><span>Carte embarquée :</span></strong><span> Arduino Uno R4 WiFi (à confirmer selon le matériel utilisé).</span></p></li><li><p><strong><span>Capteur :</span></strong><span> module ECG.</span></p></li><li><p><strong><span>Actionneurs :</span></strong><span> LED et buzzer.</span></p></li><li><p><strong><span>Communication :</span></strong><span> Wi-Fi et MQTT.</span></p></li><li><p><strong><span>Supervision :</span></strong><span> Node-RED.</span></p></li><li><p><strong><span>Développement :</span></strong><span> PlatformIO.</span></p></li></ul><div><hr></div><h2><span>🎓 6. Objectif pédagogique</span></h2><p><span>Ce projet permet de mettre en pratique les principes du prototypage embarqué, de l'acquisition de données physiologiques, de la communication entre systèmes et de la supervision à distance.</span></p><div><hr></div><h2><span>⚠️ 7. Limites du prototype</span></h2><p><span>Ce système est un démonstrateur expérimental réalisé dans un cadre pédagogique. La qualité des mesures dépend notamment du capteur, du bruit présent dans le signal et de l'algorithme d'estimation de la fréquence cardiaque.</span></p><p><span>Les seuils de 50 et 120 BPM sont des paramètres configurés pour le prototype et ne constituent pas des critères médicaux universels.</span></p><p><span>Ce dispositif n'est pas un appareil médical validé et ne doit pas être utilisé pour établir un diagnostic ou assurer une surveillance clinique.</span></p><div><hr></div><p><em><span>Projet pédagogique réalisé dans le cadre du cycle ingénieur ISIS.</span></em></p></body></html><!--EndFragment-->
</body>
</html># ❤️ Home Trainer — Surveillance de la fréquence cardiaque

**Développement d'un module embarqué utilisant Arduino, un capteur ECG, MQTT et Node-RED.**

![Présentation générale du projet Home Trainer](https://raw.githubusercontent.com/elaasahli85/proj_IOT/main/D18VMfgx-sti-3eecFb179HVxbLteGwbuwbwolO3PPCRTt_vEMb-owYXTcua1qpX-hkDHhhIpXQS4gBWzGtYbkHbnRB_yovGRXDqT_Kho_Q0FSrf4cWNOgelZQ3w2eb_9fuc-mqd9EVjCJFmU1YsRSZnMY-g69Yc554wv-Gw2X5B8xTcoNvQjvqx7bK3N4QP.jpg)

*Figure 1 — Présentation générale du projet Home Trainer.*

---

## 🎯 1. Présentation du projet

Ce projet consiste à développer un prototype de surveillance de la fréquence cardiaque destiné à être intégré, à terme, au projet global de Home Trainer.

Le système repose sur une carte Arduino, un capteur ECG et plusieurs actionneurs. Les données acquises sont transmises via le protocole MQTT, puis visualisées sur une interface de supervision réalisée avec Node-RED.

Le prototype permet de suivre l'évolution de la fréquence cardiaque, d'interagir avec le système à l'aide d'un bouton physique, de commander une LED depuis le dashboard et de déclencher une alarme sonore lorsque les seuils définis sont dépassés et que le système est activé.

![Prototype électronique Home Trainer](https://github.com/user-attachments/assets/4a5764ce-4d2b-4296-93b4-10ac5cd85828)

*Figure 2 — Vue générale du prototype électronique réalisé.*

---

## ⚙️ 2. Fonctionnalités principales

| Fonctionnalité | Description |
|---|---|
| ❤️ Acquisition | Lecture du signal ECG et estimation de la fréquence cardiaque en BPM. |
| 📊 Visualisation | Affichage des mesures sous forme de graphique dans Node-RED. |
| 🎛️ Commande du système | Activation ou désactivation à l'aide du dashboard ou du bouton physique. |
| 💡 Signalisation lumineuse | Commande d'une LED dont le rythme de clignotement dépend du BPM. |
| 🔊 Alarme sonore | Activation du buzzer lorsque la fréquence cardiaque est inférieure à 50 BPM ou supérieure à 120 BPM, si le système est activé. |
| 📡 Communication | Échange de données et de commandes entre Arduino et Node-RED via MQTT. |

---

## 🧩 3. Architecture générale

Le système s'organise autour de trois parties complémentaires :

1. **Acquisition et traitement embarqué :** Arduino acquiert le signal ECG, estime la fréquence cardiaque et détecte les appuis sur le bouton physique.
2. **Communication :** MQTT assure le transfert des mesures et des commandes entre la carte et l'interface de supervision.
3. **Supervision et commande :** Node-RED affiche les données, gère l'état du système et participe à la logique de déclenchement de l'alarme.

---

## 📚 4. Documentation technique

Les pages suivantes présentent les différents éléments du projet et leur mise en œuvre.

- [[🔌 Montage électronique et composants](https://chatgpt.com/c/Montage-electronique)](Montage-electronique)
- [[💻 Programme Arduino et communication MQTT](https://chatgpt.com/c/Code-et-MQTT)](Code-et-MQTT)
- [[📊 Flow et dashboard Node-RED](https://chatgpt.com/c/Node-RED)](Node-RED)
- [[🧪 Tests et résultats](https://chatgpt.com/c/Tests-et-resultats)](Tests-et-resultats)
- [[🚀 Intégration au Home Trainer et perspectives](https://chatgpt.com/c/Integration-et-perspectives)](Integration-et-perspectives)

---

## 🛠️ 5. Technologies utilisées

- **Carte embarquée :** Arduino Uno R4 WiFi (à confirmer selon le matériel utilisé).
- **Capteur :** module ECG.
- **Actionneurs :** LED et buzzer.
- **Communication :** Wi-Fi et MQTT.
- **Supervision :** Node-RED.
- **Développement :** PlatformIO.

---

## 🎓 6. Objectif pédagogique

Ce projet permet de mettre en pratique les principes du prototypage embarqué, de l'acquisition de données physiologiques, de la communication entre systèmes et de la supervision à distance.

---

## ⚠️ 7. Limites du prototype

Ce système est un démonstrateur expérimental réalisé dans un cadre pédagogique. La qualité des mesures dépend notamment du capteur, du bruit présent dans le signal et de l'algorithme d'estimation de la fréquence cardiaque.

Les seuils de 50 et 120 BPM sont des paramètres configurés pour le prototype et ne constituent pas des critères médicaux universels.

Ce dispositif n'est pas un appareil médical validé et ne doit pas être utilisé pour établir un diagnostic ou assurer une surveillance clinique.

---

*Projet pédagogique réalisé dans le cadre du cycle ingénieur ISIS.*
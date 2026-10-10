<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>❤️ Home Trainer — Surveillance de la fréquence cardiaque</span></h1><p><strong><span>Développement d'un module embarqué utilisant Arduino, un capteur ECG, MQTT et Node-RED.</span></strong></p><p><span>&lt;p align="center"&gt;
  &lt;img src="</span><a href="https://raw.githubusercontent.com/elaasahli85/proj_IOT/main/D18VMfgx-sti-3eecFb179HVxbLteGwbuwbwolO3PPCRTt_vEMb-owYXTcua1qpX-hkDHhhIpXQS4gBWzGtYbkHbnRB_yovGRXDqT_Kho_Q0FSrf4cWNOgelZQ3w2eb_9fuc-mqd9EVjCJFmU1YsRSZnMY-g69Yc554wv-Gw2X5B8xTcoNvQjvqx7bK3N4QP.jpg"><span>https://raw.githubusercontent.com/elaasahli85/proj_IOT/main/D18VMfgx-sti-3eecFb179HVxbLteGwbuwbwolO3PPCRTt_vEMb-owYXTcua1qpX-hkDHhhIpXQS4gBWzGtYbkHbnRB_yovGRXDqT_Kho_Q0FSrf4cWNOgelZQ3w2eb_9fuc-mqd9EVjCJFmU1YsRSZnMY-g69Yc554wv-Gw2X5B8xTcoNvQjvqx7bK3N4QP.jpg</span></a><span>" alt="Présentation générale du projet Home Trainer" width="900"&gt;
&lt;/p&gt;</span></p><p><span>&lt;p align="center"&gt;&lt;em&gt;Figure 1 — Présentation générale du projet Home Trainer.&lt;/em&gt;&lt;/p&gt;</span></p><div><hr></div><h2><span>🎯 1. Présentation du projet</span></h2><p><span>Ce projet consiste à développer un prototype de surveillance de la fréquence cardiaque destiné à être intégré, à terme, au projet global de Home Trainer.</span></p><p><span>Le système repose sur une carte Arduino, un capteur ECG et plusieurs actionneurs. Les données acquises sont transmises via le protocole MQTT, puis visualisées sur une interface de supervision réalisée avec Node-RED.</span></p><p><span>Le prototype permet de suivre l'évolution de la fréquence cardiaque, d'interagir avec le système à l'aide d'un bouton physique, de commander une LED depuis le dashboard et de déclencher une alarme sonore lorsque les seuils définis sont dépassés et que le système est activé.</span></p><p><span>&lt;p align="center"&gt;
  &lt;img src="</span><a href="https://github.com/user-attachments/assets/4a5764ce-4d2b-4296-93b4-10ac5cd85828"><span>https://github.com/user-attachments/assets/4a5764ce-4d2b-4296-93b4-10ac5cd85828</span></a><span>" alt="Prototype électronique Home Trainer" width="700"&gt;
&lt;/p&gt;</span></p><p><span>&lt;p align="center"&gt;&lt;em&gt;Figure 2 — Vue générale du prototype électronique réalisé.&lt;/em&gt;&lt;/p&gt;</span></p><div><hr></div><h2><span>⚙️ 2. Fonctionnalités principales</span></h2>
Fonctionnalité | Description
-- | --
❤️ Acquisition | Lecture du signal ECG et estimation de la fréquence cardiaque en BPM.
📊 Visualisation | Affichage des mesures sous forme de graphique dans Node-RED.
🎛️ Commande du système | Activation ou désactivation à l'aide du dashboard ou du bouton physique.
💡 Signalisation lumineuse | Commande d'une LED dont le rythme de clignotement dépend du BPM.
🔊 Alarme sonore | Activation du buzzer lorsque la fréquence cardiaque est inférieure à 50 BPM ou supérieure à 120 BPM, si le système est activé.
📡 Communication | Échange de données et de commandes entre Arduino et Node-RED via MQTT.

<div><hr></div><h2><span>🧩 3. Architecture générale</span></h2><p><span>Le système s'organise autour de trois parties complémentaires :</span></p><ol start="1"><li><p><strong><span>Acquisition et traitement embarqué :</span></strong><span> Arduino acquiert le signal ECG, estime la fréquence cardiaque et détecte les appuis sur le bouton physique.</span></p></li><li><p><strong><span>Communication :</span></strong><span> MQTT assure le transfert des mesures et des commandes entre la carte et l'interface de supervision.</span></p></li><li><p><strong><span>Supervision et commande :</span></strong><span> Node-RED affiche les données, gère l'état du système et participe à la logique de déclenchement de l'alarme.</span></p></li></ol><p><span>&lt;p align="center"&gt;
  &lt;img src="URL_DE_TON_SCHEMA" alt="Architecture fonctionnelle du système Home Trainer" width="850"&gt;
&lt;/p&gt;</span></p><p><span>&lt;p align="center"&gt;&lt;em&gt;Figure 3 — Architecture fonctionnelle du prototype.&lt;/em&gt;&lt;/p&gt;</span></p><div><hr></div><h2><span>📚 4. Documentation technique</span></h2><p><span>Les pages suivantes présentent les différents éléments du projet et leur mise en œuvre.</span></p><h3><span>🔌 Montage électronique et composants</span></h3><p><span>Présentation des composants utilisés, du câblage et des connexions entre Arduino et les différents modules électroniques.</span></p><p><span>➡️ </span><a href="https://chatgpt.com/c/Montage-electronique"><span>Consulter la page Montage électronique</span></a></p><h3><span>💻 Programme Arduino et communication MQTT</span></h3><p><span>Présentation du programme embarqué, de l'acquisition des données ECG, du traitement de la fréquence cardiaque et des échanges MQTT.</span></p><p><span>➡️ </span><a href="https://chatgpt.com/c/Code-et-MQTT"><span>Consulter la page Code Arduino et MQTT</span></a></p><h3><span>📊 Flow et dashboard Node-RED</span></h3><p><span>Présentation du flow Node-RED, de la configuration MQTT, de l'interface de supervision et de l'affichage des mesures en temps réel.</span></p><p><span>&lt;p align="center"&gt;
  &lt;img src="URL_DE_TA_CAPTURE_NODE_RED" alt="Flow et dashboard Node-RED du projet Home Trainer" width="950"&gt;
&lt;/p&gt;</span></p><p><span>&lt;p align="center"&gt;&lt;em&gt;Figure 4 — Flow et interface de supervision Node-RED.&lt;/em&gt;&lt;/p&gt;</span></p><p><span>➡️ </span><a href="https://chatgpt.com/c/Node-RED"><span>Consulter la page Node-RED</span></a></p><h3><span>🧪 Tests et résultats</span></h3><p><span>Présentation des essais réalisés, des comportements observés et de la vérification des commandes et des alarmes.</span></p><p><span>➡️ </span><a href="https://chatgpt.com/c/Tests-et-resultats"><span>Consulter la page Tests et résultats</span></a></p><h3><span>🚀 Intégration au Home Trainer et perspectives</span></h3><p><span>Présentation des possibilités d'intégration du module au projet global, des limites du prototype et des améliorations envisageables.</span></p><p><span>➡️ </span><a href="https://chatgpt.com/c/Integration-et-perspectives"><span>Consulter la page Intégration et perspectives</span></a></p><div><hr></div><h2><span>🛠️ 5. Technologies utilisées</span></h2><ul><li><p><strong><span>Carte embarquée :</span></strong><span> Arduino Uno R4 WiFi — modèle à confirmer selon le matériel utilisé.</span></p></li><li><p><strong><span>Capteur :</span></strong><span> module ECG pour l'acquisition du signal cardiaque.</span></p></li><li><p><strong><span>Actionneurs :</span></strong><span> LED et buzzer.</span></p></li><li><p><strong><span>Communication :</span></strong><span> Wi-Fi et protocole MQTT.</span></p></li><li><p><strong><span>Supervision :</span></strong><span> Node-RED.</span></p></li><li><p><strong><span>Développement :</span></strong><span> PlatformIO.</span></p></li></ul><div><hr></div><h2><span>🎓 6. Objectif pédagogique</span></h2><p><span>Ce projet permet de mettre en pratique les principes du prototypage embarqué, de l'acquisition de données physiologiques, de la communication entre systèmes et de la supervision à distance.</span></p><p><span>La documentation vise également à faciliter la compréhension, la reproduction et la réutilisation du module dans le cadre du projet global de Home Trainer.</span></p><div><hr></div><h2><span>⚠️ 7. Limites du prototype</span></h2><p><span>Ce système est un démonstrateur expérimental réalisé dans un cadre pédagogique. La qualité des mesures dépend notamment du capteur, du bruit présent dans le signal et de l'algorithme d'estimation de la fréquence cardiaque.</span></p><p><span>Les seuils de 50 et 120 BPM sont des paramètres configurés pour le prototype et ne constituent pas des critères médicaux universels.</span></p><p><span>Ce dispositif n'est pas un appareil médical validé et ne doit pas être utilisé pour établir un diagnostic ou assurer une surveillance clinique.</span></p><div><hr></div><p><span>&lt;p align="center"&gt;
  &lt;em&gt;Projet pédagogique réalisé dans le cadre du cycle ingénieur ISIS.&lt;/em&gt;
&lt;/p&gt;</span></p></body></html><!--EndFragment-->
</body>
</html># ❤️ Home Trainer — Surveillance de la fréquence cardiaque

**Développement d'un module embarqué utilisant Arduino, un capteur ECG, MQTT et Node-RED.**

<p align="center">
  <img src="https://raw.githubusercontent.com/elaasahli85/proj_IOT/main/D18VMfgx-sti-3eecFb179HVxbLteGwbuwbwolO3PPCRTt_vEMb-owYXTcua1qpX-hkDHhhIpXQS4gBWzGtYbkHbnRB_yovGRXDqT_Kho_Q0FSrf4cWNOgelZQ3w2eb_9fuc-mqd9EVjCJFmU1YsRSZnMY-g69Yc554wv-Gw2X5B8xTcoNvQjvqx7bK3N4QP.jpg" alt="Présentation générale du projet Home Trainer" width="900">
</p>

<p align="center"><em>Figure 1 — Présentation générale du projet Home Trainer.</em></p>

---

## 🎯 1. Présentation du projet

Ce projet consiste à développer un prototype de surveillance de la fréquence cardiaque destiné à être intégré, à terme, au projet global de Home Trainer.

Le système repose sur une carte Arduino, un capteur ECG et plusieurs actionneurs. Les données acquises sont transmises via le protocole MQTT, puis visualisées sur une interface de supervision réalisée avec Node-RED.

Le prototype permet de suivre l'évolution de la fréquence cardiaque, d'interagir avec le système à l'aide d'un bouton physique, de commander une LED depuis le dashboard et de déclencher une alarme sonore lorsque les seuils définis sont dépassés et que le système est activé.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4a5764ce-4d2b-4296-93b4-10ac5cd85828" alt="Prototype électronique Home Trainer" width="700">
</p>

<p align="center"><em>Figure 2 — Vue générale du prototype électronique réalisé.</em></p>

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

<p align="center">
  <img src="URL_DE_TON_SCHEMA" alt="Architecture fonctionnelle du système Home Trainer" width="850">
</p>

<p align="center"><em>Figure 3 — Architecture fonctionnelle du prototype.</em></p>

---

## 📚 4. Documentation technique

Les pages suivantes présentent les différents éléments du projet et leur mise en œuvre.

### 🔌 Montage électronique et composants

Présentation des composants utilisés, du câblage et des connexions entre Arduino et les différents modules électroniques.

➡️ [[Consulter la page Montage électronique](https://chatgpt.com/c/Montage-electronique)](Montage-electronique)

### 💻 Programme Arduino et communication MQTT

Présentation du programme embarqué, de l'acquisition des données ECG, du traitement de la fréquence cardiaque et des échanges MQTT.

➡️ [[Consulter la page Code Arduino et MQTT](https://chatgpt.com/c/Code-et-MQTT)](Code-et-MQTT)

### 📊 Flow et dashboard Node-RED

Présentation du flow Node-RED, de la configuration MQTT, de l'interface de supervision et de l'affichage des mesures en temps réel.

<p align="center">
  <img src="URL_DE_TA_CAPTURE_NODE_RED" alt="Flow et dashboard Node-RED du projet Home Trainer" width="950">
</p>

<p align="center"><em>Figure 4 — Flow et interface de supervision Node-RED.</em></p>

➡️ [[Consulter la page Node-RED](https://chatgpt.com/c/Node-RED)](Node-RED)

### 🧪 Tests et résultats

Présentation des essais réalisés, des comportements observés et de la vérification des commandes et des alarmes.

➡️ [[Consulter la page Tests et résultats](https://chatgpt.com/c/Tests-et-resultats)](Tests-et-resultats)

### 🚀 Intégration au Home Trainer et perspectives

Présentation des possibilités d'intégration du module au projet global, des limites du prototype et des améliorations envisageables.

➡️ [[Consulter la page Intégration et perspectives](https://chatgpt.com/c/Integration-et-perspectives)](Integration-et-perspectives)

---

## 🛠️ 5. Technologies utilisées

- **Carte embarquée :** Arduino Uno R4 WiFi — modèle à confirmer selon le matériel utilisé.
- **Capteur :** module ECG pour l'acquisition du signal cardiaque.
- **Actionneurs :** LED et buzzer.
- **Communication :** Wi-Fi et protocole MQTT.
- **Supervision :** Node-RED.
- **Développement :** PlatformIO.

---

## 🎓 6. Objectif pédagogique

Ce projet permet de mettre en pratique les principes du prototypage embarqué, de l'acquisition de données physiologiques, de la communication entre systèmes et de la supervision à distance.

La documentation vise également à faciliter la compréhension, la reproduction et la réutilisation du module dans le cadre du projet global de Home Trainer.

---

## ⚠️ 7. Limites du prototype

Ce système est un démonstrateur expérimental réalisé dans un cadre pédagogique. La qualité des mesures dépend notamment du capteur, du bruit présent dans le signal et de l'algorithme d'estimation de la fréquence cardiaque.

Les seuils de 50 et 120 BPM sont des paramètres configurés pour le prototype et ne constituent pas des critères médicaux universels.

Ce dispositif n'est pas un appareil médical validé et ne doit pas être utilisé pour établir un diagnostic ou assurer une surveillance clinique.

---

<p align="center">
  <em>Projet pédagogique réalisé dans le cadre du cycle ingénieur ISIS.</em>
</p>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>❤️ Moniteur de fréquence cardiaque connecté</span></h1><p><em><span>Projet Home Trainer — Arduino UNO R4 WiFi, MQTT et Node-RED</span></em></p><p><span>Ce projet consiste à développer un prototype de surveillance de la fréquence cardiaque à partir d’un capteur ECG. Une carte Arduino traite le signal et transmet les mesures à une interface Node-RED grâce au protocole MQTT.</span></p><p><br></p><p><em><span>Figure 1 — Présentation du projet.</span></em></p><div><hr></div><h2><span>🎯 1. Présentation du projet</span></h2><p><span>Le système permet de suivre la fréquence cardiaque et de signaler certaines situations selon des seuils définis dans le programme.</span></p><p><span>Les principales fonctionnalités sont :</span></p><ul><li><p><span>Affichage de la fréquence cardiaque en BPM sur un graphique.</span></p></li><li><p><span>Activation et désactivation du système depuis Node-RED ou avec un bouton physique.</span></p></li><li><p><span>Clignotement d’une LED en fonction de la fréquence cardiaque.</span></p></li><li><p><span>Déclenchement d’un buzzer lorsque la fréquence cardiaque est inférieure à 50 BPM ou supérieure à 120 BPM, si le système est activé.</span></p></li></ul><p><span>Ce projet est un prototype pédagogique. Il ne constitue pas un dispositif médical.</span></p><h2><span>🧩 2. Architecture générale</span></h2><p><span>Le système repose sur trois éléments principaux :</span></p><ol start="1"><li><p><strong><span>Arduino UNO R4 WiFi :</span></strong><span> lit le signal ECG, estime la fréquence cardiaque et commande les composants électroniques.</span></p></li><li><p><strong><span>Broker MQTT :</span></strong><span> assure l’échange des mesures et des commandes entre Arduino et Node-RED.</span></p></li><li><p><strong><span>Node-RED :</span></strong><span> affiche les données, mémorise l’état du système et gère la logique de l’alarme.</span></p></li></ol><p><span>En résumé, </span><strong><span>Arduino mesure et exécute, tandis que Node-RED supervise et décide du déclenchement de l’alarme.</span></strong></p><pre><code><span>flowchart LR
    ECG["Capteur ECG"] --&gt; A["Arduino UNO R4 WiFi"]
    BTN["Bouton physique"] --&gt; A
    A --&gt;|"BPM, bouton, état"| M(("Broker MQTT"))
    M --&gt; N["Node-RED"]
    N --&gt;|"Commandes LED et alarme"| M
    A --&gt; LED["LED"]
    A --&gt; BZ["Buzzer"]</span></code></pre><p><em><span>Figure 2 — Architecture générale du système.</span></em></p><h2><span>⚙️ 3. Fonctionnement</span></h2>
Fonction | Réalisation
-- | --
Acquisition ECG | Le capteur fournit un signal analogique à Arduino.
Calcul du BPM | Arduino détecte les battements à partir du signal mesuré.
Visualisation | Node-RED affiche les mesures sous forme de graphique.
Commande du système | Le bouton physique ou le dashboard permet de changer l’état du système.
Signalisation lumineuse | Arduino fait clignoter la LED selon la cadence reçue.
Alarme sonore | Node-RED détermine si l’alarme doit être activée ; Arduino commande le buzzer.

<p><span>Ces seuils correspondent aux paramètres du prototype et ne sont pas des seuils médicaux universels.</span></p><h2><span>🧰 4. Matériel et logiciels</span></h2><p><span>Le prototype utilise une carte Arduino UNO R4 WiFi, un capteur ECG, une LED avec sa résistance, un buzzer, un bouton-poussoir, des fils de connexion et une breadboard.</span></p><p><span>Les outils logiciels sont :</span></p><ul><li><p><a href="https://platformio.org/"><span>PlatformIO</span></a><span> pour programmer la carte.</span></p></li><li><p><a href="https://nodered.org/docs/"><span>Node-RED</span></a><span> pour créer le flow et le dashboard.</span></p></li><li><p><a href="https://github.com/knolleary/pubsubclient"><span>PubSubClient</span></a><span> pour la communication MQTT.</span></p></li><li><p><a href="https://www.emqx.com/en/mqtt/public-mqtt5-broker"><span>Broker public EMQX</span></a><span> pour échanger les messages.</span></p></li></ul><h2><span>📚 5. Documentation technique</span></h2><ul><li><p><a href="https://chatgpt.com/c/Montage-electronique"><span>🔌 Montage électronique et composants</span></a></p></li><li><p><a href="https://chatgpt.com/c/Code-et-MQTT"><span>💻 Programme Arduino et communication MQTT</span></a></p></li><li><p><a href="https://chatgpt.com/c/Node-RED"><span>📊 Flow et dashboard Node-RED</span></a></p></li><li><p><a href="https://chatgpt.com/c/Tests-et-resultats"><span>🧪 Tests et résultats</span></a></p></li><li><p><a href="https://chatgpt.com/c/Integration-et-perspectives"><span>🚀 Intégration et perspectives</span></a></p></li></ul><h2><span>⚠️ 6. Limites du prototype</span></h2><p><span>La fiabilité du calcul du BPM dépend de la qualité du signal ECG, du positionnement des électrodes et des seuils utilisés dans le programme. La communication dépend également de la disponibilité du réseau Wi-Fi et du broker MQTT.</span></p><p><span>Ce prototype n’est pas un dispositif médical validé et ne doit pas être utilisé pour établir un diagnostic.</span></p><h2><span>🎓 7. Bilan</span></h2><p><span>Ce projet permet de mettre en pratique l’acquisition de données physiologiques, la programmation embarquée, la communication MQTT et la supervision avec Node-RED.</span></p><p><span>Il constitue une première étape vers l’intégration d’un système de suivi cardiaque au projet global Home Trainer.</span></p><div><hr></div><p><em><span>Projet pédagogique — Cycle ingénieur ISIS.</span></em></p></body></html><!--EndFragment-->
</body>
</html># ❤️ Moniteur de fréquence cardiaque connecté

*Projet Home Trainer — Arduino UNO R4 WiFi, MQTT et Node-RED*

Ce projet consiste à développer un prototype de surveillance de la fréquence cardiaque à partir d’un capteur ECG. Une carte Arduino traite le signal et transmet les mesures à une interface Node-RED grâce au protocole MQTT.

![Présentation générale du projet Home Trainer](https://raw.githubusercontent.com/elaasahli85/proj_IOT/main/D18VMfgx-sti-3eecFb179HVxbLteGwbuwbwolO3PPCRTt_vEMb-owYXTcua1qpX-hkDHhhIpXQS4gBWzGtYbkHbnRB_yovGRXDqT_Kho_Q0FSrf4cWNOgelZQ3w2eb_9fuc-mqd9EVjCJFmU1YsRSZnMY-g69Yc554wv-Gw2X5B8xTcoNvQjvqx7bK3N4QP.jpg)

*Figure 1 — Présentation du projet.*

---

## 🎯 1. Présentation du projet

Le système permet de suivre la fréquence cardiaque et de signaler certaines situations selon des seuils définis dans le programme.

Les principales fonctionnalités sont :

- Affichage de la fréquence cardiaque en BPM sur un graphique.
- Activation et désactivation du système depuis Node-RED ou avec un bouton physique.
- Clignotement d’une LED en fonction de la fréquence cardiaque.
- Déclenchement d’un buzzer lorsque la fréquence cardiaque est inférieure à 50 BPM ou supérieure à 120 BPM, si le système est activé.

Ce projet est un prototype pédagogique. Il ne constitue pas un dispositif médical.

## 🧩 2. Architecture générale

Le système repose sur trois éléments principaux :

1. **Arduino UNO R4 WiFi :** lit le signal ECG, estime la fréquence cardiaque et commande les composants électroniques.
2. **Broker MQTT :** assure l’échange des mesures et des commandes entre Arduino et Node-RED.
3. **Node-RED :** affiche les données, mémorise l’état du système et gère la logique de l’alarme.

En résumé, **Arduino mesure et exécute, tandis que Node-RED supervise et décide du déclenchement de l’alarme.**

```mermaid
flowchart LR
    ECG["Capteur ECG"] --> A["Arduino UNO R4 WiFi"]
    BTN["Bouton physique"] --> A
    A -->|"BPM, bouton, état"| M(("Broker MQTT"))
    M --> N["Node-RED"]
    N -->|"Commandes LED et alarme"| M
    A --> LED["LED"]
    A --> BZ["Buzzer"]
```

*Figure 2 — Architecture générale du système.*

## ⚙️ 3. Fonctionnement

| Fonction | Réalisation |
|---|---|
| Acquisition ECG | Le capteur fournit un signal analogique à Arduino. |
| Calcul du BPM | Arduino détecte les battements à partir du signal mesuré. |
| Visualisation | Node-RED affiche les mesures sous forme de graphique. |
| Commande du système | Le bouton physique ou le dashboard permet de changer l’état du système. |
| Signalisation lumineuse | Arduino fait clignoter la LED selon la cadence reçue. |
| Alarme sonore | Node-RED détermine si l’alarme doit être activée ; Arduino commande le buzzer. |

### Seuils de l’alarme

| Fréquence cardiaque | Système activé | Système désactivé |
|---|---|---|
| Inférieure à 50 BPM | Alarme activée | Pas d’alarme |
| De 50 à 120 BPM inclus | Pas d’alarme | Pas d’alarme |
| Supérieure à 120 BPM | Alarme activée | Pas d’alarme |

Ces seuils correspondent aux paramètres du prototype et ne sont pas des seuils médicaux universels.

## 🧰 4. Matériel et logiciels

Le prototype utilise une carte Arduino UNO R4 WiFi, un capteur ECG, une LED avec sa résistance, un buzzer, un bouton-poussoir, des fils de connexion et une breadboard.

Les outils logiciels sont :

- [[PlatformIO](https://platformio.org/)](https://platformio.org/) pour programmer la carte.
- [[Node-RED](https://nodered.org/docs/)](https://nodered.org/docs/) pour créer le flow et le dashboard.
- [[PubSubClient](https://github.com/knolleary/pubsubclient)](https://github.com/knolleary/pubsubclient) pour la communication MQTT.
- [[Broker public EMQX](https://www.emqx.com/en/mqtt/public-mqtt5-broker)](https://www.emqx.com/en/mqtt/public-mqtt5-broker) pour échanger les messages.

## 📚 5. Documentation technique

- [[🔌 Montage électronique et composants](https://chatgpt.com/c/Montage-electronique)](Montage-electronique)
- [[💻 Programme Arduino et communication MQTT](https://chatgpt.com/c/Code-et-MQTT)](Code-et-MQTT)
- [[📊 Flow et dashboard Node-RED](https://chatgpt.com/c/Node-RED)](Node-RED)
- [[🧪 Tests et résultats](https://chatgpt.com/c/Tests-et-resultats)](Tests-et-resultats)
- [[🚀 Intégration et perspectives](https://chatgpt.com/c/Integration-et-perspectives)](Integration-et-perspectives)

## ⚠️ 6. Limites du prototype

La fiabilité du calcul du BPM dépend de la qualité du signal ECG, du positionnement des électrodes et des seuils utilisés dans le programme. La communication dépend également de la disponibilité du réseau Wi-Fi et du broker MQTT.

Ce prototype n’est pas un dispositif médical validé et ne doit pas être utilisé pour établir un diagnostic.

## 🎓 7. Bilan

Ce projet permet de mettre en pratique l’acquisition de données physiologiques, la programmation embarquée, la communication MQTT et la supervision avec Node-RED.

Il constitue une première étape vers l’intégration d’un système de suivi cardiaque au projet global Home Trainer.

---

*Projet pédagogique — Cycle ingénieur ISIS.*
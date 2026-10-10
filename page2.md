<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🔌 Montage électronique</span></h1><h3><em><span>Home Trainer — Surveillance de la fréquence cardiaque</span></em></h3><div><hr></div><h2><span>🎯 1. Vue d’ensemble</span></h2><p><span>Le montage électronique constitue la partie matérielle du système de surveillance de la fréquence cardiaque. Il associe un capteur ECG, une carte Arduino et des composants de signalisation afin de mesurer la fréquence cardiaque et de réagir aux conditions définies dans le programme.</span></p><p><span>Les données mesurées sont transmises à </span><strong><span>Node-RED via MQTT</span></strong><span>, permettant leur visualisation et la commande du système.</span></p><div><hr></div><h2><span>🧰 2. Les composants du prototype</span></h2>
Composant | Fonction dans le système
-- | --
🖥️ Carte Arduino compatible Wi-Fi | Acquisition et traitement des données, communication MQTT.
❤️ Capteur ECG | Acquisition du signal électrique cardiaque.
💡 LED | Signalisation lumineuse liée à la fréquence cardiaque.
🔊 Buzzer | Signal sonore lorsque les conditions d’alarme sont réunies.
🔘 Bouton-poussoir | Commande physique de l’activation du système.
🔗 Fils de connexion | Liaison électrique entre les différents composants.

<div><hr></div><p><span>&lt;p align="center"&gt;&lt;em&gt;Projet pédagogique — Cycle ingénieur ISIS&lt;/em&gt;&lt;/p&gt;</span></p></body></html><!--EndFragment-->
</body>
</html># 🔌 Montage électronique
### *Home Trainer — Surveillance de la fréquence cardiaque*

---

## 🎯 1. Vue d’ensemble

Le montage électronique constitue la partie matérielle du système de surveillance de la fréquence cardiaque. Il associe un capteur ECG, une carte Arduino et des composants de signalisation afin de mesurer la fréquence cardiaque et de réagir aux conditions définies dans le programme.

Les données mesurées sont transmises à **Node-RED via MQTT**, permettant leur visualisation et la commande du système.

---

## 🧰 2. Les composants du prototype

| Composant | Fonction dans le système |
|:--|:--|
| 🖥️ **Carte Arduino compatible Wi-Fi** | Acquisition et traitement des données, communication MQTT. |
| ❤️ **Capteur ECG** | Acquisition du signal électrique cardiaque. |
| 💡 **LED** | Signalisation lumineuse liée à la fréquence cardiaque. |
| 🔊 **Buzzer** | Signal sonore lorsque les conditions d’alarme sont réunies. |
| 🔘 **Bouton-poussoir** | Commande physique de l’activation du système. |
| 🔗 **Fils de connexion** | Liaison électrique entre les différents composants. |

> **À compléter :** ajoute les références exactes des composants utilisés et, si possible, les liens vers leurs fiches techniques.

---

## 📸 3. Photo du montage

La photo ci-dessous permet de visualiser le prototype électronique réalisé.

![Prototype électronique Home Trainer](https://github.com/user-attachments/assets/4a5764ce-4d2b-4296-93b4-10ac5cd85828)

*Figure 1 — Vue générale du prototype électronique.*

---

## 🔌 4. Connexions et affectation des broches

Le tableau suivant présente les broches utilisées dans le programme Arduino.

| Broche | Composant | Rôle |
|:--:|:--|:--|
| `A0` | Capteur ECG | Lecture du signal analogique. |
| `D10` | `LO+` du capteur ECG | Surveillance de l’état de l’électrode positive. |
| `D11` | `LO−` du capteur ECG | Surveillance de l’état de l’électrode négative. |
| `D8` | LED | Commande de la signalisation lumineuse. |
| `D6` | Buzzer | Commande de l’alarme sonore. |
| `D7` | Bouton-poussoir | Détection de l’appui avec `INPUT_PULLUP`. |

*Figure 2 — Ajouter ici, si disponible, le schéma de câblage du montage.*

---

## ⚙️ 5. Comment fonctionne le montage ?

<details>
<summary>❤️ Étape 1 — Acquisition du signal ECG</summary>

Le capteur ECG fournit un signal analogique lu par l’Arduino sur l’entrée `A0`. Les broches `LO+` et `LO−` sont utilisées pour surveiller l’état des électrodes.

</details>

<details>
<summary>📊 Étape 2 — Traitement et transmission des données</summary>

L’Arduino traite le signal afin d’estimer la fréquence cardiaque en battements par minute (BPM). La valeur obtenue est transmise à Node-RED via MQTT.

</details>

<details>
<summary>💡 Étape 3 — Signalisation lumineuse</summary>

La LED est commandée en fonction de la fréquence cardiaque reçue par l’Arduino.

</details>

<details>
<summary>🔊 Étape 4 — Déclenchement de l’alarme</summary>

Le buzzer est commandé selon les conditions d’alarme définies dans le programme et dans la logique Node-RED.

</details>

<details>
<summary>🎛️ Étape 5 — Commande physique</summary>

Le bouton-poussoir permet d’interagir avec le système. Son état est pris en compte par le programme pour transmettre l’événement correspondant.

</details>

---

## 🛡️ 6. Précautions de montage

- Vérifier le câblage avant chaque mise sous tension.
- Respecter les caractéristiques électriques des composants.
- Vérifier la compatibilité des connexions avec la carte utilisée.
- Fixer les câbles pour qu’ils ne gênent pas les mouvements pendant l’utilisation du Home Trainer.
- Ne pas considérer ce prototype comme un dispositif médical validé.

---

## 📚 7. Pour aller plus loin

| Page | Contenu |
|:--|:--|
| 🏠 [[Accueil](https://chatgpt.com/c/Home)](Home) | Présentation générale du projet. |
| 💻 [[Programme Arduino et MQTT](https://chatgpt.com/c/Code-et-MQTT)](Code-et-MQTT) | Code embarqué et communication. |
| 📊 [[Flow et dashboard Node-RED](https://chatgpt.com/c/Node-RED)](Node-RED) | Supervision et gestion des alarmes. |
| 🧪 [[Tests et résultats](https://chatgpt.com/c/Tests-et-resultats)](Tests-et-resultats) | Vérification du fonctionnement. |
| 🚀 [[Intégration et perspectives](https://chatgpt.com/c/Integration-et-perspectives)](Integration-et-perspectives) | Limites et améliorations possibles. |

---

<p align="center"><em>Projet pédagogique — Cycle ingénieur ISIS</em></p>
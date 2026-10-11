<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🧪 Tests et résultats</span></h1><h2><span>1. Objectif des tests</span></h2><p><span>Les tests ont pour objectif de vérifier le fonctionnement général du prototype : acquisition du signal ECG, transmission MQTT, affichage sur Node-RED, gestion du bouton et commande des actionneurs.</span></p><p><span>Les résultats doivent être complétés à partir des essais réellement réalisés.</span></p><h2><span>2. Protocole de test</span></h2><p><span>Pour chaque essai, vérifier les données reçues sur Node-RED et le comportement des composants.</span></p>
Test | Condition | Résultat attendu | Résultat observé
-- | -- | -- | --
Acquisition ECG | Capteur correctement connecté | Signal analogique disponible | À compléter
Affichage du BPM | Mesure valide | Valeur visible dans Node-RED | À compléter
BPM inférieur à 50 | Système activé | Commande d’alarme ON | À compléter
BPM entre 50 et 120 | Système activé | Commande d’alarme OFF | À compléter
BPM supérieur à 120 | Système activé | Commande d’alarme ON | À compléter
BPM hors seuils | Système désactivé | Pas d’alarme | À compléter
Électrode décrochée | Déconnexion détectée par le module | BPM remis à zéro selon le programme | À compléter
Appui sur le bouton | Bouton pressé | État du dashboard mis à jour | À compléter

<p><span>Ne pas simuler une fréquence cardiaque anormale sur une personne pour effectuer les tests. Les seuils peuvent être vérifiés à l’aide de messages de test ou d’une simulation logicielle.</span></p><h2><span>3. Captures des résultats</span></h2><p><span>Ajouter ici des captures d’écran du dashboard pendant les tests.</span></p><p><br></p><p><em><span>Figure 1 — Exemple de visualisation des mesures pendant les essais.</span></em></p><h2><span>4. Analyse des résultats</span></h2><p><span>À compléter après les essais :</span></p><ul><li><p><span>Le BPM est-il affiché correctement ?</span></p></li><li><p><span>Les messages MQTT sont-ils reçus régulièrement ?</span></p></li><li><p><span>Le bouton permet-il de modifier l’état du système ?</span></p></li><li><p><span>La LED suit-elle la cadence reçue ?</span></p></li><li><p><span>Le buzzer réagit-il aux commandes </span><code><span>ON</span></code><span> et </span><code><span>OFF</span></code><span> ?</span></p></li><li><p><span>Le système réagit-il correctement lorsque le signal ECG est invalide ?</span></p></li></ul><h2><span>5. Limites des tests</span></h2><p><span>La validation du fonctionnement logiciel ne suffit pas à démontrer la précision médicale du calcul du BPM. Une comparaison avec un appareil de référence serait nécessaire pour évaluer la précision de la mesure.</span></p><div><hr></div><p><a href="https://chatgpt.com/c/Home"><span>Retour à l’accueil</span></a><span> · </span><a href="https://chatgpt.com/c/Integration-et-perspectives"><span>Intégration et perspectives</span></a></p></body></html><!--EndFragment-->
</body>
</html># 🧪 Tests et résultats

## 1. Objectif des tests

Les tests ont pour objectif de vérifier le fonctionnement général du prototype : acquisition du signal ECG, transmission MQTT, affichage sur Node-RED, gestion du bouton et commande des actionneurs.

Les résultats doivent être complétés à partir des essais réellement réalisés.

## 2. Protocole de test

Pour chaque essai, vérifier les données reçues sur Node-RED et le comportement des composants.

| Test | Condition | Résultat attendu | Résultat observé |
|---|---|---|---|
| Acquisition ECG | Capteur correctement connecté | Signal analogique disponible | À compléter |
| Affichage du BPM | Mesure valide | Valeur visible dans Node-RED | À compléter |
| BPM inférieur à 50 | Système activé | Commande d’alarme `ON` | À compléter |
| BPM entre 50 et 120 | Système activé | Commande d’alarme `OFF` | À compléter |
| BPM supérieur à 120 | Système activé | Commande d’alarme `ON` | À compléter |
| BPM hors seuils | Système désactivé | Pas d’alarme | À compléter |
| Électrode décrochée | Déconnexion détectée par le module | BPM remis à zéro selon le programme | À compléter |
| Appui sur le bouton | Bouton pressé | État du dashboard mis à jour | À compléter |

Ne pas simuler une fréquence cardiaque anormale sur une personne pour effectuer les tests. Les seuils peuvent être vérifiés à l’aide de messages de test ou d’une simulation logicielle.

## 3. Captures des résultats

Ajouter ici des captures d’écran du dashboard pendant les tests.

![Capture des résultats Node-RED](URL_A_REMPLACER_PAR_LE_LIEN_REEL_DE_LA_CAPTURE)

*Figure 1 — Exemple de visualisation des mesures pendant les essais.*

## 4. Analyse des résultats

À compléter après les essais :

- Le BPM est-il affiché correctement ?
- Les messages MQTT sont-ils reçus régulièrement ?
- Le bouton permet-il de modifier l’état du système ?
- La LED suit-elle la cadence reçue ?
- Le buzzer réagit-il aux commandes `ON` et `OFF` ?
- Le système réagit-il correctement lorsque le signal ECG est invalide ?

## 5. Limites des tests

La validation du fonctionnement logiciel ne suffit pas à démontrer la précision médicale du calcul du BPM. Une comparaison avec un appareil de référence serait nécessaire pour évaluer la précision de la mesure.

---

[[Retour à l’accueil](https://chatgpt.com/c/Home)](Home) · [[Intégration et perspectives](https://chatgpt.com/c/Integration-et-perspectives)](Integration-et-perspectives)
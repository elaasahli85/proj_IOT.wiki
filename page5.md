<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Tests et résultats</h1>
<h2>1. Objectif des tests</h2>
<p>Les tests vérifient le fonctionnement général du prototype : acquisition du signal ECG, transmission MQTT, affichage sur Node-RED, gestion du bouton et commande des actionneurs (LED et buzzer).</p>
<h2>2. Protocole de test</h2>
<p>Pour chaque essai, je regarde les données reçues dans Node-RED (graphique et fenêtre de debug) et le comportement des composants.</p>

Test | Condition | Résultat attendu | Résultat observé
-- | -- | -- | --
Acquisition ECG | Capteur correctement connecté | Signal analogique disponible | [à compléter]
Affichage du BPM | Mesure valide | Valeur visible dans Node-RED | [à compléter]
BPM inférieur à 50 | Système activé | Commande d'alarme ON, buzzer | [à compléter]
BPM entre 50 et 120 | Système activé | Commande d'alarme OFF | [à compléter]
BPM supérieur à 120 | Système activé | Commande d'alarme ON, buzzer | [à compléter]
BPM hors seuils | Système désactivé | Pas d'alarme | [à compléter]
Électrode décrochée | Déconnexion détectée par LO+ / LO− | BPM remis à zéro | [à compléter]
Appui sur le bouton | Bouton pressé | État du switch du dashboard mis à jour | [à compléter]


<p>Les seuils d'alarme sont vérifiés sans simuler de rythme anormal sur une personne, en envoyant des valeurs de test sur le topic du BPM, par exemple :</p>
<pre><code class="language-bash">mosquitto_pub -h broker.emqx.io -t "arduino/ecg/bpm" -m "130"
</code></pre>
<h2>3. Captures des résultats</h2>
<p><img src="https://claude.ai/chat/images/demo-bpm.gif" alt="BPM en direct sur le dashboard"></p>
<p><em>Figure 1 : Visualisation des mesures pendant les essais.</em></p>
<h2>4. Limites des tests</h2>
<p>La validation du fonctionnement logiciel ne démontre pas la précision du calcul du BPM. Une comparaison avec un appareil de référence serait nécessaire pour évaluer la précision de la mesure.</p>
<hr>
<p><a href="https://claude.ai/chat/Home">Retour à l'accueil</a> · <a href="https://claude.ai/chat/Integration-Ouverture-Critique">Intégration, ouverture, critique</a></p></body></html><!--EndFragment-->
</body>
</html># 🧪 Tests et résultats

## 1. Objectif des tests

Les tests vérifient le fonctionnement général du prototype : acquisition du signal ECG, transmission MQTT, affichage sur Node-RED, gestion du bouton et commande des actionneurs (LED et buzzer).

## 2. Protocole de test

Pour chaque essai, je regarde les données reçues dans Node-RED (graphique et fenêtre de debug) et le comportement des composants.

| Test | Condition | Résultat attendu | Résultat observé |
|:--|:--|:--|:--|
| Acquisition ECG | Capteur correctement connecté | Signal analogique disponible | [à compléter] |
| Affichage du BPM | Mesure valide | Valeur visible dans Node-RED | [à compléter] |
| BPM inférieur à 50 | Système activé | Commande d'alarme `ON`, buzzer | [à compléter] |
| BPM entre 50 et 120 | Système activé | Commande d'alarme `OFF` | [à compléter] |
| BPM supérieur à 120 | Système activé | Commande d'alarme `ON`, buzzer | [à compléter] |
| BPM hors seuils | Système désactivé | Pas d'alarme | [à compléter] |
| Électrode décrochée | Déconnexion détectée par `LO+` / `LO−` | BPM remis à zéro | [à compléter] |
| Appui sur le bouton | Bouton pressé | État du switch du dashboard mis à jour | [à compléter] |

Les seuils d'alarme sont vérifiés sans simuler de rythme anormal sur une personne, en envoyant des valeurs de test sur le topic du BPM, par exemple :

```bash
mosquitto_pub -h broker.emqx.io -t "arduino/ecg/bpm" -m "130"
```

## 3. Captures des résultats

![BPM en direct sur le dashboard](images/demo-bpm.gif)

*Figure 1 : Visualisation des mesures pendant les essais.*

## 4. Limites des tests

La validation du fonctionnement logiciel ne démontre pas la précision du calcul du BPM. Une comparaison avec un appareil de référence serait nécessaire pour évaluer la précision de la mesure.

---

[[Retour à l'accueil](https://claude.ai/chat/Home)](Home) · [[Intégration, ouverture, critique](https://claude.ai/chat/Integration-Ouverture-Critique)](Integration-Ouverture-Critique)
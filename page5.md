<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Tests et résultats</h1>
<h2>1. Objectif des tests</h2>
<p>Les tests vérifient le fonctionnement général du prototype : acquisition du signal ECG, transmission MQTT, affichage sur Node-RED, gestion du bouton et commande des actionneurs (LED et buzzer).</p>
<h2>2. Protocole de test</h2>
<p>Pour chaque essai, je regarde les données reçues dans Node-RED (graphique et fenêtre de debug) et le comportement des composants.</p>

Test | Condition | Résultat attendu | Résultat observé
-- | -- | -- | --
Acquisition ECG | Capteur correctement connecté | Signal analogique disponible | ✅
Affichage du BPM | Mesure valide | Valeur visible dans Node-RED | ✅
BPM inférieur à 50 | Système activé | Commande d'alarme ON, buzzer | ✅
BPM entre 50 et 120 | Système activé | Commande d'alarme OFF | ✅
BPM supérieur à 120 | Système activé | Commande d'alarme ON, buzzer | ✅
BPM hors seuils | Système désactivé | Pas d'alarme | ✅
Électrode décrochée | Déconnexion détectée par LO+ / LO− | BPM remis à zéro | ✅
Appui sur le bouton | Bouton pressé | État du switch du dashboard mis à jour | ✅


<p>Les seuils d'alarme sont vérifiés sans simuler de rythme anormal sur une personne, en envoyant des valeurs de test sur le topic du BPM, par exemple :</p>
<pre><code class="language-bash">mosquitto_pub -h broker.emqx.io -t "arduino/ecg/bpm" -m "130"
</code></pre>
```html
<h2>3. Captures des résultats</h2>

<p>
  Voici une vidéo montrant le fonctionnement du moniteur
  de fréquence cardiaque connecté.
</p>

<figure>
  <video controls width="640" style="max-width: 100%;">
    <source
      src="https://raw.githubusercontent.com/elaasahli85/proj_IOT/main/59a5aa7ff1d649eebaf8b4dc531533e4.mp4"
      type="video/mp4">
    Votre navigateur ne prend pas en charge la lecture vidéo.
  </video>
  <figcaption>
    Figure 1 : Visualisation des mesures pendant les essais.
  </figcaption>
</figure>
```

<h2>4. Limites des tests</h2>
<p>La validation du fonctionnement logiciel ne démontre pas la précision du calcul du BPM. Une comparaison avec un appareil de référence serait nécessaire pour évaluer la précision de la mesure.</p>

</body>

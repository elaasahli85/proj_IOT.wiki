
<body>

<h1>🧪 Tests et résultats</h1>

<h2>1. Objectif des tests</h2>
<p>
    Les tests vérifient le fonctionnement général du prototype :
    acquisition du signal ECG, transmission MQTT, affichage sur
    Node-RED, gestion du bouton et commande des actionneurs
    (LED et buzzer).
</p>

<h2>2. Protocole de test</h2>
<p>
    Pour chaque essai, j'observe les données reçues dans Node-RED
    (graphique et fenêtre de debug) ainsi que le comportement
    des composants.
</p>

<table border="1" cellpadding="8" cellspacing="0">
    <thead>
        <tr>
            <th>Test</th>
            <th>Condition</th>
            <th>Résultat attendu</th>
            <th>Résultat observé</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Acquisition ECG</td>
            <td>Capteur correctement connecté</td>
            <td>Signal analogique disponible</td>
            <td>✅</td>
        </tr>
        <tr>
            <td>Affichage du BPM</td>
            <td>Mesure valide</td>
            <td>Valeur visible dans Node-RED</td>
            <td>✅</td>
        </tr>
        <tr>
            <td>BPM inférieur à 50</td>
            <td>Système activé</td>
            <td>Alarme activée, buzzer déclenché</td>
            <td>✅</td>
        </tr>
        <tr>
            <td>BPM entre 50 et 120</td>
            <td>Système activé</td>
            <td>Alarme désactivée</td>
            <td>✅</td>
        </tr>
        <tr>
            <td>BPM supérieur à 120</td>
            <td>Système activé</td>
            <td>Alarme activée, buzzer déclenché</td>
            <td>✅</td>
        </tr>
        <tr>
            <td>BPM hors seuils</td>
            <td>Système désactivé</td>
            <td>Aucune alarme</td>
            <td>✅</td>
        </tr>
        <tr>
            <td>Électrode décrochée</td>
            <td>Déconnexion détectée par LO+ / LO−</td>
            <td>BPM remis à zéro</td>
            <td>✅</td>
        </tr>
        <tr>
            <td>Appui sur le bouton</td>
            <td>Bouton pressé</td>
            <td>État du switch du dashboard mis à jour</td>
            <td>✅</td>
        </tr>
    </tbody>
</table>

<p>
    Les seuils d'alarme sont vérifiés sans simuler de rythme anormal
    sur une personne, en envoyant des valeurs de test sur le topic MQTT
    du BPM, par exemple :
</p>

<pre><code>mosquitto_pub -h broker.emqx.io -t "arduino/ecg/bpm" -m "130"</code></pre>

```html
<section id="tests">
    <h2>🎥 Démonstration du projet</h2>

    <video controls width="100%" style="max-width: 800px; border-radius: 10px;">
        <source
            src="https://raw.githubusercontent.com/elaasahli85/proj_IOT/main/59a5aa7ff1d649eebaf8b4dc531533e4.mp4"
            type="video/mp4">
        Votre navigateur ne prend pas en charge la lecture vidéo.
    </video>
</section>
```


<h2>4. Limites des tests</h2>
<p>
    La validation du fonctionnement logiciel ne démontre pas la
    précision du calcul du BPM. Une comparaison avec un appareil
    de référence serait nécessaire pour évaluer la précision
    de la mesure.
</p>

</body>

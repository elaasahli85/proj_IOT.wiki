<html>
<body>
<!--StartFragment--><html><head></head><body><h1>💻 Programme Arduino et communication MQTT</h1>
<h2>1. Présentation</h2>
<p>Le programme Arduino assure l'acquisition du signal ECG, l'estimation de la fréquence cardiaque, la lecture du bouton physique et la commande de la LED et du buzzer.</p>
<p>La communication Wi-Fi et MQTT permet à la carte d'échanger des données et des commandes avec Node-RED.</p>
<h2>2. Environnement de développement</h2>
<p>Le projet utilise PlatformIO avec une carte Arduino UNO R4 WiFi et la bibliothèque PubSubClient.</p>
<p>Fichier <code>platformio.ini</code> :</p>
<pre><code class="language-ini">[env:uno_r4_wifi]
platform = renesas-ra
board = uno_r4_wifi
framework = arduino
monitor_speed = 115200
lib_deps =
    knolleary/PubSubClient
</code></pre>
<p>La bibliothèque <code>WiFiS3</code> est adaptée à la connectivité Wi-Fi de cette carte.</p>
<h2>3. Calcul de la fréquence cardiaque</h2>
<p>Le programme lit la valeur analogique du capteur ECG sur <code>A0</code>. Deux seuils permettent de détecter le franchissement du signal :</p>
<ul>
<li>seuil haut : <code>550</code></li>
<li>seuil bas : <code>500</code></li>
</ul>
<p>Lorsque le signal dépasse le seuil haut, le programme détecte un battement. Il attend que le signal repasse sous le seuil bas avant de détecter le suivant.</p>
<p>Extrait simplifié :</p>
<pre><code class="language-cpp">if (!aboveThreshold &amp;&amp; ecgValue &gt; ECG_THRESHOLD_HIGH) {
    aboveThreshold = true;

    unsigned long interval = now - lastBeatTime;

    if (interval &gt;= MIN_BEAT_INTERVAL &amp;&amp;
        interval &lt;= MAX_BEAT_INTERVAL) {
        currentBPM = 60000UL / interval;
    }

    lastBeatTime = now;
}

if (ecgValue &lt; ECG_THRESHOLD_LOW) {
    aboveThreshold = false;
}
</code></pre>
<p>Le programme conserve les valeurs comprises entre 30 et 150 BPM. Si les électrodes sont détectées comme décrochées, ou si aucune mesure valide n'est obtenue pendant 3 secondes, le BPM est remis à zéro.</p>
<p>Les seuils sont propres au montage utilisé et doivent être vérifiés pour tout autre capteur ou prototype.</p>
<h2>4. Gestion du bouton</h2>
<p>Le bouton est configuré en <code>INPUT_PULLUP</code> : l'appui correspond donc à un niveau logique bas.</p>
<p>Un anti-rebond de 50 ms évite de détecter plusieurs appuis pour une seule pression. Lorsqu'un appui est confirmé, l'Arduino publie le message <code>PRESS</code> sur MQTT. Node-RED utilise cet événement pour changer l'état du système.</p>
<h2>5. Commande de la LED et du buzzer</h2>
<p>La LED est commandée selon le BPM reçu de Node-RED : sa cadence de clignotement dépend de cette valeur.</p>
<p>Le buzzer est commandé par le message reçu sur le topic d'alarme. Avec la commande <code>ON</code>, le programme génère un bip d'environ 150 ms par seconde. Avec la commande <code>OFF</code>, l'alarme s'arrête.</p>
<p>Le programme utilise <code>millis()</code> pour gérer les temporisations, sans bloquer la boucle principale avec des <code>delay()</code>.</p>
<h2>6. Communication MQTT</h2>
<p>Le broker utilisé est <code>broker.emqx.io</code>, sur le port <code>1883</code>.</p>

Topic | Sens | Contenu
-- | -- | --
arduino/ecg/bpm | Arduino → Node-RED | Fréquence cardiaque en BPM
arduino/ecg/button | Arduino → Node-RED | Événement PRESS
arduino/ecg/status | Arduino → Node-RED | État ONLINE à la connexion
arduino/ecg/led_bpm | Node-RED → Arduino | Valeur BPM utilisée pour la LED
arduino/ecg/alarm_enable | Node-RED → Arduino | Commande ON ou OFF du buzzer


<p>Les valeurs sont transmises sous forme de texte dans les messages MQTT.</p>
<h2>7. Code source</h2>
<p>Le code complet est disponible dans le dépôt : <a href="https://github.com/elaasahli85/proj_IOT/blob/main/src/main.cpp"><code>src/main.cpp</code></a></p>
<p>Les identifiants Wi-Fi sont stockés dans un fichier <code>secrets.h</code>, exclu du dépôt. Un fichier d'exemple sans mot de passe est fourni : <a href="https://github.com/elaasahli85/proj_IOT/blob/main/src/secrets.h.example"><code>secrets.h.example</code></a>.</p>
<hr>
<p><a href="https://claude.ai/chat/Home">Retour à l'accueil</a> · <a href="https://claude.ai/chat/Flow-Node-RED">Flow Node-RED</a></p></body></html><!--EndFragment-->
</body>
</html># 💻 Programme Arduino et communication MQTT

## 1. Présentation

Le programme Arduino assure l'acquisition du signal ECG, l'estimation de la fréquence cardiaque, la lecture du bouton physique et la commande de la LED et du buzzer.

La communication Wi-Fi et MQTT permet à la carte d'échanger des données et des commandes avec Node-RED.

## 2. Environnement de développement

Le projet utilise PlatformIO avec une carte Arduino UNO R4 WiFi et la bibliothèque PubSubClient.

Fichier `platformio.ini` :

```ini
[env:uno_r4_wifi]
platform = renesas-ra
board = uno_r4_wifi
framework = arduino
monitor_speed = 115200
lib_deps =
    knolleary/PubSubClient
```

La bibliothèque `WiFiS3` est adaptée à la connectivité Wi-Fi de cette carte.

## 3. Calcul de la fréquence cardiaque

Le programme lit la valeur analogique du capteur ECG sur `A0`. Deux seuils permettent de détecter le franchissement du signal :

- seuil haut : `550`
- seuil bas : `500`

Lorsque le signal dépasse le seuil haut, le programme détecte un battement. Il attend que le signal repasse sous le seuil bas avant de détecter le suivant.

Extrait simplifié :

```cpp
if (!aboveThreshold && ecgValue > ECG_THRESHOLD_HIGH) {
    aboveThreshold = true;

    unsigned long interval = now - lastBeatTime;

    if (interval >= MIN_BEAT_INTERVAL &&
        interval <= MAX_BEAT_INTERVAL) {
        currentBPM = 60000UL / interval;
    }

    lastBeatTime = now;
}

if (ecgValue < ECG_THRESHOLD_LOW) {
    aboveThreshold = false;
}
```

Le programme conserve les valeurs comprises entre 30 et 150 BPM. Si les électrodes sont détectées comme décrochées, ou si aucune mesure valide n'est obtenue pendant 3 secondes, le BPM est remis à zéro.

Les seuils sont propres au montage utilisé et doivent être vérifiés pour tout autre capteur ou prototype.

## 4. Gestion du bouton

Le bouton est configuré en `INPUT_PULLUP` : l'appui correspond donc à un niveau logique bas.

Un anti-rebond de 50 ms évite de détecter plusieurs appuis pour une seule pression. Lorsqu'un appui est confirmé, l'Arduino publie le message `PRESS` sur MQTT. Node-RED utilise cet événement pour changer l'état du système.

## 5. Commande de la LED et du buzzer

La LED est commandée selon le BPM reçu de Node-RED : sa cadence de clignotement dépend de cette valeur.

Le buzzer est commandé par le message reçu sur le topic d'alarme. Avec la commande `ON`, le programme génère un bip d'environ 150 ms par seconde. Avec la commande `OFF`, l'alarme s'arrête.

Le programme utilise `millis()` pour gérer les temporisations, sans bloquer la boucle principale avec des `delay()`.

## 6. Communication MQTT

Le broker utilisé est `broker.emqx.io`, sur le port `1883`.

| Topic | Sens | Contenu |
|:--|:--|:--|
| `arduino/ecg/bpm` | Arduino → Node-RED | Fréquence cardiaque en BPM |
| `arduino/ecg/button` | Arduino → Node-RED | Événement `PRESS` |
| `arduino/ecg/status` | Arduino → Node-RED | État `ONLINE` à la connexion |
| `arduino/ecg/led_bpm` | Node-RED → Arduino | Valeur BPM utilisée pour la LED |
| `arduino/ecg/alarm_enable` | Node-RED → Arduino | Commande `ON` ou `OFF` du buzzer |

Les valeurs sont transmises sous forme de texte dans les messages MQTT.

## 7. Code source

Le code complet est disponible dans le dépôt : [`[src/main.cpp](https://github.com/elaasahli85/proj_IOT/blob/main/src/main.cpp)`](https://github.com/elaasahli85/proj_IOT/blob/main/src/main.cpp)

Les identifiants Wi-Fi sont stockés dans un fichier `secrets.h`, exclu du dépôt. Un fichier d'exemple sans mot de passe est fourni : [`[secrets.h.example](https://github.com/elaasahli85/proj_IOT/blob/main/src/secrets.h.example)`](https://github.com/elaasahli85/proj_IOT/blob/main/src/secrets.h.example).

---

[[Retour à l'accueil](https://claude.ai/chat/Home)](Home) · [[Flow Node-RED](https://claude.ai/chat/Flow-Node-RED)](Flow-Node-RED)
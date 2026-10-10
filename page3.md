<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>💻 Programme Arduino et communication MQTT</span></h1><h2><span>1. Présentation</span></h2><p><span>Le programme Arduino assure l’acquisition du signal ECG, l’estimation de la fréquence cardiaque, la lecture du bouton physique et la commande de la LED et du buzzer.</span></p><p><span>La communication Wi-Fi et MQTT permet à la carte d’échanger des données et des commandes avec Node-RED.</span></p><h2><span>2. Environnement de développement</span></h2><p><span>Le projet utilise PlatformIO avec une carte Arduino UNO R4 WiFi et la bibliothèque PubSubClient.</span></p><p><span>Exemple de fichier </span><code><span>platformio.ini</span></code><span> :</span></p><pre><code><span>[env:uno_r4_wifi]
platform = renesas-ra
board = uno_r4_wifi
framework = arduino
monitor_speed = 115200
lib_deps =
    knolleary/PubSubClient</span></code></pre><p><span>La bibliothèque </span><code><span>WiFiS3</span></code><span> est adaptée à la connectivité Wi-Fi de cette carte.</span></p><h2><span>3. Calcul de la fréquence cardiaque</span></h2><p><span>Le programme lit la valeur analogique du capteur ECG sur </span><code><span>A0</span></code><span>. Deux seuils permettent de détecter le franchissement du signal :</span></p><ul><li><p><span>Seuil haut : </span><code><span>550</span></code></p></li><li><p><span>Seuil bas : </span><code><span>500</span></code></p></li></ul><p><span>Lorsqu’un signal dépasse le seuil haut, le programme détecte un battement. Il attend que le signal repasse sous le seuil bas avant de détecter le suivant.</span></p><p><span>Extrait simplifié :</span></p><pre><code><span>if (!aboveThreshold &amp;&amp; ecgValue &gt; ECG_THRESHOLD_HIGH) {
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
}</span></code></pre><p><span>Le programme conserve les valeurs comprises entre 30 et 150 BPM. Si les électrodes sont détectées comme décrochées, ou si aucune mesure valide n’est obtenue pendant le délai prévu, le BPM peut être remis à zéro.</span></p><p><span>Les seuils sont propres au montage utilisé et doivent être vérifiés pour tout autre capteur ou prototype.</span></p><h2><span>4. Gestion du bouton</span></h2><p><span>Le bouton est configuré en </span><code><span>INPUT_PULLUP</span></code><span>. L’appui correspond donc à un niveau logique bas.</span></p><p><span>Un anti-rebond de 50 ms permet de limiter la détection de plusieurs appuis pour une seule pression. Lorsqu’un appui est confirmé, l’Arduino publie le message </span><code><span>PRESS</span></code><span> sur MQTT.</span></p><p><span>Node-RED utilise cet événement pour changer l’état du système.</span></p><h2><span>5. Commande de la LED et du buzzer</span></h2><p><span>La LED est commandée selon la fréquence cardiaque reçue de Node-RED. Sa cadence dépend du BPM.</span></p><p><span>Le buzzer est commandé par le message reçu sur le topic d’alarme. Lorsque la commande est </span><code><span>ON</span></code><span>, le programme génère un bip d’environ 150 ms par seconde. Lorsque la commande est </span><code><span>OFF</span></code><span>, l’alarme est arrêtée.</span></p><p><span>Le programme utilise </span><code><span>millis()</span></code><span> pour gérer les temporisations sans bloquer la boucle principale avec des </span><code><span>delay()</span></code><span> prolongés.</span></p><h2><span>6. Communication MQTT</span></h2><p><span>Le broker utilisé dans la configuration du projet est </span><code><span>broker.emqx.io</span></code><span>, sur le port </span><code><span>1883</span></code><span>.</span></p>
Topic | Sens | Contenu
-- | -- | --
arduino/ecg/bpm | Arduino → Node-RED | Fréquence cardiaque en BPM.
arduino/ecg/button | Arduino → Node-RED | Événement PRESS.
arduino/ecg/status | Arduino → Node-RED | État ONLINE à la connexion.
arduino/ecg/led_bpm | Node-RED → Arduino | Valeur BPM utilisée pour la LED.
arduino/ecg/alarm_enable | Node-RED → Arduino | Commande ON ou OFF du buzzer.

<p><span>Les valeurs sont transmises sous forme de texte dans les messages MQTT.</span></p><h2><span>7. Code source</span></h2><p><span>Ajouter le fichier </span><code><span>src/main.cpp</span></code><span> au dépôt GitHub et créer un lien vers celui-ci, par exemple :</span></p><p><code><a href="https://chatgpt.com/blob/main/src/main.cpp"><span>src/main.cpp</span></a></code></p><p><span>Le lien doit être adapté à l’organisation réelle du dépôt.</span></p><p><span>Les identifiants Wi-Fi doivent être stockés dans un fichier privé, par exemple </span><code><span>secrets.h</span></code><span>, exclu du dépôt. Un fichier d’exemple sans mot de passe réel peut être fourni.</span></p><div><hr></div><p><a href="https://chatgpt.com/c/Home"><span>Retour à l’accueil</span></a><span> · </span><a href="https://chatgpt.com/c/Node-RED"><span>Flow Node-RED</span></a></p></body></html><!--EndFragment-->
</body>
</html># 💻 Programme Arduino et communication MQTT

## 1. Présentation

Le programme Arduino assure l’acquisition du signal ECG, l’estimation de la fréquence cardiaque, la lecture du bouton physique et la commande de la LED et du buzzer.

La communication Wi-Fi et MQTT permet à la carte d’échanger des données et des commandes avec Node-RED.

## 2. Environnement de développement

Le projet utilise PlatformIO avec une carte Arduino UNO R4 WiFi et la bibliothèque PubSubClient.

Exemple de fichier `platformio.ini` :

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

- Seuil haut : `550`
- Seuil bas : `500`

Lorsqu’un signal dépasse le seuil haut, le programme détecte un battement. Il attend que le signal repasse sous le seuil bas avant de détecter le suivant.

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

Le programme conserve les valeurs comprises entre 30 et 150 BPM. Si les électrodes sont détectées comme décrochées, ou si aucune mesure valide n’est obtenue pendant le délai prévu, le BPM peut être remis à zéro.

Les seuils sont propres au montage utilisé et doivent être vérifiés pour tout autre capteur ou prototype.

## 4. Gestion du bouton

Le bouton est configuré en `INPUT_PULLUP`. L’appui correspond donc à un niveau logique bas.

Un anti-rebond de 50 ms permet de limiter la détection de plusieurs appuis pour une seule pression. Lorsqu’un appui est confirmé, l’Arduino publie le message `PRESS` sur MQTT.

Node-RED utilise cet événement pour changer l’état du système.

## 5. Commande de la LED et du buzzer

La LED est commandée selon la fréquence cardiaque reçue de Node-RED. Sa cadence dépend du BPM.

Le buzzer est commandé par le message reçu sur le topic d’alarme. Lorsque la commande est `ON`, le programme génère un bip d’environ 150 ms par seconde. Lorsque la commande est `OFF`, l’alarme est arrêtée.

Le programme utilise `millis()` pour gérer les temporisations sans bloquer la boucle principale avec des `delay()` prolongés.

## 6. Communication MQTT

Le broker utilisé dans la configuration du projet est `broker.emqx.io`, sur le port `1883`.

| Topic | Sens | Contenu |
|---|---|---|
| `arduino/ecg/bpm` | Arduino → Node-RED | Fréquence cardiaque en BPM. |
| `arduino/ecg/button` | Arduino → Node-RED | Événement `PRESS`. |
| `arduino/ecg/status` | Arduino → Node-RED | État `ONLINE` à la connexion. |
| `arduino/ecg/led_bpm` | Node-RED → Arduino | Valeur BPM utilisée pour la LED. |
| `arduino/ecg/alarm_enable` | Node-RED → Arduino | Commande `ON` ou `OFF` du buzzer. |

Les valeurs sont transmises sous forme de texte dans les messages MQTT.

## 7. Code source

Ajouter le fichier `[src/main.cpp](https://chatgpt.com/blob/main/src/main.cpp)` au dépôt GitHub et créer un lien vers celui-ci, par exemple :

[`src/main.cpp`](../blob/main/src/main.cpp)

Le lien doit être adapté à l’organisation réelle du dépôt.

Les identifiants Wi-Fi doivent être stockés dans un fichier privé, par exemple `secrets.h`, exclu du dépôt. Un fichier d’exemple sans mot de passe réel peut être fourni.

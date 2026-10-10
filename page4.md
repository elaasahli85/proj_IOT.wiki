<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>📊 Flow et dashboard Node-RED</span></h1><h2><span>1. Présentation</span></h2><p><span>Node-RED assure la supervision du système. Il reçoit les mesures publiées par Arduino, met à jour le graphique et transmet les commandes destinées à la LED et au buzzer.</span></p><p><span>Le flow permet également de gérer l’état du système à partir du switch du dashboard ou du bouton physique.</span></p><h2><span>2. Flow Node-RED</span></h2><p><span>Insérer ici une capture d’écran lisible du flow complet.</span></p><p><br></p><p><em><span>Figure 1 — Flow Node-RED du projet.</span></em></p><h2><span>3. Fonctionnement des nœuds</span></h2>
Nœud | Rôle
-- | --
mqtt in BPM | Reçoit les mesures de fréquence cardiaque.
Fonction de lissage | Traite les valeurs BPM avant leur affichage et leur utilisation.
Gestion du switch | Prend en compte les commandes du dashboard et les appuis physiques.
État système | Mémorise l’état activé ou désactivé.
Fonction alarme | Compare le BPM aux seuils lorsque le système est activé.
Fonction LED | Envoie le BPM au graphique et à l’Arduino.
mqtt out | Publie les commandes MQTT destinées à Arduino.

<h2><span>4. Gestion de l’état du système</span></h2><p><span>Le système peut être activé ou désactivé depuis le switch du dashboard ou par un appui sur le bouton physique.</span></p><p><span>La fonction de gestion du switch met à jour l’état du système. Cet état est ensuite conservé dans le contexte du flow pour être utilisé par la logique d’alarme.</span></p><h2><span>5. Gestion de l’alarme</span></h2><p><span>La fonction d’alarme utilise le BPM et l’état du système. Lorsque le système est activé et que le BPM est valide, l’alarme est demandée si le BPM est inférieur à 50 ou supérieur à 120.</span></p><p><span>Exemple simplifié de la logique :</span></p><pre><code><span>const alarm =
    systemEnabled &amp;&amp;
    bpm &gt; 0 &amp;&amp;
    (bpm &lt; 50 || bpm &gt; 120);

msg.topic = "arduino/ecg/alarm_enable";
msg.payload = alarm ? "ON" : "OFF";

return msg;</span></code></pre><p><span>Cet extrait illustre la logique générale. Les variables </span><code><span>systemEnabled</span></code><span> et </span><code><span>bpm</span></code><span> doivent être définies et mises à jour dans la fonction réelle.</span></p><h2><span>6. Dashboard</span></h2><p><span>Insérer une capture d’écran du dashboard montrant le graphique de fréquence cardiaque et les commandes disponibles.</span></p><p><br></p><p><em><span>Figure 2 — Interface de supervision du système.</span></em></p><p><span>Le dashboard permet de visualiser l’évolution du BPM et de modifier l’état du système.</span></p><h2><span>7. Configuration et utilisation</span></h2><ol start="1"><li><p><span>Ouvrir Node-RED.</span></p></li><li><p><span>Importer le fichier </span><code><span>flow.json</span></code><span>, s’il est fourni dans le dépôt.</span></p></li><li><p><span>Vérifier la configuration du broker MQTT.</span></p></li><li><p><span>Vérifier les topics utilisés par les nœuds.</span></p></li><li><p><span>Cliquer sur </span><strong><span>Deploy</span></strong><span>.</span></p></li><li><p><span>Lancer le programme Arduino et vérifier la réception des mesures.</span></p></li></ol><p><span>Le broker public ne nécessite pas de configuration locale, mais les messages peuvent être visibles par d’autres utilisateurs. Pour une utilisation réelle, il est préférable de configurer un broker privé avec authentification.</span></p><div><hr></div><p><a href="https://chatgpt.com/c/Home"><span>Retour à l’accueil</span></a><span> · </span><a href="https://chatgpt.com/c/Code-et-MQTT"><span>Programme Arduino et MQTT</span></a></p></body></html><!--EndFragment-->
</body>
</html># 📊 Flow et dashboard Node-RED

## 1. Présentation

Node-RED assure la supervision du système. Il reçoit les mesures publiées par Arduino, met à jour le graphique et transmet les commandes destinées à la LED et au buzzer.

Le flow permet également de gérer l’état du système à partir du switch du dashboard ou du bouton physique.

## 2. Flow Node-RED

Insérer ici une capture d’écran lisible du flow complet.

![Flow Node-RED](URL_A_REMPLACER_PAR_LE_LIEN_REEL_DU_FLOW)

*Figure 1 — Flow Node-RED du projet.*

## 3. Fonctionnement des nœuds

| Nœud | Rôle |
|---|---|
| `mqtt in` BPM | Reçoit les mesures de fréquence cardiaque. |
| Fonction de lissage | Traite les valeurs BPM avant leur affichage et leur utilisation. |
| Gestion du switch | Prend en compte les commandes du dashboard et les appuis physiques. |
| État système | Mémorise l’état activé ou désactivé. |
| Fonction alarme | Compare le BPM aux seuils lorsque le système est activé. |
| Fonction LED | Envoie le BPM au graphique et à l’Arduino. |
| `mqtt out` | Publie les commandes MQTT destinées à Arduino. |

## 4. Gestion de l’état du système

Le système peut être activé ou désactivé depuis le switch du dashboard ou par un appui sur le bouton physique.

La fonction de gestion du switch met à jour l’état du système. Cet état est ensuite conservé dans le contexte du flow pour être utilisé par la logique d’alarme.

## 5. Gestion de l’alarme

La fonction d’alarme utilise le BPM et l’état du système. Lorsque le système est activé et que le BPM est valide, l’alarme est demandée si le BPM est inférieur à 50 ou supérieur à 120.

Exemple simplifié de la logique :

```javascript
const alarm =
    systemEnabled &&
    bpm > 0 &&
    (bpm < 50 || bpm > 120);

msg.topic = "arduino/ecg/alarm_enable";
msg.payload = alarm ? "ON" : "OFF";

return msg;
```

Cet extrait illustre la logique générale. Les variables `systemEnabled` et `bpm` doivent être définies et mises à jour dans la fonction réelle.

## 6. Dashboard

Insérer une capture d’écran du dashboard montrant le graphique de fréquence cardiaque et les commandes disponibles.

![Dashboard Node-RED](URL_A_REMPLACER_PAR_LE_LIEN_REEL_DU_DASHBOARD)

*Figure 2 — Interface de supervision du système.*

Le dashboard permet de visualiser l’évolution du BPM et de modifier l’état du système.

## 7. Configuration et utilisation

1. Ouvrir Node-RED.
2. Importer le fichier `flow.json`, s’il est fourni dans le dépôt.
3. Vérifier la configuration du broker MQTT.
4. Vérifier les topics utilisés par les nœuds.
5. Cliquer sur **Deploy**.
6. Lancer le programme Arduino et vérifier la réception des mesures.

Le broker public ne nécessite pas de configuration locale, mais les messages peuvent être visibles par d’autres utilisateurs. Pour une utilisation réelle, il est préférable de configurer un broker privé avec authentification.


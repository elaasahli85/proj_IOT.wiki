<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📊 Flow et dashboard Node-RED</h1>
<h2>1. Présentation</h2>
<p>Node-RED assure la supervision du système. Il reçoit les mesures publiées par l'Arduino, met à jour le graphique et transmet les commandes destinées à la LED et au buzzer.</p>
<p>Le flow gère aussi l'état du système (activé ou désactivé) à partir du switch du dashboard ou du bouton physique.</p>
<h2>2. Flow Node-RED</h2>
<p><img src="https://claude.ai/chat/images/flow-nodered.png" alt="Flow Node-RED"></p>
<p><em>Figure 1 : Flow Node-RED du projet.</em></p>
<h2>3. Fonctionnement des nœuds</h2>

Nœud | Rôle
-- | --
mqtt in (arduino/ecg/bpm) | Reçoit les mesures de fréquence cardiaque
smooth | Lisse les valeurs de BPM avant leur affichage et leur utilisation
Gestion switch | Prend en compte le switch du dashboard et les appuis sur le bouton physique
function Etat système | Mémorise l'état activé ou désactivé
function alarme | Compare le BPM aux seuils lorsque le système est activé
function led | Envoie le BPM au graphique et à l'Arduino (pour la LED)
mqtt out | Publie les commandes MQTT destinées à l'Arduino


<h2>4. Gestion de l'état du système</h2>
<p>Le système peut être activé ou désactivé depuis le switch du dashboard ou par un appui sur le bouton physique. Chaque appui sur le bouton inverse l'état.</p>
<p>La fonction <code>Gestion switch</code> met à jour l'état et le switch du dashboard, pour que les deux restent synchronisés. L'état est ensuite enregistré dans le contexte du flow (<code>flow.set("systemEnabled", ...)</code>) par la fonction <code>Etat système</code>, pour être utilisé par la logique d'alarme.</p>
<h2>5. Gestion de l'alarme</h2>
<p>La fonction <code>alarme</code> utilise le BPM et l'état du système. Lorsque le système est activé et que le BPM est valide (supérieur à 0), l'alarme est demandée si le BPM est inférieur à 50 ou supérieur à 120.</p>
<p>Elle est exécutée à chaque nouveau BPM et à chaque changement d'état. Le dernier BPM est conservé dans le contexte du nœud.</p>
<pre><code class="language-javascript">let systemEnabled = flow.get("systemEnabled") ?? false;
let bpm = context.get("bpm") ?? 0;

const alarm =
    systemEnabled &amp;&amp;
    bpm &gt; 0 &amp;&amp;
    (bpm &lt; 50 || bpm &gt; 120);

msg.topic = "arduino/ecg/alarm_enable";
msg.payload = alarm ? "ON" : "OFF";

return msg;
</code></pre>
<p>Extrait simplifié : la fonction complète met aussi à jour <code>bpm</code> à chaque nouveau message reçu.</p>
<h2>6. Dashboard</h2>
<p><img src="https://claude.ai/chat/images/dashboard.png" alt="Dashboard Node-RED"></p>
<p><em>Figure 2 : Interface de supervision du système.</em></p>
<p>Le dashboard affiche l'évolution du BPM (graphique), la cadence envoyée à la LED, l'état de l'alarme, et permet d'activer ou désactiver le système avec le switch.</p>
<h2>7. Configuration et utilisation</h2>
<ol>
<li>Ouvrir Node-RED.</li>
<li>Importer le fichier <a href="https://github.com/elaasahli85/proj_IOT/blob/main/flow.json"><code>flow.json</code></a> (menu ☰ → Import).</li>
<li>Vérifier la configuration du broker MQTT (<code>broker.emqx.io</code>, port 1883).</li>
<li>Vérifier les topics utilisés par les nœuds.</li>
<li>Cliquer sur <strong>Deploy</strong>.</li>
<li>Lancer le programme Arduino et vérifier la réception des mesures.</li>
</ol>
<p>Le dashboard est accessible à l'adresse <code>http://localhost:1880/ui</code>. Il nécessite la palette <code>node-red-dashboard</code>.</p>
<p>Le broker public ne nécessite pas de configuration locale, mais les messages peuvent être lus par d'autres utilisateurs. Pour une utilisation réelle, il est préférable d'utiliser un broker privé avec authentification.</p>
<hr>
<p><a href="https://claude.ai/chat/Home">Retour à l'accueil</a> · <a href="https://claude.ai/chat/Code-Arduino">Programme Arduino et MQTT</a></p></body></html><!--EndFragment-->
</body>
</html># 📊 Flow et dashboard Node-RED

## 1. Présentation

Node-RED assure la supervision du système. Il reçoit les mesures publiées par l'Arduino, met à jour le graphique et transmet les commandes destinées à la LED et au buzzer.

Le flow gère aussi l'état du système (activé ou désactivé) à partir du switch du dashboard ou du bouton physique.

## 2. Flow Node-RED

![Flow Node-RED](images/flow-nodered.png)

*Figure 1 : Flow Node-RED du projet.*

## 3. Fonctionnement des nœuds

| Nœud | Rôle |
|:--|:--|
| `mqtt in` (`arduino/ecg/bpm`) | Reçoit les mesures de fréquence cardiaque |
| `smooth` | Lisse les valeurs de BPM avant leur affichage et leur utilisation |
| `Gestion switch` | Prend en compte le switch du dashboard et les appuis sur le bouton physique |
| `function Etat système` | Mémorise l'état activé ou désactivé |
| `function alarme` | Compare le BPM aux seuils lorsque le système est activé |
| `function led` | Envoie le BPM au graphique et à l'Arduino (pour la LED) |
| `mqtt out` | Publie les commandes MQTT destinées à l'Arduino |

## 4. Gestion de l'état du système

Le système peut être activé ou désactivé depuis le switch du dashboard ou par un appui sur le bouton physique. Chaque appui sur le bouton inverse l'état.

La fonction `Gestion switch` met à jour l'état et le switch du dashboard, pour que les deux restent synchronisés. L'état est ensuite enregistré dans le contexte du flow (`flow.set("systemEnabled", ...)`) par la fonction `Etat système`, pour être utilisé par la logique d'alarme.

## 5. Gestion de l'alarme

La fonction `alarme` utilise le BPM et l'état du système. Lorsque le système est activé et que le BPM est valide (supérieur à 0), l'alarme est demandée si le BPM est inférieur à 50 ou supérieur à 120.

Elle est exécutée à chaque nouveau BPM et à chaque changement d'état. Le dernier BPM est conservé dans le contexte du nœud.

```javascript
let systemEnabled = flow.get("systemEnabled") ?? false;
let bpm = context.get("bpm") ?? 0;

const alarm =
    systemEnabled &&
    bpm > 0 &&
    (bpm < 50 || bpm > 120);

msg.topic = "arduino/ecg/alarm_enable";
msg.payload = alarm ? "ON" : "OFF";

return msg;
```

Extrait simplifié : la fonction complète met aussi à jour `bpm` à chaque nouveau message reçu.

## 6. Dashboard

![Dashboard Node-RED](images/dashboard.png)

*Figure 2 : Interface de supervision du système.*

Le dashboard affiche l'évolution du BPM (graphique), la cadence envoyée à la LED, l'état de l'alarme, et permet d'activer ou désactiver le système avec le switch.

## 7. Configuration et utilisation

1. Ouvrir Node-RED.
2. Importer le fichier [`[flow.json](https://github.com/elaasahli85/proj_IOT/blob/main/flow.json)`](https://github.com/elaasahli85/proj_IOT/blob/main/flow.json) (menu ☰ → Import).
3. Vérifier la configuration du broker MQTT (`broker.emqx.io`, port 1883).
4. Vérifier les topics utilisés par les nœuds.
5. Cliquer sur **Deploy**.
6. Lancer le programme Arduino et vérifier la réception des mesures.

Le dashboard est accessible à l'adresse `http://localhost:1880/ui`. Il nécessite la palette `node-red-dashboard`.

Le broker public ne nécessite pas de configuration locale, mais les messages peuvent être lus par d'autres utilisateurs. Pour une utilisation réelle, il est préférable d'utiliser un broker privé avec authentification.

---

[[Retour à l'accueil](https://claude.ai/chat/Home)](Home) · [[Programme Arduino et MQTT](https://claude.ai/chat/Code-Arduino)](Code-Arduino)
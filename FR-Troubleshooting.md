[Présentation](FR-Overview) · [Installation](FR-Installation) · [Configuration](FR-Setup) · [Fonctionnalités](FR-Features) · [Plusieurs routeurs](FR-Multiple-Routers) · [Home Assistant & Prometheus](FR-Integrations) · [Thèmes](FR-Themes) · [Dépannage](FR-Troubleshooting) · [Confidentialité](FR-Privacy)

# Dépannage

**Windows affiche un avertissement au lancement (« Windows a protégé votre ordinateur »).**
Les fichiers ne sont pas encore signés. *Informations complémentaires → Exécuter quand même*. Tu peux vérifier l’authenticité avec `SHA256SUMS.txt` ([Installation](FR-Installation)).

**La connexion échoue.**
- Le compte doit être **local** (pas de compte UI/cloud) et **sans authentification à deux facteurs**.
- Le rôle **View Only** (lecture seule) suffit.
- Sinon, utilise une **clé API** (UniFi Network à partir de la version 9), voir [Configuration](FR-Setup).

**« Le certificat a changé ».**
Cela arrive après une mise à jour du firmware ou un nouveau certificat de l’UDM. Vérifie si tu viens toi-même de modifier quelque chose ; dans ce cas, **Oui**.
Si le message apparaît sans raison apparente, il peut aussi s’agir d’une attaque sur le réseau – mieux vaut alors cliquer sur **Non** et vérifier.

**« Aucune donnée ».**
L’UDM n’a pas répondu depuis un moment (réseau coupé, UDM en cours de redémarrage, identifiants modifiés). L’application continue d’essayer et affiche les valeurs dès qu’elles reviennent.

**Une ligne manque.**
Vérifie sous *Paramètres → Affichage* si elle est masquée. Les nouvelles lignes apparaissent automatiquement dès que l’UDM les signale.

**Le démarrage automatique ne fonctionne pas.**
Dans *Paramètres → Système*, désactive puis réactive une fois « Démarrer avec Windows » et enregistre. Dans le Gestionnaire des tâches, vérifie sous *Applications de démarrage* que l’entrée est activée.

**Le test de débit diffère de celui du navigateur.**
Le test de débit s’exécute sur l’UDM elle-même et mesure toute la ligne ; si d’autres appareils téléchargent en même temps, l’application déduit leur trafic.

**Signaler un problème.**
*Paramètres → Système → Enregistrer le diagnostic …* crée un fichier sans mots de passe ni clés. Joins-le avec une courte description à une
[issue](https://github.com/maxxxxter/udm-wan-speed-monitor/issues).

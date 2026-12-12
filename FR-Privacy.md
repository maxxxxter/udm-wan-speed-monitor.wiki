[Présentation](FR-Overview) · [Installation](FR-Installation) · [Configuration](FR-Setup) · [Fonctionnalités](FR-Features) · [Plusieurs routeurs](FR-Multiple-Routers) · [Home Assistant & Prometheus](FR-Integrations) · [Thèmes](FR-Themes) · [Dépannage](FR-Troubleshooting) · [Confidentialité](FR-Privacy)

# Confidentialité

- Toutes les mesures restent dans un fichier SQLite **sur ton PC**. Pas de compte, pas de cloud, pas de télémétrie.
- Seuls le ping vers la cible configurée et la recherche de mises à jour sur GitHub (désactivable) passent par Internet.
- Le webhook, MQTT, Prometheus et le test DNS ne fonctionnent que si tu les actives toi-même.
- L’application se connecte au routeur uniquement en **HTTPS** et vérifie son certificat. Les redirections vers d’autres adresses sont refusées.
- Le mot de passe et la clé API sont chiffrés avec DPAPI de Windows.
- Les exports de diagnostic et de paramètres ne contiennent jamais le mot de passe, la clé API ni l’adresse du webhook.
- Le « cadenas ouvert » analyse uniquement ce que signale la reconnaissance du trafic de l’UDM ; l’application ne voit jamais aucun contenu.

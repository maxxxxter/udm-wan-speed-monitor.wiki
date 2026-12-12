[Présentation](FR-Overview) · [Installation](FR-Installation) · [Configuration](FR-Setup) · [Fonctionnalités](FR-Features) · [Plusieurs routeurs](FR-Multiple-Routers) · [Home Assistant & Prometheus](FR-Integrations) · [Thèmes](FR-Themes) · [Dépannage](FR-Troubleshooting) · [Confidentialité](FR-Privacy)

# Fonctionnalités

## Affichage en direct
- Débit descendant, montant et ping **pour chaque WAN**, avec l’état active, secours ou hors ligne, le fournisseur et ton nom personnalisé.
- Graphique sur 5 minutes, 1 heure, 24 heures, 7 ou 30 jours, avec en dessous l’historique du ping, pic et moyenne compris.
- **Temps réel** via le flux d’événements de l’UDM ; s’il s’interrompt, l’application interroge le routeur à intervalles réguliers.
- **Unités au choix :** automatique (kbit/s, Mbit/s, Gbit/s ou Mbps/Gbps), Mbit/s ou Gbit/s fixe, MB/s, MiB/s binaire.
- **Utilisation de l’abonnement :** « 87 % de 1 Gbit/s » et une ligne d’abonnement dans le graphique.

## Affichages compacts
- **Icône dans la zone de notification** avec les valeurs en direct.
- **Mini fenêtre** à épingler.
- **Affichage dans la barre des tâches** juste à côté de l’horloge.
- **Punaise** dans la barre de titre : garder la fenêtre au premier plan ou la renvoyer à l’arrière-plan.

Si plus aucun routeur ne remonte de données, tous les affichages indiquent « aucune donnée » au lieu d’anciennes valeurs.

## Pannes et alertes
- Notification Windows quand : une ligne passe hors ligne, revient en ligne, le trafic bascule sur une autre ligne, l’UDM est injoignable.
- Alertes en cas de débit descendant trop faible, de ping trop élevé ou de perte de paquets pendant une durée réglable.
- En option par **webhook** vers ntfy, Discord ou Home Assistant, avec bouton de test dans les paramètres.
- **Avertissement en cas de nouvelle IP publique**, alerte facultative pour les nouveaux appareils sur le réseau.

## Historique et statistiques
- Historique local en SQLite (par défaut : 30 jours, réglable jusqu’à 365).
- Disponibilité par mois, liste des coupures avec leur durée, volume de données par jour, **export CSV**.
- **Carte de chaleur par heure de la journée :** quand la ligne est-elle lente ?
- **Rapport hebdomadaire** en HTML, **volume par mois** avec limite et avertissement à 80 et 100 %.

## Test de débit et qualité
- **Test de débit de l’UDM** directement depuis l’application.
- **Test de débit honnête :** le trafic des autres appareils est déduit ; les tests planifiés attendent une ligne calme.
- **Note de bufferbloat** de A+ à F à chaque test de débit, **conseiller** pour les Smart Queues avec comparaison avant/après.
- **Alerte de congestion en direct**, par ex. « Montant saturé (NAS Keller), ping +120 ms » ou « goulot d’étranglement chez le fournisseur ».
- Perte de paquets et gigue mesurées en continu ; en option, **feu tricolore pour la visio et le jeu**.
- **Rapport d’abonnement** en HTML selon les critères de la Bundesnetzagentur (l’Agence fédérale allemande des réseaux) – il ne remplace pas la mesure officielle du haut débit.
- **Test DNS :** Cloudflare, Google et Quad9 comparés.
- **Carte de résultat à partager :** ton dernier test de débit sous forme d’image, dans le style de ton thème.

## Appareils
- **Gros consommateurs :** qui sature la ligne en ce moment ? Barres de proportion, en rouge avec un éclair à partir de 50 %, flammes pour le top 3, icônes d’appareil.
- **Cadenas ouvert :** si un appareil envoie beaucoup de trafic non chiffré vers Internet (HTTP, FTP, Telnet, e-mail sans TLS), un cadenas apparaît avec une explication. L’application ne voit aucun contenu, seulement ce que signale la reconnaissance du trafic de l’UDM.

## Divers
- [Plusieurs routeurs](FR-Multiple-Routers) dans une seule fenêtre, y compris comme routeur de secours.
- [Home Assistant (MQTT) et Prometheus](FR-Integrations).
- [Thèmes](FR-Themes) avec éditeur, 8 thèmes intégrés.
- Interface en 11 langues, mode portable, export de diagnostic, **mode économie d’énergie** sur batterie.
- **Mode démo** sans routeur : option de démarrage `--demo`.

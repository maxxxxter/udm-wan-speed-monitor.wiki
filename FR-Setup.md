[Présentation](FR-Overview) · [Installation](FR-Installation) · [Configuration](FR-Setup) · [Fonctionnalités](FR-Features) · [Plusieurs routeurs](FR-Multiple-Routers) · [Home Assistant & Prometheus](FR-Integrations) · [Thèmes](FR-Themes) · [Dépannage](FR-Troubleshooting) · [Confidentialité](FR-Privacy)

# Configuration

L’application a besoin d’un accès en lecture à ton UDM. Il y a deux façons de faire.

## Méthode A : compte local View Only (toutes les versions)

1. Dans UniFi, sous *Settings → Admins & Users* (Paramètres → Administrateurs et utilisateurs), crée un nouvel administrateur.
2. Choisis **Restrict to Local Access Only** (accès local uniquement, pas de compte UI), le rôle **View Only** (lecture seule), **sans authentification à deux facteurs**.
3. Dans l’application, sous *Paramètres → Connexion* : saisis l’IP du routeur (par ex. `192.168.1.1`), le nom d’utilisateur et le mot de passe.

## Méthode B : clé API (UniFi Network à partir de la version 9)

1. Dans UniFi Network, sous *Settings → Control Plane → Integrations* (Paramètres → Control Plane → Intégrations), génère une clé API.
2. Dans l’application, sous *Paramètres → Connexion*, choisis **Clé API** comme méthode de connexion et colle la clé.

## Tester et enregistrer la connexion

Clique sur **Tester la connexion**. Si ça marche, clique sur **Enregistrer**. L’application détecte toute seule toutes les lignes WAN (WAN 1, 2, 3 …).

Le mot de passe et la clé API sont enregistrés chiffrés avec DPAPI de Windows et ne sont lisibles que sous ton compte Windows sur ce PC.

## Certificat

Lors de la première connexion, l’application mémorise le certificat HTTPS de l’UDM, puis le vérifie à chaque connexion.
S’il change (par ex. après une mise à jour du firmware), l’application te demande si tu fais confiance au nouveau certificat.
Voir [Dépannage](FR-Troubleshooting).

## Autres paramètres utiles

| Page | Quoi |
|---|---|
| Affichage | langue (11 langues), thème, unités, lignes visibles, nom personnalisé pour chaque WAN, démarrer réduite |
| Abonnement et volume | débit souscrit par ligne (pour « 87 % de 1 Gbit/s » et la ligne d’abonnement), limite mensuelle, jour de facturation |
| Notifications | débit descendant trop faible, ping trop élevé, perte de paquets ; pause entre les alertes ; webhook |
| Système | Démarrer avec Windows (démarrage automatique), recherche de mises à jour, exporter/importer les paramètres, enregistrer le diagnostic |

Les paramètres de la version 1.x sont repris automatiquement au premier démarrage. Avec *Paramètres → Système → Exporter les paramètres … / Importer les paramètres …*, tu peux les transférer sur un autre PC – sans mots de passe, clés API ni adresse de webhook.

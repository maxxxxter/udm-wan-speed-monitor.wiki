[Présentation](FR-Overview) · [Installation](FR-Installation) · [Configuration](FR-Setup) · [Fonctionnalités](FR-Features) · [Plusieurs routeurs](FR-Multiple-Routers) · [Home Assistant & Prometheus](FR-Integrations) · [Thèmes](FR-Themes) · [Dépannage](FR-Troubleshooting) · [Confidentialité](FR-Privacy)

# Plusieurs routeurs

En plus du routeur principal, tu peux ajouter **jusqu’à 4 routeurs supplémentaires**, par exemple la maison et le bureau dans une seule fenêtre.
Les lignes des routeurs supplémentaires apparaissent sous forme de cartes séparées. Le test de débit et les gros consommateurs concernent le routeur principal.

## Ajouter un routeur

*Paramètres → Routeurs supplémentaires → Ajouter* : nom, adresse et identifiants (mot de passe ou clé API), comme pour le [routeur principal](FR-Setup).

## Rôle

| Rôle | Comportement |
|---|---|
| **En parallèle** | fonctionne normalement en même temps, toutes les lignes sont affichées |
| **Routeur de secours** | reste en veille ; l’application te prévient quand il prend en charge le trafic et quand il repasse en veille |

Avec **Activer/désactiver**, tu peux désactiver temporairement un routeur sans le supprimer.

## Identifiants fixes (à partir de 2.0.2)

Chaque routeur supplémentaire reçoit un identifiant fixe. Son historique, les noms de ses lignes, ses abonnements et ses limites de volume y sont rattachés.
Si tu supprimes un routeur, les autres conservent tout. Un routeur nouvellement ajouté n’hérite de rien du routeur supprimé.
Les lignes des routeurs supprimés disparaissent des statistiques et du rapport hebdomadaire.

## Valeurs obsolètes

Si un routeur ne transmet rien pendant un moment (au moins 30 secondes ou cinq fois l’intervalle d’interrogation), l’application affiche ses lignes
sans mesures et avec un état inconnu. D’anciens chiffres ne sont jamais présentés comme actuels – pas non plus à MQTT ou Prometheus.

[Présentation](FR-Overview) · [Installation](FR-Installation) · [Configuration](FR-Setup) · [Fonctionnalités](FR-Features) · [Plusieurs routeurs](FR-Multiple-Routers) · [Home Assistant & Prometheus](FR-Integrations) · [Thèmes](FR-Themes) · [Dépannage](FR-Troubleshooting) · [Confidentialité](FR-Privacy)

# Installation

Tous les fichiers se trouvent sous **[Releases → dernière version](https://github.com/maxxxxter/udm-wan-speed-monitor/releases/latest)**.

| Fichier | Pour qui | Remarques |
|---|---|---|
| `UDM-WAN-Speed-Monitor-<Version>.msi` | la plupart des utilisateurs | s’installe uniquement pour ton utilisateur, **sans droits d’administrateur**, avec raccourcis dans le menu Démarrer et sur le bureau |
| `udm-wan-speed-monitor-<Version>-portable.zip` | clé USB, sans installation | décompresser et lancer ; les paramètres et l’historique sont stockés dans le dossier `Daten` à côté de l’EXE |
| `udm-wan-speed-monitor-<Version>.exe` | scripts, utilisateurs avancés | uniquement le programme, paramètres dans le profil utilisateur |
| `SHA256SUMS.txt` | tout le monde | sommes de contrôle de tous les fichiers |

## Windows SmartScreen

Les fichiers ne sont pas encore signés numériquement. C’est pourquoi Windows peut afficher « Windows a protégé votre ordinateur » au premier lancement.
Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Vérifier le téléchargement (facultatif)

```powershell
Get-FileHash .\udm-wan-speed-monitor-<Version>.exe -Algorithm SHA256
```

La valeur doit correspondre à la ligne dans `SHA256SUMS.txt`.

## Où se trouve quoi ?

| | MSI / EXE seul | Portable |
|---|---|---|
| Programme | `%LOCALAPPDATA%\Maxxter\UDM WAN Speed Monitor` (MSI) | dossier décompressé |
| Paramètres, historique, thèmes, journal | `%LOCALAPPDATA%\UDM WAN Speed Monitor` | dossier `Daten` à côté de l’EXE |

Le dossier de données contient `config.json` (paramètres), `history.sqlite` (historique), `themes` (tes propres thèmes) et `monitor.log` (journal).

## Mettre à jour

- **Intégré :** au démarrage, l’application vérifie sur GitHub s’il existe une nouvelle version, la télécharge si tu le souhaites, contrôle la somme de contrôle et se remplace elle-même. Rien ne se passe sans ta confirmation. Tu peux désactiver la vérification dans les paramètres.
- **Avec le MSI :** lance simplement le nouveau fichier MSI, il remplace l’ancienne version. Les paramètres, l’historique et le démarrage automatique sont conservés.

## Désinstaller

- **MSI :** *Paramètres Windows → Applications → Applications installées → UDM WAN Speed Monitor → Désinstaller*. L’entrée de démarrage automatique est supprimée en même temps.
- **Portable :** supprime le dossier.
- Les paramètres et l’historique restent dans le dossier de données pour qu’une réinstallation ultérieure les retrouve. Pour tout supprimer, efface aussi `%LOCALAPPDATA%\UDM WAN Speed Monitor`.

## Lancer depuis le code source

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m wanmonitor           # démarrage normal
python -m wanmonitor --demo    # données d’exemple sans routeur
```

Options de démarrage : `--minimized` (démarrer dans la zone de notification), `--demo` (données d’exemple), `--version`.

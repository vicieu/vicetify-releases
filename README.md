<div align="center">

<img src="docs/icon.png" width="96" alt="" />

# Vicetify

**Un client Spotify de bureau, léger et sobre, pour Windows.**

Ta musique Spotify avec des effets sonores, les paroles synchronisées en plein écran, et une interface épurée qui démarre vite.

### [⬇️ Télécharger la dernière version](https://github.com/vicieu/vicetify-releases/releases/latest)

</div>

---

## Installer Vicetify

1. Ouvre la [**page de la dernière version**](https://github.com/vicieu/vicetify-releases/releases/latest).
2. En bas, dans **Assets**, clique sur **`Vicetify-<version>-windows-x64-setup.exe`**.
   La version **`portable.zip`** marche sans installation ; `SHA256SUMS.txt` sert aux mises à jour automatiques. Les fichiers macOS et Linux sont expérimentaux.
3. Lance le fichier téléchargé. L'installation se fait en quelques secondes, **sans droits administrateur**.
   Un raccourci **Vicetify** apparaît dans le menu Démarrer.

Configuration : Windows 10 (version 2004 ou plus récente) ou Windows 11, 64 bits, et un compte **Spotify Premium** pour la lecture.

### « Fichier peu téléchargé » ou « Windows a protégé votre ordinateur » ?

C'est normal : l'installateur n'est pas signé avec un certificat payant, alors Chrome et Windows se méfient par défaut.

- **Chrome** : dans la liste des téléchargements, clique sur **⋮** à côté du fichier, puis sur **Conserver**.
- **Windows SmartScreen** : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Premier lancement

Clique sur **Se connecter avec Spotify** : la page de connexion de Spotify s'ouvre dans ton navigateur. Accepte, puis reviens dans Vicetify.
Aucun mot de passe ne passe par l'appli : la connexion se fait chez Spotify, et la session reste sur ton PC, gardée par Windows.

### Spotify refuse la connexion (erreur 403) ?

L'app Spotify fournie avec Vicetify est limitée par Spotify à quelques comptes. Si le tien n'en fait pas partie, **Vicetify ouvre tout seul un guide** pour créer ta propre app Spotify : gratuit, deux minutes, et chaque valeur se copie en un clic. Les étapes, si tu préfères les suivre ici :

1. Va sur le [tableau de bord développeur de Spotify](https://developer.spotify.com/dashboard) et clique sur **Create app**.
2. Dans **Redirect URIs**, ajoute `http://127.0.0.1:8888/callback`, coche **Web API** et **Web Playback SDK**, puis enregistre.
3. Copie le **Client ID** de l'app.
4. Dans Vicetify, sur l'écran de connexion, clique sur **Utiliser ma propre app Spotify** et colle le Client ID.

## Mises à jour

Tu n'as rien à faire. Vicetify cherche une nouvelle version au lancement puis toutes les 6 h, la télécharge en arrière-plan, vérifie son empreinte, et l'installe quand tu fermes l'appli.
Pour vérifier à la main : **Réglages → Données → Mise à jour**.

## Raccourcis

| Touche | Action |
|---|---|
| `Espace` | Lecture / pause |
| `←` `→` | Reculer / avancer de 5 s |
| `L` | Paroles en plein écran |
| `F` | Fenêtre en plein écran, depuis les paroles en grand |
| `/` | Rechercher |
| `Échap` | Fermer un menu, une fenêtre ou les paroles en grand |

Tous les raccourcis se changent dans **Réglages → Clavier → Raccourcis**.

## Désinstaller

**Paramètres Windows → Applications → Applications installées → Vicetify → Désinstaller.**

---

Vicetify est un projet personnel, **sans lien avec Spotify**. La lecture passe par le lecteur officiel de Spotify et nécessite un compte Premium.

Vicetify est basé sur [SpotiRust](https://github.com/Codealuxz/SpotiRust), © 2026 Codealuxz, distribué sous licence MIT : voir [LICENSE-SpotiRust.txt](LICENSE-SpotiRust.txt).

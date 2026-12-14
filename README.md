# Fashion Room Girls

Application Flutter de jeu et de personnalisation : crée un personnage, compose ses tenues, décore une chambre et participe à des compétitions.

L’application est conçue pour s’afficher en **mode paysage**. Elle utilise Firebase pour l’authentification et les données de jeu.

## Fonctionnalités

- Création de compte et connexion par e-mail ou Google.
- Choix et personnalisation d’un personnage, avec cheveux, vêtements et accessoires.
- Garde-robe interactive : habiller la poupée, puis déplacer, agrandir ou faire pivoter certains vêtements.
- Boutique de vêtements et de meubles, avec inventaire et monnaie du jeu.
- Décoration et sauvegarde de chambres.
- Compétitions avec lobby, présentation des tenues, votes et résultats.
- Classement des joueurs.
- Musique d’ambiance.

## Prérequis

- Flutter **3.44.0** (version indiquée dans `.fvmrc`).
- Dart fourni avec Flutter.
- Un appareil Android ou un navigateur compatible pour lancer l’application.
- Un projet Firebase configuré pour Android et Web.

FVM est recommandé pour utiliser la version Flutter du projet. Les commandes ci-dessous utilisent `fvm flutter`. Si FVM n’est pas installé, remplace `fvm flutter` par `flutter` avec Flutter 3.44.0 configuré.

## Installation et lancement

Depuis la racine du dépôt :

```bash
fvm install
fvm flutter pub get
fvm flutter run
```

Pour lancer l’application dans Chrome :

```bash
fvm flutter run -d chrome
```

Pour afficher les appareils disponibles :

```bash
fvm flutter devices
```

## Configuration Firebase

Les fichiers `firebase.json` et `lib/firebase_options.dart` associent l’application au projet Firebase. La configuration présente dans le dépôt cible Android et Web. Android utilise aussi `android/app/google-services.json`.

Pour utiliser un autre projet Firebase :

1. Configure une application Android et une application Web dans Firebase.
2. Active les méthodes de connexion utilisées par le jeu, notamment e-mail/mot de passe et Google.
3. Configure Cloud Firestore et ses règles d’accès.
4. Régénère `lib/firebase_options.dart` avec FlutterFire CLI et remplace le fichier `google-services.json` Android.

Ne place jamais de clé de compte de service Firebase ni de clé privée dans l’application. Les options client Firebase ne remplacent pas les règles de sécurité Firestore.

## Organisation du projet

```text
lib/
├── application/   # état et logique partagée par les écrans
├── data/          # modèles, catalogues, dépôts et services Firebase
├── presentation/  # écrans et composants de l’interface
├── theme/         # thème, styles et composants visuels communs
├── firebase_options.dart
├── main.dart      # initialisation de Firebase et démarrage de l’application
└── router.dart    # routes de navigation

assets/            # personnages, vêtements, avatars, sons et images d’interface
room_assets/       # arrière-plans et objets disponibles pour les chambres
room_items_shop/   # images des meubles vendus dans la boutique
test/              # tests Flutter
```

`asset_cleanup/` contient des sauvegardes et des variantes d’images pour le travail graphique ; ce dossier n’est pas utilisé par l’application à l’exécution.

## Commandes utiles

```bash
fvm flutter analyze  # analyse statique du code
fvm flutter test     # exécute les tests
```

## Technologies principales

- Flutter et Dart
- Firebase Authentication et Cloud Firestore
- Riverpod pour la gestion d’état
- GoRouter pour la navigation
- Shared Preferences pour certaines données locales
- AudioPlayers pour la musique

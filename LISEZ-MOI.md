# WASSEL – application Android (APK de test)

Cette application est une « coque » Android (Capacitor) qui ouvre WASSEL en plein écran.
Au premier lancement elle demande **l'adresse du serveur** (par ex. `https://xxxx.trycloudflare.com`),
puis la mémorise. L'application elle-même ne change pas quand l'adresse du tunnel change :
il suffit de retaper la nouvelle adresse (bouton « Effacer l'adresse enregistrée »).

Elle demande l'autorisation de localisation (nécessaire au chauffeur et au client).
Limite : la localisation **en arrière-plan** (écran éteint) n'est pas incluse dans cette version de test.

## Obtenir le fichier APK – SANS rien installer (GitHub, gratuit)
1. Créez un compte sur github.com, puis un dépôt vide (bouton « New repository », nom : `wassel-apk`).
2. Dans le dépôt, « Add file » > « Upload files » : glissez **tout le contenu** de ce dossier
   (y compris le dossier caché `.github`), puis « Commit changes ».
3. Onglet **Actions** > « Build WASSEL APK » > « Run workflow ». Attendez 5 à 10 minutes.
4. Ouvrez l'exécution terminée, en bas « Artifacts » : téléchargez **WASSEL-apk** (zip) et dézippez : `app-debug.apk`.

## Ou avec Android Studio
1. Installez Android Studio, puis « Open » et choisissez le dossier `android`.
2. Menu **Build > Build APK(s)**. Le fichier est dans `android/app/build/outputs/apk/debug/app-debug.apk`.

## Installer sur un téléphone
1. Envoyez `app-debug.apk` au téléphone (WhatsApp, Telegram, Drive, câble USB).
2. Ouvrez le fichier. Autorisez « Installer des applications inconnues » pour l'application utilisée, puis « Installer ».
3. Si Google Play Protect avertit : « Installer quand même ».
4. Ouvrez WASSEL, tapez l'adresse du serveur, « Ouvrir WASSEL », autorisez la localisation.

## Remarques
- C'est un APK « debug » : parfait pour tester, pas pour le Play Store.
- Le site doit être joignable (tunnel Cloudflare actif, PC allumé).

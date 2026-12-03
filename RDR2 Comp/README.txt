Compagnon RDR2 Android
======================

Le projet contient l'application HTML dans app/src/main/assets/index.html,
emballée dans une application Android WebView (stockage local activé).

Compilation automatique en APK :
1. Crée un dépôt GitHub et téléverse le contenu de ce dossier.
2. Ouvre l'onglet Actions et lance "Build Android APK" (ou pousse sur main).
3. Dans le workflow terminé, télécharge l'artefact "compagnon-rdr2-apk".
4. Décompresse-le : app-debug.apk est l'APK installable sur Android.

La compilation APK ne peut pas être exécutée dans cet environnement : Android SDK/Gradle ne sont pas installés.

Compagnon RDR2 Android
======================

L'application HTML est intégrée dans app/src/main/assets/index.html et affichée
par une WebView Android.

Compilation GitHub Actions :
1. Téléverser le contenu de ce dossier à la racine du dépôt GitHub.
2. Vérifier que .github/workflows/build-apk.yml est bien présent.
3. Ouvrir Actions > Build Android APK > Run workflow.
4. Une fois le workflow terminé avec succès, télécharger l'artefact
   compagnon-rdr2-apk et extraire app-debug.apk.

Le workflow installe explicitement la plateforme Android 35 et les Build Tools
35.0.0 avant de lancer Gradle 8.9.

Note : l'APK n'est pas précompilé dans cette archive. Il est produit par GitHub Actions.

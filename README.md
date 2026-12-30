# JETX ANALYZER — projet Android

## Compiler un APK depuis un téléphone avec GitHub Actions
1. Crée un compte GitHub et un dépôt vide nommé `JetXAnalyzerAndroid`.
2. Extrais ce ZIP sur ton téléphone.
3. Dans le dépôt GitHub, utilise Add file > Upload files. Envoie tous les fichiers du projet, y compris `.github/workflows/build-apk.yml`, puis valide sur la branche `main`.
4. Ouvre l’onglet Actions, sélectionne `Build JETX ANALYZER APK`, puis attends la fin de la compilation.
5. Ouvre l’exécution terminée et télécharge l’artefact `JETX-ANALYZER-APK`.
6. Décompresse cet artefact ZIP et installe `app-debug.apk`.

Le prototype saisit manuellement les multiplicateurs et affiche nombre, moyenne, maximum et alerte de seuil. Il n’est pas connecté à 1xBet, n’extrait pas les données du jeu et ne prédit pas les résultats aléatoires. L’historique n’est pas encore conservé après fermeture. Ne publie jamais de mot de passe, cookie ou jeton privé dans le dépôt.

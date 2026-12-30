# ASCEND — Instructions de travail pour Claude

## Projet
ASCEND est une application Android native en Kotlin et Jetpack Compose. Elle accompagne
l'utilisateur dans ses progrès scolaires, physiques, personnels et spirituels. Le module
Foi chrétienne doit rester explicitement chrétien (Bible, prière, méditation, gratitude,
discipline inspirée notamment des Proverbes).

## Stack et contraintes
- Kotlin 2.0.21, Android Gradle Plugin 8.7.3, KSP 2.0.21-1.0.28.
- Jetpack Compose, Material 3, Room 2.6.1, Java 17, compileSdk 35, minSdk 28.
- Base Room actuelle : version 7. Toute modification de schéma exige une migration
  incrémentale et des tests de migration ; ne jamais utiliser de destructive migration.
- Le build Codemagic extrait `ascend.zip`, installe Gradle 8.11.1 et lance
  `clean testDebugUnitTest assembleDebug`. Le ZIP doit donc rester autonome et cohérent.
- Les sources Android se trouvent dans `app/src/main`. Les tests unitaires sont dans
  `app/src/test`.

## Règles impératives
1. Inspecter les sources existantes avant de modifier. Ne pas réécrire un module entier
   pour une correction locale.
2. Préserver les données utilisateur et la compatibilité des migrations Room.
3. Une action ne doit pas attribuer deux fois les mêmes XP. Les événements partagés entre
   catégories doivent utiliser une source d'identité unique et idempotente.
4. Ne pas considérer une simple case cochée comme l'accomplissement d'une tâche qui exige
   une action réelle (ouvrir l'emploi du temps, planifier, effectuer un test, etc.).
5. Les modules doivent réduire les saisies manuelles : valeurs rapides, suggestions,
   valeurs par défaut raisonnables et enregistrement guidé.
6. Ne pas faire dépendre la progression d'une catégorie de données sans rapport avec elle.
7. Les données manquantes ne doivent pas être présentées comme des échecs sans règle
   produit explicitement définie.
8. Les seuils de santé ne doivent pas être présentés comme des limites médicales universelles.
   Afficher les avertissements avec contexte et sans diagnostic.
9. Garder l'interface accessible, compacte et adaptée aux petits écrans Android.
10. Ne jamais inclure de clé, keystore, mot de passe, token ou secret dans Git.

## Vérifications avant livraison
- Lancer les tests unitaires et une compilation Android complète.
- Vérifier les imports et les types Compose/Room avec les dépendances réelles.
- Vérifier les migrations Room et la conservation des données.
- Tester les parcours sur appareil, y compris permissions et notifications.
- Mettre à jour `SUIVI_ASCEND.txt` et garder `ascend.zip` synchronisé avec les sources.
- Distinguer explicitement les tests exécutés de ceux qui restent à faire.

## État de la première étape 0.12.1
- Avertissement hydratation à partir de 4 L/jour, sans présenter ce chiffre comme une
  limite médicale universelle.
- Progression hydratation plafonnée à l'objectif et protection contre les valeurs de saisie
  accidentelles très élevées.
- Progression d'hygiène visible dans le module Corps et intégrée au score hebdomadaire.
- Tests unitaires ajoutés pour les calculs de progression hydratation et hygiène.
- Compilation et tests instrumentés à exécuter sur Codemagic avant validation.

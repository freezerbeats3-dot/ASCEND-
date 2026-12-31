# Dépôt GitHub ASCEND — candidate 0.24.0

Pour utiliser le workflow Codemagic fourni dans ce pack, place **ces deux fichiers à la racine du dépôt GitHub** :

1. `ascend1.zip` — archive du projet, contenant le dossier `ASCEND/` à sa racine ;
2. `codemagic.yaml` — workflow externe qui vérifie l'archive, la décompresse et lance les tests ainsi que l'APK debug.

Codemagic doit ensuite être connecté à ce dépôt et lancer le workflow `ascend-android`.

## Résultat attendu

- Les tests sont lancés avec `testDebugUnitTest`.
- L'APK debug est construit avec `assembleDebug`.
- L'APK et les rapports sont accessibles dans les artefacts du build Codemagic.

Le workflow ne signe pas l'application pour une publication Play Store. Il faut d'abord obtenir un build vert, installer l'APK sur un appareil et tester les parcours, en particulier l'export PDF du bulletin. Consulter `AUDIT_LIVRAISON_0.24.0.md` pour les limites fonctionnelles et les vérifications non exécutées.

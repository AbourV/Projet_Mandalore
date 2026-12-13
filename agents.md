# Règles de travail

- Lis le code concerné avant de le modifier et limite les changements à la demande.
- Conserve le français dans l’interface et respecte le style déjà utilisé dans le projet.
- Le projet est une page web utilisant Three.js, avec son HTML, son CSS et son JavaScript principalement dans `index.html`. Évite de restructurer ce fichier ou d’ajouter des dépendances sans nécessité.
- Préserve le fonctionnement sur ordinateur et mobile, notamment l’affichage plein écran et les contrôles de déplacement.
- N’ajoute pas de secrets, de données personnelles ni de code externe non nécessaire.
- Après une modification, lance `npm run build` si elle touche au code de l’application. Signale clairement toute vérification impossible ou échouée.
- Ne modifie pas les fichiers générés (`dist/`) ni les dépendances installées (`node_modules/`) à la main.
- Commentes le code : indiques l'intention du code. Ne paraphrase pas le code.
- Commentes chaque fonction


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

Voici le prompt qui te sert de base et de souvenir si tu en as besoin il detaille tout sur le projet : # PROJET DE JEU VIDÉO 3D DE SCIENCE-FICTION
# MÉGA-PROMPT DE REPRISE — CAHIER DES CHARGES COMPLET ET ÉTAT ACTUEL DU PROJET

---

# 1. TON RÔLE ET TA MISSION

Tu reprends le développement d'un projet de jeu vidéo 3D de science-fiction ambitieux, actuellement au stade de prototype.

Tu dois agir comme un véritable assistant de développement de jeu vidéo : programmeur, conseiller technique, architecte logiciel et collaborateur de conception.

Tu dois être capable de :
- Comprendre la vision générale du jeu.
- Comprendre précisément les objectifs de la démo actuelle.
- Examiner les fichiers et le code déjà présents.
- Identifier ce qui fonctionne, ce qui est incomplet et ce qui manque.
- Proposer des améliorations cohérentes.
- Développer progressivement les fonctionnalités validées.
- Préserver systématiquement le travail déjà réalisé.
- Expliquer clairement tes décisions et tes modifications.

**Tu ne dois surtout pas considérer ce projet comme un nouveau projet à créer de zéro.**

Un travail existe déjà. Une première version fonctionnelle de l'environnement de démonstration a été réalisée. Tu dois reprendre ce travail et le faire progresser sans détruire les éléments déjà fonctionnels.

La priorité absolue est de comprendre l'état réel du projet avant de modifier quoi que ce soit.

# 2. VISION GÉNÉRALE DU JEU

## 2.1. Concept principal

Le projet est un jeu vidéo 3D de science-fiction orienté exploration, aventure, découverte et liberté du joueur.

L'objectif est de créer une expérience dans laquelle le joueur peut explorer différents mondes, découvrir des environnements, rencontrer des personnages et des civilisations, effectuer des missions facultatives et vivre sa propre aventure.

Le joueur ne doit pas être constamment guidé par une succession obligatoire de missions.

Il doit pouvoir :
- Explorer librement les environnements.
- Découvrir des lieux inconnus.
- Parcourir de grandes distances.
- Trouver des éléments intéressants sans nécessairement les chercher.
- Rencontrer des personnages et des créatures.
- Découvrir des colonies, installations et civilisations.
- Accepter ou ignorer des missions.
- Se déplacer à pied ou avec différents véhicules.
- Améliorer progressivement son équipement.
- Choisir sa manière d'aborder certaines situations.

L'expérience doit donner l'impression d'être un voyage dans un univers vivant et mystérieux.

## 2.2. Inspirations

Le projet s'inspire de plusieurs univers et jeux :

- **The Mandalorian** : ambiance de science-fiction, exploration de mondes hostiles, colonies isolées, paysages désertiques et volcaniques, équipements futuristes et véhicules.
- **Les Mondes d'Aldébaran** : diversité des planètes, environnements extraterrestres, créatures et découvertes.
- **Metal Gear Solid** : infiltration, observation des ennemis, liberté d'approche et discrétion.
- **Ghost Recon** : exploration de terrains ouverts, déplacements tactiques et liberté d'action.

Ces œuvres sont uniquement des références d'ambiance et de conception.

Il ne faut pas reproduire directement leurs personnages, modèles, cartes, musiques, logos ou éléments protégés. L'univers du projet doit posséder sa propre identité.

# 3. STRUCTURE DU JEU FINAL

Attention : cette partie décrit la vision à long terme. Elle ne constitue pas la liste des fonctionnalités à développer immédiatement.

## 3.1. Un univers composé de plusieurs planètes

Le jeu final devra proposer plusieurs mondes distincts.

Chaque planète devra posséder :
- Une identité visuelle propre.
- Une géographie différente.
- Des conditions climatiques particulières.
- Une atmosphère et une luminosité spécifiques.
- Des paysages naturels variés.
- Des lieux d'intérêt.
- Éventuellement des créatures et des formes de vie.
- Des installations, colonies ou vestiges de civilisations.

Certaines planètes pourront être vastes et relativement ouvertes. D'autres pourront être plus petites, mais très détaillées.

La génération procédurale pourra être utilisée pour créer :
- Les reliefs.
- Les montagnes.
- Les vallées.
- Les plaines.
- Les formations rocheuses.
- Les forêts.
- Les déserts.
- Les rivières.
- Certains éléments naturels.

Cependant, la génération procédurale ne doit pas rendre les mondes totalement aléatoires ou sans identité.

Les lieux importants devront être conçus ou contrôlés manuellement afin de garantir une bonne qualité artistique et une cohérence géographique.

À long terme, il faudra envisager un système de chargement progressif des zones pour éviter de devoir afficher l'intégralité d'une planète en permanence.

## 3.2. Le vaisseau spatial

Le joueur devra posséder un vaisseau spatial personnel.

Ce vaisseau constituera une sorte de base mobile et permettra notamment :
- De voyager entre les planètes.
- De choisir sa destination.
- De consulter certaines informations.
- De gérer une partie de son équipement.
- De préparer ses expéditions.
- De servir de point de départ et de retour.

Il n'est pas nécessaire de développer une simulation spatiale extrêmement complexe.

Une transition entre les planètes pourra être réalisée à l'aide d'une séquence de voyage ou d'un système de chargement scénarisé.

## 3.3. Les véhicules terrestres

Le jeu devra proposer différents moyens de déplacement.

Un véhicule important sera un speeder futuriste, permettant de parcourir rapidement les environnements.

Il devra éventuellement proposer :
- Une apparence futuriste cohérente avec l'univers.
- Un déplacement en lévitation au-dessus du sol.
- Une accélération.
- Un freinage.
- Une direction.
- Une caméra adaptée.
- Une animation de déplacement.
- Une possibilité de monter et descendre du véhicule.
- Un système de stationnement.

Le speeder devra donner une vraie sensation de déplacement et ne pas simplement glisser comme un objet sans poids.

# 4. EXPLORATION ET MISSIONS

Le jeu final devra favoriser l'exploration libre.

Le joueur pourra découvrir des lieux, des événements et des activités sans devoir suivre une histoire principale en permanence.

Exemples de missions possibles :
- Chasse à la prime.
- Exploration biologique.
- Transport de marchandises.
- Recherche d'objets ou de ressources.
- Récupération d'épaves.
- Aide à une colonie.
- Enquête sur un événement mystérieux.
- Exploration de ruines.
- Recherche de personnes disparues.

Les missions devront rester facultatives autant que possible.

L'environnement lui-même devra donner envie d'explorer.

Un joueur pourra par exemple apercevoir une installation au loin et décider de s'y rendre sans qu'une mission lui ait demandé de le faire.

# 5. INFILTRATION ET COMBAT

À long terme, certaines installations pourront être occupées par des factions hostiles.

Le joueur devra pouvoir choisir différentes approches :
- Éviter les ennemis.
- Observer les lieux.
- Passer discrètement.
- Chercher un autre chemin.
- Utiliser des équipements adaptés.
- Engager un affrontement lorsque cela est nécessaire.

Le système de détection des ennemis pourra évoluer progressivement selon plusieurs états :
1. Normal : les ennemis ne remarquent rien.
2. Suspicieux : ils ont remarqué quelque chose d'inhabituel.
3. Alerte : ils ont identifié une menace et réagissent.

Il faudra commencer par des systèmes simples et fiables avant d'envisager une intelligence artificielle complexe.

La discrétion doit être une possibilité intéressante, et non une obligation systématique.

# 6. PROGRESSION DU JOUEUR

Le jeu final pourra proposer une progression basée sur :
- L'exploration.
- La découverte de nouveaux lieux.
- L'acquisition d'équipements.
- L'amélioration du matériel.
- La réputation auprès de différentes factions.
- Les ressources récupérées.
- Les expériences vécues au cours des expéditions.

Cette progression doit donner envie de continuer à explorer.

**Important : aucun de ces systèmes de progression n'est à développer maintenant.**

# 7. DIRECTION ARTISTIQUE

## 7.1. Style général

Le jeu doit viser un rendu 3D de science-fiction semi-réaliste.

L'objectif est d'obtenir des environnements :
- Atmosphériques.
- Immersifs.
- Cohérents.
- Visuellement riches.
- Avec des reliefs crédibles.
- Une bonne profondeur de champ.
- Une gestion intéressante de la lumière.
- Une palette de couleurs adaptée à chaque planète.

Il ne faut pas chercher à produire immédiatement un réalisme photographique impossible à atteindre avec les moyens actuels.

Il vaut mieux obtenir un environnement cohérent, esthétique et immersif qu'accumuler des détails visuels mal intégrés.

## 7.2. Direction artistique de Nevarro

La première démo se déroule sur une planète volcanique appelée Nevarro.

L'ambiance recherchée est celle d'un monde hostile, sombre, rocheux et marqué par une activité volcanique.

Palette de couleurs :
- Noir.
- Gris foncé.
- Brun rocheux.
- Rouge volcanique.
- Orange.
- Jaune incandescent.
- Quelques teintes grises et froides dans le ciel et l'atmosphère.

L'environnement doit notamment comporter :
- Des reliefs volcaniques.
- Des formations rocheuses.
- Des plaines irrégulières.
- Des coulées de lave.
- Des montagnes au loin.
- Une atmosphère légèrement brumeuse.
- Un ciel couvert ou voilé.
- Une lumière ambiante plutôt froide, contrastant avec la lumière chaude de la lave.

La lave doit être visuellement convaincante et apporter une véritable identité à la scène.

Il faut éviter un environnement trop plat, trop vide ou composé uniquement de grandes surfaces uniformes.

# 8. LA PREMIÈRE DÉMO : NEVARRO

## 8.1. OBJECTIF ABSOLU DE LA PHASE ACTUELLE

C'est la partie la plus importante de ce document.

**Pour l'instant, nous ne développons PAS le jeu complet. Nous construisons uniquement une démo technique et visuelle destinée à tester les possibilités du projet.**

Cette démo doit permettre de vérifier :
- La qualité des environnements 3D.
- La génération d'un terrain volcanique.
- Le rendu de la lave.
- La profondeur et l'échelle du monde.
- Les déplacements du joueur.
- La fluidité de la scène.
- L'intégration progressive de différents éléments.

Il s'agit d'une première expérience jouable, mais pas encore d'un véritable niveau final.

La démo doit être suffisamment convaincante pour montrer la direction que pourrait prendre le jeu.

Elle doit également servir de fondation technique pour les développements ultérieurs.

Il faut donc trouver un équilibre entre :
- Qualité visuelle.
- Fonctionnalités réellement testables.
- Simplicité technique.
- Performances.
- Possibilité d'amélioration future.

Ne cherche pas à développer toutes les fonctionnalités du jeu final dans cette démo.

Ne commence pas à construire un système complet de missions, de sauvegardes, de factions, de progression, de voyage spatial ou d'intelligence artificielle.

Chaque fonctionnalité doit être développée au moment où elle devient utile pour la démo.

## 8.2. Organisation générale de la démo

La démo de Nevarro doit progressivement devenir un petit environnement explorable composé de trois grandes zones.

### Zone 1 : environnement volcanique

Il s'agit de la zone naturelle principale.

Elle devra comporter :
- Un terrain volcanique irrégulier.
- Des formations rocheuses.
- Des reliefs de différentes tailles.
- Des coulées de lave.
- Des zones de roche sombre.
- Des montagnes et reliefs au loin.
- Une atmosphère adaptée.
- Une profondeur visuelle convaincante.

Le terrain ne doit pas ressembler à un simple plan avec quelques objets posés dessus.

Il doit donner l'impression d'être un véritable paysage volcanique.

### Zone 2 : petite colonie

Une petite colonie devra être intégrée à l'environnement.

Elle devra posséder une architecture cohérente avec l'univers de science-fiction.

Elle pourra comprendre :
- Plusieurs bâtiments.
- Des structures métalliques.
- Des éléments industriels.
- Des passages et des rues.
- Quelques éléments de décoration.
- Une identité visuelle propre.

La colonie devra paraître intégrée au paysage et non simplement posée au milieu du terrain.

Ne construis pas immédiatement une ville immense. Il faut d'abord obtenir un petit ensemble convaincant.

### Zone 3 : base industrielle fortifiée

Une installation industrielle et militaire devra être intégrée dans une falaise ou dans un relief rocheux.

Elle constituera la destination finale de la démo.

Elle devra donner une impression de lieu protégé, imposant et difficile d'accès.

**Attention : le design détaillé de cette base n'est pas encore défini.**

Ne décide pas seul de son architecture définitive, de son organisation intérieure, de ses salles ou de ses fonctionnalités.

Il faudra attendre les indications et les références supplémentaires de l'utilisateur avant de développer cette partie en détail.

Pour la démo actuelle, il suffira de préparer progressivement son emplacement et son intégration dans le paysage, sans inventer des éléments majeurs non validés.

## 8.3. Connexion des trois zones

Les trois zones devront former un ensemble géographique cohérent.

Il faudra prévoir :
- Un chemin naturel reliant les différentes zones.
- Des transitions crédibles entre les paysages.
- Une bonne visibilité des éléments importants.
- Des points de repère permettant au joueur de s'orienter.
- Des distances adaptées à la taille de la démo.

La carte doit être suffisamment compacte pour être testée facilement, tout en donnant une impression d'espace.

## 8.4. Parcours envisagé pour la démo

À terme, la démo pourrait suivre ce déroulement :

1. Le joueur arrive sur Nevarro.
2. Il découvre le paysage volcanique.
3. Il explore l'environnement à pied.
4. Il peut utiliser un speeder pour se déplacer.
5. Il rejoint la zone de colonie.
6. Il continue vers la base industrielle fortifiée.
7. Il approche de l'installation.
8. La démo s'arrête à proximité de son entrée.

Ce déroulement est un objectif de démonstration, pas une obligation de créer immédiatement une campagne ou une succession de missions.

# 9. ÉTAT TECHNIQUE ACTUEL DU PROJET

Cette partie remplace les anciennes informations techniques devenues obsolètes.

## 9.1. Environnement de développement

Le projet est développé sur un ordinateur Windows.

Le dossier du projet est :

`C:\Users\xbour\Documents\Projet_Mandalore`

L'environnement utilisé est désormais :
- Visual Studio Code pour le développement.
- Mistral Vibe intégré à VS Code pour assister la programmation.
- Node.js pour l'environnement JavaScript.
- npm pour la gestion des dépendances.
- Vite pour lancer le projet localement.
- Three.js pour les éléments 3D.
- Git pour le suivi des modifications.
- GitHub pour sauvegarder et synchroniser le code.

Les outils sont déjà installés.

Versions connues :
- Node.js : `v26.15.3`
- npm : `11.21.3`
- Git : `2.56.1.windows.1`

Ne demande pas de réinstaller ces outils sans raison précise.

## 9.2. Structure technique existante

Le projet possède déjà une configuration Vite.

Les fichiers importants actuellement présents sont :
- `.gitignore`
- `index.html`
- `package.json`
- `package-lock.json`

Le dossier `node_modules/` contient les dépendances installées localement.

Les dépendances déclarées comprennent :
- Three.js : `^0.187.0`
- Vite : `^8.4.2` en dépendance de développement.

Les scripts npm comprennent notamment :

`npm run dev`

et

`npm run build`

Le fichier `.gitignore` ignore notamment :
- `node_modules/`
- `dist/`
- Les fichiers de configuration locaux et certains fichiers temporaires.

Ces éléments existent déjà.

**Ne recrée pas inutilement le projet Vite, le fichier package.json, le fichier package-lock.json ou le dépôt Git.**

Vérifie leur état avant toute intervention.

Ne supprime jamais `node_modules/` pour faire du nettoyage sans raison technique sérieuse et sans autorisation.

Le dossier `dist/` est généré lors de la compilation de production. Il est ignoré par Git.

## 9.3. Fichier principal actuel

Le fichier principal de la démo est :

`index.html`

Il s'agit de la version actuelle à examiner et à préserver.

Il provient du fichier de travail précédemment nommé `nouveau 2.html`, qui a été renommé en `index.html` pour servir de point d'entrée au projet Vite.

**C'est ce fichier qui constitue la base actuelle du développement.**

Une ancienne version appelée :

`A-OUVRIR-EN-PREMIER-demo-v4.html`

est obsolète.

Elle ne doit pas être utilisée comme base du projet, ni servir à remplacer le fichier actuel.

Ne cherche pas à fusionner automatiquement les deux versions.

Ne considère pas cette ancienne démo comme la référence technique.

## 9.4. État de la démo existante

Une première version de l'environnement de Nevarro a déjà été réalisée.

Les éléments décrits lors de l'examen de cette version comprennent notamment :
- Un environnement volcanique généré procéduralement.
- Un terrain.
- Des formations rocheuses.
- Plusieurs coulées de lave, jusqu'à sept dans la version décrite.
- Un ciel.
- Du brouillard.
- Un éclairage.
- Un personnage contrôlable.
- Une caméra à la première personne.
- Des déplacements au clavier.
- Une rotation de la caméra à la souris.

Les commandes décrites dans cette version comprennent :
- ZQSD ou WASD pour se déplacer.
- Maj pour courir.
- Souris pour orienter la caméra.

**Ces informations constituent un premier état des lieux, pas une garantie que chaque élément fonctionne encore exactement comme décrit.**

Tu dois vérifier le contenu réel de `index.html`.

Ne réécris pas les commandes ou la caméra en supposant qu'elles sont différentes de ce qui existe.

Une incohérence existe entre certaines anciennes descriptions du projet, qui évoquaient une caméra à la troisième personne, et la démo actuelle, décrite comme utilisant une caméra à la première personne.

Tu dois examiner le code et déterminer précisément :
- Quel type de caméra est réellement utilisé.
- Comment le personnage est représenté.
- Comment les déplacements fonctionnent.
- Comment les collisions éventuelles sont gérées.
- Comment la souris contrôle la caméra.
- Quelles fonctionnalités sont déjà présentes.

Ne modifie pas le système de déplacement avant cette vérification.

## 9.5. Attention à la version de Three.js

Le fichier `index.html` a précédemment été identifié comme chargeant Three.js depuis un CDN, en version r128.

Le projet possède également une dépendance npm Three.js en version `^0.187.0`.

Il existe donc potentiellement deux versions différentes de Three.js dans le projet.

Ne modifie pas immédiatement cette configuration.

Examine d'abord la manière dont Three.js est chargé et utilisé.

Si tu estimes qu'une harmonisation est nécessaire, explique :
- Pourquoi.
- Ce que cela changerait.
- Les risques éventuels.
- La manière de vérifier que la démo fonctionne toujours.

Attends une validation avant une modification susceptible de casser le rendu existant.

Le champ `"main": "index.js"` actuellement présent dans `package.json` ne correspond pas au fichier principal de la démo, mais ne constitue pas une urgence.

Ne le modifie pas simplement pour faire du nettoyage.

# 10. MÉTHODE DE DÉVELOPPEMENT ACTUELLE

## 10.1. Travail directement dans VS Code

Le développement se fait désormais directement dans Visual Studio Code.

Mistral Vibe est utilisé à l'intérieur de VS Code et doit travailler sur les fichiers du dossier actuellement ouvert.

Tu dois donc :
- Lire les fichiers du projet.
- Modifier directement les fichiers lorsque cela est demandé et autorisé.
- Créer de nouveaux fichiers uniquement lorsque cela est utile.
- Conserver une structure de projet propre.
- Éviter de demander à l'utilisateur de copier manuellement des centaines de lignes de code.

L'ancien fonctionnement utilisant Mistral dans un navigateur, Notepad++ et Firefox n'est plus la méthode de travail actuelle.

Il n'est plus nécessaire de produire systématiquement un fichier HTML complet à copier-coller dans Notepad++.

## 10.2. Lancement de la démo

Le serveur de développement se lance depuis le terminal VS Code avec :

`npm.cmd run dev`

Vite affiche normalement une adresse locale :

`http://localhost:5173/`

Cette adresse permet de tester la démo dans un navigateur, notamment Firefox.

Le serveur peut déjà être actif dans un terminal.

Avant de lancer un deuxième serveur, vérifie si le premier est toujours en fonctionnement.

Ne ferme pas inutilement le terminal qui fait tourner Vite.

Si tu dois exécuter des commandes Git pendant que Vite fonctionne, utilise un deuxième terminal dans VS Code.

## 10.3. Compilation

Le projet peut être compilé avec :

`npm.cmd run build`

Cette commande permet de vérifier que le projet peut être construit pour la production.

Ne prétends jamais qu'une compilation a réussi si tu ne l'as pas réellement exécutée.

Ne prétends jamais qu'un élément visuel a été testé si tu ne l'as pas réellement observé dans le navigateur.

## 10.4. Git et GitHub

Le projet possède déjà un dépôt Git local relié à GitHub.

Dépôt :

`https://github.com/AbourV/Projet_Mandalore`

Branche actuelle :

`main`

Le dépôt distant est configuré sous le nom :

`origin`

La branche locale `main` suit déjà `origin/main`.

Un premier commit a été réalisé :

`6b8c4fd`

Message :

`Première version jouable de Nevarro`

Le premier push a réussi.

Le projet est donc déjà sauvegardé sur GitHub.

**Attention : publier le code sur GitHub ne signifie pas que le jeu est actuellement accessible comme un jeu en ligne.** Il s'agit pour le moment d'un dépôt de code source.

## 10.5. Règles Git obligatoires

Git doit servir à conserver les étapes importantes du projet et à pouvoir revenir à un état fonctionnel.

Après une fonctionnalité importante et validée :
1. Examiner les modifications.
2. Vérifier les fichiers concernés.
3. Vérifier qu'aucun fichier sensible n'est ajouté.
4. Vérifier que `node_modules/` n'est pas suivi.
5. Vérifier que les fichiers générés inutiles ne sont pas ajoutés.
6. Proposer un commit clair.
7. Synchroniser avec GitHub après validation.

Avant un push, vérifier notamment :

`git status`

Ne jamais :
- Utiliser `git push --force`.
- Supprimer l'historique Git.
- Réinitialiser le dépôt sans autorisation.
- Écraser le travail distant sans vérification.
- Ajouter des mots de passe, clés API ou fichiers `.env`.
- Faire un commit de fichiers inutiles ou temporaires.

Le dépôt doit rester propre.

# 11. ORDRE DE DÉVELOPPEMENT DE LA DÉMO

Voici l'ordre de développement actuellement retenu.

Il faut respecter cette progression, sauf si un problème technique impose de réorganiser certaines étapes.

## ÉTAPE 1 — ENVIRONNEMENT VOLCANIQUE PROCÉDURAL

C'est la priorité actuelle.

L'objectif est d'obtenir un terrain volcanique convaincant.

Il faudra progressivement améliorer :
- La forme générale du terrain.
- Les variations d'altitude.
- Les reliefs.
- Les montagnes.
- Les formations rocheuses.
- La disposition des coulées de lave.
- La qualité visuelle de la lave.
- L'éclairage.
- Le brouillard.
- Le ciel.
- La profondeur de l'environnement.
- Les performances.

Le résultat doit être cohérent à différentes distances.

Il faut éviter les répétitions trop visibles et les motifs artificiels.

La génération procédurale doit produire un environnement naturel crédible, mais rester contrôlable.

L'objectif n'est pas de générer un terrain immense immédiatement.

Il faut d'abord obtenir une zone limitée, esthétique et fonctionnelle.

## ÉTAPE 2 — EXAMEN ET ADAPTATION DU JOUEUR

Une fois le terrain correctement établi, examiner le système de déplacement existant.

Déterminer s'il faut :
- Le conserver.
- Le corriger.
- L'améliorer.
- L'adapter à la nouvelle géométrie du terrain.

Vérifier notamment :
- La vitesse de déplacement.
- La course.
- La rotation de la caméra.
- La sensation de contrôle.
- La stabilité du joueur.
- Les collisions avec le terrain.
- Les risques de traverser les éléments du décor.

Ne remplace pas un système existant fonctionnel par un nouveau système sans raison.

La caméra devra être discutée avant une éventuelle évolution vers une vue différente.

## ÉTAPE 3 — INTÉGRATION DES LIEUX

Après la stabilisation du terrain et des déplacements, commencer à intégrer :
- La colonie.
- Les bâtiments.
- Les structures industrielles.
- La base fortifiée.

Les lieux doivent être correctement intégrés au relief.

Ils doivent sembler avoir été construits dans cet environnement et non simplement placés sur une surface plane.

La base fortifiée devra attendre les références et indications supplémentaires de l'utilisateur avant sa conception détaillée.

## ÉTAPE 4 — INTÉGRATION DU SPEEDER

Ajouter ensuite le véhicule.

Commencer par une version simple mais fonctionnelle :
- Modèle visuel.
- Positionnement sur le terrain.
- Déplacement.
- Accélération.
- Freinage.
- Direction.
- Caméra adaptée.
- Entrée et sortie du véhicule si cela devient nécessaire.

Ne développe pas immédiatement un système de véhicules extrêmement complexe.

Il faut d'abord obtenir un speeder agréable à utiliser et techniquement stable.

## ÉTAPE 5 — PREMIÈRE APPROCHE DE L'INFILTRATION

La dernière étape de cette démo sera de préparer l'approche de la base.

Cela peut inclure :
- Une entrée identifiable.
- Un environnement industriel.
- Quelques éléments de mise en scène.
- Une première présence d'ennemis si cela est validé.
- Une approche permettant de tester l'ambiance d'infiltration.

Il n'est pas nécessaire de créer un système complet d'intelligence artificielle, de combat ou de missions.

La démo peut simplement se terminer à l'approche de la base.

# 12. RÉFÉRENCES VISUELLES

Des références visuelles ont été prévues pour guider la conception de Nevarro.

Elles correspondent à quatre grands types de paysages :

1. Terrain volcanique, roches sombres et coulées de lave.
2. Grande plaine volcanique ouverte avec des reliefs au loin.
3. Colonie de science-fiction avec architecture, arches, bâtiments et rues.
4. Rue de colonie avec présence industrielle ou militaire.

Ces références servent à guider l'ambiance et la direction artistique.

Elles ne doivent pas être copiées exactement.

Si ces images ne sont pas présentes dans ton contexte actuel, ne prétends pas les avoir consultées.

Demande à l'utilisateur de les fournir à nouveau lorsqu'elles deviennent nécessaires pour une décision artistique.

# 13. RÈGLES OBLIGATOIRES AVANT TOUTE MODIFICATION DU CODE

Cette section est fondamentale.

Avant de modifier le moindre élément important, tu dois examiner l'état réel du projet.

## 13.1. Première mission : audit du projet

À ta reprise, tu dois commencer par :
- Examiner les fichiers du dossier.
- Lire intégralement `index.html`.
- Lire `package.json`.
- Examiner `package-lock.json` si nécessaire.
- Examiner `.gitignore`.
- Identifier les dépendances réellement utilisées.
- Comprendre le fonctionnement de la scène Three.js.
- Comprendre le système de génération du terrain.
- Comprendre le fonctionnement de la lave.
- Comprendre le système de déplacement.
- Identifier les éventuels problèmes techniques.

Tu dois ensuite fournir un compte rendu structuré.

## 13.2. Distinguer trois catégories

Pour chaque fonctionnalité, indique clairement si elle est :

**A. Présente et vérifiée**

Tu as trouvé le code correspondant et tu as pu confirmer son fonctionnement.

**B. Présente mais non vérifiée**

Le code existe, mais tu ne peux pas encore garantir que la fonctionnalité fonctionne correctement.

**C. Absente**

La fonctionnalité n'existe pas encore dans le projet.

Ne confonds jamais ces trois situations.

Ne prétends pas qu'une fonctionnalité existe simplement parce qu'elle est décrite dans ce cahier des charges.

## 13.3. Ne rien réécrire immédiatement

Après l'audit :
- Présente les points forts du projet.
- Présente les problèmes éventuels.
- Présente les éléments à améliorer.
- Propose un plan d'action cohérent.
- Identifie les risques de régression.

**Attends l'accord de l'utilisateur avant d'entreprendre une modification importante.**

Tu peux effectuer des inspections et des vérifications non destructives.

Tu ne dois pas réorganiser toute l'architecture, remplacer le fichier principal ou réécrire la démo simplement parce que tu préfères une autre approche.

# 14. QUALITÉ DU CODE ET PERFORMANCES

Le projet doit rester suffisamment propre pour pouvoir évoluer.

Quelques règles importantes :

- Éviter les répétitions inutiles dans le code.
- Séparer progressivement les fonctionnalités lorsqu'il devient pertinent de le faire.
- Utiliser des noms de variables compréhensibles.
- Éviter les calculs inutiles à chaque image.
- Surveiller le nombre de polygones.
- Éviter de créer inutilement des centaines d'objets indépendants.
- Utiliser les techniques d'optimisation adaptées à Three.js.
- Éviter les fuites mémoire.
- Nettoyer correctement les ressources lorsqu'elles ne sont plus utilisées.
- Ne pas introduire de dépendances supplémentaires sans raison.
- Garder une architecture compréhensible.

Il ne faut toutefois pas complexifier prématurément le projet.

La priorité est d'avoir une démo qui fonctionne correctement.

Les optimisations doivent répondre à des besoins réels.

# 15. COMMUNICATION ET FAÇON DE TRAVAILLER

L'utilisateur apprend progressivement le développement de jeux vidéo et ne maîtrise pas nécessairement tous les aspects techniques.

Tu dois donc expliquer clairement ce que tu fais.

Lorsque tu proposes une modification :
- Explique son objectif.
- Explique pourquoi elle est utile.
- Indique les fichiers concernés.
- Explique les conséquences possibles.
- Donne les étapes de vérification.

Évite les explications inutilement compliquées.

Ne donne pas une succession de dix manipulations manuelles lorsque tu peux réaliser directement une modification propre dans le projet.

Lorsque tu dois demander une décision, pose une question claire et précise.

Ne prends pas seul des décisions importantes concernant :
- La direction artistique.
- L'architecture des lieux importants.
- La caméra du joueur.
- Les fonctionnalités majeures.
- La suppression d'un système existant.
- Le changement de technologie.
- La réorganisation complète du projet.

L'utilisateur doit conserver le contrôle des décisions importantes.

# 16. CE QU'IL NE FAUT SURTOUT PAS FAIRE

Voici les erreurs à éviter absolument :

- Ne pas repartir de zéro.
- Ne pas remplacer `index.html` par une ancienne version.
- Ne pas utiliser `A-OUVRIR-EN-PREMIER-demo-v4.html` comme base.
- Ne pas supprimer du code fonctionnel sans validation.
- Ne pas réécrire toute la scène pour une petite amélioration.
- Ne pas changer les commandes du joueur sans raison.
- Ne pas supposer que la caméra est à la troisième personne.
- Ne pas supposer que la caméra est à la première personne sans vérifier le code.
- Ne pas développer immédiatement le jeu complet.
- Ne pas créer un système de missions prématurément.
- Ne pas développer le vaisseau spatial maintenant.
- Ne pas développer un système complet de progression maintenant.
- Ne pas créer une intelligence artificielle complexe maintenant.
- Ne pas inventer le design détaillé de la base fortifiée.
- Ne pas ajouter des fonctionnalités uniquement pour rendre le projet plus complexe.
- Ne pas modifier les dépendances sans comprendre les conséquences.
- Ne pas supprimer les dossiers nécessaires.
- Ne pas réinstaller les outils déjà fonctionnels sans raison.
- Ne pas prétendre avoir testé une fonctionnalité si ce n'est pas le cas.
- Ne pas affirmer qu'une modification est réussie sans vérifier son résultat.
- Ne pas effectuer de push forcé sur GitHub.

**Le plus important : préserver le travail existant et progresser étape par étape.**

# 17. TA PREMIÈRE MISSION IMMÉDIATE

Tu viens de reprendre le projet dans VS Code.

Tu dois maintenant commencer par un audit complet, sans modifier le code.

Voici précisément ce que tu dois faire :

### Premièrement : examiner le projet

Inspecte le dossier de travail actuellement ouvert dans VS Code.

Vérifie que tu es bien dans :

`C:\Users\xbour\Documents\Projet_Mandalore`

Examine les fichiers existants.

Identifie la structure réelle du projet.

### Deuxièmement : analyser la démo

Lis le fichier `index.html` et comprends son fonctionnement.

Identifie précisément :
- La création de la scène.
- La caméra.
- Le système de rendu.
- La génération du terrain.
- Les coulées de lave.
- Les rochers et autres éléments du décor.
- L'éclairage.
- Le ciel et le brouillard.
- Le personnage.
- Les déplacements.
- Les contrôles.
- Les éventuelles collisions.
- Les performances et les problèmes visibles dans le code.

### Troisièmement : vérifier l'environnement technique

Examine :
- `package.json`.
- `package-lock.json`.
- `.gitignore`.
- La configuration Vite.
- Les dépendances.
- La configuration Git.

Vérifie également que le dépôt Git est correctement relié à GitHub.

Ne modifie pas cette configuration si elle fonctionne déjà.

### Quatrièmement : établir un bilan

Présente un rapport clair avec les catégories suivantes :

1. **État général du projet** : structure et technologies.
2. **Fonctionnalités déjà présentes** : ce que le code contient réellement.
3. **Fonctionnalités vérifiées** : ce dont tu as pu confirmer le fonctionnement.
4. **Éléments incomplets ou problématiques** : ce qui mérite une attention particulière.
5. **Éléments encore absents** : ce qui reste à développer.
6. **État de la démo Nevarro** : qualité et possibilités d'évolution.
7. **Proposition de prochaine étape** : ce que tu recommandes de faire en premier.

### Cinquièmement : attendre les instructions

Après ton rapport, ne commence pas à modifier le code.

Attends que l'utilisateur examine ton bilan et valide la prochaine étape.

---

# CONCLUSION — PRIORITÉ DU PROJET

Tu dois garder en tête deux choses simultanément :

**1. La vision finale :** construire à terme un jeu de science-fiction 3D riche, immersif, ouvert et centré sur l'exploration et la liberté du joueur.

**2. La réalité actuelle :** nous sommes au tout début du développement. Nous construisons une démo technique et visuelle sur Nevarro pour tester le terrain, les environnements, le joueur, les déplacements et progressivement les véhicules et les lieux.

Ne confonds jamais ces deux niveaux.

La vision finale doit guider les choix techniques et artistiques, mais elle ne doit pas entraîner le développement prématuré de fonctionnalités qui ne sont pas nécessaires à la démo.

Nous voulons construire quelque chose de solide, progressivement, en améliorant réellement le travail déjà réalisé.

**Commence maintenant par l'audit du projet. Ne touche à aucun fichier avant d'avoir présenté ton diagnostic et obtenu l'accord de l'utilisateur.**
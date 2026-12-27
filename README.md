# Fusée Live — Tapote, écris le mot, vole !

Jeu interactif pour TikTok LIVE. Les spectateurs tapotent l'écran pour remplir le réservoir d'une fusée, et écrivent dans le chat le **mot du capitaine** annoncé par Nova pour ajouter du carburant. S'ils arrêtent, la fusée redescend, l'alarme sonne, et elle finit par s'écraser. Le capitaine Nova commente tout à voix haute.

Version : **Fusée Live — version 5**. Deux fichiers seulement : `index.html` (le jeu complet) et `README.md`.

## Nouveautés de la version 5

- **Cadrage iPhone corrigé** (défaut vu sur capture réelle : boutons quasi invisibles collés à la barre d'état, jeu flottant) : barre du haut ancrée sous la safe-area de l'appareil, boutons **Pause** et **Réglages** avec texte, toujours pleinement visibles (fini l'estompage à 38 %), 48 px de haut, au premier plan et tappables en permanence. Pastille de connexion et badge « v5 » visibles en haut. Le jeu est ancré juste sous cette barre et se termine à 78 % de la hauteur, le bas restant libre pour les commentaires TikTok. Recadrage automatique si la fenêtre visible change (barre Safari, rotation).
- Sécurité et toutes les fonctions de la version 4 conservées à l'identique (bloc sécurité inchangé, vérifié par empreinte).

## Nouveautés de la version 4

- **Visuel adulte premium** : palette bleu nuit/noir, cyan électrique et orange brûlé ; fusée métallique élancée (panneaux, rivets, inscriptions « FUSÉE LIVE / FL-04 », hublot cerclé), capitaine Nova en commandant sobre (veste sombre, galons, badge), panneaux techniques, jauge carburant segmentée à seuils (vert, orange, rouge clignotant en alarme), nuages en voiles, décor d'altitude conservé (Terre, Lune, Mars, Jupiter, Saturne, Uranus, Neptune).
- **Mots du capitaine** : toutes les 45 à 75 secondes (réglable Calme / Normale / Souvent), Nova annonce un mot de mission en énorme à l'écran et à voix haute, par exemple « Écrivez ORBITE dans le chat ! ». Banque de 248 mots spatiaux sans accent. Le mot reste actif 30 secondes (réglable) pour absorber le retard du live.
- **Récompenses** : chaque bonne réponse ajoute du carburant (3 % par défaut), le **premier** à écrire le mot gagne un bonus (+6 % par défaut) avec son pseudo et sa photo affichés en grand, un compteur de réponses et un objectif collectif (atteint = TURBO collectif de 5 s) sont affichés en direct. Classement **Héros du chat** (top 5) en panneau latéral — en alternance avec l'Équipage, et toujours visible pendant un mot — et au récap de fin de vol.
- **Reconnaissance souple** : casse et accents indifférents (FUSÉE = FUSEE), mot seul ou dans une phrase courte (« go orbite ! »), lettres répétées et faute légère sur les mots longs tolérées. Un seul comptage par spectateur et par mot.
- **Alarme** : si le carburant passe en alarme sans mot actif, Nova relance un mot d'urgence (SAUVETAGE, CARBURANT…).
- **Pause automatique** : ouvrir les Réglages pendant un vol met le jeu en pause (reprendre avec le bouton Pause/Reprendre).
- Le mode démo écrit aussi les mots, pour montrer la mécanique sans live réel.

Tout le reste est conservé : tapotages avec réserve anti-retard, vote 1/2 sur les obstacles, cadeaux turbo/sabotage plafonné, pseudo abonné sur la coque, voix locale gratuite, Euler direct depuis l'appareil, GitHub Pages.

## 1. Mettre en ligne sur GitHub Pages

1. Sur GitHub, ouvre le dépôt existant du jeu (ou crée-en un, par exemple `fusee-live`, en **Public**).
2. **Add file → Upload files** : dépose `index.html` et `README.md` à la racine en remplaçant les anciens, puis **Commit changes**.
3. **Settings → Pages** : Source « Deploy from a branch », Branch **main**, dossier **/ (root)**, puis **Save**.
4. Attends une ou deux minutes, puis recharge la page du jeu. Vérifie dans **Réglages** le repère **« Fusée Live — version 5 »** (badge « v5 » aussi visible en haut de l'écran de jeu). Si l'ancienne version s'affiche encore, recharge en vidant le cache (fermer puis rouvrir l'onglet suffit le plus souvent).

## 2. Connecter Euler Stream

1. Ouvre le jeu sur l'appareil qui diffuse, puis **Réglages → 1. Connexion**.
2. Entre ton pseudo TikTok (sans @) et ta clé Euler.
3. Lance ton live TikTok, puis appuie sur **Connecter**.
4. La pastille en haut passe à **Connecté au live**. La démo se coupe et le jeu revient à l'accueil.

À savoir :

- La clé reste dans la mémoire du navigateur de cet appareil. Elle n'est envoyée qu'à Euler, et n'est jamais réaffichée. Euler impose de la mettre dans l'adresse de connexion : ne partage jamais de capture des outils de développement du navigateur.
- **Entre la clé avant de partager ton écran.** Ne l'écris jamais dans les fichiers GitHub, ils sont publics.
- Sur un appareil prêté ou partagé, appuie sur **Effacer la clé** à la fin.
- En cas de coupure, le jeu réessaie après 15 s, 30 s, puis 60 s. Pendant ce temps, le carburant est gelé.
- Clé refusée : le jeu s'arrête d'essayer et te le dit. Live non détecté : nouvel essai toutes les 60 s.
- Après un rechargement de la page, il faut appuyer de nouveau sur **Connecter**.

## 3. Lancer un live

1. Ouvre le jeu sur la tablette, puis **Réglages → Plein écran**. Sur iPhone : bouton Partager, « Sur l'écran d'accueil », puis ouvre le jeu depuis cette icône.
2. Démarre le live TikTok en partage d'écran.
3. Connecte Euler, puis **▶ Lancer la partie**. Le jeu enchaîne ensuite tout seul, même après un crash.

Titre conseillé (28 caractères max) : **Tapote, la fusée va tomber !**

Commentaire épinglé conseillé : **Tapote l'écran ET écris le mot du capitaine pour remplir le carburant !**

## 4. Comment ça marche

- **Tapotages** : chacun ajoute du carburant. Un gros paquet arrivé en retard est versé en douceur.
- **Mots du capitaine** : le mot annoncé reste actif 30 s. Chaque spectateur compte une fois par mot. Le premier gagne le bonus, l'objectif collectif déclenche un turbo de 5 s. Les points Héros du chat : 1 point par mot trouvé, +2 pour un premier.
- **Réserve** : par défaut, sans aucun tapotage, alarme après 50 s, réservoir vide après 67 s, crash après 76 s.
- **Obstacles** : environ un par minute. Le chat écrit 1 ou 2 (ou gauche, droite, un, deux). Une voix par personne, la dernière compte. La trajectoire est piégée environ une fois sur trois, jamais deux fois de suite : −30 % de carburant. Un mot actif et un vote peuvent coexister.
- **Beaucoup de monde** : le réservoir se vide un peu plus vite (jusqu'à 1,8 fois) et chaque tapotage compte un peu moins. L'objectif collectif des mots grandit avec le nombre de tapoteurs actifs.

| Cadeau (réglable) | Effet |
|---|---|
| Petit cadeau | Un peu de carburant |
| Dès 20 pièces | TURBO |
| Dès 100 pièces | SUPER TURBO et bouclier anti-crash de 20 s |
| Cadeau valant exactement 5 pièces | SABOTAGE |

- Une série (60 roses) compte une seule fois, à la fin de la série, avec sa valeur totale.
- Un spectateur qui écrit « sabotage » transforme son prochain cadeau (dans les 90 s) en sabotage.
- Un sabotage retire 35 % au maximum, 45 % au total sur 30 s, et ne descend jamais la jauge sous 10 %.

## 5. Réglages importants

- **Mots du capitaine** (section Jeu) : activer/couper, fréquence (Calme 75–105 s, Normale 45–75 s, Souvent 30–45 s), durée du mot actif, carburant par réponse, bonus du premier.
- **Trop facile ou trop dur ?** Section Jeu : « Vitesse de vidage » et « Carburant par tapotage ». Le jeu affiche aussitôt le temps avant alarme et avant crash.
- **Voix** : section Son et commandant, choisis une voix française et teste-la.
- **Tablette qui rame** : section Affichage, qualité « Tablette éco ». En mode Auto, la qualité baisse seule si l'image ralentit.
- **Démo** : active au premier lancement, avec des spectateurs simulés qui tapotent, votent et écrivent les mots. Tu peux la couper dans Connexion.
- **Tests** : la dernière section permet de tout essayer, y compris lancer un mot, la reconnaissance des mots et le filtre de sécurité.

## 6. Sécurité

- Aucun message du chat n'est affiché, lu ou sous-titré. Seuls comptent les votes, les cadeaux, les tapotages, les abonnements, les arrivées, la détection du mot annoncé et quelques intentions simples (bonjour, au revoir), avec des réponses toutes faites.
- Un pseudo refusé devient « Astronaute N », sans photo. Pour les mots, il ne peut ni être « premier » (le bonus passe au suivant), ni apparaître au classement Héros du chat. Le pseudo d'origine n'est pas conservé par le jeu.
- Le filtre est volontairement sévère. Un pseudo innocent peut être remplacé, et les pseudos écrits dans un autre alphabet (arabe, cyrillique…) le sont toujours, car le filtre ne sait pas les vérifier.
- **Aucun filtre n'est exhaustif.** Une insulte inédite ou une nouvelle orthographe peut passer. Garde tes **mots-clés bloqués TikTok** activés et un modérateur si possible.
- **Les photos de profil ne sont pas analysées.** Seul le pseudo décide si la photo s'affiche.
- La liste des mots bloqués est encodée dans `index.html` pour ne pas apparaître en clair. Ce n'est pas un secret : quelqu'un de motivé peut la décoder.

## 7. Limites honnêtes

- Le retard entre un tapotage ou un commentaire et son arrivée est réel. La réserve et les 30 s du mot l'absorbent, ils ne le suppriment pas.
- La voix dépend de l'appareil. Sans voix française installée, il ne reste que les sous-titres, ou une voix choisie par l'appareil.
- Certaines tablettes n'envoient pas le son du jeu dans le partage d'écran TikTok : vérifie-le avec un second téléphone.
- Les événements disponibles et les limites de connexion dépendent de ton offre Euler.

**Version 5** : cadrage iPhone/tablette corrigé (barre Pause/Réglages visible et tappable, ancrage safe-area). **Version 4** : visuel premium et mots du capitaine implémentés à partir de la version 2 auditée (le zip « v3 » intermédiaire n'a pas été repris : il n'implémentait ni le visuel ni les mots, et cassait un paramètre Euler ; seule son idée de pause auto a été conservée, déjà présente en v2). **Testé** dans Chrome sur ordinateur, en 440×956, 800×1280 et 393×852 avec safe-area iPhone : boutons Pause/Réglages mesurés visibles et tappables (48 px, opacité 1, non couverts, clics réels), jeu ancré sous la barre, bas à 78 %, boucle complète accueil → vol → alarme → crash → récap → relance, mots (reconnaissance casse/accents/phrase/faute, un comptage par spectateur, premier bonus unique, objectif turbo, pseudo bloqué jamais premier ni classé, mot d'urgence en alarme, démo qui répond), tapotages, votes, cadeaux, sécurité (631/631 attaques bloquées, 50/50 normaux acceptés), charge, affichage sans recouvrement ni texte coupé, connexion Euler simulée, 0 erreur JavaScript.

**Pas testé en vrai live** : Euler avec une vraie clé, les vrais cadeaux, les vraies photos de profil, la fluidité et la voix sur Redmi Pad 2 et iPhone. Avant d'annoncer les effets, fais un live d'essai avec **une rose, puis un cadeau plus gros**, et vérifie qu'un mot écrit dans le vrai chat TikTok est bien compté.

# Fusée Live — Tapote, écris le mot, vole !

Jeu interactif pour TikTok LIVE. Les spectateurs tapotent l'écran pour remplir le réservoir d'une fusée, et écrivent dans le chat le **mot du capitaine** annoncé par Nova pour ajouter du carburant. S'ils arrêtent, la fusée redescend, l'alarme sonne, et elle finit par s'écraser. Le capitaine Nova commente tout à voix haute.

Version : **Fusée Live — version 7**. Deux fichiers seulement : `index.html` (le jeu complet) et `README.md`.

## Nouveautés de la version 7

Objectif : que l'arrivant soit pris tout de suite, que chaque tapotage se voie, et qu'il y ait quelque chose à gagner à l'écran (titres et badges du vol, **aucun vrai cadeau promis**).

- **Arrivant happé dès l'arrivée** : bandeau doré immédiat « BIENVENUE pseudo — TAPOTE pour décoller avec nous ! », objectif personnel affiché (« pseudo : 10 tapotages = badge Recrue ») et Nova dit son pseudo à voix haute. Les arrivées en rafale sont regroupées en un seul bandeau. En démo, des arrivants simulés déclenchent la même bienvenue.
- **Chaque tapotage se voit** : étincelles dorées qui montent et convergent vers la fusée, pseudo du tapoteur qui flotte avec son compteur (+N, rafales regroupées par pseudo, plafonné pour la tablette), compteur de tapotages qui pulse, classement **Top tapoteurs** mis à jour en direct avec le dernier actif en surbrillance dorée.
- **Badges et titres débloqués en direct** (bandeau doré plein + Nova par pseudo + confettis) : **✦ Recrue** (10 tapotages), **▲ Pilote** (50), **★ As du ciel** (150), **♛ Légende du vol** (400), **✧ Héros du mot** (premier à écrire le mot du capitaine), **✚ Sauveur** (15 tapotages pendant l'alarme carburant). Le bandeau annonce aussi le prochain badge à viser. Les titres s'affichent à côté des pseudos (Top tapoteurs, Héros du chat, Équipage) et au récap (podium avec titres, héros avec titre). Badges remis à zéro à chaque nouveau vol : tout le monde peut les regagner.
- **Coffres d'altitude** : chaque palier franchi = « COFFRE DÉBLOQUÉ ! » avec un **titre d'équipage** collectif (Recrues du ciel, Patrouille des nuages, Astronautes du live, Équipage lunaire…). Le panneau du bas affiche le **prochain coffre** à ouvrir.
- **Nova personnelle** : phrases par pseudo sur l'arrivée, le badge débloqué, le sauvetage, le premier mot, le coffre et le dépassement en tête du classement (nouveau N°1), en file voix sans couper la phrase en cours et avec anti-spam.
- **Rendu premium anti-cheap** : bandeau deux lignes doré en dégradé, panneaux verre dépoli avec halos, bordures lumineuses, fusée FL-07 avec halo lumineux et liseré doré, fond étoilé plus profond, accueil avec les badges à gagner affichés, CTA qui pulse. Cadrage v5 conservé (barre Pause/Réglages libellée sous safe-area, jeu jusqu'à ~78 % de la hauteur, bas libre pour les commentaires).
- Conservés à l'identique : bloc de sécurité (même empreinte que la v6, **919/919 attaques bloquées, 63/63 normaux acceptés**), mots du capitaine (248), vote 1/2, cadeaux, Euler direct depuis l'appareil, pseudos décorés (MEHDI / user345675).

## Nouveautés de la version 6

- **Pseudos décoratifs Unicode reconnus** (défaut vu en vrai live : surnom « 🅼🅴🅷🅳🅸 » + drapeau pirate, pseudo `user345675`, affiché « Astronaute 1 » malgré 27 tapotages). Les lettres encadrées/cerclées pleines, indicateurs régionaux, lettres mathématiques, pleine largeur, petites capitales et chiffres cerclés sont normalisés en lettres lisibles **avant** le filtre de sécurité et l'affichage : le joueur s'affiche « MEHDI ». Si le surnom reste illisible (emoji seul, alphabet non vérifiable) sans être bloqué, le jeu retombe sur le pseudo unique (ex. `user345675`). Un surnom ou pseudo bloqué par le filtre reste refusé sans repli, sans photo.
- Sécurité renforcée et retestée : **919/919 attaques bloquées** (dont les variantes décorées Unicode), **63/63 pseudos normaux acceptés** (dont 13 décorés affichés lisibles).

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
4. Attends une ou deux minutes, puis recharge la page du jeu. Vérifie dans **Réglages** le repère **« Fusée Live — version 7 »** (badge « v7 » aussi visible en haut de l'écran de jeu). Si l'ancienne version s'affiche encore, recharge en vidant le cache (fermer puis rouvrir l'onglet suffit le plus souvent).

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

Commentaire épinglé conseillé : **Tapote l'écran ET écris le mot du capitaine ! 10 taps = badge Recrue, 50 = Pilote !**

## 4. Comment ça marche

- **Tapotages** : chacun ajoute du carburant et se voit à l'écran (étincelles dorées + pseudo flottant). Un gros paquet arrivé en retard est versé en douceur.
- **Badges** : 10 tapotages = Recrue, 50 = Pilote, 150 = As du ciel, 400 = Légende du vol ; premier mot du capitaine = Héros du mot ; 15 tapotages en alarme carburant = Sauveur. Titres affichés dans les classements et au podium, remis à zéro à chaque vol. Ce sont des titres de jeu, pas de vrais cadeaux.
- **Coffres** : chaque palier d'altitude débloque un coffre et un titre d'équipage collectif annoncé par Nova.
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

**Version 7** : arrivant happé (bandeau doré + objectif + Nova par pseudo), tapotages visibles (étincelles, pseudos flottants, classement en direct surligné), badges/titres (Recrue 10, Pilote 50, As du ciel 150, Légende du vol 400, Héros du mot, Sauveur), coffres d'altitude avec titres d'équipage, rendu premium, badge v7. **Version 6** : pseudos décoratifs Unicode normalisés avant filtre et affichage, repli sur le pseudo unique si surnom illisible non bloqué, sécurité 919/919. **Version 5** : cadrage iPhone/tablette corrigé (barre Pause/Réglages visible et tappable, ancrage safe-area). **Version 4** : visuel premium et mots du capitaine implémentés à partir de la version 2 auditée (le zip « v3 » intermédiaire n'a pas été repris : il n'implémentait ni le visuel ni les mots, et cassait un paramètre Euler ; seule son idée de pause auto a été conservée, déjà présente en v2). **Testé** dans Chrome réel (headless, puppeteer) en 440×956 et 800×1280, 48/48 vérifications : accueil/badges, arrivée simulée et Euler MemberMessage simulé (bandeau + objectif + voix Nova en file), tapotages (pseudo flottant +N, étincelles, surbrillance, plafond 12 pseudos flottants), badges aux seuils 10/50/150/400, Sauveur en alarme, Héros du mot (248 mots, premier + 2e spectateur), coffre de palier, arrivées multiples regroupées, démo qui accueille, vote 1/2, cadeaux rose/turbo, pseudo décoré MEHDI, boutons Pause/Réglages tappés pour de vrai (48 px, pause auto Réglages), affichage sans recouvrement ni texte coupé (accueil/vol/récap, deux formats), cadrage bas à 78 %, sécurité (919/919 attaques bloquées, 63/63 normaux acceptés, bloc sécurité identique à la v6 par empreinte), 0 erreur JavaScript. Captures du vrai rendu dans `captures/v7-01…v7-07`.

**Pas testé en vrai live** : Euler avec une vraie clé, les vrais cadeaux, les vraies photos de profil, la fluidité et la voix sur Redmi Pad 2 et iPhone. Avant d'annoncer les effets, fais un live d'essai avec **une rose, puis un cadeau plus gros**, et vérifie qu'un mot écrit dans le vrai chat TikTok est bien compté.

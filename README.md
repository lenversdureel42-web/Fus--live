# Fusée Live — Tapote pour voler !

Jeu interactif pour TikTok LIVE. Les spectateurs tapotent l'écran pour remplir le réservoir d'une fusée. S'ils arrêtent, elle redescend, l'alarme sonne, et elle finit par s'écraser. Le capitaine Nova commente tout à voix haute.

Version : **Fusée Live — version 2**. Deux fichiers seulement : `index.html` (le jeu complet) et `README.md`.

## 1. Mettre en ligne sur GitHub Pages

1. Sur GitHub, crée un dépôt (par exemple `fusee-live`), en **Public**.
2. **Add file → Upload files** : dépose `index.html` et `README.md` à la racine, puis **Commit changes**.
3. **Settings → Pages** : Source « Deploy from a branch », Branch **main**, dossier **/ (root)**, puis **Save**.
4. Attends une ou deux minutes. L'adresse du jeu s'affiche dans cette même page.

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

Titre conseillé : **Tapote, la fusée va tomber !**

Commentaire épinglé conseillé : **Nouveau ? Tapote l'écran pour garder la fusée en l'air, écris 1 ou 2 pour éviter les obstacles !**

## 4. Comment ça marche

- **Tapotages** : chacun ajoute du carburant. Un gros paquet arrivé en retard est versé en douceur.
- **Réserve** : par défaut, sans aucun tapotage, alarme après 50 s, réservoir vide après 67 s, crash après 76 s.
- **Obstacles** : environ un par minute. Le chat écrit 1 ou 2 (ou gauche, droite, un, deux). Une voix par personne, la dernière compte. La trajectoire est piégée environ une fois sur trois, jamais deux fois de suite : −30 % de carburant.
- **Beaucoup de monde** : le réservoir se vide un peu plus vite (jusqu'à 1,8 fois) et chaque tapotage compte un peu moins.
- **Record et total de tapotages** : gardés 6 heures sur l'appareil. Bouton « Nouveau live » pour repartir de zéro.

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

- **Trop facile ou trop dur ?** Section Jeu : « Vitesse de vidage » et « Carburant par tapotage ». Le jeu affiche aussitôt le temps avant alarme et avant crash.
- **Voix** : section Son et commandant, choisis une voix française et teste-la.
- **Tablette qui rame** : section Affichage, qualité « Tablette éco ». En mode Auto, la qualité baisse seule si l'image ralentit.
- **Démo** : active au premier lancement, avec des spectateurs simulés. Tu peux la couper dans Connexion.
- **Tests** : la dernière section permet de tout essayer, y compris le filtre de sécurité.

## 6. Sécurité

- Aucun message du chat n'est affiché, lu ou sous-titré. Seuls comptent les votes, les cadeaux, les tapotages, les abonnements, les arrivées et quelques intentions simples (bonjour, au revoir), avec des réponses toutes faites.
- Un pseudo refusé devient « Astronaute N », sans photo. Le pseudo d'origine n'est pas conservé par le jeu.
- Le filtre est volontairement sévère. Un pseudo innocent peut être remplacé, et les pseudos écrits dans un autre alphabet (arabe, cyrillique…) le sont toujours, car le filtre ne sait pas les vérifier.
- **Aucun filtre n'est exhaustif.** Une insulte inédite ou une nouvelle orthographe peut passer. Garde tes **mots-clés bloqués TikTok** activés et un modérateur si possible.
- **Les photos de profil ne sont pas analysées.** Seul le pseudo décide si la photo s'affiche.
- La liste des mots bloqués est encodée dans `index.html` pour ne pas apparaître en clair. Ce n'est pas un secret : quelqu'un de motivé peut la décoder.

## 7. Limites honnêtes

- Le retard entre un tapotage et son arrivée est réel. La réserve l'absorbe, elle ne le supprime pas.
- La voix dépend de l'appareil. Sans voix française installée, il ne reste que les sous-titres, ou une voix choisie par l'appareil.
- Certaines tablettes n'envoient pas le son du jeu dans le partage d'écran TikTok : vérifie-le avec un second téléphone.
- Les événements disponibles et les limites de connexion dépendent de ton offre Euler.

**Version 2** : audit Plume du zip Claude, trous de sécurité fermés après attaque indépendante. **Testé** dans Chrome sur ordinateur, en 440×956 et 800×1280 : boucle complète, réserve, votes, cadeaux, sécurité, charge, affichage, voix simulée et connexion Euler simulée.

**Pas testé en vrai live** : Euler avec une vraie clé, les vrais cadeaux, les vraies photos de profil, la fluidité et la voix sur Redmi Pad 2 et iPhone. Avant d'annoncer les effets, fais un live d'essai avec **une rose, puis un cadeau plus gros**.

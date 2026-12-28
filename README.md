# Fusée Live — Tapote, la fusée évolue !

Jeu interactif pour TikTok LIVE. La fusée part en ruine. Les spectateurs tapotent pour la faire monter, et elle se transforme, palier après palier, sans fin. Le capitaine Nova commente tout à voix haute.

Version : **Fusée Live — version 8**. Deux fichiers seulement : `index.html` (le jeu complet) et `README.md`.

## 1. Mettre en ligne sur GitHub Pages

1. Ouvre le dépôt du jeu sur GitHub (ou crée-en un, en **Public**).
2. **Add file → Upload files** : dépose `index.html` et `README.md` à la racine en remplaçant les anciens, puis **Commit changes**.
3. **Settings → Pages** : « Deploy from a branch », Branch **main**, dossier **/ (root)**, puis **Save**.
4. Attends une ou deux minutes, recharge la page, et vérifie le badge **v8** en haut.

## 2. Connecter Euler et lancer le live

1. **Réglages → 1. Connexion** : pseudo TikTok sans @, clé Euler. **Fais-le avant de partager ton écran.**
2. Réglages → **Plein écran**. Sur iPhone : Partager, « Sur l'écran d'accueil », puis ouvre le jeu depuis l'icône.
3. Démarre le live TikTok en partage d'écran, appuie sur **Connecter**, puis sur **▶ Lancer la partie**.

- La clé reste sur l'appareil et n'est envoyée qu'à Euler. Ne la mets jamais dans GitHub.
- En cas de coupure : nouvel essai après 15 s, 30 s, puis 60 s, et le carburant est gelé. Clé refusée : le jeu s'arrête et le dit.
- Après un rechargement de la page, appuie de nouveau sur **Connecter**.

Titre conseillé : **Tapote, la fusée évolue !**

Commentaire épinglé conseillé : **Tapote pour faire évoluer la fusée ! Écris 1 ou 2 pour voter, REPARE pour la réparer, BOUCLIER pour la protéger.**

## 3. Ce qui change dans la version 8

### La fusée évolue
- Départ rouillé, cabossé et fumant, puis 12 formes dessinées : Rafistolée, Réparée, Propre, Sportive, Chromée, Dorée, Cristal, Plasma, Royale, Céleste, Légendaire, Infinie. Ensuite, des formes générées sans fin (Forme 13, 14, 15…).
- La prochaine forme est une silhouette noire avec « ? » et la distance restante.
- **Chaque partie repart de la Forme 1 cassée** : évolution, décors et altitude à zéro, après un crash comme le lendemain. **Seul le record est conservé.**
- Réglages → Évolution et abonnés : vitesse Lente, Normale ou Rapide, et un bouton pour repartir de la fusée abîmée.

### Les décors changent
- 12 décors dessinés, du pas de tir aux confins, puis des décors générés sans fin. Le premier change pendant la forme 2, puis un nouveau toutes les 3 formes.

### Le chat sert à quelque chose
- **1 ou 2** : obstacles et choix de route. **1, 2 ou 3** : ailes (moins de pièges), réacteur (plus vite) ou blindage (dégâts divisés par deux), visibles jusqu'à la prochaine évolution.
- **REPARE** : ressoude la coque à plusieurs et ajoute 12 % de carburant. Une fois par personne toutes les 20 s, quand la coque est sous 85 %.
- **BOUCLIER** : charge un bouclier commun qui bloque le prochain piège ou sabotage. Une fois par personne toutes les 25 s.
- Le mot du capitaine est entièrement supprimé.

### À plusieurs, sinon ça redescend
- Sous **TOP TAPOTEURS**, le dernier titre obtenu s'affiche immédiatement avec le pseudo : par exemple « ♥ Alpha Tapote — Fidèle ».
- Juste dessous, **OBJECTIF ÉQUIPE** montre combien de tapoteurs actifs il faut ensemble. Exemple mesuré : 5 spectateurs connus, 1 seul tapoteur = objectif **1/3**, alerte rouge « ÇA REDESCEND ! », consigne « ÇA REDESCEND : 1/3 TAPOTEURS ! ».
- Le carburant se vide plus vite quand davantage de spectateurs sont connus du jeu. À l'inverse, le bonus d'équipe augmente le carburant par tapotage : ×0,65 seul, ×0,95 à 2, ×1,25 à 3, ×1,45 à 4-5, ×1,60 à 6 et plus.
- Quand l'objectif n'est pas atteint et que la fusée ralentit ou perd du carburant, Nova annonce la redescente puis appelle par pseudo jusqu'à 3 spectateurs connus qui ne tapotent pas. Les dons gardent leur priorité vocale.
- Les noms d'abonnés sur la coque sont limités à **3 maximum**. Le 4e abonné remplace le plus ancien des trois.

### Les titres montent sans plafond
- 10 Recrue, 50 Pilote, 150 As du ciel, 400 Légende du vol, 1 000 Commandant, 2 500 Amiral, 5 000 Titan, 10 000 Dieu du ciel, 25 000, 50 000, 100 000, et ainsi de suite.
- Titres spéciaux : Sauveur, Mécanicien, Gardien, Éclaireur, Fidèle, Donateur.
- Le total de chaque joueur est gardé sur l'appareil (500 joueurs au maximum), sous une empreinte, sans son pseudo.

### Cadeaux et abonnés
| Cadeau (réglable) | Effet |
|---|---|
| Rose, petit cadeau | Carburant + réparation |
| Dès 20 pièces | TURBO |
| Dès 100 pièces | Turbo, anti-crash de 20 s, évolution accélérée |
| Cadeau valant exactement 5 pièces | SABOTAGE (35 % au maximum, jamais sous 10 % de carburant) |

- Les cadeaux ne peuvent pas dépasser 15 % d'un palier d'évolution : tapoter reste le moteur, et le classement ne compte que les tapotages.
- Une série de roses compte une seule fois, à la fin. Un cadeau reçu entre deux vols est gardé pour le décollage suivant.
- Objectif d'abonnés réglable (+10 par défaut), visible pendant tout le vol. Nova appelle à s'abonner aux moments forts seulement.
- Récap de fin : record conservé, forme atteinte ce vol, podium avec titres, nouveaux abonnés ; la partie suivante repart de la fusée cassée.

### Les dons passent toujours d'abord
- Ordre de Nova : don, événement majeur, vote, titre, puis arrivée et rappel. Même idée pour les bandeaux.
- Un don n'est jamais supprimé ni coupé. Il attend la fin de la phrase en cours. À partir de 5 dons en attente, ils sont remerciés par groupes de 4, tous cités.

### Autres corrections
- « Retour au jeu » relance la partie, sauf si tu l'avais mise en pause toi-même.
- Le vidage dépend du nombre de spectateurs connus et le rendement des tapotages du nombre de tapoteurs actifs : un seul joueur ne suffit plus quand plusieurs spectateurs regardent.
- **Le record repart de zéro** : les altitudes de la v7 utilisaient une autre échelle.

## 4. Preuves : ce qui a été mesuré

Tests faits dans Chrome sur ordinateur, avec un faux serveur Euler et une voix simulée.

**Durée d'un palier en vitesse Lente**, vol sans crash, en minutes :

| Tapoteurs simulés | Forme 2 | puis 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| 3 calmes (1 tapotage/s chacun) | 4,3 | 6,7 | 10,1 | 13,6 | 17,1 | 20,6 | 24,0 |
| 5 actifs (2,4/s chacun) | 2,9 | 5,7 | 8,6 | 11,6 | 14,6 | 17,6 | 20,6 |
| 40 actifs (2,4/s chacun) | 2,4 | 8,5 | 12,9 | 17,3 | 21,6 | 26,0 | 30,4 |

**40 spectateurs pendant 5 minutes**, en 800×1280, avec un don toutes les 2,7 s en moyenne et des rafales de 9 :

| Mesure | Résultat |
|---|---|
| Tapotages envoyés / comptés | 37 672 / 37 672 |
| Dons reçus / dits par Nova / affichés | 109 / 109 / 109 |
| Dons coupés, pseudos de donateurs oubliés | 0 |
| Attente avant le merci vocal | 4,7 s en médiane, 16,7 s au pire (rafale de 9) |
| Votes, abonnés, arrivées simulés | 480, 20, 211 |
| Images par seconde | 59 en moyenne, 48 au minimum |
| Particules / pseudos flottants au maximum | 90 / 12 |
| Mémoire | stable |
| Erreurs JavaScript, recouvrements | 0 |

**Autres contrôles**
1. Évolution : départ abîmé, silhouette, transformation ; après crash, la partie suivante repart Forme 1 cassée, évolution à zéro, record conservé. 5 000 formes générées (13 à 5012), toutes différentes.
2. Décors : 12 dessinés, un toutes les 3 formes, bandeau dans sa propre zone.
3. Mot du capitaine : aucune trace dans le code ni à l'écran.
4. Chat : 52/52 messages bien compris (votes, REPARE, BOUCLIER, pièges comme « prépare » ou « boucles »), anti-spam respecté.
5. Pseudo bloqué : ni tapotage, ni vote, ni REPARE, ni cadeau, ni abonnement comptés.
6. Don pendant une évolution, 9 titres et 5 arrivées : le don passe en premier après la phrase en cours, puis l'évolution, puis « 9 nouveaux Pilotes », puis les arrivées.
7. Affichage : aucun recouvrement ni texte coupé en 440×956, 393×852 et 800×1280, bas libre sous 78 %.
8. Sécurité : bloc de la v7 identique au caractère près. **919/919 attaques bloquées, 63/63 normaux acceptés**, MEHDI en lettres encadrées affiché « MEHDI ».
9. Correction équipe testée dans Chromium en 440×956, 393×852 et 800×1280, 0 erreur JavaScript, 0 recouvrement : 5 spectateurs connus et 1 tapoteur donnent objectif 1/3, vidage 2,204 %/s aux réglages par défaut, bonus solo ×0,65, alerte de redescente, appel Nova de 3 pseudos inactifs ; à 3 tapoteurs, bonus ×1,25. Quatre abonnements successifs laissent exactement les 3 derniers noms sur la coque.

## 5. Sécurité

- Aucun message du chat n'est affiché, lu ou sous-titré.
- Un pseudo refusé n'a ni nom, ni photo, ni action. Ses cadeaux ne déclenchent rien non plus.
- Un pseudo non bloqué mais illisible devient « Astronaute N » et peut jouer.
- **Aucun filtre n'est exhaustif.** Il peut laisser passer une nouvelle orthographe, ou refuser un pseudo innocent. Garde tes **mots-clés bloqués TikTok** et un modérateur si possible.
- Les photos de profil ne sont pas analysées : seul le pseudo décide.

## 6. Limites honnêtes

**Pas testé** : le vrai live, une vraie clé Euler, les vrais cadeaux, la voix entendue, la fluidité, la chauffe et l'autonomie de la vraie Redmi Pad 2.

- Un don attend la fin de la phrase en cours. Elle dure souvent 2 à 3 s, parfois plus si elle cite plusieurs pseudos.
- Si les dons s'enchaînent sans arrêt, Nova peut sauter des titres, des arrivées, et parfois l'annonce vocale d'un événement majeur. Les titres et événements majeurs passent alors surtout en bandeau.
- Seul le record est gardé dans le navigateur. Vider ses données, changer d'appareil ou d'adresse le fait perdre. L'évolution repart à zéro à chaque partie.
- La démo n'enregistre rien. Hors démo, les boutons de la section Tests coupent l'enregistrement jusqu'à la prochaine connexion ou au rechargement.
- Le retard des tapotages est absorbé par la réserve, pas supprimé.
- Avant d'annoncer les effets, fais un live d'essai avec une rose, puis un cadeau de 50 pièces ou plus.

## Rééquilibrage v8 (28 décembre)
- Paliers d'évolution en racine carrée : lente mais atteignable. Forme 1 ≈ 2 min de bonne montée, forme 12 ≈ 7 min, forme 40 ≈ 11 min et palier suivant ≈ 51 km (avant : des millions/milliards de km au niveau 40). Vitesse douce : 18 m/s au départ, ≈ 88 m/s à la forme 40.
- Affichage aéré : panneaux latéraux plus étroits et translucides, centre élargi, fusée plus fine (style adulte : métal sombre, coques pointues, hublot réduit), pseudos flottants sur les côtés.
- Réglages : panneau partiel translucide (environ 60 % de la hauteur, fond flouté), le jeu reste visible dessous et derrière ; le contenu défile dans le panneau.
- Tests Chromium 440×956 et 800×1280 : 0 erreur JS, sécurité 919/919 attaques bloquées, 63/63 normaux. Non testé en vrai live/Euler/cadeaux ni sur Redmi Pad 2 physique.

## Correctif audit général (28 décembre, après le live de 14 h 25)
- **Roses réelles** : une série de roses compte une fois à la fin, mais **3 roses envoyées séparément par le même pseudo comptent 3 fois**, même sans `groupId` (avant : la 2e et la 3e pouvaient être ignorées). Formats Euler variés acceptés : `giftDetails`, `extendedGiftInfo`, champs à plat, `snake_case` (`repeat_count`, `repeat_end`, `group_id`, `diamond_count`). Fin de série dupliquée ignorée ; si le silence a soldé une série et que la fin arrive ensuite, seul le delta manquant est appliqué.
- **Une rose ne sabote jamais** : même si le réglage sabotage vaut 1 par accident, un cadeau de 1 pièce reste un petit cadeau ; un turbo ne devient pas un sabotage par sa valeur. Le sabotage explicite (écrire « sabotage » puis offrir) reste possible.
- **Carburant** : le plafond cadeaux atteint donne 0, jamais un retrait ; la réserve en attente est bornée et ne peut plus devenir négative ni infinie.
- **Rafales** : 60 roses + 3 000 tapotages + commentaires/abonnés/arrivées traités sans gel ; bandeaux de remerciement regroupés par 6 pseudos, Nova regroupe jusqu'à 8 pseudos quand la file est longue, tous cités ; sons plafonnés pour ne pas saturer la tablette.
- **Robustesse** : réglages ou données locales corrompus assainis au chargement (avant : une valeur texte pouvait empêcher le jeu de démarrer) ; messages Euler malformés ignorés proprement, aucun « object Object » affiché ou prononcé ; une erreur isolée dans une partie de la boucle ne gèle plus tout le jeu.
- **Affichage** : sur tablette, le Top 5 est entier (avant : le 5e était coupé), la distance de la prochaine évolution n'est plus tronquée, l'équipage montre 3 noms, les sous-titres de rafale rétrécissent au lieu de déborder.
- **Tests Chromium** : 30/30 (roses combo/séparées/variantes, doublons, delta, sabotage, plafond, rafale 60 roses, malformés, réglages corrompus, affichages 440×956, 393×852, 800×1280, 1280×800, 360×640, phases accueil/compte à rebours/crash/relance, mots 52/52, sécurité **919/919** et 63/63, bloc Safety inchangé au caractère près). Captures `v8-fix-01` à `v8-fix-04` dans `captures/`.
- **Limite honnête** : pas encore retesté en vrai live avec de vraies roses ni sur la Redmi Pad 2 physique ; à valider au prochain live avec une rose, puis trois roses séparées.

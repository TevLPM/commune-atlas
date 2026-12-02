# Commune Atlas : sans installation

Décompressez cette archive, puis double-cliquez sur `Commune-Atlas-Intermediaire.html`. Ouvrez-le dans Edge, Chrome ou Firefox récent : aucun Python, serveur, terminal ou droit administrateur n’est nécessaire.

## Garder votre collection

- **Barre de statut** : le jeu indique en haut si la sauvegarde du navigateur est active ou indisponible.
- **Copie de secours** : menu « ••• », puis « Exporter en JSON ». Conservez le fichier téléchargé pour restaurer la partie avec « Choisir une sauvegarde JSON ».
- **Même emplacement** : gardez le HTML au même endroit et utilisez le même navigateur/profil. Évitez la navigation privée ; exportez avant de déplacer le fichier ou d’effacer les données du navigateur.
- **Ordinateur géré** : si le stockage est bloqué, le jeu reste utilisable mais votre export JSON est indispensable avant fermeture. Le jeu ne contourne pas les politiques de l’ordinateur.

Le stockage d’un fichier ouvert par double-clic dépend du navigateur, comme le précise la [documentation MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage). Un export JSON régulier est recommandé même lorsque la sauvegarde automatique semble fonctionner.

## Retrouver votre ancienne partie

Avant de remplacer le précédent HTML, exportez sa collection depuis « ••• » et gardez ce JSON en secours. Ouvrez le nouveau fichier, puis importez ce JSON si la partie n’est pas automatiquement retrouvée au même emplacement.

Les anciennes sauvegardes V1, V2 et V3 sont reconnues : tous les exemplaires d’une commune rejoignent automatiquement sa rareté démographique fixe, sans perte de cartes ni de succès.

## L’illustration d’accueil

Le nouveau fond est une reproduction d’un vrai tableau : « Saint-Cirq-Lapopie », d’Henri Martin. La reproduction est fournie en CC0 par [Paris Musées / Petit Palais](https://www.parismuseescollections.paris.fr/fr/petit-palais/oeuvres/saint-cirq-lapopie), avec son crédit intégré au jeu et détaillé dans `NOTICE_IMAGE.md` ; ce n’est plus une image générée par IA.

## Ce que contient le fichier

Le catalogue, les silhouettes des communes, la carte des découvertes, les populations, les polices, l’image et le jeu sont intégrés au HTML. Vous pouvez jouer hors connexion ; les liens de provenance n’ouvrent Internet que si vous choisissez de les suivre.

## Nouveautés de cette édition (Édition Population)

- **Rareté fixe par ordre croissant de population** : plus de sept raretés par commune — les 34 958 communes sont classées par population croissante et réparties selon la même distribution en pourcentage que les probabilités de tirage :
  - **Commune** (50 %) : 17 479 communes (0 à 461 hab.)
  - **Peu commune** (25 %) : 8 739 communes (461 à 1 181 hab.)
  - **Rare** (14 %) : 4 894 communes (1 181 à 2 971 hab.)
  - **Super rare** (7 %) : 2 447 communes (2 972 à 7 829 hab.)
  - **Super super rare** (3 %) : 1 049 communes (7 830 à 26 211 hab.)
  - **Épique** (0,9 %) : 315 communes (26 214 à 116 357 hab.)
  - **Légendaire** (0,1 %) : 35 grandes villes (117 662 à 2 103 778 hab., de Rouen à Paris)
- **Cartes épurées sans drapeaux départementaux** : la silhouette géographique de la commune ressort sur un fond net teinté par sa rareté.
- **Sauvegarde séparée** : cette édition utilise sa propre clé de sauvegarde dans le navigateur afin de ne pas écraser l’édition classique à sept raretés par commune si vous conservez les deux fichiers. Les sauvegardes JSON antérieures restent importables (tous les exemplaires d’une commune rejoignent sa rareté démographique).
- **Personnalisation esthétique directe dans le HTML** : ouvrez `Commune-Atlas-Intermediaire.html` dans un éditeur de texte (Bloc-notes, Notepad++, VS Code) et cherchez `PERSONNALISATION ESTHÉTIQUE` tout en haut du fichier pour modifier les couleurs, les raretés, les polices ou le rendu des cartes.
- **Évolution exponentielle des communes** : chaque commune commence au niveau 1 (`Nv. 1`) et évolue grâce à vos doublons : 1 doublon supplémentaire pour le niveau 2 (2 exemplaires cumulés), 2 de plus pour le niveau 3 (4 cumulés), 4 de plus pour le niveau 4 (8 cumulés), et ainsi de suite en doublant à chaque palier. Chaque palier coûte aussi des pièces : ×1, ×3, ×8 puis ×20 le prix de vente d’un exemplaire classique. Une carte chromatique peut fusionner avec des classiques et reste conservée. Le badge de niveau suit un dégradé de couleurs de 1 à 5. Faites évoluer vos communes à l’unité depuis leur fiche ou d’un coup avec « Faire évoluer » dans « Ma collection ». Les niveaux acquis sont définitifs et vos doublons investis restent comptabilisés pour les succès.
- **Carte départementale épurée** : dans « L’atlas », dès que vous sélectionnez un département, le contour départemental s’efface pour laisser apparaître uniquement les polygones des communes, sans double contour discordant.
- **Nouveautés de décembre** : quêtes du jour (onglet Succès, 70 à 100 pièces chacune) avec énergies bonus, tickets de combat gagnés en ouvrant des paquets (un départ en expédition coûte 1 ticket), butin du deck affronté, bonus des communes insulaires, recherche par numéro de département exacte dans l’éditeur de deck et deck sélectionné mémorisé au rechargement.
- **Recharge toutes les 3 minutes** : +1 énergie toutes les 3 minutes, jusqu’à 10 énergies de réserve ; les énergies bonus (quêtes et succès, de 2 à 10 par succès) s’y ajoutent.
- **Tout ouvrir** : un bouton ouvre d’un coup tous les paquets disponibles (50 au maximum) et regroupe les cartes tirées.
- **Boutique personnelle** : chaque partie a sa propre sélection de cartes, différente de celle de vos camarades.
- **Expéditions** : enregistrez jusqu’à huit decks de cinq communes, repérez un parcours et affrontez cinq adversaires. Il faut battre deux statistiques à chaque duel ; en Expert, l’adversaire en impose une. Les statistiques de base vont de 1 à 25, avec un total fixe selon la rareté, et peuvent dépasser 25 après évolution. Chaque légendaire a une capacité passive (liste dans LISEZ-MOI.md et dans les règles du jeu). Les gains (pièces et cartes) dépendent du palier atteint. Les decks et le parcours sont inclus dans l’export de sauvegarde.
- **Préfixes et suffixes communs** : deux communes du deck qui partagent un préfixe (Saint-, Mont-, Ker-…) ou un suffixe (-y, -ville, -heim…) gagnent chacune +1 à une statistique. L’éditeur de deck indique les groupes actifs ; la liste complète se trouve dans « Règles et récompenses » et dans `LISEZ-MOI.md`.
- **Classement Elo (Expert)** : une cote qui démarre à 1000 évolue à chaque duel Expert, avec des paliers de Hameau à Capitale. Se retirer compte comme une défaite. Pour vous mesurer à vos amis, échangez votre code de profil depuis le panneau « Cote Elo » de l’onglet Expéditions : il n’y a pas de serveur, donc pas de classement mondial. Vos anciennes sauvegardes restent valables.
- **Deck et apparence** : force du deck affichée dans l’éditeur, classeur en tableau triable (département, Puissance, Rempart, Agilité, total) et habillage plus ludique (boutons en relief, tableau de bord des expéditions). Les couleurs de cet habillage se trouvent à la fin de `style.css`, dans le bloc « ÉDITION JEU » (inutile de toucher au HTML : le fichier autonome reprend la même feuille de style).
- **Vente groupée des doublons** : bouton « Vendre les doublons » dans « Ma collection » et « La boutique » pour vendre d’un coup tous les exemplaires en surnombre d’une même commune et d’une même rareté, avec récapitulatif par rareté avant confirmation et maintien sur la page courante lors de toute vente.
- **Départements par ordre numérique** : le menu et le tri par département suivent désormais l’ordre numérique officiel (`01` à `19`, `2A`, `2B`, `21` à `95`, puis `971` à `988`).
- **Boutique de douze cartes** : nouvelle sélection à midi et minuit, heure de Paris, sans connexion. Un achat par offre et par rotation ; recharger ne renouvelle pas les cartes.
- **Vendre et acheter** : ouvrez une fiche de votre classeur et choisissez « Vendre cette variante ». La dernière copie est protégée par défaut, la quantité et le prix sont confirmés avant la vente. Les pièces sont fictives ; aucun paiement réel.
- **Valeurs selon la rareté** : vente classique de 1 / 3 / 8 / 20 / 60 / 180 / 600 pièces ; achat quatre fois plus cher. Chromatique : prix multiplié par dix. Légendaire en boutique : 1 % par emplacement, sans garantie parmi douze offres ; paquets inchangés.
- **Révélations simplifiées** : effet de base (halo, balayage et huit éclats) uniquement sur Super super rare et épique ; uniquement le nouvel effet doré sur légendaire. Plus de célébration de rareté sur rare et super rare. Le prisme indépendant des chromatiques et la réduction des animations du système sont conservés.
- **Classeur regroupé** : une seule carte par commune, à la meilleure rareté correspondant aux filtres, avec × pour le total correspondant. Un clic ouvre toujours le détail de toutes les raretés et variantes ; aucune carte n’est supprimée.
- **Revoir le dernier paquet** : les dix cartes sont directement retournées, sans rejouer les effets ni consommer d’énergie.
- **Accueil épuré** : la phrase superposée à la peinture est retirée ; la reproduction et son crédit sont conservés.
- **Succès conservés** : vendre ne fait pas perdre les succès ni leur meilleure progression. L’atlas montre les communes encore possédées. Après votre premier échange, utilisez cette série 05 ou une version plus récente pour rouvrir votre JSON.
- **Paquet au survol** : simple inclinaison, sans déplacement de son centre.
- **Dix cartes triées** : rareté croissante dans chaque paquet ; la plus rare se trouve en dernière position, en bas à droite.
- **Populations corrigées** : les fiches de communes déléguées ne remplacent plus celles des communes actuelles.
- **52 succès** : nouvel onglet avec objectifs, progression, catégories, recherche et filtres acquis/à débloquer. Vos cartes existantes comptent ; les combinaisons de paquets ne sont récupérées que si elles sont vérifiables.
- **Ouverture en série** : dix paquets avec moins de dix minutes entre deux ouvertures. Revoir un paquet ne compte pas ; le meilleur enchaînement est conservé.
- **Conditions précises** : « Unique » demande exactement 111, 222… ou 999 habitants. « Grande superficie » utilise une estimation depuis les contours simplifiés ; « Completionist » couvre les 101 départements et « Cartographe » toutes les communes du catalogue.
- **Carte des découvertes** : ouvrez « L’atlas », choisissez un territoire, puis cliquez sur un département pour afficher ses communes. Le filtre « Variantes » permet de voir toutes les cartes, les classiques uniquement ou les chromatiques uniquement. La couleur correspond à la meilleure rareté de cette variante, ou à la rareté choisie ; les chromatiques sont hachurées. La recherche filtre la vue affichée, sans menu de localisation.
- **Couleurs des cartes** : le fond et la bordure rendent la rareté plus visible. Les chromatiques gardent leur effet irisé, sans le libellé superposé « CHROMATIQUE ».
- **Tris du classeur** : population, rareté, quantité totale par commune et nom, dans les deux sens. Les quantités additionnent toutes les raretés et variantes ; les populations absentes restent en dernier.
- **Pagination** : `<<` et `>>` vont à la première ou dernière page des résultats filtrés.

La carte utilise des contours officiels simplifiés pour l’affichage, pas un fond cadastral. Les populations proviennent du [référentiel Etalab 2026](https://github.com/datagouv/decoupage-administratif), avec des millésimes démographiques variables : il ne s’agit pas d’un recensement 2026.

Le guide `LISEZ-MOI.md` détaille les règles, le catalogue et les sources. Ses instructions Python concernent uniquement une ancienne méthode facultative, pas ce fichier autonome.

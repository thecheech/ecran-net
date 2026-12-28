---
name: ecran-net
description: Rend les interfaces plus nettes et empêche le superflu de revenir. À utiliser pour construire, concevoir, restyler, relire ou nettoyer toute interface (pages, composants, formulaires, tableaux, graphiques, textes d'UI), ou lorsqu'on demande un écran net, d'épurer, de deslop, ou de nettoyer un écran.
---

# Écran net

Appliquer ces règles à toute interface construite ou modifiée. Pour nettoyer un écran existant : le confronter à chaque section, corriger chaque écart, puis supprimer encore.

Si les règles de design du projet contredisent celles-ci, suivre celles du projet.

## Processus

- Pour une refonte importante, dessiner environ 3 options structurellement différentes dans un outil de design (Paper, Figma, Subframe) s'il y en a un, puis attendre un choix avant de coder.
- Si un MCP de design ou de recherche produit est installé, s'en servir pour inspecter le produit existant et des écrans comparables avant de modifier l'interface.
- Avant de montrer un écran : le critiquer, puis supprimer encore.
- En retirant de l'UI, supprimer aussi le câblage devenu inutile et le code mort.

## Texte

- Supprimer tout texte dont l'utilisateur n'a pas besoin pour décider ou agir. Les sous-libellés qui reformulent le libellé sont le cas le plus fréquent.
- Employer les mots des clients, avec un seul terme par concept sur toutes les surfaces. Garder les détails du code et le jargon technique hors de l'UI, sauf si ce jargon fait partie du produit.
- Chaque fait n'apparaît qu'une fois par page.
- Un champ de formulaire a un seul libellé visible. Une seconde ligne sous le champ est réservée au message d'erreur.
- Les explications utiles mais secondaires vont dans une infobulle, jamais en sous-libellé ni en pavé de texte sur la page.
- Écrire un texte simple et littéral. Pas de slogan, de titre « mignon », ni de tournure « X, pas Y ».
- Un bouton nomme l'action exacte (« Créer le projet »). Éviter les libellés génériques comme « Envoyer » ou « Soumettre ».
- Pas de surtitre au-dessus d'un titre, pas de numérotation avec zéro initial (« 01 », « 02 »), pas de tout en capitales.
- Ne jamais coller des mots avec un séparateur (`mot · mot`, `a | b`). Séparer par l'espacement, des colonnes ou une liste, selon le contenu.
- Pas de caractères décoratifs ou inhabituels (`¶`, `§`) dans les titres ou les listes.
- Ne pas inventer de métriques ou de stats de remplissage (« 6 545+ clients satisfaits », « 7× plus rapide »). Afficher des données réelles ou l'UI réelle du produit.

## Moins d'interface

- Rester aussi minimal que raisonnable. Une page doit rester lisible, sans surcharge visuelle.
- Supprimer les données à faible valeur : compteurs ou horodatages inutiles, tuiles KPI, barres de répartition, sauf si l'utilisateur peut agir dessus.
- Utiliser le moins de bordures possible, et ne jamais les imbriquer.
- Pas de bordure gauche colorée comme accent.
- Un badge signale uniquement une exception que l'utilisateur doit remarquer. Jamais pour le cas par défaut, ni pour une métadonnée ordinaire.
- La couleur sert uniquement à porter un sens. Construire la hiérarchie d'abord avec la taille et la graisse du texte.
- Un seul bouton primaire plein par vue.
- Aucun halo, dégradé, point clignotant ou icône décorative.
- Pas d'icône étincelle (`IconSparkles` ou équivalent). Choisir une icône qui correspond au sens.
- Pas d'emoji (💸, 🔥, ⚙️) comme icône d'UI ou de navigation. Utiliser un jeu d'icônes cohérent.
- Masquer une section qui ne s'applique pas au contexte.
- Afficher un état vide avec CTA seulement si l'utilisateur peut ajouter les données manquantes. Laisser l'état vide s'il sert à faire découvrir une fonctionnalité ou à proposer une offre.
- Un état vide dit ce que l'utilisateur obtiendra de la fonctionnalité.
- L'UI d'upsell, de cross-sell et de promotion peut utiliser la couleur, répéter un CTA, et s'afficher avant que l'utilisateur puisse agir. Ne pas masquer les fonctionnalités verrouillées.

## Mise en page

- Appliquer le principe de proximité : les éléments liés sont proches, et des écarts plus grands entre les groupes créent les pauses visuelles.
- Placer chaque contrôle à côté de l'élément qu'il modifie.
- Donner à chaque vue un élément dominant.
- Garder le contenu principal visible sans défilement sur un portable 14 pouces, et vérifier aussi une largeur étroite.
- Utiliser le conteneur de page partagé du projet s'il en a un. À l'intérieur, occuper la largeur disponible avant de passer à la ligne ou de tronquer, et ne pas ajouter de largeur max supplémentaire au texte. Les formulaires courts et les cartes isolées peuvent plafonner leur largeur.
- Mettre le padding sur le parent, pas sur chaque enfant.
- Choisir un seul alignement par section.
- Aligner les éléments exactement, et donner la même taille aux contrôles frères.
- Sur les listes et conteneurs internes, masquer la barre de défilement OS par défaut ou la remplacer par le style du projet.
- Aucun décalage de mise en page : réserver l'espace des états de chargement, de survol et de sélection, et ne jamais changer la graisse du texte à la sélection.

## Comportement

- Rendre toute la ligne cliquable, avec un indice visible avant le survol (chevron, soulignement, curseur, ou équivalent).
- Sur une vue dense, montrer d'abord le résumé. Plafonner les longues listes avec « Afficher plus ».
- Un seul squelette de chargement, calqué sur la mise en page finale. Ne pas enchaîner les squelettes, et ne pas faire clignoter un état vide pendant le chargement.
- Ne jamais imbriquer des modales. Trouver ou proposer un autre mécanisme.
- Garder les onglets et les filtres dans l'URL, pour que les vues soient partageables et survivent à un rechargement.

## Cohérence

- Réutiliser le composant existant, et appliquer chaque changement à toutes les pages sœurs.
- Garder les pages simples, avec un ancrage visuel fort (métrique clé, tableau principal, capture du produit).
- Afficher les logos à la place des mots dès que possible pour les marques, dépendances et intégrations.
- Réserver le monospace au texte machine littéral (code, commandes, identifiants). Les options de listes déroulantes et de menus utilisent la police du corps.
- Tracer les graphiques avec des lignes droites et des marques carrées. Toujours afficher les points isolés.

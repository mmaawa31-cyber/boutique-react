# Boutique React

Une mini-boutique en React et TypeScript : catalogue, recherche, filtre par catégorie et panier.

## Lancer le projet

    npm install
    npm run dev

## Comparaison des deux ateliers

**Combien de fois fallait-il réafficher ?**
Dans l'atelier 1 : 10 appels directs (7 à afficherPanier() et 3 à afficherCatalogue()), plus 2 écouteurs d'événements qui appelaient afficherCatalogue. Dans l'atelier 2 : aucun, React réaffiche quand l'état change.

**Quels fichiers sont identiques ?**
types.ts, catalogue.ts, outils.ts et panier.ts, car ils contiennent des données et des calculs sans toucher à la page.

**Un avantage et une difficulté**
Avantage : l'écran se met à jour tout seul.
Difficulté : comprendre les composants et les props.
# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Priorité : Renaud et ses proches ; ensuite, toute personne qui arrive par un lien. L'application doit se comprendre sans explication de la part de Renaud.

Des joueurs du datapack More Mob Heads qui suivent les têtes déjà obtenues.

## Product Purpose

Une checklist des têtes de mobs avec taux de drop, lieux et objets d'accouplement.

## Positioning

Les taux sans et avec Looting III, le lieu et le suivi de collection réunis au même endroit.

## Operating Context

Consultée pendant le jeu pour savoir quoi chasser et où.

## Capabilities and Constraints

- Filtre multi-termes, nom exact, vues obtenues / manquantes, tri par colonne ; cases mémorisées dans le navigateur.
- Site statique sur GitHub Pages, modules ES ; données dans `data/heads.json`, seule source des lignes.
- Les « (?) » des données sont des incertitudes à conserver. Non affilié à Mojang ni à Vanilla Tweaks.

## Brand Commitments

- Nom : More Mob Heads – checklist des têtes (dépôt `MoreMobsHeadsChecklist`).
- Fait partie d'une seule famille douzeEnsemble, reconnaissable d'un produit à l'autre.
- La référence est l'identité actuelle du site douzeensemble.fr (dépôt `Website`) : monogramme, orange de marque, police Bricolage Grotesque auto-hébergée. L'application s'aligne dessus au fil des chantiers ; son apparence actuelle n'est pas forcément conforme.
- Interface en français.

## Evidence on Hand

- Captures dans `Website/realisations/moremobsheadschecklist/`, page de présentation sur douzeensemble.fr.
- Aucun témoignage, chiffre d'usage ou retour utilisateur disponible : ne pas en inventer.

## Product Principles

1. Trouver ce qui manque en quelques secondes.
2. Données fidèles au datapack, incertitudes visibles.
3. Cocher ne fait pas perdre sa place dans le tableau.
4. Rien à installer ni à créer.

## Accessibility & Inclusion

Cible : WCAG 2.2 AA. axe-core tourne dans les tests e2e.

Thème Auto / Clair / Sombre et réglages d'accessibilité (texte plus grand, contraste, animations réduites). Le tableau reste un vrai tableau. Écarts connus : `doc/accessibilite.md`.

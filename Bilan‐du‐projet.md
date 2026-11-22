# Bilan du projet

> Catégorie : [Tests et validations](https://github.com/ranasib27-dot/TP3_Wiki_Projet/wiki/Categorie%E2%80%90Tests)

## Ce qui a été réalisé
- Un Wiki complet pour le projet « Système d'alerte IoT pour la détection de fumée », avec une page d'accueil (présentation, objectifs, architecture, équipe), une infobox et un sommaire.
- Un modèle de page (Template Module) utilisé pour décrire les trois modules techniques : capteur et acquisition, communication IoT, interface utilisateur.
- Des pages de catégories (Modules, Documentation, Tests) pour classer les contenus.
- Des pages de documentation : cahier des charges, schémas électriques, code source.
- Une page de scénarios de test, une page de discussion pour valider les modules, une carte de navigation et une barre latérale.

## Organisation de l'équipe
| Membre | Contributions principales |
|---|---|
| Sib Rana | Page d'accueil, infobox et sommaire, modèle de page, catégories, documentation, carte de navigation, barre latérale, page de discussion |
| Dadoua Douaa | Pages des trois modules, scénarios de test, page de résultats, bilan, corrections après discussion |

Le suivi des contributions de chacune est visible dans l'historique des pages (onglet Revisions) : auteur, date et message de chaque modification.

## Validation des changements
Les trois modules ont été relus dans la page « Discussion Modules » : chaque commentaire a donné lieu à une correction dans la page concernée, puis à une décision de validation.

## Difficultés rencontrées
- **Fonctionnalités MediaWiki absentes du Wiki GitHub.** Le Wiki GitHub utilise le Markdown : il n'a pas de vrais modèles, de catégories, d'infobox ni de sommaire automatique. Nous les avons remplacés par une page modèle à copier, des pages de catégories, un tableau Markdown et un sommaire à liens d'ancrage.
- **Liens internes cassés.** Quand le titre d'une page contient un tiret, GitHub le remplace par un caractère spécial dans l'adresse. Les liens écrits avec un tiret normal ne trouvaient donc pas la page. Nous avons contourné le problème dans la barre latérale en utilisant les adresses complètes. Une solution plus propre est d'utiliser des espaces dans les titres.
- **Travail à distance.** Il a fallu se coordonner pour ne pas modifier la même page en même temps, et vérifier que les titres de pages correspondaient exactement aux liens.
- **Tests non réalisés.** Le prototype physique n'a pas été monté dans le cadre de ce TP, centré sur la documentation. Les scénarios de test sont décrits mais n'ont pas été exécutés : aucun résultat n'est annoncé.

## Ce que nous avons appris
- Structurer une documentation technique avec des modules, des catégories et une navigation claire.
- Valider un travail collaboratif par une page de discussion, et le tracer grâce à l'historique.
- Les limites du Wiki GitHub par rapport à MediaWiki, et comment les contourner.

## Améliorations possibles
- Réaliser le prototype (capteur MQ-2 et Arduino ou ESP32), puis exécuter les scénarios T1 à T4 et reporter les résultats et captures.
- Renommer les pages avec des espaces dans les titres pour que tous les liens internes fonctionnent.
- Ajouter des schémas et des photos du montage dans les pages de documentation.
- Lier les pages du Wiki aux commits GitHub du code source.
Voir aussi : [Module 1](Module-1-Capteur-et-acquisition) | [Module 2](Module-2-Communication-IoT) | [Module 3](Module-3-Interface-utilisateur)
[Retour à l'accueil](Home)
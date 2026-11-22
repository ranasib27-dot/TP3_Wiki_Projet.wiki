# Module 3 : Interface utilisateur

> Catégorie : [Modules techniques](Categorie-Modules)

## Informations générales
| Champ | Valeur |
|---|---|
| Responsable | Dadoua Douaa |
| Statut | À faire |
| Version | 0.1 |
| Dernière mise à jour | (date du jour) |

## Description
Ce module affiche les mesures et les alertes à l'utilisateur dans une interface web ou mobile, et envoie une notification ou un e-mail quand la fumée est détectée. Les événements sont enregistrés dans une base de données.

## Composants et technologies
 - Outil d'affichage retenu : page web simple
- Chemin des données : message MQTT (module 2) → base de données → affichage de l'alerte

## Entrées et sorties
- Entrées : messages MQTT du module 2
- Sorties : affichage des alertes, notification ou e-mail, historique enregistré

## Tests associés
- [Scénarios de test](Scenarios-de-test)

## Problèmes connus
- Choix de l'outil d'affichage à valider avec l'équipe

[Retour à l'accueil](Home)
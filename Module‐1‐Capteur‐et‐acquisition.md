

# Module 1 : Capteur et acquisition

> Catégorie : [Modules techniques](Categorie-Modules)

## Informations générales
| Champ | Valeur |
|---|---|
| Responsable | Dadoua Douaa |
| Statut | En cours |
| Version | 0.1 |
| Dernière mise à jour | (mets la date du jour) |

## Description
Ce module détecte la fumée avec un capteur MQ-2 relié à un microcontrôleur (Arduino ou ESP32). Il lit la valeur analogique du capteur et la compare à un seuil d'alerte.

## Composants et technologies
- Capteur de fumée MQ-2
- Microcontrôleur Arduino ou ESP32
- Résistances, câbles, breadboard

## Entrées et sorties
- Entrées : concentration de fumée mesurée par le MQ-2 (signal analogique)
- Sorties : valeur numérique de la mesure et état « alerte / normal »

## Remarques techniques
- Le MQ-2 a besoin d'un temps de préchauffage avant de donner des mesures stables.
- Si on utilise un ESP32 (logique 3,3 V), il faut vérifier que le signal analogique du capteur ne dépasse pas la tension tolérée par l'entrée.

## Tests associés
- [Scénarios de test](Scenarios-de-test)

## Problèmes connus
- Calibration du seuil à ajuster selon l'environnement

[Retour à l'accueil](Home)
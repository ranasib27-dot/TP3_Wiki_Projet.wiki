# Cahier des charges

> Catégorie : [Documentation](Categorie-Documentation)

## Contexte
Détecter la fumée dans une pièce et alerter l'utilisateur à distance.

## Exigences fonctionnelles
| N° | Exigence |
|---|---|
| F1 | Le système mesure en continu la concentration de fumée |
| F2 | Une alerte est déclenchée quand le seuil est dépassé |
| F3 | Les mesures sont envoyées au serveur via le réseau |
| F4 | L'utilisateur visualise les alertes dans une interface web ou mobile |
| F5 | Chaque événement est enregistré dans une base de données |

## Contraintes
- Matériel : capteur MQ-2 et Arduino ou ESP32
- Communication : Wi-Fi et MQTT
- Documentation tenue à jour dans ce Wiki

## Livrables
Prototype fonctionnel, code source, schémas, rapport de tests, Wiki.

Voir aussi : [Modules techniques](Categorie-Modules) | [Schémas électriques](Schemas-electriques) | [Retour à l'accueil](Home)
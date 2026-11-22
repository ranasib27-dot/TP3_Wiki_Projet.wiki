# Module 2 : Communication IoT

> Catégorie : [Modules techniques](Categorie-Modules)

## Informations générales
| Champ | Valeur |
|---|---|
| Responsable | Dadoua Douaa |
| Statut | En cours |
| Version | 0.1 |
| Dernière mise à jour | (date du jour) |

## Description
Ce module transmet les mesures du microcontrôleur vers le serveur via Wi-Fi, avec le protocole MQTT : le microcontrôleur publie les mesures et le serveur s'abonne pour les recevoir.

## Composants et technologies
- Wi-Fi (ESP32 ou module Wi-Fi)
- Protocole MQTT et broker (par exemple Mosquitto)

## Entrées et sorties
- Entrées : mesure et état d'alerte du module 1
- Sorties : message MQTT publié sur un topic, par exemple maison/salon/fumee

## Tests associés
- [Scénarios de test](Scenarios-de-test)

## Problèmes connus
- Gestion de la reconnexion en cas de coupure Wi-Fi

[Retour à l'accueil](Home)

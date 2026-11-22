# Système d'alerte IoT pour la détection de fumée
### Fiche du projet
| | |
|---|---|
| **Projet** | Système d'alerte IoT pour la détection de fumée |
| **Domaine** | Internet des objets (IoT) |
| **Matériel** | Capteur MQ-2, Arduino / ESP32 |
| **Communication** | Wi-Fi, protocole MQTT |
| **Équipe** | Sib Rana, Dadoua Douaa |
| **Statut** | En cours |

### Sommaire
1. [Présentation](#présentation)
2. [Objectifs](#objectifs)
3. [Architecture du système](#architecture-du-système)
4. [Composants principaux](#composants-principaux)
5. [Équipe](#équipe)
6. [Navigation](#navigation)
7. [Carte de navigation complète](Carte-de-navigation)

## Présentation
Ce projet consiste à concevoir un système IoT capable de détecter la fumée dans une pièce et d'envoyer une alerte (notification ou e-mail) via une plateforme connectée.

## Objectifs
- Détecter la fumée avec un capteur fiable
- Transmettre l'information en temps réel via le réseau
- Afficher et historiser les alertes dans une interface web ou mobile
- Documenter, tester et valider chaque module

## Architecture du système
```
[Capteur MQ-2] -> [Microcontrôleur Arduino/ESP32] -> [Wi-Fi / MQTT] -> [Serveur + Base de données] -> [Interface web/mobile + alertes]
```

## Composants principaux
| Composant | Rôle |
|---|---|
| Capteur de fumée MQ-2 | Mesure la concentration de fumée |
| Arduino / ESP32 | Lit le capteur et envoie les données |
| Passerelle réseau (Wi-Fi / MQTT) | Transporte les messages |
| Base de données | Enregistre les événements |
| Interface web ou mobile | Affiche les alertes |

## Équipe
| Membre | Pseudo GitHub | Rôle |
|---|---|---|
| Sib Rana | ranasib27-dot | Accueil, modèle de page, navigation |
| Dadoua Douaa | duaa25 | Modules techniques, tests, bilan |

## Navigation
- [Modules techniques](Categorie-Modules)
- [Documentation](Categorie-Documentation)
- [Tests et validations](Categorie-Tests)
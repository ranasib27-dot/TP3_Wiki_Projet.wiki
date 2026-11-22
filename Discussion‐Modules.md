# Discussion : validation des modules

## Module 1 : Capteur et acquisition
- **Rana** : La description et les composants sont clairs. Il manque la valeur du seuil d'alerte (400 dans le code) et le temps de préchauffage du MQ-2. Peux-tu les ajouter ?
- **Douaa** : C'est ajouté dans la page : le seuil de 400 (à calibrer) et la remarque sur le préchauffage.
- **Décision** : Validé après correction.

## Module 2 : Communication IoT
- **Rana** : Le topic MQTT est bien indiqué. Précise aussi le broker utilisé et le port, pour que le module soit reproductible.
- **Douaa** : J'ai ajouté le broker Mosquitto et le port 1883.
- **Décision** : Validé après correction.

## Module 3 : Interface utilisateur
- **Rana** : Le statut est « À faire » et l'outil d'affichage n'est pas choisi. Peux-tu indiquer l'outil retenu et comment les données du module 2 arrivent à l'interface ?
- **Douaa** : J'ai précisé l'outil choisi et le chemin des données : MQTT, base de données, affichage.
- **Décision** : Validé après correction.

[Retour à l'accueil](Home)
# Code source

> Catégorie : [Documentation](Categorie-Documentation)

## Dépôt GitHub
- [Dépôt du projet](https://github.com/ranasib27-dot/TP3_Wiki_Projet)

## Exemple de lecture du capteur (Arduino)
```cpp
const int PIN_MQ2 = A0;
const int SEUIL = 400;

void setup() { Serial.begin(9600); }

void loop() {
  int valeur = analogRead(PIN_MQ2);
  Serial.println(valeur);
  if (valeur > SEUIL) Serial.println("ALERTE FUMEE");
  delay(1000);
}
```
Le seuil est à calibrer selon l'environnement.

Voir aussi : [Module 1](Module-1-Capteur-et-acquisition) | [Retour à l'accueil](Home)
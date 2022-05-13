# Projet électronique : Accordeur de guitare

## Sommaire : 

1. Contexte 
2. Matériel et choix
3. Branchements 
4. Tests et résultats
5. Bibliographie

## 1 - Contexte

Dans le cadre du module de Projet d'application électronique, nous avions pour sujet le développement d'un accordeur de guitare. Ce dernier doit être capable de détecter la fréquence fondamentale d'un son joué, puis de la comparer à une fréquence de référence et indiquer à l'utilisateur si le son est inférieur ou supérieur à celui voulu. On peut alors afficher des instructions précises pour guider l'accordage, telles que "Resserrez la vis", "Desserrez la vis", ou "Corde bien accordée !".

(insérer les diagrammes d'exigences et des cas d'utilisation)

## 2 - Matériel et choix

Nous avons à notre disposition une carte Teensy, ainsi qu'un microphone Sparkfun Sound Detector. Nous avons également utilisé une alimentation symétrique pour faire fontionner ce micro, et la carte Teensy était directement alimentée par l'ordinateur auquel elle était branchée. Nous avons utilisé une breadboard pour connecter les masses des différents composants et de l'alimentation. 

(insérer diagramme de blocs ?)

Le logiciel Internet Audio System Design Tool nous a permis d'explorer toutes les fonctions possibles avec la carte Teensy, puis l'ensemble du projet s'est codé sur Arduino.

_Caractérisation du signal :_
Nous savons que la carte Teensy peut capter des signaux entre 0 et 5V, et c'est le type de signaux que le microphone renvoie de sa sortie Audio. Cependant après affichage de cette sortie analogique, nous avons remarqué qu'elle n'était pas centrée et qu'il y avait saturation à 5V pour quelques pics, donc perte d'information. Pour pouvoir régler l'offset à 2,5V et minimiser ces pertes, nous avons diminué l'alimentation du microphone de 5 à 3,2V. Avec ce changement, le composant pouvait toujours fonctionner et notre sortie était mieux réglée. 

(insérer screen à 5V et 3,2V)

## 3 - Branchements

![schema_app3](https://user-images.githubusercontent.com/77839995/168247618-8e510378-8eca-4e71-84f5-f5f3ffca494a.png)


## 4 - Tests et résultats

Nous avons déterminé les fréquences de référence d'une guitare bien accordée, et nous avons codé un algorithme qui détecte d'abord quelle est la fréquence de référence la plus proche de celle jouée par l'utilisateur (on détecte donc la corde qui doit être accordée), puis qui effectue la comparaison des fréquences et affiche les instructions à suivre.

(insérer fréquences de réf d'une guitare et affichage correspondant sur le moniteur)

Nous nous sommes ensuite penchés sur la réalisation d'une jauge qui permettrait un résultat plus visuel.

(insérer screen affichage jauge)

L'ensemble des tests a été réalisé en deux temps : d'abord avec un générateur de fréquence pur sur Internet, puis ensuite avec une véritable guitare. La sensibilité était un point clé de ce projet car le son produit par une guitare est parfois faible et sujet à distorsions, nous avons donc alterné les différents types de tests pour pouvoir rectifier notre projet dès que possible.

(insérer screens de résultat pour chaque cordes)

## 5 - Bibliographie
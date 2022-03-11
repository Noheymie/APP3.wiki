# Projet élec : Accordeur de guitare

## Séance 1:

Découverte du sujet, lecture de documentation/choix composants , création des différents diagrammes qui vont guider le projet.
On doit d'abord s'occuper du LA 440Hz puis on verra avec les autres fréquences ensuite.

## Séance 2: 

On nous donne un détecteur audio simple et un Teensy: on va capter le signal avec le détecteur, puis on le transfère au Teensy pour le traitement FFT, et enfin on code la comparaison des fréq et ce qu'il faut afficher avec Arduino.
Démarrage sur teensyduino : on veut faire des tests avec une sinusoïde dont on choisit la fréquence (un module est censé pouvoir donner la fréq fondamentale d'une guitare elec ou basse -> on va tester ça et sinon y'a des modules fft (précision?) )

On n'arrive pas à faire fonctionner le code sur Arduino : le moniteur n'affiche jamais rien, que ce soit pour la fondamentale ou la fft.
VICTOIRE: la fft fonctionne avec un sinus !!!! Faudra check les bins pour déterminer si c'est à la bonne fréquences mais on a les probabilités qui s'affichent.
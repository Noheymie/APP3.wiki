# Projet élec : Accordeur de guitare

## Séance 1:

Découverte du sujet, lecture de documentation/choix composants , création des différents diagrammes qui vont guider le projet.
On doit d'abord s'occuper du LA 440Hz puis on verra avec les autres fréquences ensuite.

## Séance 2: 

On nous donne un détecteur audio simple et un Teensy: on va capter le signal avec le détecteur, puis on le transfère au Teensy pour le traitement FFT, et enfin on code la comparaison des fréq et ce qu'il faut afficher avec Arduino.
Démarrage sur teensyduino : on veut faire des tests avec une sinusoïde dont on choisit la fréquence (un module est censé pouvoir donner la fréq fondamentale d'une guitare elec ou basse -> on va tester ça et sinon y'a des modules fft (précision?) )

On n'arrive pas à faire fonctionner le code sur Arduino : le moniteur n'affiche jamais rien, que ce soit pour la fondamentale ou la fft.
👍 : la fft fonctionne avec un sinus !!!! Faudra check les bins pour déterminer si c'est à la bonne fréquences mais on a les probabilités qui s'affichent. Le problème venait d'une ligne oubliée: AudioMemory(12),  une fonction qui permet d'allouer de l'espace mémoire (jusqu'à 28 blocs) à de l'audio.

## Séance 3:

On a fait fonctionner la FFT et la notefreq qui donne la fréquence fondamentale d'un son (👍 entre 70 et 1200 Hz pour un signal généré nous-même).

Il faut étudier le micro maintenant: limites, amplification, test
On va utiliser l'output audio parce qu'on veut étudier le signal entier. Il y a un gain naturel de 100 qui est modulable via R17, alim à 5V mais Teensy donne max du 3.3V -> pb d'alim ? 
Micro sera probablement trop sensible : rajouter de la résistance en R17 (qui est en parallèle avec R3) -> voir tableau gains associés

Test en reliant le micro au teensy : La LED du micro s'allume avec bruit autour (assez sensible) -> simuler un La avec téléphone pour voir si il y a bonne transmission et analyse par teensy -> pas de réaction 
On va donner une vraie alim à 5V au micro -> le prgrm affiche des valeurs mais sensibilité à voir (affiche que autour de 50Hz alors qu'on lui donne du 440Hz) -> trop sensible ? bruit ?
On va mettre de la résistance en R17 pour diminuer la sensibilité

![R17](https://user-images.githubusercontent.com/101406580/160098342-45e51626-49ca-4575-90bc-df71f3e33c3f.PNG)

-> continue de capter 50Hz (bruit du réseau électrique/machines ...)
idem avec FFT, concentration vers premiers bins (50Hz)

C'est comme si teensy ne captait pas l'audio transmis par la carte micro -> ?? on lui envoie 2.5V il devrait le capter

## Séance 4 : 

Objectif du jour: réussir la liaison entre les deux cartes, c'est-à-dire envoyer le signal audio capté par le microphone à la carte teensy pour analyse.
Ensuite on pourra enfin tester notre code sur des sons en direct.

Objectif secondaire : mettre le code sur Github

Système : alim 5V pour le micro, teensy alimentée par les 5V du port USB, relier les ground
On utilise la sortie audio du microphone parce qu'on veut analyser le signal complet 

![teensy](https://user-images.githubusercontent.com/101406580/161220390-3a6cad4d-cf66-40c4-a3e6-fffbd79d7c1c.PNG)
![enveloppes and co](https://user-images.githubusercontent.com/101406580/161220945-a0711b2d-5693-4455-b212-cc42385c74eb.PNG)

On avait vu que l'enveloppe fonctionne (détection de tension) mais pas la sortie audio ??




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

_Objectif du jour:_ réussir la liaison entre les deux cartes, c'est-à-dire envoyer le signal audio capté par le microphone à la carte teensy pour analyse.
Ensuite on pourra enfin tester notre code sur des sons en direct.

_Objectif secondaire :_ mettre le code sur Github

Montage : alim 5V pour le micro, teensy alimentée par les 5V du port USB, relier les ground
On utilise la sortie audio du microphone parce qu'on veut analyser le signal complet 

![enveloppes and co](https://user-images.githubusercontent.com/101406580/161220945-a0711b2d-5693-4455-b212-cc42385c74eb.PNG)

On avait vu que l'enveloppe fonctionne (détection de tension) mais pas la sortie audio ??

On utilise le pin A2 de la teensy recommandé pour les input audio

Idée: filtrer les 50Hz avec montage de résistances et capacités.
Prof: il faut une **ground** à la teensy aussi, on la relie à celle du micro

tests notefreq: 
* plus de 50Hz qui traîne !!!
* quand on fait avec la voix on a des résultats mais une certaine latence ? pas toujours de réaction + pas de réaction à fréq générée par l'accordeur téléphone (alors qu'on le laisse longtemps) 
* on diminue l'audio memory à 30

tests FFT : 
* capte le téléphone : on lui passe un B4 (Si4 ~ 494 Hz), on a une FFT avec pic aux bins 12 (516Hz) et 24 (1kHz) -> le 12 correspond bien mais pas le 24

Comment préciser les valeurs ? Comment stabiliser les résultats (en avoir pour toutes les fréquences) pour FFT et notefreq ?

tests sur l'amplitude détectée pour observer les limites (utiliser le peak meter) : en collant le téléphone au micro l'amplitude sature et il capte toutes les fréquences 
-> test de notefreq en collant : toujours rien

![freq](https://user-images.githubusercontent.com/101406580/161231660-f4fcc07b-cd8a-4141-b2f3-b1f2852ae80f.PNG)

🥇  notefreq fonctionne ! On avait oublié le Serial.begin(9600)
On obtient la fréquence générée avec une très bonne précision !!

Settings : AudioMemory à 30, Serial.begin à 9600 , notefreq.begin(.15)

_Nouvel objectif 1_ : Coder la partie comparative pour annoncer si la corde est trop serrée (fréq trop haute) ou pas assez (fréq trop basse) -> déterminer un intervalle de précision cohérent avec le projet

_Nouvel objectif 2_ : Tester la sensibilité du capteur (code de guitare c'est un son rapide, et y'a encore une petite latence avec notre capteur), idéalement tester avec une vraie guitare (ou ukulele)

Intervalle de précision posé à 0.5 au vu des observations précédentes. 
Test : ça fonctionne, petit bug au premier changement de note mais fonctionne très bien ensuite, détecte note trop basse, trop haute, ou juste.

## Séance 5 : 

Idée de programme pour reconnaître la corde jouée par proximité. 
Fonctionne avec A4 (440Hz) -> détecte que c'est cette fréquence et que c'est juste.

Pb: le code "crash" au bout de quelques valeurs -> peut-être surchargé, repart après 2sec, et varie bien quand on varie la fréquence

Pb2 : la note de référence (note "visée") ne change pas alors qu'on se rapproche d'une autre -> résolu ! c'était un pb de type pas conformes, ça restait à i=0 donc A4. 

Idée : créer une petite jauge qui place les jalons (notes exactes d'une guitare) et la note jouée, et peut-être si le temps faire la même mais centraliser la jauge sur la note de référence (demande la création de 6 jauges différentes en soit).

Premiers tests de jauge avec la gamme de 4 : on crée une ligne avec des tirets, on place les jalons et on met une étoile qui va situer la fréquence de la note jouée. -> ça fonctionne

![fréq guitare](https://user-images.githubusercontent.com/101406580/163553447-a9a4803b-89c1-40a1-b6db-45c12c0d057b.PNG)

Guitare empruntée au BDA, test time.
Son pas assez long pour acquisition du capteur, ok pour le La à 110Hz mais autres cordes non
-> régler tps acquisition ? sensibilité ?

Affinage de l'affichage de la jauge, donner le nom des notes, recherches sur la suppression de la sortie pendant l'acquisition (avoir une seule ligne qui s'actualise plutôt que plein de lignes qui s'enchaînent).

## Séance 6 : 

Comment régler l'accordeur ? Pb de sensibilité (on peut toujours rajouter une R mais c'est dernière solution) ou temps d'acquisition ?

Test: AudioMemory(40) -> théorie : plus il y a de mémoire, moins le système est réactif, MAIS si on a pas un échantillon assez conséquent on pourra pas évaluer la fondamentale.
Il faut trouver le compromis entre réactivité et efficacité.

Si on génère un son très rapidement (<1s) il réagit quand même -> problème avec le son même de la guitare, puissance ?
Corde de guitare produit un son qui "tombe" (s'atténue dans le temps) -> distorsions

Analyse de la sortie du micro avec analogRead (retourne valeur entre 0 et 1023 qui correspond à tension entre 0 et 5V): saturation au delà de 5V -> au-dessus de ce que peux traiter Teensy + offset à 3,8 .
=> Mettre l'Offset à 2,5V déjà (la sparkfun audio est censée recracher du 0-5V mais avec un offset à 3,8 ça fait plus du 1-6V)
Idée : diminuer l'alim (l'offset est censé être à 1/2 de l'alim), et au-dessus de 3,5V c'est toujours censé fonctionner.

Alim descendue à 3,3V et on a notre offset à 2,5V.

## Séance 7 : 

Alim à 3,2
Toutes les cordes sont captées !!! 💯 💯 💯 
Pb d'affichage avec la jauge (étoile sur fréq inférieure à la note alors qu'on est au dessus).
Reprendre l'affichage d'origine ? (note jouée / note voulue / resserrer ou déserrer ou accordé).

Début de rédaction du wiki propre, screens, bibliographie, schéma branchements...

## Séance 8 : 

Il nous manque une corde, mais sinon affichage très réactif.
On change l'affichage pour avoir f(jouée), f(réf), action à réaliser (serrer/déserrer la vis) -> pb de saut de ligne eheh.
On choisit une précision à 0,5Hz -> à tester et ajuster si on peut serrer la vis au demi Hz près.
La bibliographie est clean. 
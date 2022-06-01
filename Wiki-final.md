# Projet électronique : Accordeur de guitare

## Sommaire : 

1. Contexte 
2. Matériel et choix
3. Branchements 
4. Tests et résultats
5. Analyse
6. Bibliographie

## 1 - Contexte

Dans le cadre du module de Projet d'application électronique, nous avions pour sujet le développement d'un accordeur de guitare. Ce dernier doit être capable de détecter la fréquence fondamentale d'un son joué, puis de la comparer à une fréquence de référence et indiquer à l'utilisateur si le son est inférieur ou supérieur à celui voulu. On peut alors afficher des instructions précises pour guider l'accordage, telles que "Resserrez la vis", "Desserrez la vis", ou "Corde bien accordée !".


![Diagrammes-Diag exigences](https://user-images.githubusercontent.com/101406580/169850391-03daa4c0-5a11-4b9e-8f73-3d3615c436b2.jpg)

_Diagramme d'exigences du projet_


![Diagrammes-Diag cas d'utilisation](https://user-images.githubusercontent.com/101406580/169850075-e743d0e7-240e-4a2b-855e-836e59cc0dd8.jpg)

_Diagramme des cas d'utilisation du projet_

## 2 - Matériel et choix

Nous avons à notre disposition une carte Teensy, ainsi qu'un microphone Sparkfun Sound Detector. Nous avons également utilisé une alimentation symétrique pour faire fonctionner ce micro, et la carte Teensy était directement alimentée par l'ordinateur auquel elle était branchée. Nous avons utilisé une breadboard pour connecter les masses des différents composants et de l'alimentation. 

![TEENSY_32_H_01](https://user-images.githubusercontent.com/101406580/168260201-b5ed1e53-6959-4545-966c-ac5c9b57133a.png)
_Carte Teensy_

Le logiciel Internet Audio System Design Tool nous a permis d'explorer toutes les fonctions possibles avec la carte Teensy, puis l'ensemble du projet s'est codé sur l'IDE Arduino. 

![design 2](https://user-images.githubusercontent.com/101406580/169856941-10268582-e57a-4744-902b-8d09f5627435.JPG)
`// GUItool: begin automatically generated code`  
`AudioInputAnalog         adc1;           //xy=426,261 //A2`  
`AudioAnalyzeNoteFrequency notefreq1;      //xy=686,82`  
`AudioConnection          patchCord1(adc1, notefreq1);`  
`// GUItool: end automatically generated code`  

![sparkfun](https://user-images.githubusercontent.com/101406580/168260010-ce282065-4f39-4640-982a-1f7399d6b5cd.jpg)
_Microphone Sparkfun Sound Detector_

![SoundDetectorSound](https://user-images.githubusercontent.com/77839995/169855895-74582ea8-9852-4197-a4c2-dbab7b57838f.png)
_Caractérisation de la sortie du Sound Detector_ 

_Choix de la méthode :_
Nous pensions d'abord passer une transformée de Fourier pour détecter la fréquence fondamentale du son joué, cependant grâce au logiciel cité précédemment nous avons découvert une fonction qui nous permettait directement d'obtenir cette fréquence, avec la probabilité associée. C'est la fonction montrée sur le logiciel Teensy ci-dessus.

_Caractérisation du signal :_
Nous savons que la carte Teensy peut capter des signaux entre 0 et 5V, et c'est le type de signaux que le microphone renvoie de sa sortie Audio. Cependant après affichage de cette sortie analogique, nous avons remarqué qu'elle n'était pas centrée et qu'il y avait saturation à 5V pour quelques pics, donc perte d'information. Pour pouvoir régler l'offset à 2,5V et minimiser ces pertes, nous avons diminué l'alimentation du microphone de 5 à 3,2V. Avec ce changement, le composant pouvait toujours fonctionner et notre sortie était mieux réglée. 

![mesure_5V_440Hz](https://user-images.githubusercontent.com/77839995/168253210-d6df7ef0-d397-4f60-b5eb-d4368cc8b18d.png)
_Mesure avec alimentation 5V pour une fréquence de 440Hz_

![mesure_3 2V_440Hz](https://user-images.githubusercontent.com/77839995/168253315-8ed47f41-8868-4f62-909c-fa624d011cdc.png)
_Mesure avec alimentation 3,2V pour une fréquence de 440Hz_

![Diagrammes-Diag blocs](https://user-images.githubusercontent.com/101406580/169856439-fbc86c88-f4d2-40b2-a7d1-83edf44ca763.jpg)
_Diagramme de blocs_


## 3 - Branchements

![schema_app3_updated](https://user-images.githubusercontent.com/77839995/169848984-3f964d5e-8cdd-42d7-bf3a-5af933f6209d.png)

## 4 - Tests et résultats

Nous avons déterminé les fréquences de référence d'une guitare bien accordée, et nous avons codé un algorithme qui détecte d'abord quelle est la fréquence de référence la plus proche de celle jouée par l'utilisateur (on détecte donc la corde qui doit être accordée), puis qui effectue la comparaison des fréquences et affiche les instructions à suivre.

![fréq guitare](https://user-images.githubusercontent.com/101406580/168255516-9a093785-e421-411b-894e-7a5c7c3f8716.PNG)

Nous nous sommes ensuite penchés sur la réalisation d'une jauge qui permettrait un résultat plus visuel. Le symbole '*' indique la position sur l'axe de la note détectée. L'axe sous cette étoile indique la position des notes de références : 



Le schéma ci-dessous montre la démarche que nous avons eu pour créer notre axe d'affichage : 
![Jauge](https://user-images.githubusercontent.com/101406580/169852590-2e6b1538-ebfa-40d1-921e-44e7b61dd59b.jpg)
_Calculs afin de réaliser la jauge de la guitare_

![G_E2](https://user-images.githubusercontent.com/77839995/169847744-75e495b6-bbe1-46f8-bdb3-792a80bef0aa.png)

_Résultats pour chaque cordes_

L'ensemble des tests a été réalisé en deux temps : d'abord avec un générateur de fréquence pur sur Internet, puis ensuite avec une véritable guitare. La sensibilité était un point clé de ce projet car le son produit par une guitare est parfois faible et sujet à distorsions, nous avons donc alterné les différents types de tests pour pouvoir rectifier notre projet dès que possible.

On remarque que ce type d'affichage (sur le moniteur série Arduino) reste peu précis dans certaines situations car on peut observer un petit décalage entre la fréquence calculée et les notes de références. En effet, lors de nos calculs pour déterminer la positions des notes sur l'axe, nous avons du faire des approximations dû au fait que l'on ne peut afficher qu'un nombre limité de tiret sur une largeur d'écran. Cependant, en effectuant les tests avec un accordeur à pince en simultané, nous avons observé des résultats tout à fait cohérents avec ce dernier. Nous avons donc réalisé et validé les mesures ci-dessous à chaque fois que l'accordeur à pince considérait la corde accordée: 

![Corde1_E2_test](https://user-images.githubusercontent.com/77839995/171366981-8a1486d1-bd15-4e0e-a085-76f5b531700f.png)

![Corde2_A2_test](https://user-images.githubusercontent.com/77839995/171367008-290ff751-43da-4f0f-ad6f-b719ad6bd88a.png)

![Corde3_D3_test](https://user-images.githubusercontent.com/77839995/171367034-ce0e3bf8-b247-4e79-a078-a444d11e9698.png)

![Corde4_G3_test](https://user-images.githubusercontent.com/77839995/171367065-18c7b969-f23e-4709-acc9-7f8eee03ad4d.png)

![Corde5_B3_test](https://user-images.githubusercontent.com/77839995/171367070-036b5b4a-1853-4647-a496-9bc405c01368.png)

![Corde6_E4_test](https://user-images.githubusercontent.com/77839995/171367181-948b52fe-2905-4c9d-8d91-b0da15a7e1f4.png)


## 5 - Analyse

Le bruit ambiant peut jouer sur la précision de l'accordeur, ainsi que la puissance même du son et les distorsions liées à l'action humaine de pincer la corde. Nous pensons donc qu'un accordeur à pince, qui s'accroche au manche de la guitare et évalue les fréquences grâce aux vibrations, est un appareil plus précis que le nôtre. C'est notamment ce que nous avons pu observer lorsque l'on a utilisé les deux accordeurs en simultané, pour la corde la plus fine : elle a tendance à faire vibrer ses voisines, ce qui la rendait difficile à détecter par notre projet, alors que l'accordeur à pince captait bien que c'était la corde principale qui vibrait. Pour déjouer cela nous devons bloquer les autres cordes autour avant de la jouer près de notre microphone, cela ajoute une limite d'utilisation.  

Pour ce qui est de la sensibilité de notre accordeur, il était possible d'augmenter celle du microphone en retirant une résistance et en en ajoutant une autre: nous n'avons pas ressenti la nécessité d'effectuer un tel travail à l'échelle de notre projet, mais c'est une piste d'amélioration possible. 
Enfin il serait intéressant de tester notre accordeur avec un autre instrument, ce qui nécessiterait de changer la quantité et les valeurs des fréquences de référence. On pourrait imaginer un système qui propose différents instruments et selon le choix sélectionne les fréquences adaptées.

## 6 - Bibliographie

Explorer fonctionnalités du Teensy, convertir diagrammes en code Arduino: [pjrc.com](https://www.pjrc.com/teensy/gui/)

Documentation Teensy: [pjrc.com](https://www.pjrc.com/store/teensy32.html)

Guide de fonctionnement du microphone: [sparkfun.com](https://learn.sparkfun.com/tutorials/sound-detector-hookup-guide?_ga=2.4184944.1756638361.1652431666-5523271.1648198335)

Générateur de fréquences: [szynalski.com](https://www.szynalski.com/tone-generator/)

Création de diagrammes: [diagrams.net](https://app.diagrams.net/)

Schéma branchements: [fritzing.org](https://fritzing.org/)

Algorithme YIN: [ircam.fr](http://recherche.ircam.fr/equipes/pcm/cheveign/pss/2002_JASA_YIN.pdf)

Fréquences des cordes de guitare: [wikipedia.org](https://fr.wikipedia.org/wiki/Accordage)
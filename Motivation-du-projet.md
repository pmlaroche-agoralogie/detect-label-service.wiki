De nombreuses planches d'herbiers scannées sont publiées intégralement, comme par exemple celle-ci : 
http://mediaphoto.mnhn.fr/media/1441381633726ttCwJlmrl5PE83H3
Le MNHN en publie plus de 10 millions.

Pour certaines plantes, on désire ne pas rendre visible les données sur la localisation de la récolte, en particulier pour éviter que des "bio-pirates" aillent en cueillir / détruire . 
Vu les nombres en jeux, un travail manuel n'est pas envisageable. La méthode préférée est de reperer les étiquettes et les "censurer" (exemple : http://label-finder.agoralogie.fr/exemple_censored_95f57cdf-8b81-4cef-b988-ecdb9faa8780.jpg , une zone blanche est rajouté sur l'etiquette) 

Pour cela, nous avons utiliser la méthode décrite dans http://penseeartificielle.fr/mobilenet-ssd-identifier-objets-camera-smartphone/
en installant sur la machine http://label-finder.agoralogie.fr/ un python 3 et la version 1.5 de Tensorflow.
Puis, avec deux ensembles distincts d'images (un mix arbitraire de 1000 planches, et 1000 planches de plantes du genre "Plantago", nous avons isolé un groupe d'images pour l'apprentissage, puis construit un modèle de reseau de neurones SSD. 

Le programme de base entoure les zones identifiées, en notant le pourcentage de certitude du modele, par exemple sur http://label-finder.agoralogie.fr/icedigmodel1/103_E00105239.jpg-detect-jpg il y a 4 rectangles, dont un à droite sur à 43%, et 3 à gauche, dont un grand qui englobe deux plus petits. 

On a réalisé ça en bricolant le programme donné dans la reference, pour donner ça : 
https://github.com/pmlaroche-agoralogie/detect-label-service/blob/master/reco-michel.py
qui exporte les liste de zones dans un fichier externe, pour qu'on puisse les retraiter par exemple en php , et extraire ceux qui nous interessent.

Chaque modele a des avantages et des inconvénients, des types d'étiquettes qu'il repere moins bien.
Les deux modeles sont dans le git : https://github.com/pmlaroche-agoralogie/detect-label-service , ils ont en commun un fichier decrivant les types d'objets que peuvent reconnaitre ces modeles. Nous sommes parti d'un modele reconnaissant 50 objets communs, et on a juste modifié l'apprentissage pour le type d'objet 1, qui est maintenant une etiquette ( voir  https://github.com/pmlaroche-agoralogie/detect-label-service/blob/master/modeles-mobile-ssd/mscoco_label_map.pbtxt ) . 


Ensuite, nous avons réalisé des tests sur un autre ensemble de test, du projet ICEDIG, et observé que lancer les deux modèles en prenant les rectangles bien isolés par l'un ou l'autre était une procédure encore plus performante.

Actuellement, une API est programmée en PHP, qui prend des parametres comme indiqué dans ce wiki  https://github.com/pmlaroche-agoralogie/detect-label-service/wiki
qui va chercher l'image passé en parametre, la stocke et la nomme sur le serveur, puis crée un fichier de commande qui est executé en shell, qui lance python3 avec comme parametre ce fichier image, ensuite php renvoie les resultats. 

On peut executer http://label-finder.agoralogie.fr/demo.php  avec l'url http://mediaphoto.mnhn.fr/media/1441381633726ttCwJlmrl5PE83H3 comme exemple, et un indice de confiance de 65 pour voir ce qu'il se passe.

On peut trouver des urls de tests avec de bonnes images d'herbier en cherchant depuis http://lesherbonautes.mnhn.fr/specimens?institute=MNHN

Le projet demandé : 
faire ces étapes en un seul programme python3, et rajouter un peu de logique "métier".
Précisement : 
documenter l'installation depuis un serveur vierge (sous debian9 idealement) du minimum de paquets
mettre en place un projet python3 qui sert l'API (directement ou via un module apache)
le projet python3 doit avoir un parametre qui n'est pas dans le php : lire un fichier donnant des correspondances API-key - > ip autorisée   (on evite autant que possible les bases de données quand un petit fichier de configuration fait l'affaire)
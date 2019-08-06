De nombreuses planches d'herbiers scannées sont publiées intégralement, comme par exemple celle-ci : 
http://mediaphoto.mnhn.fr/media/1441381633726ttCwJlmrl5PE83H3
Le MNHN en publie plus de 10 millions.

Pour certaines plantes, on désire ne pas rendre visible les données sur la localisation de la récolte, en particulier pour éviter que des "bio-pirates" aillent en cueillir / détruire . 
Vu les nombres en jeux, un travail manuel n'est pas envisageable. La méthode préférée est de reperer les étiquettes et les "censurer" (exemple : http://label-finder.agoralogie.fr/exemple_censored_95f57cdf-8b81-4cef-b988-ecdb9faa8780.jpg , une zone blanche est rajouté sur l'etiquette) 

Pour cela, nous avons utiliser la méthode décrite dans http://penseeartificielle.fr/mobilenet-ssd-identifier-objets-camera-smartphone/
en installant sur la machine http://label-finder.agoralogie.fr/ un python 3 et la version 1.5 de Tensorflow.
Puis, avec deux ensembles distincts d'images (un mix arbitraire de 1000 planches, et 1000 planches de plantes du genre "Plantago", nous avons isolé un groupe d'images pour l'apprentissage, puis construit un modèle de reseau de neurones SSD. 

Le programme de base entoure les zones identifiées, en notant le pourcentage de certitude du modele, par exemple sur http://label-finder.agoralogie.fr/icedigmodel1/103_E00105239.jpg-detect-jpg il y a 4 rectangles, dont un à droite sur à 43%, et 3 à gauche, dont un grand qui englobe deux plus petits.

Chaque modele a des avantages et des inconvénients, des types d'étiquettes qu'il repere moins bien.

Ensuite, nous avons réalisé des tests sur un autre ensemble de test, du projet ICEDIG, et observé que lancer les deux modèles en prenant les rectangles bien isolés par l'un ou l'autre était une procédure encre plus performante.
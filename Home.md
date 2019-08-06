Welcome to the detect-label-service wiki!

testing on : label-finder.agoralogie.fr/find.php?source=http://lesherbonautes.mnhn.fr/tiles/icedig/1124_B_10_0002884.jpg&confidence=77.4&key=klxqjhfsgf&fileout=0

Call parameters :

image URL
string < 1024 caracteres
example : http://lesherbonautes.mnhn.fr/tiles/icedig/1124_B_10_0002884.jpg

confidence requested
real number
example :  77,4

identification token 
string ascii7 < 128 characters
example : d!9hhgqfqbfsAXdbfsdbf5qYx
a different token for each user :  MNHN, GBIF, etc..

for each token, a config file give : 
authorized calling IP adress 
authorized domain name list for the image URL

fileout = 0,1 , default 0
if 0, a answer is only a list of area, if 1 one image is computed, with white on the selected area, and a url is given to download it. The TTL of the image is short, depending of the server, but probably no more than 1 hour.



Reply a json :

success : 0,1
0 -> fail 1-> success
what about an answer : suspicion ?

area list :  { (X1,Y1,X2,Y2,confidence), (X1,Y1,X2,Y2,confidence)}
area list ordered by confidence

url : image modified with white area to mask the labels

optionnal : 
error : description of the error (url not working, image to small, etc..


# Situation 1

## Identification du problème
Lorsqu'on se connecte a `www.woodytoys.lab` avec `links` depuis _**directeur**_, tout fonctionne
![Capture d’écran du 2024-12-26 05-59-33](https://github.com/user-attachments/assets/77b9209f-b7af-40bf-9113-2c49a1135c71)
![Capture d’écran du 2024-12-26 05-59-18](https://github.com/user-attachments/assets/7735627c-6ec9-4340-9265-becaa840632c)

Cependant, lorsqu'on fait de même pour `blog.woodytoys.lab`, on tombe aussi sur la page web de `www.woodytoys.lab`
![Capture d’écran du 2024-12-26 06-01-22](https://github.com/user-attachments/assets/90cc69a9-742f-482b-bdac-53fec4cf272a)
![Capture d’écran du 2024-12-26 06-01-33](https://github.com/user-attachments/assets/31c0f6ed-cab5-4529-a32c-a4f63445ce72)



## Collecte des symptômes

Les links précédents permettent déja de conclure plusieurs choses: 
1. La connexion entre les machines est fonctionnelle puisque nous reçevons une réponse.
2. La page www.woodytoys.lab renvoie la bonne page, elle. Le problème vient donc de la configuration de blog plutot qu'un problème plus général.
3. La page www.woodytoys.lab est envoyée même quand on demande spécifiquement blog.woodytoys.lab.

Le problème vient donc du serveur web et de sa configuration.

Un apache2ctl -S pour vérifier la configuration du server web nous révèle que blog.woodytoys.lab écoute en fait sur le port 8000.

![Capture d’écran 2025-01-11 141148](https://github.com/user-attachments/assets/c7d29533-adca-4030-ac12-9ec0750171c6)

Si on cible spécifiquement le port 8000 dans notre `links` vers blog, on tombe donc sur le bon site.

![Capture d’écran du 2024-12-26 06-08-20](https://github.com/user-attachments/assets/a9215132-609d-475a-ae61-bf5f4e4dd358)
![Capture d’écran du 2024-12-26 06-09-06](https://github.com/user-attachments/assets/8f9fa233-da4d-4ee5-ada9-5317e9af31ec)

C'est donc bel et bien un problème dans la configuration de notre site `blog.woodytoys.lab`

## Description du problème 
Le fichier de configuration de blog est ci-dessous.

![Capture d’écran du 2024-12-26 06-12-34](https://github.com/user-attachments/assets/b0bad584-47f9-4727-9236-95c3d1d620eb)

L'hote virtuel est sur le port 8000 comme indiqué à la 1ère ligne ce qui le rends inaccessible par les requêtes qui ne précisent pas le bon port car ce n'est pas le port par défaut.

## Proposition de solution 

Pour le rendre fonctionnel, il nous suffit de remplacer le `8000` de la 1ère ligne en `80`.

![Capture d’écran du 2024-12-26 06-15-50](https://github.com/user-attachments/assets/24c62528-034d-406c-a6bf-b31ac7000c6c)

Et on peut constater que ça marche.

![Capture d’écran du 2024-12-26 06-17-47](https://github.com/user-attachments/assets/aac75bdc-46fa-4f60-b46a-0a8e8010b24c)

# Situation 2

## Identification du problème

Le links depuis directeur pour avoir blog fonctionne normalement.

![Capture d’écran du 2024-12-26 06-22-02](https://github.com/user-attachments/assets/47b81730-7bba-4d53-9fae-f576be385dfc)

Le problème survient quand on essaie d'accédé à `www.woodytoys.lab`.
![Capture d’écran du 2024-12-26 06-23-04](https://github.com/user-attachments/assets/d163dcb6-5f3b-4bf6-a5cb-4154315c66e7)




## Collecte des symptômes

`URL not found on this server` indique déja que la requête est arrivée au bout de sa course sans problème car nous avons un réponse. Le soucis survient du au fait que notre demande n'a pas de page qui lui est associée.

Effectuer un `links` en précisant que nous cherchons la page index.html nous renvoie la bonne page ce qui indique une erreur de configuration dans le fichier de configuration de `www.woodytoys.lab`

![Capture d’écran du 2024-12-26 06-29-25](https://github.com/user-attachments/assets/44c1e256-a9c5-4dd9-9714-06db31991382)

![Capture d’écran du 2024-12-26 06-29-46](https://github.com/user-attachments/assets/d3eb87b6-9f8c-4f8d-8d3b-7d2003d96ee3)


## Description du problème 

Dans la machine _**www**_, on ouvre le fichier /etc/apache2/sites-available/www-woodytoys-lab.conf pour constater que le `DirectoryIndex` est home.html, un fichier qui n'existe pas. Lorsqu'on faisait links http://www.woodytoys.lab, on nous dirigeait donc vers home.html ce qui nous renvoyait donc une erreur 404 car il n'y a pas de fichier à ce nom.

![Capture d’écran du 2024-12-26 06-31-35](https://github.com/user-attachments/assets/0fbb9fe0-cddf-488c-9064-4670744a2f1b)



## Proposition de solution 
Il faut changer le `DirectoryIndex` pour qu'il pointe vers un fichier qui existe comme index.html par exemple.

![Capture d’écran du 2024-12-26 06-34-22](https://github.com/user-attachments/assets/8e2434d0-1dbc-4a3e-bf41-31ca98690be9)

Et cela règle bel et bien le problème car le links nous affiche désormais bien index.html

![Capture d’écran du 2024-12-26 06-35-23](https://github.com/user-attachments/assets/5f50edf8-bd20-4bf2-9fd2-2c101473f336)


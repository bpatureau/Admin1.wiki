

# Situation 1
## Identification du problème
Le directeur se plaint de problèmes de connexion internet ou d'accès aux services de l'entreprise. En l'occurence, le directeur ne peut pas accéder à internet

![Capture d’écran du 2024-12-26 04-16-47](https://github.com/user-attachments/assets/423c3ce7-8d46-4131-9e94-617e084d5241)

## Collecte des symptômes

En faisant un ping depuis la machine du directeur et de l'atelier vers google, on se rends compte que un problème semble survenir de la resolution des noms.

![Capture d’écran du 2024-12-26 04-16-47](https://github.com/user-attachments/assets/423c3ce7-8d46-4131-9e94-617e084d5241)

En continuant sur la piste des noms, un ping sur une adresse IP extérieure au lieu d'un nom fonctionne ce qui confirme le fait que le problème soit lié au DNS.

![Capture d’écran du 2024-12-26 04-27-54](https://github.com/user-attachments/assets/afce9b37-82ba-4868-957f-0bfd3be81bcc)

En regardant les traces wireshark d'un ping vers google depuis directeur et en plaçant notre écoute sur le lien vers le Resolver, on constate que le resolver refuse les requêtes de l'ordinateur ce qui veut dire que le problème est définitivement dans le DNS et sa configuration. Il ne reste plus qu'a savoir où dans sa configuration

![Capture d’écran 2025-01-11 130221](https://github.com/user-attachments/assets/7c620da7-fb3b-43db-a8c6-6d27ba296241)

Malheureusement, en ouvrant le fichier named.conf pour voir où se situe les fichiers de log du système, on constate que la configuration des logs n'a pas été faite. On crée donc la configuration afin d'avoir un outil supplémentaire dans la résolution du cas.

![Capture d’écran 2025-01-11 131140](https://github.com/user-attachments/assets/fe9cd9e9-fc84-47ff-aebb-6575922efb09)

Les logs sont les suivants, le premier pour query et le second pour misc:

![Capture d’écran 2025-01-11 131622](https://github.com/user-attachments/assets/3ba8aee7-ca9f-4b4b-bb55-a35347d2737a)

![Capture d’écran 2025-01-11 131822](https://github.com/user-attachments/assets/c8a1fff0-5ddf-44ff-ad1f-4ab25af17ea6)

Ces logs nous permettent de savoir que les requêtes sont reçues et traitées par le server mais elles sont refusées et la cause est liées au `allow-query-cache` ce qui veux dire que la machine qui envoie la requête n'a pas l'autorisation d'avoir une réponse.

## Description du problème 
Puisqu'on sait que le problème vient de notre DNS et plus précisément de la façon dont on défini les machines autorisées à communiquer avec notre resolver, le problème est caché dans le fichier de configuration de ce service et en effet: 

![Capture d’écran du 2024-12-26 04-37-15](https://github.com/user-attachments/assets/c258426f-1a87-46a5-a000-77865eab9979)

Le problème est donc dans la machine _**resolver**_ dans `/etc/bind/named.conf`.
Dans la section `allow-recursion` des options, on peut voir que l'adresse est mal configurée puisqu'elle est de `192.168.1.0/24` alors que notre réseau interne est de `192.168.0.0/24`. Impossible donc que le DNS fasse son travail dans le bon réseau.

## Proposition de solution 
La solution la plus simple a ce problème est donc de changer l'adresse erronée afin qu'elle soit celle de notre réseau interne et donc de passer de `192.168.1.0/24` à `192.168.0.0/24`. Il faut ensuite relancer DNS pour appliquer les modifications apportées.

![Capture d’écran du 2024-12-26 04-46-45](https://github.com/user-attachments/assets/80f93631-524d-458d-8267-f3cc9d89557a)

Une fois cela fait, le pc du directeur doit pouvoir ping www.google.com sans problème pour pouvoir considérer le problème comme réglé, comme ceci: 

![Capture d’écran du 2024-12-26 04-48-15](https://github.com/user-attachments/assets/c13ad139-5ac1-44d8-b386-a427a32d0bb2)

# Situation 2

## Identification du problème

Le directeur n'a pas accès aux sites sur notre réseau local comme `www.woodytoys.lab`.

![Capture d’écran du 2024-12-26 05-02-17](https://github.com/user-attachments/assets/b1508d7a-dbe0-493d-83b4-2467d0796eb2)

## Collecte des symptômes

En utilisant `dig www.woodytoys.lab` depuis _**directeur**_, on se rends compte qu'on reçoit une réponse de la part du **_resolver_** mais qu'elle ne contient aucune adresse ip pour `www.woodytoys.lab`.
En utilisant la même commande mais depuis le _**SOA**_, on obtient bel et bien l'adresse ip de `www.woodytoys.lab`. De plus, le fait que le 
dig nous renvoie `SERVER: 127.0.0.1` indique que la machine accède à cette information en local.

![Capture d’écran du 2024-12-26 05-13-54](https://github.com/user-attachments/assets/2a5b74b6-2f55-40c6-8059-1af01ad20bcb)

Le SOA est donc responsable des problèmes rencontrés.

Wireshark nous indique que le SOA envoie une réponse à la query se qui veut dire qu'il est joignable.

![Capture d’écran 2025-01-11 132850](https://github.com/user-attachments/assets/57457d3c-dabf-4fbe-a94b-0e0c4fe9a011)

Enfin, un netstat -nltpu sur le SOA nous permet de trouver le problème, l'ensemble des adresses écoutées sont en 127.0.0.1 et donc aucun sur notre réseau local (192.168.0.0). Le problème vient donc de la configuration du `listen-on` de notre SOA

![Capture d’écran 2025-01-11 133035](https://github.com/user-attachments/assets/46fad070-6a21-4909-a985-cb5ddfdf672e)

## Description du problème 

Dans la machine _**SOA**_, le fichier `/etc/bind/named.conf` est la cause du problème. En effet, l'option `listen-on` est configurée sur 127.0.0.1. Cette configuration ne permet pas aux machines du réseau de contacter le SOA.

![Capture d’écran du 2024-12-26 05-16-37](https://github.com/user-attachments/assets/913fa6de-17fe-4c1f-9f68-51d9b1b7e6f8)

## Proposition de solution 

Afin de permettre à toutes les machines de contacter le SOA, il suffit de changer sa configuration pour mettre `any` au lieu de `127.0.0.1` dans le `listen-on`.

![Capture d’écran du 2024-12-26 05-24-07](https://github.com/user-attachments/assets/f446afc7-171b-47d9-a05d-c6b983dec8ae)

# Situation 3

## Identification du problème
Lorsqu'on `ping` sur www.woodytoys.lab depuis _**directeur**_, on a une erreur.

![Capture d’écran du 2024-12-26 05-34-08](https://github.com/user-attachments/assets/7567ed40-7127-4528-ac97-83f4aa2fd236)


## Collecte des symptômes
Puis-ce que la réponse à notre ping indique un éventuel problème de nom, regardons la trace wireshark de ce ping sur la route vers le resolver. Le ping précédent, vu depuis wireshark, ressemble à ceci

![Capture d’écran du 2024-12-26 05-36-24](https://github.com/user-attachments/assets/e2148b1d-f398-430a-8a27-31a43a96d960)

Les infos sur le coté droit nous informent que il n'existe pas le nom www.woodytoys.lab dans la configuration du resolver. Un `dig @192.168.0.2 www.woodytoys.lab` nous permet de le confirmer car aucune adresse ip n'est renvoyé pour www.woodytoys.lab. 

![Capture d’écran 2025-01-11 142140](https://github.com/user-attachments/assets/43a4bf4b-e8de-4ff2-8433-564291e1c959)

## Description du problème 

Le fichier de configuration du _**resolver**_, /etc/bind/named.conf n'est pas entièrement configuré, il manque 2 zones dans son fichier: la zone `www.woodytoys.lab` et la zone `0.168.192.in-addr.arpa`.

![Capture d’écran du 2024-12-26 05-39-19](https://github.com/user-attachments/assets/1e6d5130-03ed-4708-b70e-e6587c2fface)

## Proposition de solution 

Terminer la configuration du **_resolver_** en ajoutant les zones manquantes réglera le problème.

![Capture d’écran du 2024-12-26 05-45-39](https://github.com/user-attachments/assets/c160adfc-bd33-41b8-859a-9cea331cc387)



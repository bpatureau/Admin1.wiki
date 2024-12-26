

# Situation 1
## Identification du problème
Le directeur se plaint de problèmes de connexion internet ou d'accès aux services de l'entreprise. En l'occurence, le directeur ne peut pas accéder à internet
![Capture d’écran du 2024-12-26 04-16-47](https://github.com/user-attachments/assets/423c3ce7-8d46-4131-9e94-617e084d5241)

## Collecte des symptômes

En faisant un ping depuis la machine du directeur et de l'atelier vers google, on se rends compte que un problème semble survenir de la resolution des noms.
![Capture d’écran du 2024-12-26 04-16-47](https://github.com/user-attachments/assets/423c3ce7-8d46-4131-9e94-617e084d5241)

En continuant sur la piste des noms, un ping sur une adresse IP extérieure au lieu d'un nom fonctionne ce qui confirme le fait que le problème soit lié au DNS.
![Capture d’écran du 2024-12-26 04-27-54](https://github.com/user-attachments/assets/afce9b37-82ba-4868-957f-0bfd3be81bcc)

## Description du problème 
Puisqu'on sait que le problème vient de notre DNS, le problème est sans doute caché dans le fichier de configuration de ce service et en effet: 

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


![Capture d’écran du 2024-12-26 05-06-33](https://github.com/user-attachments/assets/b4e38312-bf46-4aa4-8eee-6da0ef47961d)

## Description du problème 

Dans la machine _**SOA**_, le fichier `/etc/bind/named.conf` est la cause du problème. En effet, l'option `listen-on` est configurée sur 127.0.0.1. Cette configuration ne permet pas aux machines du réseau de contacter le SOA.

![Capture d’écran du 2024-12-26 05-16-37](https://github.com/user-attachments/assets/913fa6de-17fe-4c1f-9f68-51d9b1b7e6f8)

## Proposition de solution 

Afin de permettre à toutes les machines de contacter le SOA, il suffit de changer sa configuration pour mettre `any` au lieu de `127.0.0.1` dans le `listen-on`.
![Capture d’écran du 2024-12-26 05-24-07](https://github.com/user-attachments/assets/f446afc7-171b-47d9-a05d-c6b983dec8ae)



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

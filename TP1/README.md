## Etape 1

1. Une machine virtuelle est un environnement logiciel qui nous permet d'héberger une autre machine (os, des ressources de calculs, stockage et réseau) sur notre machine hôte

2. Isolation, choix des ressources, moins de serveur (car plusieurs VM sur un serveur physique) => moins de maintenance

3. En tant qu'utilisateur, on ne peut pas savoir si on travaille sur une machine virtuelle une fois configurée et connecté cependant la connexion et la configuration est plus complexe.

# Etape 2

1. un conteneur est un environnement permettant de regrouper des applications et leurs dépendances (librairies, logiciels…). Un conteneur ne contient pas d'os mais doit tourner sur un os défini (partage le noyau de l'hote).

2. Les conteneurs sont hébergés sur un Os hôte contrairement aux VM qui dépendent directement de l'hyperviseur (qui peut être sans OS). Une VM a ses propres ressources physiques virtualisées alors que le conteneur exploite directement les ressources de la machine hôte.

3. Ils permettent d'isoler une application et ses dépendances, c'est plus facilement reproductible qu'une VM notamment car c'est plus léger et fonctionnel. C'est egalement beaucoup plus rapide au demarrage.

# Etape 3

1. Il permet de créer plusieurs conteneurs avec les memes spécifications rapidement (meme image). On limite aussi les erreurs manuelles si on doit en deployer beaucoup.

2. l'image docker est en mode lecture seule par contre le conteneur docker est en mode d'exécution. Une image peut donner plusieurs conteneurs.

# Etape 4

1. Docker Compose remplace une suite de commande pour lancer manuellement une app et il permet de lancer plusieurs conteneurs en 1 seule commande, ça simplifie la gestion de plusieurs services.

2. Le fichier docker-compose.yml permet d'ordonnancer la creation et le lancement des conteneurs et de l'application. Il decrit de façon declarative les services, leurs images, les ports...

3. Il y a des limitations de ressources. Il ne peut pas lancer des conteneurs à l'infini. Ca ne fonctionne que sur un seul hote (donc une machine).

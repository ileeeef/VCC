# TP1

## Etape 1

1. Quel est le rôle de VM-K8s dans l’architecture mise en place? Quelle est la différence entre
cette machine et les nœuds workers?

Le VM-K8s joue un role de master kubernetes dans l'architecture de cluster kubernetes, la différence netre le master et le workers qu'il a une adresse ip flottante lié à lui qui lui permet d'accèder aux autres VMs or que le contaire est impossible.

2. Pourquoi le Docker Registry et le master Kubernetes sont-ils installés sur deux VMs diffé
rentes?

Ils sont installés sur deux VMs différentes pour séparer leurs rôles, améliorer la sécurité et éviter les conflits de ressources

3. Le script d’installation vous a permis d’installer Kubernetes sans exécuter manuellement
toutes les commandes nécessaires. Citez les opérations importantes réalisées par le script
master et expliquez très brièvement en quoi elles sont nécessaires au fonctionnement du
cluster.

-----------------------------------------------
## Etape 2

1. Quel est le rôle d’un Deployment dans Kubernetes? Pourquoi ne déploie-t-on pas directement
un Pod?

Un Deployment Kubernete sdécrit ce que Kubernetes doit exécuter: quelle image conteneur utiliser, combien de replicas (Pods) créer, comment les identifier, où les exécuter.. 
On ne deploit pas directement sur un pod car il exécute directement l'application par contre le deployment s'assure que les Pods nécessaires existent et fonctionnent correctement


2. Quelle est la différence entre une image Docker, un Pod et un Deployment? Comment les 3
sont-ils liés ?

-----------------

3. Expliquez le principe de réconciliation. Quelle composante Kubernetes est responsable de ce
comportement?

------
la composante responsable de ce comportement est le deployment

## Etape 3

1. Pourquoi ne peut-on pas simplement utiliser l’adresse IP du Pod calculator-calc pour permettre
à un utilisateur d’accéder à l’application?

Un Pod possède une adresse IP qui peut changer lorsqu’il est supprimé et recréé : il serait donc problématique pour un utilisateur de communiquer directement avec l’adresse IP du Pod 

2. Comment Kubernetes sait-il que le Service calculator-calc doit transmettre les requêtes au
Pod de calculator-calc?

On créé un service dans le dossier "configuration" du calc-service avec u app name qui doit être identique à celui donné dans le Deployment, sans quoi le Service ne fera pas le lien avec les Pods à exposer

3. Quelle est la différence entre le port exposé, le port cible et le NodePort utilisés dans votre
architecture?

Le port exposé est le http, le port cible est le port du conteneur et le NodePort permet d’exposer le Service sur un port de la VM qui héberge le nœud Kubernetes

## Etape 4

1. Pourquoi les quatre microservices utilisent-ils un port de type ClusterIP, tandis que calc
service utilise un port de type NodePort?

car Les Pods ne peuvent pas être utilisés directement par calc-service


2. comment Kubernetes permet-il au frontend de contacter le backend sans connaître l’adresse
IP du Pod?
-----

3. On propose de configurer le frontend avec l’adresse IP actuelle des Pods backend (sum, sub...),
par exemple "http ://10.x.x.x :<PORT>". Pourquoi cette solution n’est-elle pas adaptée à
Kubernetes?
----------

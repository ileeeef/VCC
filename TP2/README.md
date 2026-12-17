# Etape 1

1. Le reseau prive permet aux VMs de communiquer entre elles et le routeur externe permet de relier le reseau privé et le reseau public. Il permet aussi d'isoler des autres clients

2. Pour s'adapter à chaque besoin des clients : calcul, stockage, reseau, coût... 

3. Internet -> IP flottante -> réseau externe (entrée par passerelle) -> routeur -> reseau prive (net-discovery) ->security group -> VM


# Etape 2

1. Pour se connecter en SSH il faut  : creer le reseau, le groupe de securite (autoriser le SSH), creer cles SSH, lancer la VM (choisir l'image,le gabarit... ), donner une ip flottante à la VM (qu'elle soit accessible depuis le reseau public) puis commande de connexion ssh avec la cle 

2. Adresse IP privée : adresse de la VM sur le reseau interne, communication entre les vm du reseau interne, non joignable depuis exterieur.  
Adresse IP flottante : adresse publique de la VM, visible depuis l’extérieur, sert de point d’entrée. Elle est traduite par le routeur pour rediriger vers IP privée  
Groupes de sécurité : pare-feu virtuel, décident quel trafic est autorisé à atteindre la VM 

3. Les adresses publiques sont rares et couteuses alors ce serait trop couteux d'associer à chaque VM une IP publique. Les Ip flottante sont reattribuable donc pratique. Pour les IP privées elles sont reutilisable d'un projet à l'autre (en fonction des reseaux privees)
D'un point de vue securité, isole les VM du reseau public direct est positif


# Etape 3

1. Une adresse IP publique rend la VM joignable, mais ne dit rien sur ce qui doit être autorisé. Les Security Groups sont le pare-feu , sans regle les connexions sont bloquées, il donne acces sueleument aux ports necessaires

2. PC -> Internet -> IP flottante -> routeur -> reseau privé -> Security Group ->  VM -> hello-api


# Etape 4

1. Image officielle : OS vierge (fourni et maintenu par le fournisseur)
Snapshot : copie de l'etat de la VM à un instant donné (OS, config, logiciels ...)

2. Ajuster CPU/RAM à la charge sans avoir à réinstaller, payer uniquement ce dont on a besoin, rapide et sans perte de configuration.

3. Pour dupliquer un environnement complet deja configuré, pour avoir une sauvegarde avant une manip risquée et pouvoir restaurer à l'identique



# Etape 1

```mermaid
flowchart TB
    User(["Utilisateur (Internet)"])
    Router["routerdefault"]

    User -->|"HTTP POST : 194.199.106.109:50000"| Router

    subgraph Net["Réseau privé net-calc : 192.168.10.0/24 (groupe de sécurité vcc-3)"]
        subgraph VM1["vm-calc (insa-tiny) + IP flottante 194.199.106.109"]
            C1["Conteneur calc-service<br/>port 80 (publié sur 50000)"]
        end
        subgraph VM2["vm-sum (insa-tiny)"]
            C2["Conteneur sum-service<br/>port 50001"]
        end
        subgraph VM3["vm-sub (insa-tiny)"]
            C3["Conteneur sub-service<br/>port 50002"]
        end
        subgraph VM4["vm-mul (insa-tiny)"]
            C4["Conteneur mul-service<br/>port 50003"]
        end
        subgraph VM5["vm-div (insa-tiny)"]
            C5["Conteneur div-service<br/>port 50004"]
        end
    end

    Router --> |"TCP 50000 -> 80"|C1
    C1 -->|"HTTP 50001"| C2
    C1 -->|"HTTP 50002"| C3
    C1 -->|"HTTP 50003"| C4
    C1 -->|"HTTP 50004"| C5
```

On a repris comme dans le TP d'avant, l'envoi du  port 50000 de la VM sur le port 80 du conteneur pour calc-service.

# Etape 2

1. point d'entree public, proxy ssh (pour se connecter aux autres VM on passe par elle), recoit les requetes des utilisateurs (car calc-service) puis redirige vers micro-service correspondant

2. Nos services sont isolés, la panne d'une VM n'entraine pas l'arret complet de l'application et les services internes ne sont pas directement exposés. On a egalement des ressources dediées pour chaque service 

# Etape 3

1. HTTP depuis Internet vers vm-calc (pour faire les requetes) entree port 50000 redirige vers 80 conteneur 
calc-service vers sum,sub,mul et div : entree port 50001, 50002, 50003, 50004 des vm correspondantes  
Pouvoir faire ssh depuis hote donc TCP 22 vers vm-calcl depuis exterieur + TCP 22 sur tout le groupe de securite  
\+ ICMP dans groupe de secu pour pouvoir ping

2. On diminue la surface d'attaque en ouvrant que les ports necessaires. Par exemple, les ports des vm des micro-services ne sont pas joignables depuis Internet seulement celui de l'orchestrateur (vm-calc)

3. On ne peut pas utiliser docker compose sur toutes les VM en simultané car il pilote un seul hote Docker or ici on est sur plusieurs machines (donc hote). On pourrait par contre utiliser Kubernetes pour faire ça 👀

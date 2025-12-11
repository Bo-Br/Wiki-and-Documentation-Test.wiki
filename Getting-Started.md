# A Faire

#### donc : 
1. Tu fais ça

2. Puis tu fais ça

    2.1 En faisant ça 

    2.2 Puis ça


```mermaid
graph TD
    A[Début] --> B{Utilisateur connecté?}
    B -->|Oui| C[Afficher dashboard]
    B -->|Non| D[Page de connexion]
    D --> E[Saisir identifiants]
    E --> F{Identifiants valides?}
    F -->|Oui| C
    F -->|Non| G[Afficher erreur]
    G --> D
```
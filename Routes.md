# Documentation des routes

### Récupérer tous les niveaux

**Route:** `/api/v1/niveaux`  
**Méthode:** `GET`

#### Description
Cette route permet de récupérer tous les niveaux présents dans la base de données.

#### Réponse
- **Succès (200 OK):**
  ```json
  [
    {
      "id_": int,
      "nom": "string",
      "description": "string",
      "duree": int,
      "difficulte": "string",
      "couleur": "string",
      "nbEvent": int
    },
    {
     ...
    }
  ]
  ```
- **Erreur (404 Not Found):**
  ```json
  {
    "error": "Aucun niveau trouvé"
  }
  ```


---


### Vérifier l'existence et l'association d'un module et d'un matricule

**Route:** `/api/v1/verify?matricule=<matricule>&module=<module>`  
**Méthode:** `GET`   
*P.S:* Les paramètres matricule et module peuvent être interchangés d'ordre dans l'appel.

#### Description
Cette route permet de vérifier si un matricule et module donnés sont liés. Si c'est le cas, leurs description et instructions sont retournés.

#### Paramètres
- `matricule` (str, case-sensitive) : Le matricule à vérifier (ex: `ABC123`, `XYZ789`).
- `module` (str, case-sensitive) : Le nom du module parmi `"Lights"`, `"Bipolarite"`, `"PatPlay"`, `"Fils"`.

#### Réponse
**Si le module et le matricule existent et sont liés :**

- **Succès (200 OK)**
  - **Si le module est `PatPlay` :**
    ```json
    {
      "description": "string",
      "instructions1": [
        {"attribut": "valeur",
         "...": "..."
        }, 
        {
         ...
        }
      ],
      "instructions2": [
        {"attribut": "valeur",
         "...": "..."
        },
        {
         ...
        }
      ]
    }
    ```
  - **Si le module est autre que `PatPlay` :**
    ```json
    {
      "description": "string",
      "instructions": [
        {
          "attribut": "valeur",
          "..." : "..."
        },
        {
         ...
        }
      ]
    }
  
    ```
**Si le module ou le matricule n'existe pas ou ne sont pas liés :**
  - **Erreur (404 Not Found)**
  
    ```json
    {
      "result": false
    }
    ```
  
---

### Créer un compte administrateur

**Route:** `/api/v1/admin`  
**Méthode:** `POST`  
**Body requis**:  
```json
{
  "pseudo": "pseudo",
  "mdp": "mdp",
  "token": "token"
}
```

#### Description
Cette route permet la création d'un nouvel administrateur. L'utilisation des tokens et le hashage de mot de passe sont utilisés lors de la création

#### Réponse
- **Succès (200 OK)**
 ```json
{
    "message": "La création de l'administrateur a bien été effectuée."
}
```

- Erreurs
  - **Mauvaise requête (400 Bad request)**
  ```json
  {
      "error": "Les informations sont incomplètes veuillez réessayer."
  }
  ```

  - **Absence de token (403 Forbidden)**
  ```json
  {
      "error":"La requête manque un token"
  }
  ```

  - **Token invalide (403 Forbidden)**
  ```json
  {
      "error": "Le token est expiré ou invalide"
  }
  ```

  - **Autre erreur de serveur (500 Internal Server Error)**
  ```json
  {
      "error": "Il y a un problème dans la création de l'administrateur."
  }

---

### Créer un compte utilisateur

**Route:** `/api/v1/utilisateur`  
**Méthode:** `POST`  
**Body requis**:  
```json
{
  "pseudo": "pseudo",
  "mdp": "mdp",
}
```

#### Description
Cette route permet la création d'un nouvel utilisateur. L'utilisation de hashage de mot de passe sont utilisés lors de la création..

#### Réponse
- **Succès (200 OK)**
 ```json
{
    "message": "La création de l'utilisateur a bien été effectuée."
}
```

- Erreurs
  - **Mauvaise requête (400 Bad request)**
  ```json
  {
      "error": "Les informations sont incomplètes veuillez réessayer."
  }
  ```


  - **Autre erreur de serveur (500 Internal Server Error)**
  ```json
  {
      "error": "Il y a un problème dans la création de l'utilisateur."
  }


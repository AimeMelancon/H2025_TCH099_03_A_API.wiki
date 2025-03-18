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
      "couleur": "string",
      "description": "string",
      "difficulte": "string",
      "duree": int
      "id": int
      "nbEvent": int
      "nom": "string"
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


### Récupérer un niveau spécifique

**Route:** `/api/v1/niveaux/<int:niveau>`  
**Méthode:** `GET`

#### Paramètres
- `niveau` (int) : L'ID du niveau à récupérer.

#### Réponse
- **Succès (200 OK):**
  ```json
  {
    "couleur": "string",
    "description": "string",
    "difficulte": "string",
    "duree": int
    "id": int
    "nbEvent": int
    "nom": "string"
  }
  ```
- **Erreur (404 Not Found):**
  ```json
  {
    "error": "Niveau non trouvé"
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
        {"carre": "valeur",
         "...": "..."
        }, 
        {
         ...
        }
      ],
      "instructions2": [
        {"id": "valeur",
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
  


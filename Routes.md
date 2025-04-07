# Documentation des routes

### Tester la connexion à l'API

**Route:** `/api/v1`  
**Méthode:** `GET`

#### Description
Cette route permet seulement aux applications utilisants l'API de vérifier si la connexion est bien établie.

#### Réponse
- **Succès (200 OK):**
```json
{
    "estConnecte": true
}
```

---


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
- **Niveau inexistant (404 Not Found):**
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
- `matricule`: Le matricule à vérifier (ex: `ABC123`, `XYZ789`).
- `module`: Le nom du module parmi `"Lights"`, `"Bipolarity"`, `"PatPlay"`, `"Wires"`.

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
### Un module, sa solution et un événement

**Route:** `/api/v1/module?=<module>`  
**Méthode:** `GET`   

#### Description
Cette route permet de générer un certain module avec des composantes aléatoires, ainsi que sa solution et récupérer un événement rattaché. 

#### Paramètres
- `module`: Le nom du module parmi `"Lights"`, `"Bipolarity"`, `"PatPlay"`, `"Wires"`.

#### Réponse
**Si le module existe**

- **Succès (200 OK)**
```json
{
    "module": {
        [...]
    },
    "eventData": {
        "id_": int,
        "nom": "string",
        "description": "string",
        "duree": int,
        "couleur": "string",
        "typeModule": "string",
        "matricule": "string"
    }
}
```
**Module inexistant (404 Not found)**:
```json
{
    "erreur": "Module non trouvé"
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
  "pseudo": "string",
  "mdp": "string",
}
```

#### Description
Cette route permet la création d'un nouvel utilisateur. L'utilisation de hashage de mot de passe sont utilisés lors de la création.

#### Réponse
- **Succès (200 OK)**
 ```json
{
    "message": "La création de l'utilisateur a bien été effectuée."
}
```

- **Erreurs**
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

---

### Vérification d'un token

**Route:** `/api/v1/testDeConnexion`  
**Méthode:** `POST`  
**Body requis**:  
```json
{
  "token": "string"
}
```

#### Description
Cette route vérifie si un token est donné est bel et bien valide.

#### Réponse
- **Succès (200 OK)**
 ```json
{
    "test": true
}
```

- **Erreurs**
  - **Token expiré ou invalide (403 Forbidden)**
  ```json
  {
      "error": "Le token est expiré ou invalide"
  }
  ```


  - **Token manquant (403 Forbidden)**
  ```json
  {
      "error": "La requête manque un token"
  }
  ```

---

### Se connecter à un compte

**Route:** `/api/v1/login`  
**Méthode:** `POST`  
**Body requis**:  
```json
{
  "pseudo": "string",
  "mdp": "string",
}
```

#### Description
Cette route permet de se connecter à un compte figurant dans la base de donnée.

#### Réponse
- **Succès (200 OK)**
 ```json
{
    
    "connexion": true,
    "utilisateur": "string",
    "admin": boolean,
    "token": "string"

}
```

- **Erreurs**
  - **Informations erronées (401 Unauthorized)**
  ```json
  {
      "error": "L'identifiant ou le mot de passe fournie n'est pas valide."
  }
  ```


  - **Autre erreur de serveur (500 Internal Server Error)**
  ```json
  {
      "error": "Échec de la connexion veuillez réessayer: {erreur}"
  }


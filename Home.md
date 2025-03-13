_`/api/v1/instructions/<matricule>`_ :  
    Cette route récupère les instructions apartenant à un certain matricule choisie.
<code><div class="no-copy">
<p>
   <Strong> Paramètres </Strong> </Strong>: 
      matricule (str): Le matricule lui-même, qui est un string d'une longueur de 6 charactères
    <Strong>Retour</Strong>:
</p>
<p>
      Si le matricule existe: 
        {"description": [...], "id": [...], "nom": [...]}
        Réponse HTTP: 200 OK
</p>
<p>
      Sinon:
</p>
<p>
        {"error": "Aucun niveau trouvé"}
        Réponse HTTP: 404 Not Found
</p>
</div></code>

    /api/v1/instructions/<matricule>


_`/api/v1/<module>/<matricule>`_ :  
    Cette route vérifie si le nom du module est présent, si le matricule existe et s'ils sont liés. 
<code><div class="no-copy">
<p>
     <Strong> Paramètres </Strong>: 
      module (str): Le nom du module
      matricule (str): Le matricule lui-même, qui est un string d'une longueur de 6 charactères.
</p>
<p>
    <Strong>Retour</Strong>:
</p>
<p>    
      Si le module et matricule spécifiés existe existe dans la base de données, et s'ils sont liés:
        {"result": true}  
        Réponse HTTP: 200 OK
</p>
<p>
      Sinon:
        {"result": false}
        Réponse HTTP: 404 Not Found
</p>
</div></code>

    /api/v1/<module>/<matricule>

_`/api/v1/niveaux`_ :
    Cette route récupère tous les niveaux présents dans la base de données.
<code><div class="no-copy">
<p>
<Strong>Retour</Strong>:
</p>
<p>
      S'il y a des niveaux:
        Une liste de dictionnaires (hashmaps)  tel que:
        [{"color" : (string), "description": (string), "difficulty": (string), "duration": (integer), "id": (integer), "nom": (string)}, ...]
        Réponse HTTP: 200 OK
</p>
<p>
      Sinon:
</p>
<p>
        {"error": "Instruction non trouvée."}
        Réponse HTTP: 404 Not Found
</p>
</div></code>

    /api/v1/niveaux

 _`/api/v1/modules/<module>`_ :
    Cette route récupère un module par son nom.
<code><div class="no-copy">
<p>
 <Strong>Paramètre</Strong>: 
      module (str): Le nom du module
</p>
<p>
    Retour:
</p>
<p>
      Si le module existe:
        {"nom" : (string), "schema": (string)}
        Réponse HTTP: 200 OK
</p>
<p>
      Sinon:
</p>
<p>
        {"error": "Module non trouvé"}
        Réponse HTTP: 404 Not Found
</p></code>

    /api/v1/modules/<module>
Bienvenue sur le Wiki de **annuaire-sante-fhir** !

# Où puis-je trouver les StructureDefinition ? # 
Les StructureDefinition sont disponibles ici : 
* [Simplifier.net](https://simplifier.net/Modelisationdesstructuresetdesprofessionnels)  
* [Github.com/ansforge](https://github.com/ansforge/ModelisationFHIRdesacteursdesante)

# Quels paramètres de recherche sont implémentés sur IRIS DP ? # 
Tous paramètres de recherche disponibles sont accessibles via le CapabilityStatement : 
* [CapabilityStatement.json](https://github.com/ansforge/annuaire-sante-fhir-documentation/tree/main/metadata/CapabilityStatement/CapabilityStatement.json)
* [CapabilityStatement.xml](https://github.com/ansforge/annuaire-sante-fhir-documentation/tree/main/metadata/CapabilityStatement/CapabilityStatement.xml)

# Où puis-je trouver le nom du Practitionner ? #
Le nom et le prénom d'exercice du PS sont restitués au niveau de la ressource PractitionerRole. 
La recherche par nom et par prénom ne peut se faire que sur la ressource practitionerRole en utilisant le paramètre "name" pour le prénom 
et/ou le nom, "given" sur le prénom ou "family" sur le nom de famille. 

# Pourquoi le nom et le prénom ne sont pas présents dans la ressource Practitioner ? #
Dans la ressource Practitioner : c'est le nom et le prénom d'usage de la personne provenant de son état civil qui sont présents or 
ces données ne sont pas publiques donc pas restituées par IRIS DP. Ces données seront présentes dans le service données à accès restreint.

# Que signifie le code IDNST dans la ressource Organization?
Dans la ressource Organization dans identifier, on a le code : IDNST qu'est ce qu'il signifie ?

      {
        "use": "official",
        "type": {
          "coding": [
            {
              "system": "[http://interopsante.org/CodeSystem/fr-v2-0203"](http://interopsante.org/CodeSystem/fr-v2-0203%22),
              "code": "IDNST"
            }
          ]
        },
        "system": "urn:oid:1.2.250.1.71.4.2.2",
        "value": "001604103000"
      },

IDNST : IDentification Nationale de la STructure  
Correspondance dans le MOS : idNat_Struct (https://mos.esante.gouv.fr/4.html#_f6152a96-2f8f-4f69-89f5-18f024d4b4d8)
Mise en correspondance FHIR R4: Organization.identifier

# Puis-je trier les résultats retournés par l'API? 
Non, nous prenons pas en charge le paramètre _sort
 
# Est-ce que le lien « Next » que nous avons dans la réponse paginée à une requête porte le contexte de toute la requête ?  
Oui, consultez ce lien pour plus d'information https://github.com/ansforge/annuaire-sante-fhir-serveur/blob/main/docs/technical-notes/search-consistency.md
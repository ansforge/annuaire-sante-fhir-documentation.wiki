Bienvenue sur le Wiki de **annuaire-sante-fhir-documentation** !

Une documentation complète sur l'API FHIR de l'Annuaire Santé en libre accès est disponible sur le [lien suivant](https://ansforge.github.io/annuaire-sante-fhir-documentation/). 

# Où puis-je trouver le CapabilityStatement FHIR ? # 
Le CapabilityStatement FHIR (ou metadata) correspondent à l'ensemble des spécifications techniques du serveur FHIR. Vous pourrez trouver:
* les ressources disponibles
* les paramètres de recherche (search parameters)
* les modificateurs de résultats de la recherche (modifying search results). 

Pour plus d'informations, consulter la [documentation](https://ansforge.github.io/annuaire-sante-fhir-documentation/pages/guide/version-2/getting-started/test-api.html).

# Où puis-je trouver le nom du Practitionner ? #
Le nom ou prénom d'exercice du professionnel sont restitués au niveau de la ressource Practitioner. Ces données sont situées sur cette ressource car elles sont liées à l'exercice professionnel. La recherche par nom peut se faire de deux manières:
* Soit via le paramètre de recherche name (pour le prénom et le nom)
* Soit via les paramètres de recherche dédiés family (nom de l'exercice professionnel) ou given (prénom de l'exercice professionnel)


# Que signifie le code IDNST ou IDNPS ?
Ces codes sont présents sur la ressource Organization ou Practitioner.
* dans la ressource Practitioner : le code IDNST correspond à l'identifiant national de la structure
* dans la ressource Organization : le code IDNPS correspond à l'identifiant national du professionnel de santé
 

# Est-ce que le lien « Next » que nous avons dans la réponse paginée à une requête porte le contexte de toute la requête ?  
Oui, consultez le [lien suivant](https://ansforge.github.io/annuaire-sante-fhir-documentation/).  pour plus d'information.
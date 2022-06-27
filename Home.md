Bienvenue sur le wiki de **annuaire-sante-api-openfhir** !

# StructureDefinition # 
Les StructureDefinition sont disponibles ici : 
* [Simplifier.net](https://simplifier.net/Modelisationdesstructuresetdesprofessionnels)  
* [Github.com/ansforge](https://github.com/ansforge/ModelisationFHIRdesacteursdesante)

# Quelques exemples de  requêtes # 
**CapabilityStatement :**
* Tous les paramètres de recherche implémentés sur IRIS DP sont accessibles via le CapabilityStatement
-->  _https://[server-url]/fhir/metadata?_

**Organization :**
* Lire toutes les Organization -->  _https://[server-url]/fhir/Organization?_
* Rechercher toutes les structures se trouvant dans la ville de Lyon (code postal : 69002)
-->  _https://[server-url]/fhir/Organization?address-postalcode:exact=69002_
* Rechercher toutes les structures possédant un numéro FINESS
-->  _https://[server-url]/fhir/Organization?identifier=http://finess.sante.gouv.fr%7C_
* Rechercher tous les établissements publics de santé (code NOS : SA01)
-->  _https://[server-url]/fhir/Organization?type=https://mos.esante.gouv.fr/NOS/TRE_R02-SecteurActivite/FHIR/TRE-R02-
SecteurActivite%7CSA01_

**Device :**
* Appel de la ressource Device pour restituer les données correspondant aux activités de soin et équipements sociaux 
-->  _https://[server-url]/fhir/Device?_
* Lire tous les Device ayant été modifiés depuis le 22 avril 2022 inclus -->  _https://[server-url]/fhir/Device&lastUpdated=ge2022-04-22_

**Practitioner :**
* Lire tous les Practitioner 
-->  _https://[server-url]/fhir/Practitioner?_
* Appel de la ressource Practitioner correspondant à un PS spécifique à l’aide son identifiant logique
-->  _https://[server-url]/fhir/Practitioner/003-137167_
* Rechercher tous les professionnels de santé ayant comme code civilité « MME »
-->  _https://[server-url]/fhir/Practitioner?name:exact=MME_
* Rechercher tous les professionnels de santé dont le nom de domaine de leurs messageries sécurisées de santé est « @medecin.mssante.fr »
-->  _https://[server-url]/fhir/Practitioner?mailbox-mss:contains=@medecin.mssante.fr_
* Rechercher le PS qui possède comme messagerie sécurisé de santé : monsieur.patate@toystory.mssante.fr
-->  _https://[server-url]/fhir/Practitioner?mailbox-mss:exact=monsieur.patate@toystory.mssante.fr_
* Rechercher tous les PS possédant un numéro RPPS
-->  _https://[server-url]/fhir/Practitioner?identifier=http://rpps.fr%7C_

**HealthcareService :**
* Appel de la ressource HealthcareService pour restituer les données correspondant aux activités de soin et équipements sociaux 
-->  _https://[server-url]/fhir/HealthcareService?_
* Appel de la ressource HealthcareService correspondant à une données complémentaire FINESS spécifique à l’aide son identifiant logique
-->  _https://[server-url]/fhir//HealthcareService/004-19605372?_
* Obtenir tous les équipements sociaux et activités de soins rattachés à une seule et même structure
-->  _https://[server-url]/fhir//HealthcareService?organization=001-01-440000719_
* Rechercher toutes les données complémentaires FINESS dont leurs données ont été mises à jours avant le 18/08/2022
-->  _https://[server-url]/fhir//HealthcareService?_lastUpdated=le2022-06-18_

# CapabilityStatement #
* [CapabilityStatement.json](https://github.com/ansforge/annuaire-sante-api-openfhir/blob/main/metadata/CapabilityStatement.json)
* [CapabilityStatement.xml](https://github.com/ansforge/annuaire-sante-api-openfhir/blob/main/metadata/CapabilityStatement.xml)
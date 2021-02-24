The ChemReg 2.0 prototype system has three core components: an API server built with the Django REST Framework; a user interface built in the VueJS framework; and Resolver, another API built in the Python Flask framework. Each component can be deployed and run in a Docker container specified in its respective code repository, following the "Deploying with Docker" instructions in each repository's documentation. Other operational details for each component are documented in the respective repositories' wiki pages.

## ChemReg 2.0 API
The Chemcurator API is a Django REST Framework service with a PostgreSQL database providing model persistence. Compounds, Substances, and Lists are published as serialized resources, and custom serializers and controlled vocabularies ensure the validity of the resources' descriptive attributes. The API is compliant with the [JSON:API](https://jsonapi.org/) standard. All of the CRUD functions of the API enforce business logic through the Dajngo REST Framework's serializer objects. 

`LINKS TO FLOWCHART PDFS GO HERE`

## ChemReg 2.0 Front End
The user interface was designed in VueJS and depends upon the ChemReg API and Resolver API for its data. Users can draw and edit defined and ill-defined chemical compounds with the [Ketcher](https://github.com/Chemical-Curation/chemcurator_vuejs/wiki/Ketcher) and [Marvin JS](https://github.com/Chemical-Curation/chemcurator_vuejs/wiki/Marvin-JS) tools, respectively. 

## ChemReg Resolver
The Resolver is a web service that accepts unstructured identifiers and returns a list of curated compound or substance IDs. It is a standalone web service, built in the Flask Python framework. A PostgreSQL database stores a collection of key-value pairs, where the keys are Substance or Compound DTX IDs and the values are semi-structured collections of identifiers. A management command in the `chemcurator_django` environment populates the Resolver with indexed versions of the Compound and Substance records.
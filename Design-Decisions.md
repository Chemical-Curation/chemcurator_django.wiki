# Design decisions that inform the ChemReg 2.0 system

The EPA product team specified ChemReg 2.0 as a Single Page Application (SPA) client with a REST API server to provide data. 

## Django REST Framework API Back End

After deploying and customizing the Django REST Framework (DRF) for Factotum, the team chose to use it as the API server for ChemReg. The complex serialization and deserialization DRF provides is well-suited to the complex business logic of chemical curation. 

## VueJS Front End

There are numerous frameworks for building SPA clients, and the ChemReg team selected [VueJS](https://vuejs.org/) for its active development and its integration with the [Vuex state management library](https://vuex.vuejs.org/).

## Resolver

The Flask API framework was chosen because it offers a smaller footprint than Django REST Framework, and the Resolver is not responsible for the complex serialization and deserialization tasks that the Chemcurator backend handles. 

The Resolver's search engine-like function is better served by an index of semi-structured documents than by a rigidly normalized Object Relational Model (ORM), so the team chose to store indexed substances and compounds as documents in PostgreSQL. Indexing logic can then be maintained separately from the REST API's data model. 

## Compound Editors

The compound editors are user interfaces for the display and editing of defined and ill-defined chemical compounds. The VueJS front end interacts with containerized instances of each editor through an assigned port, and sends structure changes to the API when necessary.

### Ketcher

EPA's development staff had already customized the [Ketcher open-source chemical structure editor](https://lifescience.opensource.epam.com/ketcher/) when work began on ChemReg 2.0, and the [custom fork](https://github.com/Chemical-Curation/ketcher) was integrated into the application stack. 

### MarvinJS

Unlike Ketcher, which is open source, the [MarvinJS editor](https://chemaxon.com/products/marvin-js) is a licensed product and has not been customized for Chemreg.

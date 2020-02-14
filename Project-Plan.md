**Goal**  
Develop a user interface and suite of APIs for registering chemical lists and curating substances, to allow for centralized management of chemicals

**In Scope**
- Critical functionality for chemical curation
   - Registering chemical lists
   - Curating chemicals (creating/storing compounds, transformation of structural formats, generating Inchi Keys, validating inputs meet structural formatting requirements, system for chemical resolution through defined synonyms including aggregrating the resolution of multiple identifiers into a single score, automated mapping between a source-substance and a generic substance including updating mappings as reference data is updated, document storage for SciFinder reports, integration of graphical editor for drawing chemical structures)
     - creating/storing com
- APIs allowing for the above to occur programatically (i.e. outside of UI)
- Work necessary to mitigate disruption to current users of ChemReg/DSSTox (e.g. interim solutions may need to be developed to avoid disruption of critical work, training on APIs will need to occur)

**Out of Scope**
- Storage of phys-chem properties
- Storage of QSAR models and descriptors for modeling
- Chemical Storage Management

**Dependencies**  
All of the below are currently dependent on or will be linked to ChemReg/DSSTox, therefore plans must be put into place to mitigate disruption to these services during the ChemReg transition, to plan for integration of new ChemReg APIs with relevant tools/projects below, and to make alternate plans for storage of data currently stored in DSSTox
- Interaction with NCD
- Integration with CCD through data integration layer
- ChemTrack/InVitroDB
- Chemical properties
   - Storage of chemical properties (need to alter connectivity with DSSTox)
   - Loading of chemical properties through the UI will no longer be available
- Storage of QSAR models
- Storage of descriptors used for modeling
- Current access of researchers to DTXSIDs (PIs will need to alter code to switch from directly accessing DB to using APIs; training of PIs and technical assistance may be needed)

**Epics**  
ChemReg UI  
Compounds API  
Substance API  
Research API  
Resolution API  
Lists API  
Mitigate Service Disruption  
Service Cut-over
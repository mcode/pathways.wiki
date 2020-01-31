# Overview
![pathways_architecture_20191205](https://user-images.githubusercontent.com/13512036/73575246-c793b600-4445-11ea-83b3-df89c9eb3a2f.jpg)

(Source for this diagram, from https://draw.io : [pathways_architecture_20191205.xml.txt](https://github.com/mcode/pathways/files/4141464/pathways_architecture_20191205.xml.txt) -- rename to .xml)

# Evaluation Engine
The Evaluation Engine represents the core function that identifies where a patient is on a pathway. It takes as input a FHIR bundle representing one patient and a pathway definition, and returns the patient's current location on the pathway, documentation of previous steps from the pathway, and the recommendation at the patient's current location in the pathway, if any. For more specifics on the data model, see [Pathway Data Model](pathway-data-model).

### CQL Extractor
(see src/engine/cql-extractor.ts)
The CQL extractor takes the CQL library referenced in the Pathway, along with the CQL referenced in all recommendation states within the pathway, to construct a single CQL document. Each state within the pathway contains a CQL expression which is used to determine whether the patient has already gone through the given state or not.

### CQL Converter
(see src/engine/cql-to-elm.ts)
The CQL document from the previous step is sent to the CQL-to-ELM webservice (URL configurable) to convert the CQL into an executable format, ELM.

### ELM Executor
(see src/engine/elm-executor.ts)
The ELM from the previous step is executed against the patient's FHIR record, to produce a set of results for all the CQL expressions used in the pathways.

### Pathway Locator
(see src/engine/output-results.ts)
The results from the ELM executor are used to step through the pathway one state at a time to find the first state where the result of the CQL is either missing or indicates incomplete. (for instance a medication regimen may be started but not yet finished)
The pathway locator returns the patient's current location on the pathway, documentation of previous steps from the pathway, and the recommendation at the patient's current location in the pathway, if any.

# Visualization

Work in progress. 

# Referenced Libraries and Projects

 - **fhir-client**: https://github.com/smart-on-fhir/client-js
 - **Pathways Service**: https://gitlab.mitre.org/mcode/pathways-server
 - **CQL-to-ELM Webservice**: https://github.com/cqframework/cql-translation-service

 - **(TBD if needed) shim server**: https://github.com/standardhealth/proxy-shim




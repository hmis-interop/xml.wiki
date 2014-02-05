# Rationale for Logical Model
A [logical model](http://en.wikipedia.org/wiki/Logical_data_model) is useful for defining the relationships between things (objects/actors/entities) in your data model.  A logical model is not database specific, like an entity relational model.  Usually a [conceptual model](http://en.wikipedia.org/wiki/Conceptual_data_model) is first defined before a logical model, and some of this has been done by means of the "HMIS Glossary of Terms" based on the various iterations of the federal HMIS Data Standard.  

# Changes Needed to Logical Model
The existing data model (see section below) provided with the HMIS 3.0 Schema documentation should be modified to clarify usage and accommodate pending changes to HMIS Data Standard expected in 2014.

#Existing Work
## Logical model for HUD HMIS XML 3.0 (current)
![UML Class Diagram for HUD HMIS XML 3.0](http://xsd.alexandriaconsulting.com/trac/export/1078/tags/HUD_HMIS_XML/HUD_HMIS_XML_3.0-RC5-final/class_diagram.png)

-the source file for this diagram is located [here](https://github.com/hmis-interop/xml/blob/master/doc/HUD_HMIS_UML.zargo) in the repository.  It is written using the open source Argo UML program: [http://argouml.tigris.org](http://argouml.tigris.org)

-the logical model uses a AIRS XSD 3.1 logical model

-we need to determine if current CSV format fits this model.  If not, we should harmonize them with a revision to this model.

## Preliminary logic model for March 2010 HMIS Data Standards
This is an approximation of the logical model assumed by the APR Programming Specifications and the March 2010 HMIS Data Standards.
![Preliminary Diagram for HMIS Data Standards]
(https://www.lucidchart.com/publicSegments/view/52d6b65a-da08-49dc-8bba-532a0a00c655/image.png)

## food for thought: Cross government agency interoperability model project (NIEM): 

 * https://www.niem.gov/technical/Pages/niem-uml.aspx

 * Draft logic model by NIEM Human Services Domain 
![from http://www.acf.hhs.gov/nhsia-definition HHS ACF Interoperability Project](https://github.com/hserv/open-human-services/blob/master/doc/NHSIA_conceptual_data_model.jpeg?raw=true)
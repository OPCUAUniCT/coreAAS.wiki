# ConceptDictionaryType, ConceptDescriptionType, EmbeddedDataSpecificationType, DataSpecificationType and DataSpecificationIEC61360Type

![Prova](https://raw.githubusercontent.com/OPCUAUniCT/coreAAS/master/images/concepts.jpg)

## ConceptDictionary attributes
The following table summarizes all the attributes belonging to the entity ConceptDictionary.

| Attribute (*=mandatory) | Type | OPC UA Mapping | Notes |
| --------- | ---- | -------------- | ------|
| **idShort*** | string | N/A | idShort is allowed in the XML/JSON schema of AAS but the specification says that is Not Allowed for the AssetAdministrationShell entity. |
| **category** | string | N/A | |
| **description** | [langString] 0...* | UA Property containing an Array of Localized Text | ⚠️  Not yet properly implemented in the current version. _description_ contain only a LocalizedText and not an array. |
| **parent** | Reference | N/A | ⚠️  In the Schema it is a string but in the specification it is a Reference. This in an incongruence.|
| **conceptDescription** | [Reference] 0...* | UA Object of FolderType named *ConceptDescriptions* | |

## Notes

## ConceptDescription attributes
The following table summarizes all the attributes belonging to the entity ConceptDescription.

| Attribute (*=mandatory) | Type | OPC UA Mapping | Notes |
| --------- | ---- | -------------- | ------|
| **identification*** | Identifier | UA Property | _identification_ is of type Identifier. An OPC UA Structured DataType has been defined in order to map such a type.|
| **administration** | AdministrativeInformation | UA Object referred with HasComponent | The ObjectType AdministrativeType maps the type AdministrativeInformation. An ObjectType is used because Administrative information is an HasDataSpecification entity in the AAS metamodel.|
| **idShort*** | string | N/A | idShort is allowed in the XML/JSON schema of AAS but the specification says that is Not Allowed for the AssetAdministrationShell entity. |
| **category** | string | N/A | |
| **description** | [langString] 0...* | UA Property containing an Array of Localized Text | ⚠️  Not yet properly implemented in the current version. _description_ contain only a LocalizedText and not an array. |
| **parent** | Reference | N/A | ⚠️  In the Schema it is a string but in the specification it is a Reference. This in an incongruence.|
| **hasDataSpecification** | [Reference] 0...* | EmbeddedDataSpecificationType instances referenced by HasEmbeddedDataSpecification | More details about this in the EmbeddeddataSpecificationType instances. |
| **isCaseOf** | Reference | UA Object of AASReferenceType | |

## Notes

# EmbeddedDataSpecificationType

HasDataSpecification entities in the AAS metamodel can feature a Data Specification Template. This means that instances of a same entity (or class) can have additional and different attributes, based on the template they are referring. A feature like this is not possible to implement in OPC UA since it requires that Object of the same ObjectTypes feature additional Properties on the basis of another Object (which is the template). A feature like this is possible if implemented in an OPC UA SDK but it's out of the modelling rule of OPC UA.
The idea here used is based on the XML/JSON serialization of AAS, which declares an object name EmbeddedDataSpecification which wrap two things:

- A reference to the Data Specification template, and
- An object (whose structure depends on the aforementioned reference) featuring the additional attributes with actual values.

In CoreAAS, EmbeddedDataSpecificationType has been defined for this purpose. Instances of this ObjectType must be defined for HasDataSpecification Entities and referenced by means of HasEmbeddedDataSpecification References.

# DataSpecificationType

This is an abstract ObjectType representing a supertype for all the Data Specification Template. If a new DataSpecificationTemplate should be defined, then a new subtype of this ObjectType must be created to define the additional properties provided from such a new template. Instances of these subtypes must be inserted as component of an EmbeddedDataSpecificationType instances. 
All the subtypes od DataSpecificationType must expose an Identification Property, since they must be referenced inside the EmbeddedDataSpecificationType instances. 
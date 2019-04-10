# SubmodelElementCollectionType

This ObjectType represents a SubmodelElementCollection entity. The structure of this ObjectType is depicted in the following picture:

![Prova](https://raw.githubusercontent.com/OPCUAUniCT/coreAAS/master/images/submodelelementcollectiontype.jpg)

## SubmodelElementType attributes
The following table summarizes all the attributes belonging to the entity SubmodelElement.

| Attribute (*=mandatory) | Type | OPC UA Mapping | Notes |
| --------- | ---- | -------------- | ------|
| **idShort*** | string | UA Property |  |
| **category** | string | UA Property with Enumeration DataType | |
| **description** | [langString] 0...* | UA Property containing an Array of Localized Text |  |
| **parent** | Reference | UA Object of AASReferenceType | ⚠️  In the Schema it is a string but in the specification it is a Reference. This in an incongruence.|
| **hasDataSpecification** | [Reference] 0...* | EmbeddedDataSpecificationType instances referenced by HasEmbeddedDataSpecification | More details about this in the EmbeddeddataSpecificationType instances. |
| **hasSemantic** | Reference | UA Object of AASReferenceType referenced by HasComponent |  |
| **kind** | Kind | UA Property | _kind_ is of type Kind. An OPC UA Structured DataType has been defined in order to map such a type. |
| **qualifiers**| [Constraint] 0...* | **Not Mapped** | Maybe it will be included in the future. |


## Notes
# AASType

This ObjectType represents an AssetAdministrationShell entity. The structure of this ObjectType is depicted in the following picture:

![Prova](https://raw.githubusercontent.com/OPCUAUniCT/coreAAS/master/images/aastype.jpg)

## AssetAdministrationShell attributes
The following table summarizes all the attributes belonging to the entity AssetAdministrationShell.

| Attribute (*=mandatory) | Type | OPC UA Mapping | Notes |
| --------- | ---- | -------------- | ------|
| **identification*** | Identifier | UA Property | _identification_ is of type Identifier. An OPC UA Structured DataType has been defined in order to map such a type.|
| **administration** | AdministrativeInformation | UA Object referred with HasComponent | The ObjectType AdministrativeType maps the type AdministrativeInformation. An ObjectType is used because Administrative information is an HasDataSpecification entity in the AAS metamodel.|
| **idShort** | string | N/A | idShort is allowed in the XML/JSON schema of AAS but the specification says that is Not Allowed for the AssetAdministrationShell entity. |
| **category** | string | N/A | |
| **description** | [langString] 0...* | UA Property containing an Array of Localized Text | ⚠️  Not yet properly implemented in the current version. _description_ contain only a LocalizedText and not an array. |
| **parent** | Reference | N/A | ⚠️  In the Schema it is a string but in the specification it is a Reference. This in an incongruence.|
| **hasDataSpecification** | [Reference] 0...* | Mapped using EmbeddedDataSpecificationType instances referenced by HasEmbeddedDataSpecification | More details about this in the EmbeddeddataSpecificationType instances. |
| **derivedFrom** | Reference | UA Object of AASReferenceType and referenced by IsDerivedFrom | IsDerived from is a new Hierarchical ReferenceType |
| **asset** | Reference | UA Object of AssetType referenced by HasHasset | ❌  This mapping shall be changed in order to respect CMR-2. More details in the Note below. |
| **submodel** | [Ref] 0...* | A Folder Submodels organizes instances of SubmodelType | ❌  This mapping shall be changed in order to respect CMR-2. More details in the Note below. |
| **view** | [View] 0...* | **Not Mapped** | ❌ |
| **conceptDictionary** | [ConceptDictionary] 0...* | A Folder ConceptDictionaries organizes instances of ConceptDictionary |

## Notes
1. The attribute **asset** must be mapped with an UA Object of Type AASReferenceTyp, e having _asset_ as browsename, in order to have this attribute still containing a Reference. Furthermore, if the AAS Reference as local = true, a new Non-Hierarchical ReferenceType named HasLocalAsset must be used to reference the AssetType instance mapping the Asset. The ReferenceType HasAsset must be removed from the Information Model.

2. Same consideration made for **asset** must be done for **submodel**. The UA Folder Submodels must organizes AASReferenceType instances instead of SubmodelType instances. A new Non-Hierarchical referenceType named HasLocalSubmodel must be defined in order to reference SubmodelType instances when they are local. The source nodel of HasLocalSubmodel References is the AASType instance.
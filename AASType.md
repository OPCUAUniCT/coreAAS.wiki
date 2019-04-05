# AASType

This ObjectType represents an AssetAdministrationShell entity. The structure of this ObjectType is depicted in the following picture:

![Prova](https://raw.githubusercontent.com/OPCUAUniCT/coreAAS/master/images/aastype.jpg)

## AssetAdministrationShell attributes
The following table summarizes all the attributes belonging to the entity AssetAdministrationShell.

| Attribute (*=mandatory) | Type | OPC UA Mapping | Notes |
| --------- | ---- | -------------- | ------|
| identification* | Identifier | UA Property | _identification_ is of type Identifier. An OPC UA Structured DataType has been defined in order to map such a type.|
| administration | AdministrativeInformation | UA Object referred with HasComponent | The ObjectType AdministrativeType maps the type AdministrativeInformation. An ObjectType is used because Administrative information is an HasDataSpecification entity in the AAS metamodel.|
| idShort | string | N/A | idShort is allowed in the XML/JSON schema of AAS but the specification says that is Not Allowed for the AssetAdministrationShell entity. |
| category | string | N/A | |
| description | [langString] | UA Property containing an Array of Localized Text | :warning: Not yet properly implemented in the current version. _description_ contain only a LocalizedText and not an array. |
| parent | Reference | N/A | :warning: In the Schema it is a string but in the specification it is a Reference. This in an incongruence.|
# V1.3.0
## Changes since V1.2.1:
- `NotAsbestosContaining` now requires all materials in all layers to be free of asbestos, instead of at least one
- `hasHistoricalProtection` is no longer a subproperty of `hasProtection`; instead, a general axiom states that historical protection implies protection
- the domain of `hasAddress` is extended from `Resident` to `Resident` or `bot:Zone`
- the range of `hasFixedPrice` is changed from `qudt:Unit` to `xsd:decimal`
- removed mandatory restrictions: `ownerUntil` for `Owner`, `residentUntil` for `Resident`, `isSignedBy` and `hasSignatureDate` for `Tender`
- corrected `qudt:PER-M2` to `unit:PER-M2` for `PlaceAirAirHeatpump`, `PlaceAirWaterHeatpump`, `PlaceAirWaterHeatpumpWithCooling`, `PlaceGeothermalHeatpumpHorizontal`, `PlaceGeothermalHeatpumpVertical`
- corrected the IRI of `foaf:Person` from `http://xmlns.com/foaf/spec/Person` to `http://xmlns.com/foaf/0.1/Person`
- corrected spelling, grammar and language tags in labels, comments and annotations

## Additions since V1.2.0:
- ontology metadata: `owl:versionIRI`, `owl:priorVersion`

# V1.2.0
## Changes since V1.1.0:
- prices that are not per unit are now indicated with `hasFixedPrice` instead of `hasUnitPrice`
- the prices of the heat pumps (`PlaceAirAirHeatpump`, `PlaceAirWaterHeatpump`, `PlaceAirWaterHeatpumpWithCooling`, `PlaceGeothermalHeatpumpHorizontal`, `PlaceGeothermalHeatpumpVertical`) and `ReplaceVentilationSystem` now consist of a fixed price and a unit price
- updated the unit price of `InsulateAtticFloor`

## Additions since V1.1.0:
- datatype properties: `hasFootprintArea`
- annotation properties: `hasFixedPrice`

# V1.1.0
## Changes since V1.0.0:
- removed the concept `PlaceFloorHeating`
- all renovation suggestions now have a `hasUnitPrice` and `ordering`, and a `hasPriceUnit` where the price is per square metre
- simplified the `permitNeeded` annotation of `PlacePVPanelsOnRoof`
- the QUDT unit vocabulary is now imported

## Additions since V1.0.0:
- datatype properties: `hasGlazingPercentage`
- annotation properties: `hasPriceUnit`, `ordering`

# V1.0.0
## Changes since V0.0.1:
- all named individuals are now concepts of the RENO ontology

## Additions since V0.0.1:
- concepts: `RenovationSuggestion`, `AtticFloor`, `FloorAboveBasement`, `FullFloor`, `CavityWall`, `FullBrickWall`, `AtticSpace`, `Persona`, `Daniel`, `Oscar`, `Carlos`, `HotWater`, `ColdWater`, `Coal`, `UnknownInsulationGrade`
- object properties: `clustering`, `recommendation`, `forRenovationIntervention`
- datatype properties: `hasUValue`, `hasSurfaceArea`, `hadNegativeExperiencesWithPastRenovations`, `isUnsureAboutSavingsOfRenovation`, `isAfraidRenovationCausesDistraction`, `isSureRenovationLeadsToMoreComfort`, `hasRoofUnderlayment`, `inFavourOfPlugAndPlayPV`, `hasRoomsWithHeatIssue`, `hasAmountOfStories`, `hasWidth`, `hasHighConsumption`, `hasReasonToChangeEmissionSystem`
- annotation properties: `hasPointOfAttention`, `permitNeeded`, `hasNuisanceLevel`, `requiresMultiPhase`, `hasUnitPrice` 
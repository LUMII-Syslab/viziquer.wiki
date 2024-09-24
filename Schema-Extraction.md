The ViziQuer tool uses the schema of a data endpoint both for its visualization and for auto-completion support in the visual query creation.

The schema can be obtained from the SPARQL endpoint by the ![OBIS Schema Extractor](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor) tool that produces the schema in a custom .JSON file format.

## Schema Extractor

To install and run ![OBIS Schema Extractor](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor), follow the (simple) instructions from the tool's GitHub repository.

The schema extractor calculates class-to-property relations, as well as other schema aspects, if instructed so by the parameters (to be entered in the swagger environment). 
Some hints regarding the parameter usage:

- `calculateSubclassRelations`: recommended to enable to obtain the subclassing hierarchy
- `calculateMultipleInheritanceSubclasses`: recommended to obtain full class hierarchy (can be turned off on very large endpoints as an optimization)
- `calculatePropertyPropertyRelations`: essential for finer-grained query auto-completion; not essential for schema drawing
- `calculateSourceAndTargetPairs`: can provide further statistics in data schemas 
- `calculateDomainsAndRanges`: recommended for both code completion and schema information
- `calculateImportanceIndexes`: important for property placement in schema at the most relevant class
- `calculateClosedClassSets`: can be skipped; potential for use in SHACL shape generation (not supported currently)
- `calculateCardinalitiesMode`: how detailed cardinality information is to be collected (currently not essential for schemas)
- `calculateDataTypes`: how detailed data type information is to be collected (currently not essential for schemas)
- `sampleLimitForDataTypeCalculation`: sample size for data type estimates (if data types are calculated at all, place a small number, e.g. 100000 to avoid delays on larger schemas)
- `sampleLimitForPropertyClassRelationCalculation`: ignore
- `sampleLimitForPropertyToPropertyRelationCalculation`: ignore
- `checkInstanceNamespaces`: used in advanced query environment tuning, can be set to false
- `addedLabels`: keep default (can be used in advanced query environment tuning)
- `minimalAnalyzedClassSize`: for very large data sets can restrict the detailed analysis of smaller classes
- `addIntersectionClasses`: possibility to include information about the class intersection in the data schema (currently not further utilized)
- `exactCountCalculations`: use DISTINCT operator in queries; more precise statistics, but can be slower (recommendation: false)
- `excludedNamespaces`: recommended to add http://www.openlinksw.com/schemas/virtrdf# (to avoid collecting Virtuoso system classes)

## Schema Storage

1. The schema storage and serving to the visual environment is provided the Data Shape Server (DSS): https://github.com/LUMII-Syslab/data-shape-server.
Setting it up includes setting up a Postgres server with a respective database.

2. Instructions and software for importing the data schema is in https://github.com/LUMII-Syslab/data-shape-server/tree/main/import-generic
(the schemas from OBIS Schema Extractor are expected).
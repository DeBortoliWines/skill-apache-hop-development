# Apache Hop Reference & Architecture Guide

This guide details XML structures for Apache Hop pipelines (`.hpl`) and workflows (`.hwf`), project standards, and categorized transform references.

---

## 1. Pipeline Structure (`.hpl`)

All pipelines must follow this structural layout:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pipeline>
  <info>
    <name>pipeline_name</name>
    <name_sync_with_filename>Y</name_sync_with_filename>
    <description/>
    <extended_description/>
    <pipeline_version/>
    <pipeline_type>Normal</pipeline_type>
    <parameters>
      <parameter>
        <name>PARAM_NAME</name>
        <default_value>default_val</default_value>
        <description>Param description</description>
      </parameter>
    </parameters>
  </info>
  <order>
    <hop>
      <from>Source Transform</from>
      <to>Target Transform</to>
      <enabled>Y</enabled>
    </hop>
  </order>
  <!-- Transforms go here -->
  <transform>
    <name>Source Transform</name>
    <type>RowGenerator</type>
    <!-- Config details -->
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
</pipeline>
```

---

## 2. Workflow Structure (`.hwf`)

Workflows coordinate pipelines and high-level execution flow:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<workflow>
  <name>workflow_name</name>
  <name_sync_with_filename>Y</name_sync_with_filename>
  <description/>
  <extended_description/>
  <workflow_version/>
  <workflow_status>0</workflow_status>
  <parameters>
    <parameter>
      <name>PARAM_NAME</name>
      <default_value>default_val</default_value>
      <description>Param description</description>
    </parameter>
  </parameters>
  <actions>
    <action>
      <name>START</name>
      <description/>
      <type>SPECIAL</type>
      <attributes/>
      <repeat>N</repeat>
      <schedulerType>0</schedulerType>
      <parallel>N</parallel>
      <xloc>50</xloc>
      <yloc>100</yloc>
    </action>
    <action>
      <name>Log Params</name>
      <description/>
      <type>WRITE_TO_LOG</type>
      <loglevel>Basic</loglevel>
      <logmessage>Incoming Parameter: ${PARAM_NAME}</logmessage>
      <logsubject>Params Check</logsubject>
      <parallel>N</parallel>
      <xloc>200</xloc>
      <yloc>100</yloc>
    </action>
    <action>
      <name>Success</name>
      <description/>
      <type>SUCCESS</type>
      <parallel>N</parallel>
      <xloc>400</xloc>
      <yloc>100</yloc>
    </action>
  </actions>
  <hops>
    <hop>
      <from>START</from>
      <to>Log Params</to>
      <enabled>Y</enabled>
      <evaluation>Y</evaluation>
      <unconditional>Y</unconditional>
    </hop>
    <hop>
      <from>Log Params</from>
      <to>Success</to>
      <enabled>Y</enabled>
      <evaluation>Y</evaluation>
      <unconditional>N</unconditional>
    </hop>
  </hops>
</workflow>
```

---

## 3. Transform Reference Guides (Categorized Markdown)

Refer to the specific markdown reference file to copy exact, production-ready XML schemas and examples:

- **[Input & Output Transforms](TRANSFORMS_INPUT_OUTPUT.md)**: RowGenerator, DataGrid, CSVInput, ExcelInput, ParquetFileInput, JsonInput, AvroFileInput, YamlInput, TableInput, SystemInfo, TableOutput, ParquetFileOutput, XMLOutput, EnhancedJsonOutput, TypeExitExcelWriterTransform, BeamOutput, CubeInput, CubeOutput, DataStreamInput, DataStreamOutput, FilesFromResult, FilesToResult, GetFileNames, GetFilesRowsCount, GetSubFolders, LoadFileInput, PropertyInput, Tika, XMLInputStream, getXMLData.
- **[Data Transform & Formatting](TRANSFORMS_TRANSFORMS.md)**: SelectValues, Sequence, Calculator, GroupBy, MemoryGroupBy, SortRows, Formula, FilterRows, SwitchCase, NullIf, IfNull, Coalesce, StringOperations, StringCut, ReplaceString, Denormaliser, Normaliser, Append, CheckSum, CloneRow, ClosureGenerator, FieldsChangeSequence, Flattener, RandomValue, RegexEval, RepeatFields, SetValueField, SnowflakeId, SplitFieldToRows3, StandardizePhoneNumber, StreamSchema, TransformMetaStructure, Unique, UniqueRowsByHashSet, Validator, ValueMapper.
- **[Lookups & Joins](TRANSFORMS_LOOKUPS_JOINS.md)**: StreamLookup, DBLookup, MergeJoin, MultiwayMergeJoin, FuzzyMatch, DBJoin, SchemaMapping, MergeRows.
- **[Scripting & Utility Transforms](TRANSFORMS_SCRIPTING_UTILS.md)**: ScriptValueMod, SuperScript, UserDefinedJavaClass, WriteToLog, Abort, Delay, SimpleMapping, MappingInput, MappingOutput, PipelineExecutor, WorkflowExecutor, SetVariable, GetVariable, ProcessFiles, ReservoirSampling, TokenReplacementPlugin, TypeExitEdi2XmlTransform, JavaFilter, MetaInject, RowsFromResult, RowsToResult, Fake, DetectEmptyStream, DetectLastRow.

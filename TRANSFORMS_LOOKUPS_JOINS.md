# Lookups & Joins Reference

This guide contains exact, production-ready XML schemas and examples for each transform within the Lookups & Joins category.

## DBJoin


### XML Template:
```xml
<transform>
    <name>Template DBJoin</name>
    <type>DBJoin</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <cache>N</cache>
    <cache_size>0</cache_size>
    <connection>h2</connection>
    <outer_join>N</outer_join>
    <parameter>
</parameter>
    <replace_vars>N</replace_vars>
    <rowlimit>0</rowlimit>
    <sql>select 'testString' as test</sql>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## DBLookup


### XML Template:
```xml
<transform>
    <name>Template DBLookup</name>
    <type>DBLookup</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <cache_size>0</cache_size>
    <cache>Y</cache>
    <connection>h2</connection>
    <cache_load_all>Y</cache_load_all>
    <lookup>
      <eat_row_on_failure>N</eat_row_on_failure>
      <fail_on_multiple>N</fail_on_multiple>
      <key>
        <condition>=</condition>
        <name>id</name>
        <field>id</field>
      </key>
      <value>
        <type>String</type>
        <default>-</default>
        <rename>myUuid</rename>
        <name>uuid</name>
      </value>
      <table>dblu_uuid</table>
    </lookup>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## FuzzyMatch


### XML Template:
```xml
<transform>
    <name>Template FuzzyMatch</name>
    <type>FuzzyMatch</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <from>Data grid</from>
    <lookupfield>name</lookupfield>
    <mainstreamfield>name</mainstreamfield>
    <outputmatchfield>match</outputmatchfield>
    <outputvaluefield>measure value</outputvaluefield>
    <caseSensitive>N</caseSensitive>
    <closervalue>Y</closervalue>
    <minimalValue>0</minimalValue>
    <maximalValue>1</maximalValue>
    <separator>,</separator>
    <algorithm>soundex</algorithm>
    <lookup>
      <value>
        <name>name</name>
        <rename>lookupName</rename>
      </value>
    </lookup>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## MergeJoin


### XML Template:
```xml
<transform>
    <name>Template MergeJoin</name>
    <type>MergeJoin</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <join_type>INNER</join_type>
    <transform1>A</transform1>
    <transform2>B</transform2>
    <keys_1>
      <key>id1</key>
    </keys_1>
    <keys_2>
      <key>id2</key>
    </keys_2>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## MergeRows


### XML Template:
```xml
<transform>
    <name>Template MergeRows</name>
    <type>MergeRows</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <keys>
      <key>id</key>
    </keys>
    <values>
      <value>name</value>
      <value>score</value>
    </values>
    <flag_field>flagfield</flag_field>
    <reference>source1</reference>
    <compare>source2</compare>
    <compare>
    </compare>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## MultiwayMergeJoin


### XML Template:
```xml
<transform>
    <name>Template MultiwayMergeJoin</name>
    <type>MultiwayMergeJoin</type>
    <description>sdgsdf</description>
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <join_type>INNER</join_type>
    <transform0>Sort rows Country</transform0>
    <transform1>Sort rows</transform1>
    <number_input>2</number_input>
    <keys>
      <key>Country_Code</key>
      <key>Country_Code</key>
    </keys>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SchemaMapping


### XML Template:
```xml
<transform>
    <name>Template SchemaMapping</name>
    <type>SchemaMapping</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <mappings>
      <mapping>
        <fieldSchemaDefinition>SchemaCompany</fieldSchemaDefinition>
        <fieldStream>Company</fieldStream>
      </mapping>
      <mapping>
        <fieldSchemaDefinition>SchemaReportDate</fieldSchemaDefinition>
        <fieldStream>Report_Date</fieldStream>
      </mapping>
      <mapping>
        <fieldSchemaDefinition>SchemaAmount</fieldSchemaDefinition>
        <fieldStream>Amount</fieldStream>
      </mapping>
    </mappings>
    <schemaName>Test Schema</schemaName>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## StreamLookup


### XML Template:
```xml
<transform>
    <name>Template StreamLookup</name>
    <type>StreamLookup</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <from>Countries</from>
    <input_sorted>N</input_sorted>
    <preserve_memory>N</preserve_memory>
    <sorted_list>N</sorted_list>
    <integer_pair>N</integer_pair>
    <lookup>
      <key>
        <name>countryCode</name>
        <field>code</field>
      </key>
      <value>
        <name>name</name>
        <rename>countryName</rename>
        <default>${UNKNOWN_COUNTRY_NAME}</default>
        <type>String</type>
      </value>
    </lookup>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```


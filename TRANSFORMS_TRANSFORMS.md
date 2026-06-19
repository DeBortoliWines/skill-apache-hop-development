# Data Transform & Formatting Reference

This guide contains exact, production-ready XML schemas and examples for each transform within the Data Transform & Formatting category.

## Append


### XML Template:
```xml
<transform>
    <name>Template Append</name>
    <type>Append</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <head_name>Special cases null values</head_name>
    <tail_name>mod</tail_name>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Calculator


### XML Template:
```xml
<transform>
    <name>Template Calculator</name>
    <type>Calculator</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <calculation>
      <calc_type>CONSTANT</calc_type>
      <field_a>c:\temp\test-parquet</field_a>
      <field_name>base_filename</field_name>
      <remove>Y</remove>
      <value_length>-1</value_length>
      <value_precision>-1</value_precision>
      <value_type>String</value_type>
    </calculation>
    <calculation>
      <calc_type>CONSTANT</calc_type>
      <field_a>10000</field_a>
      <field_name>den</field_name>
      <remove>Y</remove>
      <value_length>-1</value_length>
      <value_precision>-1</value_precision>
      <value_type>Integer</value_type>
    </calculation>
    <calculation>
      <calc_type>DIVIDE</calc_type>
      <field_a>seq</field_a>
      <field_b>den</field_b>
      <field_name>ratio</field_name>
      <remove>N</remove>
      <value_length>-1</value_length>
      <value_precision>-1</value_precision>
      <value_type>Integer</value_type>
    </calculation>
    <calculation>
      <calc_type>ADD</calc_type>
      <field_a>base_filename</field_a>
      <field_b>ratio</field_b>
      <field_name>filename</field_name>
      <remove>N</remove>
      <value_length>-1</value_length>
      <value_precision>-1</value_precision>
      <value_type>String</value_type>
    </calculation>
    <failIfNoFile>Y</failIfNoFile>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## CheckSum


### XML Template:
```xml
<transform>
    <name>Template CheckSum</name>
    <type>CheckSum</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <checksumtype>CRC32</checksumtype>
    <fields>
      <field>
        <name>id</name>
      </field>
      <field>
        <name>mod</name>
      </field>
    </fields>
    <resultfieldName>crc32</resultfieldName>
    <resultType>hexadecimal</resultType>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## CloneRow


### XML Template:
```xml
<transform>
    <name>Template CloneRow</name>
    <type>CloneRow</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <addcloneflag>N</addcloneflag>
    <addclonenum>N</addclonenum>
    <nrcloneinfield>N</nrcloneinfield>
    <nrclones>9</nrclones>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## ClosureGenerator


### XML Template:
```xml
<transform>
    <name>Template ClosureGenerator</name>
    <type>ClosureGenerator</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <parent_id_field>supervisorId</parent_id_field>
    <child_id_field>employeeId</child_id_field>
    <distance_field>distance</distance_field>
    <is_root_zero>N</is_root_zero>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Coalesce


### XML Template:
```xml
<transform>
    <name>Template Coalesce</name>
    <type>Coalesce</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <field>
        <input>A, B, C</input>
        <name>result</name>
        <remove>N</remove>
        <type>String</type>
      </field>
      <field>
        <input>A, B</input>
        <name>result2</name>
        <remove>N</remove>
        <type>String</type>
      </field>
    </fields>
    <empty_is_null>Y</empty_is_null>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Denormaliser


### XML Template:
```xml
<transform>
    <name>Template Denormaliser</name>
    <type>Denormaliser</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <key_field>colorCode</key_field>
    <group>
      <field>
        <name>id</name>
      </field>
    </group>
    <fields>
      <field>
        <field_name>colorValue</field_name>
        <key_value>white</key_value>
        <target_name>colorWhite</target_name>
        <target_type>String</target_type>
        <target_format />
        <target_length>-1</target_length>
        <target_precision>-1</target_precision>
        <target_decimal_symbol />
        <target_grouping_symbol />
        <target_currency_symbol />
        <target_null_string />
        <target_aggregation_type>-</target_aggregation_type>
      </field>
      <field>
        <field_name>colorValue</field_name>
        <key_value>black</key_value>
        <target_name>colorBlack</target_name>
        <target_type>String</target_type>
        <target_format />
        <target_length>-1</target_length>
        <target_precision>-1</target_precision>
        <target_decimal_symbol />
        <target_grouping_symbol />
        <target_currency_symbol />
        <target_null_string />
        <target_aggregation_type>-</target_aggregation_type>
      </field>
      <field>
        <field_name>colorValue</field_name>
        <key_value>red</key_value>
        <target_name>colorRed</target_name>
        <target_type>String</target_type>
        <target_format />
        <target_length>-1</target_length>
        <target_precision>-1</target_precision>
        <target_decimal_symbol />
        <target_grouping_symbol />
        <target_currency_symbol />
        <target_null_string />
        <target_aggregation_type>-</target_aggregation_type>
      </field>
      <field>
        <field_name>colorValue</field_name>
        <key_value>green</key_value>
        <target_name>colorGreen</target_name>
        <target_type>String</target_type>
        <target_format />
        <target_length>-1</target_length>
        <target_precision>-1</target_precision>
        <target_decimal_symbol />
        <target_grouping_symbol />
        <target_currency_symbol />
        <target_null_string />
        <target_aggregation_type>-</target_aggregation_type>
      </field>
      <field>
        <field_name>colorValue</field_name>
        <key_value>blue</key_value>
        <target_name>colorBlue</target_name>
        <target_type>String</target_type>
        <target_format />
        <target_length>-1</target_length>
        <target_precision>-1</target_precision>
        <target_decimal_symbol />
        <target_grouping_symbol />
        <target_currency_symbol />
        <target_null_string />
        <target_aggregation_type>-</target_aggregation_type>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## FieldsChangeSequence


### XML Template:
```xml
<transform>
    <name>Template FieldsChangeSequence</name>
    <type>FieldsChangeSequence</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <field>
        <name>Field_A</name>
      </field>
      <field>
        <name>Field_B</name>
      </field>
      <field>
        <name>Field_C</name>
      </field>
    </fields>
    <increment>2</increment>
    <resultfieldName>Result</resultfieldName>
    <start>3</start>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## FilterRows


### XML Template:
```xml
<transform>
    <name>Template FilterRows</name>
    <type>FilterRows</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <send_true_to>Success</send_true_to>
    <send_false_to>Abort</send_false_to>
    <compare>
      <condition>
        <negated>N</negated>
        <leftvalue>tot</leftvalue>
        <function>=</function>
        <rightvalue />
        <value>
          <name>constant</name>
          <type>Integer</type>
          <text>3</text>
          <length>-1</length>
          <precision>0</precision>
          <isnull>N</isnull>
          <mask>####0;-####0</mask>
        </value>
      </condition>
    </compare>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Flattener


### XML Template:
```xml
<transform>
    <name>Template Flattener</name>
    <type>Flattener</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <field_name>flatten</field_name>
    <fields>
      <field>
        <name>target1</name>
      </field>
      <field>
        <name>target2</name>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Formula


### XML Template:
```xml
<transform>
    <name>Template Formula</name>
    <type>Formula</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <formulas>
      <formula>
        <field_name>percentage</field_name>
        <formula>[three]%</formula>
        <replace_field />
        <value_length>-1</value_length>
        <value_precision>-1</value_precision>
        <value_type>1</value_type>
      </formula>
      <formula>
        <field_name>eight</field_name>
        <formula>[one]+([ten]-[three])</formula>
        <replace_field />
        <value_length>-1</value_length>
        <value_precision>-1</value_precision>
        <value_type>5</value_type>
      </formula>
      <formula>
        <field_name>mixed_computation</field_name>
        <formula>((([two_and_a_half]*[three])/[ten])^[three])^[two_and_a_half]</formula>
        <replace_field />
        <value_length>-1</value_length>
        <value_precision>-1</value_precision>
        <value_type>1</value_type>
      </formula>
      <formula>
        <field_name>big_num_computation</field_name>
        <formula>[big_number]*3</formula>
        <replace_field />
        <value_length>-1</value_length>
        <value_precision>-1</value_precision>
        <value_type>6</value_type>
      </formula>
    </formulas>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## GroupBy


### XML Template:
```xml
<transform>
    <name>Template GroupBy</name>
    <type>GroupBy</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <all_rows>N</all_rows>
    <ignore_aggregate>N</ignore_aggregate>
    <field_ignore />
    <directory>${java.io.tmpdir}</directory>
    <prefix>grp</prefix>
    <add_linenr>N</add_linenr>
    <linenr_fieldname />
    <give_back_row>N</give_back_row>
    <group>
      </group>
    <fields>
      <field>
        <aggregate>tot</aggregate>
        <subject />
        <type>COUNT_ANY</type>
        <valuefield />
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## IfNull


### XML Template:
```xml
<transform>
    <name>Template IfNull</name>
    <type>IfNull</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <replaceAllByValue>?</replaceAllByValue>
    <replaceAllMask />
    <selectFields>N</selectFields>
    <selectValuesType>Y</selectValuesType>
    <setEmptyStringAll>N</setEmptyStringAll>
    <valuetypes>
      <valuetype>
        <name>Integer</name>
        <value>999</value>
        <mask>#</mask>
        <set_type_empty_string>N</set_type_empty_string>
      </valuetype>
      <valuetype>
        <name>Number</name>
        <value>0.5</value>
        <mask>#.#</mask>
        <set_type_empty_string>N</set_type_empty_string>
      </valuetype>
      <valuetype>
        <name>String</name>
        <value>?</value>
        <mask />
        <set_type_empty_string>N</set_type_empty_string>
      </valuetype>
    </valuetypes>
    <fields>
      </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## MemoryGroupBy


### XML Template:
```xml
<transform>
    <name>Template MemoryGroupBy</name>
    <type>MemoryGroupBy</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <field>
        <aggregate>count</aggregate>
        <type>COUNT_ANY</type>
      </field>
    </fields>
    <give_back_row>N</give_back_row>
    <group>
</group>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Normaliser


### XML Template:
```xml
<transform>
    <name>Template Normaliser</name>
    <type>Normaliser</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <typefield>type</typefield>
    <fields>
      <field>
        <name>fieldA</name>
        <value>A</value>
        <norm>field</norm>
      </field>
      <field>
        <name>fieldB</name>
        <value>B</value>
        <norm>field</norm>
      </field>
      <field>
        <name>fieldC</name>
        <value>C</value>
        <norm>field</norm>
      </field>
      <field>
        <name>fieldD</name>
        <value>D</value>
        <norm>field</norm>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## NullIf


### XML Template:
```xml
<transform>
    <name>Template NullIf</name>
    <type>NullIf</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <field>
        <name>strA</name>
        <value>a3</value>
      </field>
      <field>
        <name>intB</name>
        <value>22</value>
      </field>
      <field>
        <name>numC</name>
        <value>333.33</value>
      </field>
      <field>
        <name>boolD</name>
        <value>false</value>
      </field>
      <field>
        <name>strE</name>
        <value />
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## RandomValue


### XML Template:
```xml
<transform>
    <name>Template RandomValue</name>
    <type>RandomValue</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <field>
        <name>IntNumber</name>
        <type>random integer</type>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## RegexEval


### XML Template:
```xml
<transform>
    <name>Template RegexEval</name>
    <type>RegexEval</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <allowcapturegroups>N</allowcapturegroups>
    <canoneq>N</canoneq>
    <caseinsensitive>Y</caseinsensitive>
    <comment>N</comment>
    <dotall>N</dotall>
    <fields>
</fields>
    <matcher>string</matcher>
    <multiline>N</multiline>
    <replacefields>Y</replacefields>
    <resultfieldname>matches</resultfieldname>
    <script>.*hop.*</script>
    <unicode>N</unicode>
    <unix>N</unix>
    <usevar>N</usevar>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## RepeatFields


### XML Template:
```xml
<transform>
    <name>Template RepeatFields</name>
    <type>RepeatFields</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <group_fields>
      <group_field>id</group_field>
    </group_fields>
    <repeats>
      <field>
        <source_field>value1</source_field>
        <target_field>v1</target_field>
        <type>previous</type>
      </field>
      <field>
        <source_field>value2</source_field>
        <target_field>v2</target_field>
        <type>previous</type>
      </field>
    </repeats>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## ReplaceString


### XML Template:
```xml
<transform>
    <name>Template ReplaceString</name>
    <type>ReplaceString</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <field>
        <case_sensitive>N</case_sensitive>
        <in_stream_name>value_variable</in_stream_name>
        <is_unicode>N</is_unicode>
        <replace_by_string>${REPLACE_PARAM}</replace_by_string>
        <replace_string>backslash</replace_string>
        <set_empty_string>N</set_empty_string>
        <use_regex>N</use_regex>
        <whole_word>N</whole_word>
      </field>
      <field>
        <case_sensitive>N</case_sensitive>
        <in_stream_name>value_field</in_stream_name>
        <is_unicode>N</is_unicode>
        <replace_field_by_string>replaceBy</replace_field_by_string>
        <replace_string>backslash</replace_string>
        <set_empty_string>N</set_empty_string>
        <use_regex>N</use_regex>
        <whole_word>N</whole_word>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SelectValues

> [!IMPORTANT]
> **Constraint on Multi-Tab Usage**: When using both the **Select & Alter** (`<fields>`) and the **Meta-Data** (`<meta>`) configuration tabs together in a `SelectValues` transform, you **MUST** include the original column name in the **Select & Alter** section before you can reference it or format it in the **Meta-Data** section. Failing to list the field in the select section will drop it from the stream before the metadata format/type conversion can be applied.

### XML Template:
```xml
<transform>
    <name>Template SelectValues</name>
    <type>SelectValues</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <meta>
        <conversion_mask>MM-dd-yyyy HH:mm:ss</conversion_mask>
        <date_format_lenient>N</date_format_lenient>
        <length>-2</length>
        <lenient_string_to_number>N</lenient_string_to_number>
        <name>timestamp_string</name>
        <precision>-2</precision>
        <rename>timestamp_string</rename>
        <roundingType>half_even</roundingType>
        <storage_type />
        <type>Timestamp</type>
      </meta>
      <select_unspecified>N</select_unspecified>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Sequence


### XML Template:
```xml
<transform>
    <name>Template Sequence</name>
    <type>Sequence</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <connection>duckdb</connection>
    <increment_by>1</increment_by>
    <max_value>999999999</max_value>
    <seqname>SEQ_</seqname>
    <start_at>1</start_at>
    <use_counter>Y</use_counter>
    <use_database>N</use_database>
    <valuename>seq</valuename>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SetValueField


### XML Template:
```xml
<transform>
    <name>Template SetValueField</name>
    <type>SetValueField</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <field>
        <name>value</name>
        <replaceby>value2</replaceby>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SnowflakeId


### XML Template:
```xml
<transform>
    <name>Template SnowflakeId</name>
    <type>SnowflakeId</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <data_center_id>2</data_center_id>
    <machine_id>31</machine_id>
    <val_name>snowflakeId</val_name>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SortRows


### XML Template:
```xml
<transform>
    <name>Template SortRows</name>
    <type>SortRows</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <directory>${java.io.tmpdir}</directory>
    <prefix>out</prefix>
    <sort_size>1000000</sort_size>
    <free_memory />
    <compress>N</compress>
    <compress_variable />
    <unique_rows>N</unique_rows>
    <fields>
      <field>
        <name>short_file</name>
        <ascending>Y</ascending>
        <case_sensitive>N</case_sensitive>
        <collator_enabled>N</collator_enabled>
        <collator_strength>0</collator_strength>
        <presorted>N</presorted>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SplitFieldToRows3


### XML Template:
```xml
<transform>
    <name>Template SplitFieldToRows3</name>
    <type>SplitFieldToRows3</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <splitfield>movies</splitfield>
    <delimiter>,\s*</delimiter>
    <newfield>movie</newfield>
    <rownum>Y</rownum>
    <rownum_field>movieNr</rownum_field>
    <resetrownumber>Y</resetrownumber>
    <delimiter_is_regex>Y</delimiter_is_regex>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## StandardizePhoneNumber


### XML Template:
```xml
<transform>
    <type>StandardizePhoneNumber</type>
    <name>Template StandardizePhoneNumber</name>
    <fields>
      <field>
        <input>PHONE</input>
        <output>PHONE_CLEANED</output>
        <format>NATIONAL</format>
        <country>COUNTRY</country>
        <defaultCountry>BE</defaultCountry>
        <numbertype>TYPE</numbertype>
        <isvalidnumber>VALIDE</isvalidnumber>
      </field>
    </fields>
    <distribute>Y</distribute>
    <copies>1</copies>
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <attributes />
  </transform>
  
```

## StreamSchema


### XML Template:
```xml
<transform>
    <name>Template StreamSchema</name>
    <type>StreamSchema</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <transforms>
      <transform>
        <name>Group by</name>
      </transform>
      <transform>
        <name>Memory group by</name>
      </transform>
    </transforms>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## StringCut


### XML Template:
```xml
<transform>
    <name>Template StringCut</name>
    <type>StringCut</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <field>
        <in_stream_name>StringToCut</in_stream_name>
        <out_stream_name>StringCutOut</out_stream_name>
        <cut_from>0</cut_from>
        <cut_to>5</cut_to>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## StringOperations


### XML Template:
```xml
<transform>
    <name>Template StringOperations</name>
    <type>StringOperations</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <fields>
      <field>
        <in_stream_name>s1</in_stream_name>
        <out_stream_name />
        <trim_type>both</trim_type>
        <lower_upper>none</lower_upper>
        <padding_type>none</padding_type>
        <pad_char />
        <pad_len />
        <init_cap>no</init_cap>
        <mask_xml>none</mask_xml>
        <digits>none</digits>
        <remove_special_characters>none</remove_special_characters>
      </field>
      <field>
        <in_stream_name>s2</in_stream_name>
        <out_stream_name />
        <trim_type>none</trim_type>
        <lower_upper>lower</lower_upper>
        <padding_type>none</padding_type>
        <pad_char />
        <pad_len />
        <init_cap>no</init_cap>
        <mask_xml>none</mask_xml>
        <digits>none</digits>
        <remove_special_characters>none</remove_special_characters>
      </field>
      <field>
        <in_stream_name>s3</in_stream_name>
        <out_stream_name />
        <trim_type>none</trim_type>
        <lower_upper>none</lower_upper>
        <padding_type>right</padding_type>
        <pad_char>20</pad_char>
        <pad_len>-</pad_len>
        <init_cap>no</init_cap>
        <mask_xml>none</mask_xml>
        <digits>none</digits>
        <remove_special_characters>none</remove_special_characters>
      </field>
      <field>
        <in_stream_name>s4</in_stream_name>
        <out_stream_name />
        <trim_type>none</trim_type>
        <lower_upper>none</lower_upper>
        <padding_type>none</padding_type>
        <pad_char />
        <pad_len />
        <init_cap>yes</init_cap>
        <mask_xml>none</mask_xml>
        <digits>none</digits>
        <remove_special_characters>none</remove_special_characters>
      </field>
      <field>
        <in_stream_name>s5</in_stream_name>
        <out_stream_name />
        <trim_type>none</trim_type>
        <lower_upper>none</lower_upper>
        <padding_type>none</padding_type>
        <pad_char />
        <pad_len />
        <init_cap>no</init_cap>
        <mask_xml>escapexml</mask_xml>
        <digits>none</digits>
        <remove_special_characters>none</remove_special_characters>
      </field>
      <field>
        <in_stream_name>s6</in_stream_name>
        <out_stream_name />
        <trim_type>none</trim_type>
        <lower_upper>none</lower_upper>
        <padding_type>none</padding_type>
        <pad_char />
        <pad_len />
        <init_cap>no</init_cap>
        <mask_xml>none</mask_xml>
        <digits>remove_digits</digits>
        <remove_special_characters>none</remove_special_characters>
      </field>
      <field>
        <in_stream_name>s7</in_stream_name>
        <out_stream_name />
        <trim_type>none</trim_type>
        <lower_upper>none</lower_upper>
        <padding_type>none</padding_type>
        <pad_char />
        <pad_len />
        <init_cap>no</init_cap>
        <mask_xml>none</mask_xml>
        <digits>none</digits>
        <remove_special_characters>lf</remove_special_characters>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SwitchCase


### XML Template:
```xml
<transform>
    <name>Template SwitchCase</name>
    <type>SwitchCase</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <cases>
      <case>
        <target_transform>A</target_transform>
        <value>A</value>
      </case>
      <case>
        <target_transform>B</target_transform>
        <value>B</value>
      </case>
      <case>
        <target_transform>C</target_transform>
        <value>C</value>
      </case>
      <case>
        <target_transform>D</target_transform>
        <value>D</value>
      </case>
    </cases>
    <case_value_decimal />
    <case_value_format />
    <case_value_group />
    <case_value_type>None</case_value_type>
    <default_target_transform>Rest</default_target_transform>
    <fieldname>value</fieldname>
    <use_contains>N</use_contains>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## TransformMetaStructure


### XML Template:
```xml
<transform>
    <name>Template TransformMetaStructure</name>
    <type>TransformMetaStructure</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <commentsFieldname>Comments</commentsFieldname>
    <fieldFieldname>Fieldname</fieldFieldname>
    <includeCommentsField>Y</includeCommentsField>
    <includeFieldnameField>Y</includeFieldnameField>
    <includeLengthField>Y</includeLengthField>
    <includeOriginField>Y</includeOriginField>
    <includePositionField>Y</includePositionField>
    <includePrecisionField>Y</includePrecisionField>
    <includeTypeField>Y</includeTypeField>
    <lengthFieldname>Length</lengthFieldname>
    <originFieldname>Origin</originFieldname>
    <outputRowcount>N</outputRowcount>
    <positionFieldname>Position</positionFieldname>
    <precisionFieldname>Precision</precisionFieldname>
    <typeFieldname>Type</typeFieldname>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Unique


### XML Template:
```xml
<transform>
    <name>Template Unique</name>
    <type>Unique</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <count_rows>Y</count_rows>
    <count_field>CounterField</count_field>
    <reject_duplicate_row>Y</reject_duplicate_row>
    <error_description>ErrorDescription</error_description>
    <fields>
      <field>
        <name>Field_A</name>
        <case_insensitive>Y</case_insensitive>
      </field>
      <field>
        <name>Field_B</name>
        <case_insensitive>N</case_insensitive>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## UniqueRowsByHashSet


### XML Template:
```xml
<transform>
    <name>Template UniqueRowsByHashSet</name>
    <type>UniqueRowsByHashSet</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <error_description>duplicate</error_description>
    <fields>
      <field>
        <name>Field_A</name>
      </field>
      <field>
        <name>Field_B</name>
      </field>
    </fields>
    <reject_duplicate_row>Y</reject_duplicate_row>
    <store_values>Y</store_values>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Validator


### XML Template:
```xml
<transform>
    <name>Template Validator</name>
    <type>Validator</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <concat_errors>N</concat_errors>
    <validate_all>Y</validate_all>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type>String</data_type>
      <data_type_verified>Y</data_type_verified>
      <error_code>STR1_NULL</error_code>
      <error_description>Field string1 is null</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <min_length />
      <name>string1</name>
      <null_allowed>N</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <validation_name>string1: not null</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type_verified>N</data_type_verified>
      <error_code>STR1_LEAD_SPACES</error_code>
      <error_description>Field string1 contains leading space(s)</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <min_length />
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <start_string_not_allowed> </start_string_not_allowed>
      <validation_name>string1: no leading spaces</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type_verified>N</data_type_verified>
      <end_string_not_allowed> </end_string_not_allowed>
      <error_code>STR1_TRAIL_SPACES</error_code>
      <error_description>FIeld string1 has trailing spaces</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <min_length />
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <validation_name>string1: no trailing spaces</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type_verified>N</data_type_verified>
      <error_code>STR1_TOO_LONG</error_code>
      <error_description>Field string1 has more than 15 characters</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length>15</max_length>
      <min_length />
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <validation_name>string1: max length 15</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type_verified>N</data_type_verified>
      <error_code>STR1_COM</error_code>
      <error_description>Field string1 starts with COM</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <min_length />
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <start_string_not_allowed>COM</start_string_not_allowed>
      <validation_name>string1: no COM start</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type_verified>N</data_type_verified>
      <end_string_not_allowed>END</end_string_not_allowed>
      <error_code>STR1_END</error_code>
      <error_description>Field string1 ends with END</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <min_length />
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <validation_name>string1: no END end</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type_verified>N</data_type_verified>
      <error_code>STR1_MIN_LENGTH</error_code>
      <error_description>Field string1 is shorter than 6 characters</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <min_length>6</min_length>
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <validation_name>string1: min length 6</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type_verified>N</data_type_verified>
      <error_code>STR1_REGEX_NON_ALPHA</error_code>
      <error_description>Field string1 contains non-alphanumeric characters</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <min_length />
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <regular_expression_not_allowed>.*[^a-zA-Z\d\s:].*</regular_expression_not_allowed>
      <validation_name>string1: regex no non-alpha</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type_verified>N</data_type_verified>
      <error_code>STR1_ONLY_ALPHA</error_code>
      <error_description>Field string1 can only contain alpha-numeric characters</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <min_length />
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <regular_expression>^[a-zA-Z\d\s]*$</regular_expression>
      <validation_name>string1: only alpha</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type>String</data_type>
      <data_type_verified>N</data_type_verified>
      <error_code>STR1_MIN_VALUE</error_code>
      <error_description>Field string1 value is lower than minimum aaa</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <min_length />
      <min_value>aaa</min_value>
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <validation_name>string1: min value</validation_name>
    </validator_field>
    <validator_field>
      <allowed_value>
</allowed_value>
      <data_type>String</data_type>
      <data_type_verified>N</data_type_verified>
      <error_code>STR1_MAX_VALUE</error_code>
      <error_description>Field string1 value is higher than maximum zzz</error_description>
      <is_sourcing_values>N</is_sourcing_values>
      <max_length />
      <max_value>zzz</max_value>
      <min_length />
      <name>string1</name>
      <null_allowed>Y</null_allowed>
      <only_null_allowed>N</only_null_allowed>
      <only_numeric_allowed>N</only_numeric_allowed>
      <validation_name>string1: max value</validation_name>
    </validator_field>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## ValueMapper


### XML Template:
```xml
<transform>
    <type>ValueMapper</type>
    <name>Template ValueMapper</name>
    <field_to_use>Country_Code</field_to_use>
    <target_field>Country_Name</target_field>
    <non_match_default>[${NOT_DEFINED}]</non_match_default>
    <target_type />
    <fields>
      <field>
        <target_value>[${NOT_DEFINED}]</target_value>
        <empty_string_equals_null>Y</empty_string_equals_null>
      </field>
      <field>
        <source_value>BE</source_value>
        <target_value>Belgium</target_value>
        <empty_string_equals_null>Y</empty_string_equals_null>
      </field>
      <field>
        <source_value>CA</source_value>
        <target_value>Canada</target_value>
        <empty_string_equals_null>Y</empty_string_equals_null>
      </field>
      <field>
        <source_value>FR</source_value>
        <target_value>France</target_value>
        <empty_string_equals_null>Y</empty_string_equals_null>
      </field>
      <field>
        <source_value>UK</source_value>
        <target_value>United Kingdom</target_value>
        <empty_string_equals_null>Y</empty_string_equals_null>
      </field>
      <field>
        <source_value>US</source_value>
        <target_value>United States</target_value>
        <empty_string_equals_null>Y</empty_string_equals_null>
      </field>
      <field>
        <source_value>DE</source_value>
        <target_value>German</target_value>
        <empty_string_equals_null>Y</empty_string_equals_null>
      </field>
      <field>
        <source_value>PT</source_value>
        <target_value />
        <empty_string_equals_null>Y</empty_string_equals_null>
      </field>
    </fields>
    <distribute>Y</distribute>
    <copies>1</copies>
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <attributes />
  </transform>
  
```


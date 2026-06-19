# Input and Output Transforms Reference

This guide contains exact, production-ready XML schemas and examples for each transform within the Input and Output Transforms category.

## AvroFileInput


### XML Template:
```xml
<transform>
    <name>Template AvroFileInput</name>
    <type>AvroFileInput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <data_filename_field>filename</data_filename_field>
    <output_field>avro</output_field>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## BeamOutput


### XML Template:
```xml
<transform>
    <name>Template BeamOutput</name>
    <type>BeamOutput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <file_description_name />
    <file_prefix>0021-row-denormaliser-beam</file_prefix>
    <file_suffix>.csv</file_suffix>
    <output_location>${java.io.tmpdir}/0021/</output_location>
    <windowed>N</windowed>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## CSVInput


### XML Template:
```xml
<transform>
    <name>Template CSVInput</name>
    <type>CSVInput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <filename>${PROJECT_HOME}/files/customers-100.txt</filename>
    <filename_field />
    <rownum_field />
    <include_filename>N</include_filename>
    <separator>;</separator>
    <enclosure>"</enclosure>
    <header>Y</header>
    <buffer_size>50000</buffer_size>
    <lazy_conversion>N</lazy_conversion>
    <add_filename_result>N</add_filename_result>
    <parallel>N</parallel>
    <newline_possible>N</newline_possible>
    <encoding />
    <fields>
      <field>
        <name>id</name>
        <type>Integer</type>
        <format> #</format>
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>15</length>
        <precision>0</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>name</name>
        <type>String</type>
        <format />
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>10</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>firstname</name>
        <type>String</type>
        <format />
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>13</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>zip</name>
        <type>Integer</type>
        <format> #</format>
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>15</length>
        <precision>0</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>city</name>
        <type>String</type>
        <format />
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>8</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>birthdate</name>
        <type>Date</type>
        <format>yyyy/MM/dd</format>
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>street</name>
        <type>String</type>
        <format />
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>11</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>housenr</name>
        <type>Integer</type>
        <format> #</format>
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>15</length>
        <precision>0</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>stateCode</name>
        <type>String</type>
        <format />
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>9</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>state</name>
        <type>String</type>
        <format />
        <currency>$</currency>
        <decimal>.</decimal>
        <group>,</group>
        <length>30</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## CubeInput


### XML Template:
```xml
<transform>
    <name>Template CubeInput</name>
    <type>CubeInput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <file>
      <name>${java.io.tmpdir}/file-0050.cube</name>
    </file>
    <limit>0</limit>
    <addfilenameresult>N</addfilenameresult>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## CubeOutput


### XML Template:
```xml
<transform>
    <name>Template CubeOutput</name>
    <type>CubeOutput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <file>
      <name>${java.io.tmpdir}/file-0050.cube</name>
      <add_to_result_filenames>N</add_to_result_filenames>
      <do_not_open_newfile_init>N</do_not_open_newfile_init>
    </file>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## DataGrid


### XML Template:
```xml
<transform>
    <name>Template DataGrid</name>
    <type>DataGrid</type>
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
        <set_empty_string>N</set_empty_string>
        <length>-1</length>
        <name>A</name>
        <precision>-1</precision>
        <type>String</type>
      </field>
      <field>
        <set_empty_string>N</set_empty_string>
        <length>-1</length>
        <name>B</name>
        <precision>-1</precision>
        <type>String</type>
      </field>
      <field>
        <set_empty_string>N</set_empty_string>
        <length>-1</length>
        <name>C</name>
        <precision>-1</precision>
        <type>String</type>
      </field>
    </fields>
    <data>
      <line>
        <item>a1</item>
        <item />
        <item />
      </line>
      <line>
        <item />
        <item>b2</item>
        <item />
      </line>
      <line>
        <item />
        <item />
        <item>c3</item>
      </line>
      <line>
        <item>a4</item>
        <item>b4</item>
        <item>c4</item>
      </line>
      <line>
        <item />
        <item>b5</item>
        <item>c5</item>
      </line>
      <line>
        <item>a6</item>
        <item />
        <item>c6</item>
      </line>
    </data>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## DataStreamInput


### XML Template:
```xml
<transform>
    <type>DataStreamInput</type>
    <name>Template DataStreamInput</name>
    <data-stream>arrow-stream-file</data-stream>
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

## DataStreamOutput


### XML Template:
```xml
<transform>
    <type>DataStreamOutput</type>
    <name>Template DataStreamOutput</name>
    <data-stream>arrow-random-access-file</data-stream>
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

## EnhancedJsonOutput


### XML Template:
```xml
<transform>
    <name>Template EnhancedJsonOutput</name>
    <type>EnhancedJsonOutput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <outputValue>outputValue</outputValue>
    <jsonBloc>result</jsonBloc>
    <operation_type>writetofile</operation_type>
    <use_arrays_with_single_instance>N</use_arrays_with_single_instance>
    <json_prittified>N</json_prittified>
    <encoding>UTF-8</encoding>
    <addtoresult>N</addtoresult>
    <file>
      <name>${java.io.tmpdir}/enhanced-json-empty-input</name>
      <split_output_after>0</split_output_after>
      <extention>json</extention>
      <append>N</append>
      <split>N</split>
      <haspartno>N</haspartno>
      <add_date>N</add_date>
      <add_time>N</add_time>
      <create_parent_folder>N</create_parent_folder>
      <doNotOpenNewFileInit>N</doNotOpenNewFileInit>
    </file>
    <additional_fields>
      <json_size_field />
    </additional_fields>
    <key_fields>
    </key_fields>
    <fields>
      <field>
        <name>filename</name>
        <element>filename</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>short_filename</name>
        <element>short_filename</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>path</name>
        <element>path</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>type</name>
        <element>type</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>exists</name>
        <element>exists</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>ishidden</name>
        <element>ishidden</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>isreadable</name>
        <element>isreadable</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>iswriteable</name>
        <element>iswriteable</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>lastmodifiedtime</name>
        <element>lastmodifiedtime</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>size</name>
        <element>size</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>extension</name>
        <element>extension</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>uri</name>
        <element>uri</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
      <field>
        <name>rooturi</name>
        <element>rooturi</element>
        <json_fragment>N</json_fragment>
        <is_without_enclosing>N</is_without_enclosing>
        <remove_if_blank>N</remove_if_blank>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## ExcelInput


### XML Template:
```xml
<transform>
    <name>Template ExcelInput</name>
    <type>ExcelInput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <header>Y</header>
    <noempty>Y</noempty>
    <stoponempty>N</stoponempty>
    <filefield />
    <sheetfield />
    <sheetrownumfield />
    <rownumfield />
    <sheetfield />
    <filefield />
    <limit>0</limit>
    <encoding />
    <add_to_result_filenames>Y</add_to_result_filenames>
    <accept_filenames>N</accept_filenames>
    <accept_field />
    <accept_transform_name />
    <file>
      <name>${PROJECT_HOME}/files/excel/basic.ods</name>
      <filemask />
      <exclude_filemask />
      <file_required>N</file_required>
      <include_subfolders>N</include_subfolders>
    </file>
    <fields>
      <field>
        <name>col1</name>
        <type>Integer</type>
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
        <repeat>N</repeat>
        <format />
        <currency />
        <decimal />
        <group />
      </field>
      <field>
        <name>col2</name>
        <type>Date</type>
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
        <repeat>N</repeat>
        <format>yyy/MM/dd</format>
        <currency />
        <decimal />
        <group />
      </field>
      <field>
        <name>col3</name>
        <type>String</type>
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
        <repeat>N</repeat>
        <format />
        <currency />
        <decimal />
        <group />
      </field>
      <field>
        <name>col4</name>
        <type>Number</type>
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
        <repeat>N</repeat>
        <format>0.00</format>
        <currency />
        <decimal />
        <group />
      </field>
    </fields>
    <sheets>
      <sheet>
        <name>Sheet1</name>
        <startrow>0</startrow>
        <startcol>0</startcol>
      </sheet>
    </sheets>
    <strict_types>N</strict_types>
    <error_ignored>N</error_ignored>
    <error_line_skipped>N</error_line_skipped>
    <bad_line_files_destination_directory />
    <bad_line_files_extension>warning</bad_line_files_extension>
    <error_line_files_destination_directory />
    <error_line_files_extension>error</error_line_files_extension>
    <line_number_files_destination_directory />
    <line_number_files_extension>line</line_number_files_extension>
    <shortFileFieldName />
    <pathFieldName />
    <hiddenFieldName />
    <lastModificationTimeFieldName />
    <uriNameFieldName />
    <rootUriNameFieldName />
    <extensionFieldName />
    <sizeFieldName />
    <spreadsheet_type>ODS</spreadsheet_type>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## FilesFromResult


### XML Template:
```xml
<transform>
    <name>Template FilesFromResult</name>
    <type>FilesFromResult</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## FilesToResult


### XML Template:
```xml
<transform>
    <name>Template FilesToResult</name>
    <type>FilesToResult</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <filename_field>filename</filename_field>
    <file_type>GENERAL</file_type>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## GetFileNames


### XML Template:
```xml
<transform>
    <name>Template GetFileNames</name>
    <type>GetFileNames</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <doNotFailIfNoFile>N</doNotFailIfNoFile>
    <dynamic_include_subfolders>N</dynamic_include_subfolders>
    <file>
      <file_required>N</file_required>
      <filemask>sample-file..txt</filemask>
      <include_subfolders>N</include_subfolders>
      <name>${PROJECT_HOME}/files/</name>
    </file>
    <filefield>N</filefield>
    <filter>
      <filterfiletype>all_files</filterfiletype>
    </filter>
    <isaddresult>Y</isaddresult>
    <limit>0</limit>
    <raiseAnExceptionIfNoFile>N</raiseAnExceptionIfNoFile>
    <rownum>N</rownum>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## GetFilesRowsCount


### XML Template:
```xml
<transform>
    <name>Template GetFilesRowsCount</name>
    <type>GetFilesRowsCount</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <files_count>Y</files_count>
    <files_count_fieldname>filesCount</files_count_fieldname>
    <rows_count_fieldname>rowsCount</rows_count_fieldname>
    <rowseparator_format>LINEFEED</rowseparator_format>
    <row_separator />
    <isaddresult>Y</isaddresult>
    <filefield>N</filefield>
    <filename_Field />
    <smartCount>Y</smartCount>
    <file>
      <name>${PROJECT_HOME}/files/</name>
      <filemask>.*\.txt$</filemask>
      <exclude_filemask />
      <file_required>N</file_required>
      <include_subfolders>N</include_subfolders>
    </file>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## GetSubFolders


### XML Template:
```xml
<transform>
    <name>Template GetSubFolders</name>
    <type>GetSubFolders</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <file>
      <file_required>Y</file_required>
      <name>${java.io.tmpdir}/0060/</name>
    </file>
    <foldername_dynamic>N</foldername_dynamic>
    <limit>0</limit>
    <rownum>Y</rownum>
    <rownum_field>rowNumber</rownum_field>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## JsonInput


### XML Template:
```xml
<transform>
    <name>Template JsonInput</name>
    <type>JsonInput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <include>N</include>
    <include_field />
    <rownum>N</rownum>
    <addresultfile>N</addresultfile>
    <readurl>N</readurl>
    <removeSourceField>N</removeSourceField>
    <IsIgnoreEmptyFile>N</IsIgnoreEmptyFile>
    <doNotFailIfNoFile>Y</doNotFailIfNoFile>
    <ignoreMissingPath>Y</ignoreMissingPath>
    <defaultPathLeafToNull>Y</defaultPathLeafToNull>
    <rownum_field />
    <files>
      <file>
        <name>${PROJECT_HOME}/files/file-input-include-subfolders</name>
        <filemask>^[^/]+\.json$</filemask>
        <exclude_filemask>.*-events\.json$</exclude_filemask>
        <file_required>N</file_required>
        <include_subfolders>Y</include_subfolders>
      </file>
    </files>
    <fields>
      <field>
        <name>id</name>
        <path>$.id</path>
        <type>String</type>
        <format />
        <currency />
        <decimal />
        <group />
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
        <repeat>N</repeat>
      </field>
    </fields>
    <limit>0</limit>
    <IsInFields>N</IsInFields>
    <IsAFile>N</IsAFile>
    <valueField />
    <shortFileFieldName />
    <pathFieldName />
    <hiddenFieldName />
    <lastModificationTimeFieldName />
    <uriNameFieldName />
    <rootUriNameFieldName />
    <extensionFieldName />
    <sizeFieldName />
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## LoadFileInput


### XML Template:
```xml
<transform>
    <name>Template LoadFileInput</name>
    <type>LoadFileInput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <include>N</include>
    <include_field />
    <rownum>N</rownum>
    <addresultfile>N</addresultfile>
    <IsIgnoreEmptyFile>N</IsIgnoreEmptyFile>
    <IsIgnoreMissingPath>N</IsIgnoreMissingPath>
    <rownum_field />
    <encoding>UTF-8</encoding>
    <file>
      <name>${PROJECT_HOME}/files/file-input-include-subfolders</name>
      <filemask>.*\.txt$</filemask>
      <exclude_filemask />
      <file_required>N</file_required>
      <include_subfolders>Y</include_subfolders>
    </file>
    <fields>
      <field>
        <name>file_size</name>
        <element_type>size</element_type>
        <type>Integer</type>
        <format />
        <currency />
        <decimal />
        <group />
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
        <repeat>N</repeat>
      </field>
    </fields>
    <limit>0</limit>
    <IsInFields>N</IsInFields>
    <DynamicFilenameField />
    <shortFileFieldName>short_file</shortFileFieldName>
    <pathFieldName />
    <hiddenFieldName />
    <lastModificationTimeFieldName />
    <uriNameFieldName />
    <rootUriNameFieldName />
    <extensionFieldName />
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## ParquetFileInput


### XML Template:
```xml
<transform>
    <name>Template ParquetFileInput</name>
    <type>ParquetFileInput</type>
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
        <source_field>id</source_field>
        <target_field>id</target_field>
        <target_format />
        <target_length />
        <target_precision />
        <target_type>Integer</target_type>
      </field>
      <field>
        <source_field>str</source_field>
        <target_field>str</target_field>
        <target_format />
        <target_length />
        <target_precision />
        <target_type>String</target_type>
      </field>
      <field>
        <source_field>num</source_field>
        <target_field>num</target_field>
        <target_format />
        <target_length />
        <target_precision />
        <target_type>Number</target_type>
      </field>
      <field>
        <source_field>dat</source_field>
        <target_field>dat</target_field>
        <target_format>yyyy/MM/dd HH:mm:ss</target_format>
        <target_length />
        <target_precision />
        <target_type>Date</target_type>
      </field>
      <field>
        <source_field>bool</source_field>
        <target_field>bool</target_field>
        <target_format />
        <target_length />
        <target_precision />
        <target_type>Boolean</target_type>
      </field>
      <field>
        <source_field>big</source_field>
        <target_field>big</target_field>
        <target_format />
        <target_length>60</target_length>
        <target_precision>30</target_precision>
        <target_type>BigNumber</target_type>
      </field>
    </fields>
    <filename_field>filename</filename_field>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## ParquetFileOutput


### XML Template:
```xml
<transform>
    <name>Template ParquetFileOutput</name>
    <type>ParquetFileOutput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <compression_codec>UNCOMPRESSED</compression_codec>
    <data_page_size>8192</data_page_size>
    <dictionary_page_size>1048576</dictionary_page_size>
    <fields>
      <field>
        <source_field>Name</source_field>
        <target_field>Name</target_field>
      </field>
      <field>
        <source_field>CompanyName</source_field>
        <target_field>CompanyName</target_field>
      </field>
      <field>
        <source_field>Industry</source_field>
        <target_field>Industry</target_field>
      </field>
      <field>
        <source_field>IntNumber</source_field>
        <target_field>Int_Number</target_field>
      </field>
    </fields>
    <filename_base>${PROJECT_HOME}/files/parquet-test</filename_base>
    <filename_create_parent_folders>Y</filename_create_parent_folders>
    <filename_datetime_format>yyyyMMdd-HHmmss</filename_datetime_format>
    <filename_ext>parquet</filename_ext>
    <filename_include_copy>Y</filename_include_copy>
    <filename_include_date>N</filename_include_date>
    <filename_include_datetime>N</filename_include_datetime>
    <filename_include_split>Y</filename_include_split>
    <filename_include_time>N</filename_include_time>
    <filename_split_size>100</filename_split_size>
    <row_group_size>268435456</row_group_size>
    <version>2.0</version>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## PropertyInput


### XML Template:
```xml
<transform>
    <name>Template PropertyInput</name>
    <type>PropertyInput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <file_type>property</file_type>
    <encoding>UTF-8</encoding>
    <include>N</include>
    <include_field />
    <filename_Field />
    <rownum>N</rownum>
    <isaddresult>Y</isaddresult>
    <filefield>N</filefield>
    <rownum_field />
    <resetrownumber>N</resetrownumber>
    <resolvevaluevariable>N</resolvevaluevariable>
    <ini_section>N</ini_section>
    <ini_section_field />
    <section />
    <file>
      <name>${PROJECT_HOME}/files/properties-test-invalid.properties</name>
      <exclude_filemask />
      <filemask />
      <file_required>N</file_required>
      <include_subfolders>N</include_subfolders>
    </file>
    <fields>
      <field>
        <name>Key</name>
        <column>key</column>
        <type>String</type>
        <format />
        <length>-1</length>
        <precision>-1</precision>
        <currency />
        <decimal />
        <group />
        <trim_type>none</trim_type>
        <repeat>N</repeat>
      </field>
      <field>
        <name>Value</name>
        <column>value</column>
        <type>String</type>
        <format />
        <length>-1</length>
        <precision>-1</precision>
        <currency />
        <decimal />
        <group />
        <trim_type>none</trim_type>
        <repeat>N</repeat>
      </field>
    </fields>
    <limit>0</limit>
    <shortFileFieldName />
    <pathFieldName />
    <hiddenFieldName />
    <lastModificationTimeFieldName />
    <uriNameFieldName />
    <rootUriNameFieldName />
    <extensionFieldName />
    <sizeFieldName />
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## RowGenerator


### XML Template:
```xml
<transform>
    <name>Template RowGenerator</name>
    <type>RowGenerator</type>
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
        <name>A</name>
        <type>Integer</type>
        <format>#</format>
        <currency />
        <decimal />
        <group />
        <nullif>9876</nullif>
        <length>-1</length>
        <precision>-1</precision>
        <set_empty_string>N</set_empty_string>
      </field>
      <field>
        <name>B</name>
        <type>String</type>
        <format />
        <currency />
        <decimal />
        <group />
        <nullif>A value</nullif>
        <length>-1</length>
        <precision>-1</precision>
        <set_empty_string>N</set_empty_string>
      </field>
      <field>
        <name>C</name>
        <type>Number</type>
        <format>#.00</format>
        <currency />
        <decimal />
        <group />
        <nullif>123.45</nullif>
        <length>-1</length>
        <precision>-1</precision>
        <set_empty_string>N</set_empty_string>
      </field>
      <field>
        <name>D</name>
        <type>Date</type>
        <format>yyyy/MM/dd HH:mm:ss</format>
        <currency />
        <decimal />
        <group />
        <nullif>2021/05/10 17:38:07</nullif>
        <length>-1</length>
        <precision>-1</precision>
        <set_empty_string>N</set_empty_string>
      </field>
      <field>
        <name>E</name>
        <type>String</type>
        <format />
        <currency />
        <decimal />
        <group />
        <nullif />
        <length>-1</length>
        <precision>-1</precision>
        <set_empty_string>Y</set_empty_string>
      </field>
    </fields>
    <limit>15</limit>
    <never_ending>N</never_ending>
    <interval_in_ms>5000</interval_in_ms>
    <row_time_field>now</row_time_field>
    <last_time_field>FiveSecondsAgo</last_time_field>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SystemInfo


### XML Template:
```xml
<transform>
    <name>Template SystemInfo</name>
    <type>SystemInfo</type>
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
        <name>sysdate</name>
        <type>system date (variable)</type>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## TableInput


### XML Template:
```xml
<transform>
    <name>Template TableInput</name>
    <type>TableInput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <connection>h2</connection>
    <execute_each_row>N</execute_each_row>
    <limit>0</limit>
    <sql>select 'testString' as test</sql>
    <variables_active>N</variables_active>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## TableOutput


### XML Template:
```xml
<transform>
    <name>Template TableOutput</name>
    <type>TableOutput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>4</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <connection>h2</connection>
    <schema />
    <table>dblu_uuid</table>
    <commit>10000</commit>
    <truncate>Y</truncate>
    <ignore_errors>N</ignore_errors>
    <use_batch>Y</use_batch>
    <specify_fields>N</specify_fields>
    <partitioning_enabled>N</partitioning_enabled>
    <partitioning_field />
    <partitioning_daily>N</partitioning_daily>
    <partitioning_monthly>Y</partitioning_monthly>
    <tablename_in_field>N</tablename_in_field>
    <tablename_field />
    <tablename_in_table>Y</tablename_in_table>
    <return_keys>N</return_keys>
    <return_field />
    <fields>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Tika


### XML Template:
```xml
<transform>
    <name>Template Tika</name>
    <type>Tika</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <add-result-file>N</add-result-file>
    <content-field>content</content-field>
    <dynamic-filename-field />
    <encoding>UTF-8</encoding>
    <extension-field>extension</extension-field>
    <file-in-field>N</file-in-field>
    <file-size-field>fileSize</file-size-field>
    <files>
      <file>
        <exclude-mask>.*testLotusEml.eml$</exclude-mask>
        <include-sub-folders>Y</include-sub-folders>
        <mask>.*</mask>
        <name>zip:s3anon://apache-hop/tika-test-files.zip</name>
        <required>Y</required>
      </file>
    </files>
    <hidden-field>hiddenFlag</hidden-field>
    <ignore-empty-file>N</ignore-empty-file>
    <include-filename-field>filename</include-filename-field>
    <include-row-number-field>rowNumber</include-row-number-field>
    <last-modification-time-field>lastModificationDate</last-modification-time-field>
    <metadata-field>metadata</metadata-field>
    <output-format>Plain text</output-format>
    <path-field>path</path-field>
    <root-uri-field>rootUri</root-uri-field>
    <row-limit>0</row-limit>
    <short-filename-field>shortFilename</short-filename-field>
    <uri-field>uri</uri-field>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## TypeExitExcelWriterTransform


### XML Template:
```xml
<transform>
    <name>Template TypeExitExcelWriterTransform</name>
    <type>TypeExitExcelWriterTransform</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <add_to_result_filenames>Y</add_to_result_filenames>
    <appendEmpty>0</appendEmpty>
    <appendLines>N</appendLines>
    <appendOffset>0</appendOffset>
    <appendOmitHeader>N</appendOmitHeader>
    <fields>
      <field>
        <commentAuthorField />
        <commentField />
        <format />
        <formula>N</formula>
        <hyperlinkField />
        <name>f1</name>
        <styleCell />
        <title>f1</title>
        <titleStyleCell />
        <type>String</type>
      </field>
    </fields>
    <file>
      <SpecifyFormat>N</SpecifyFormat>
      <add_date>N</add_date>
      <add_time>N</add_time>
      <autosizecolums>N</autosizecolums>
      <createParentFolder>Y</createParentFolder>
      <date_time_format />
      <do_not_open_newfile_init>Y</do_not_open_newfile_init>
      <extension>xlsx</extension>
      <filename_field />
      <filename_in_field>N</filename_in_field>
      <if_file_exists>new</if_file_exists>
      <if_sheet_exists>new</if_sheet_exists>
      <name>${PROJECT_HOME}/files/excel/temp-excel-output</name>
      <password />
      <protect_sheet>N</protect_sheet>
      <protected_by />
      <sheetname>Sheet1</sheetname>
      <split>N</split>
      <splitevery>0</splitevery>
      <stream_data>N</stream_data>
    </file>
    <footer>N</footer>
    <forceFormulaRecalculation>N</forceFormulaRecalculation>
    <header>Y</header>
    <leaveExistingStylesUnchanged>N</leaveExistingStylesUnchanged>
    <makeSheetActive>Y</makeSheetActive>
    <rowWritingMethod>overwrite</rowWritingMethod>
    <startingCell>A1</startingCell>
    <template>
      <enabled>N</enabled>
      <filename>template.xls</filename>
      <hidden>N</hidden>
      <sheet_enabled>N</sheet_enabled>
      <sheetname />
    </template>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## XMLInputStream


### XML Template:
```xml
<transform>
    <name>Template XMLInputStream</name>
    <type>XMLInputStream</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <sourceFromInput>Y</sourceFromInput>
    <sourceFieldName>xml</sourceFieldName>
    <filename />
    <addResultFile>N</addResultFile>
    <nrRowsToSkip>0</nrRowsToSkip>
    <rowLimit>0</rowLimit>
    <defaultStringLen>1024</defaultStringLen>
    <encoding>UTF-8</encoding>
    <enableNamespaces>N</enableNamespaces>
    <enableTrim>Y</enableTrim>
    <includeFilenameField>N</includeFilenameField>
    <filenameField>xml_filename</filenameField>
    <includeRowNumberField>N</includeRowNumberField>
    <rowNumberField>xml_row_number</rowNumberField>
    <includeDataTypeNumericField>N</includeDataTypeNumericField>
    <dataTypeNumericField>xml_data_type_numeric</dataTypeNumericField>
    <includeDataTypeDescriptionField>Y</includeDataTypeDescriptionField>
    <dataTypeDescriptionField>xml_data_type_description</dataTypeDescriptionField>
    <includeXmlLocationLineField>N</includeXmlLocationLineField>
    <xmlLocationLineField>xml_location_line</xmlLocationLineField>
    <includeXmlLocationColumnField>N</includeXmlLocationColumnField>
    <xmlLocationColumnField>xml_location_column</xmlLocationColumnField>
    <includeXmlElementIDField>Y</includeXmlElementIDField>
    <xmlElementIDField>xml_element_id</xmlElementIDField>
    <includeXmlParentElementIDField>Y</includeXmlParentElementIDField>
    <xmlParentElementIDField>xml_parent_element_id</xmlParentElementIDField>
    <includeXmlElementLevelField>Y</includeXmlElementLevelField>
    <xmlElementLevelField>xml_element_level</xmlElementLevelField>
    <includeXmlPathField>Y</includeXmlPathField>
    <xmlPathField>xml_path</xmlPathField>
    <includeXmlParentPathField>Y</includeXmlParentPathField>
    <xmlParentPathField>xml_parent_path</xmlParentPathField>
    <includeXmlDataNameField>Y</includeXmlDataNameField>
    <xmlDataNameField>xml_data_name</xmlDataNameField>
    <includeXmlDataValueField>Y</includeXmlDataValueField>
    <xmlDataValueField>xml_data_value</xmlDataValueField>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## XMLOutput


### XML Template:
```xml
<transform>
    <name>Template XMLOutput</name>
    <type>XMLOutput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <encoding>UTF-8</encoding>
    <fields>
      <field>
        <content_type>Element</content_type>
        <currency />
        <decimal />
        <element>one</element>
        <format />
        <group />
        <length>100</length>
        <name>f1</name>
        <nullif />
        <precision>-1</precision>
        <type>String</type>
      </field>
      <field>
        <content_type>Element</content_type>
        <currency />
        <decimal />
        <element>two</element>
        <format>#</format>
        <group />
        <length>7</length>
        <name>f2</name>
        <nullif />
        <precision>0</precision>
        <type>Integer</type>
      </field>
      <field>
        <content_type>Element</content_type>
        <currency />
        <decimal />
        <element>three</element>
        <format>#.00</format>
        <group />
        <length>9</length>
        <name>f3</name>
        <nullif />
        <precision>2</precision>
        <type>Number</type>
      </field>
    </fields>
    <file>
      <SpecifyFormat>N</SpecifyFormat>
      <add_date>N</add_date>
      <add_time>N</add_time>
      <add_to_result_filenames>N</add_to_result_filenames>
      <date_time_format />
      <do_not_open_newfile_init>N</do_not_open_newfile_init>
      <extension>xml</extension>
      <name>${java.io.tmpdir}/xml-output-file</name>
      <omit_null_values>Y</omit_null_values>
      <split>N</split>
      <splitevery>0</splitevery>
      <zipped>N</zipped>
    </file>
    <name_space />
    <xml_main_element>Rows</xml_main_element>
    <xml_repeat_element>Row</xml_repeat_element>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## YamlInput


### XML Template:
```xml
<transform>
    <name>Template YamlInput</name>
    <type>YamlInput</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <include>N</include>
    <include_field />
    <rownum>N</rownum>
    <addresultfile>N</addresultfile>
    <validating>N</validating>
    <IsIgnoreEmptyFile>N</IsIgnoreEmptyFile>
    <doNotFailIfNoFile>Y</doNotFailIfNoFile>
    <rownum_field />
    <encoding />
    <file>
      <name>${PROJECT_HOME}/files/yaml-input.yaml</name>
      <filemask />
      <file_required>N</file_required>
      <include_subfolders>N</include_subfolders>
    </file>
    <fields>
      <field>
        <name>organisation</name>
        <path>organisation</path>
        <type>String</type>
        <format />
        <currency />
        <decimal />
        <group />
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>acronym</name>
        <path>acronym</path>
        <type>String</type>
        <format />
        <currency />
        <decimal />
        <group />
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>project</name>
        <path>project</path>
        <type>String</type>
        <format />
        <currency />
        <decimal />
        <group />
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>javaFileCount</name>
        <path>javaFileCount</path>
        <type>Integer</type>
        <format />
        <currency />
        <decimal />
        <group />
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>awesome</name>
        <path>awesome</path>
        <type>Boolean</type>
        <format />
        <currency />
        <decimal />
        <group />
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>used-apache-projects</name>
        <path>used-apache-projects</path>
        <type>String</type>
        <format />
        <currency />
        <decimal />
        <group />
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
      <field>
        <name>statistics</name>
        <path>statistics</path>
        <type>String</type>
        <format />
        <currency />
        <decimal />
        <group />
        <length>-1</length>
        <precision>-1</precision>
        <trim_type>none</trim_type>
      </field>
    </fields>
    <limit>0</limit>
    <IsInFields>N</IsInFields>
    <IsAFile>N</IsAFile>
    <YamlField />
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## getXMLData


### XML Template:
```xml
<transform>
    <name>Template getXMLData</name>
    <type>getXMLData</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <IsAFile>N</IsAFile>
    <IsIgnoreEmptyFile>N</IsIgnoreEmptyFile>
    <IsInFields>N</IsInFields>
    <XmlField />
    <addresultfile>N</addresultfile>
    <doNotFailIfNoFile>Y</doNotFailIfNoFile>
    <encoding>UTF-8</encoding>
    <extensionFieldName />
    <fields>
      <field>
        <currency />
        <decimal />
        <element_type>Node</element_type>
        <format />
        <group />
        <length>100</length>
        <name>one</name>
        <precision>-1</precision>
        <repeat>N</repeat>
        <result_type>valueof</result_type>
        <trim_type>none</trim_type>
        <type>String</type>
        <xPath>one</xPath>
      </field>
      <field>
        <currency />
        <decimal />
        <element_type>Node</element_type>
        <format>#</format>
        <group />
        <length>7</length>
        <name>two</name>
        <precision>0</precision>
        <repeat>N</repeat>
        <result_type>valueof</result_type>
        <trim_type>none</trim_type>
        <type>Integer</type>
        <xPath>two</xPath>
      </field>
      <field>
        <currency />
        <decimal />
        <element_type>Node</element_type>
        <format>#.00</format>
        <group />
        <length>9</length>
        <name>three</name>
        <precision>2</precision>
        <repeat>N</repeat>
        <result_type>valueof</result_type>
        <trim_type>none</trim_type>
        <type>Number</type>
        <xPath>three</xPath>
      </field>
    </fields>
    <file>
      <exclude_filemask />
      <file_required>N</file_required>
      <filemask />
      <include_subfolders>N</include_subfolders>
      <name>${java.io.tmpdir}/xml-output-file.xml</name>
    </file>
    <hiddenFieldName />
    <ignorecomments>N</ignorecomments>
    <include>N</include>
    <include_field />
    <lastModificationTimeFieldName />
    <limit>0</limit>
    <loopxpath>/Rows/Row</loopxpath>
    <namespaceaware>N</namespaceaware>
    <pathFieldName />
    <prunePath />
    <readurl>N</readurl>
    <rootUriNameFieldName />
    <rownum>N</rownum>
    <rownum_field />
    <shortFileFieldName />
    <sizeFieldName />
    <uriNameFieldName />
    <usetoken>N</usetoken>
    <validating>N</validating>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```


# Scripting & Utility Transforms Reference

This guide contains exact, production-ready XML schemas and examples for each transform within the Scripting & Utility Transforms category.

## Abort


### XML Template:
```xml
<transform>
    <name>Template Abort</name>
    <type>Abort</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <abort_option>ABORT_WITH_ERROR</abort_option>
    <always_log_rows>Y</always_log_rows>
    <row_threshold>0</row_threshold>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Delay


### XML Template:
```xml
<transform>
    <name>Template Delay</name>
    <type>Delay</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <scaletime>seconds</scaletime>
    <scaletime_from_field>N</scaletime_from_field>
    <timeout>5</timeout>
    <use_scaletime_fallback>N</use_scaletime_fallback>
    <use_timeout_fallback>N</use_timeout_fallback>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## DetectEmptyStream


### XML Template:
```xml
<transform>
    <name>Template DetectEmptyStream</name>
    <type>DetectEmptyStream</type>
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

## DetectLastRow


### XML Template:
```xml
<transform>
    <name>Template DetectLastRow</name>
    <type>DetectLastRow</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <resultfieldname>result</resultfieldname>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## Fake


### XML Template:
```xml
<transform>
    <name>Template Fake</name>
    <type>Fake</type>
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
        <name>Name</name>
        <topic>name</topic>
        <type>Name</type>
      </field>
      <field>
        <name>CompanyName</name>
        <topic>name</topic>
        <type>Company</type>
      </field>
      <field>
        <name>Industry</name>
        <topic>industry</topic>
        <type>Company</type>
      </field>
    </fields>
    <locale>en</locale>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## GetVariable


### XML Template:
```xml
<transform>
    <name>Template GetVariable</name>
    <type>GetVariable</type>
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
        <length>-1</length>
        <name>param_instance</name>
        <precision>-1</precision>
        <trim_type>none</trim_type>
        <type>String</type>
        <variable>${PARAM_INSTANCE}</variable>
      </field>
      <field>
        <length>-1</length>
        <name>param_start_value</name>
        <precision>-1</precision>
        <trim_type>none</trim_type>
        <type>Integer</type>
        <variable>${PARAM_START_VALUE}</variable>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## JavaFilter


### XML Template:
```xml
<transform>
    <name>Template JavaFilter</name>
    <type>JavaFilter</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <condition>value.toString().equals("1")</condition>
    <send_false_to>false</send_false_to>
    <send_true_to>true</send_true_to>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## MappingInput


### XML Template:
```xml
<transform>
    <name>Template MappingInput</name>
    <type>MappingInput</type>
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
        <name>fieldA</name>
        <type>Integer</type>
        <length>-1</length>
        <precision>-1</precision>
      </field>
      <field>
        <name>fieldB</name>
        <type>Integer</type>
        <length>-1</length>
        <precision>-1</precision>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## MappingOutput


### XML Template:
```xml
<transform>
    <name>Template MappingOutput</name>
    <type>MappingOutput</type>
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

## MetaInject


### XML Template:
```xml
<transform>
    <name>Template MetaInject</name>
    <type>MetaInject</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <filename>${PROJECT_HOME}/0042-formula-mdi-typeconverter-called.hpl</filename>
    <run_configuration>local</run_configuration>
    <source_transform />
    <source_output_fields>    </source_output_fields>
    <target_file />
    <create_parent_folder>Y</create_parent_folder>
    <no_execution>N</no_execution>
    <stream_source_transform />
    <stream_target_transform />
    <mappings>
      <mapping>
        <target_transform_name>Generate rows</target_transform_name>
        <target_attribute_key>type</target_attribute_key>
        <target_detail>Y</target_detail>
        <source_transform />
        <source_field>Integer</source_field>
      </mapping>
      <mapping>
        <target_transform_name>Generate rows</target_transform_name>
        <target_attribute_key>nullif</target_attribute_key>
        <target_detail>Y</target_detail>
        <source_transform />
        <source_field>1</source_field>
      </mapping>
      <mapping>
        <target_transform_name>Formula</target_transform_name>
        <target_attribute_key>value_type</target_attribute_key>
        <target_detail>Y</target_detail>
        <source_transform />
        <source_field>Integer</source_field>
      </mapping>
      <mapping>
        <target_transform_name>Generate rows</target_transform_name>
        <target_attribute_key>limit</target_attribute_key>
        <target_detail>N</target_detail>
        <source_transform />
        <source_field>1</source_field>
      </mapping>
      <mapping>
        <target_transform_name>Generate rows</target_transform_name>
        <target_attribute_key>name</target_attribute_key>
        <target_detail>Y</target_detail>
        <source_transform />
        <source_field>f</source_field>
      </mapping>
      <mapping>
        <target_transform_name>Formula</target_transform_name>
        <target_attribute_key>formula</target_attribute_key>
        <target_detail>Y</target_detail>
        <source_transform />
        <source_field>[f]+1</source_field>
      </mapping>
      <mapping>
        <target_transform_name>Formula</target_transform_name>
        <target_attribute_key>field_name</target_attribute_key>
        <target_detail>Y</target_detail>
        <source_transform />
        <source_field>test</source_field>
      </mapping>
    </mappings>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## PipelineExecutor


### XML Template:
```xml
<transform>
    <name>Template PipelineExecutor</name>
    <type>PipelineExecutor</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <run_configuration>local</run_configuration>
    <filename>${PROJECT_HOME}/0002-repeating-work.hpl</filename>
    <group_size>1</group_size>
    <group_field />
    <group_time />
    <parameters>
      <variable_mapping>
        <variable>NUMBER</variable>
        <field>nr</field>
        <input>Just a number to log</input>
      </variable_mapping>
      <inherit_all_vars>Y</inherit_all_vars>
    </parameters>
    <execution_result_target_transform />
    <execution_time_field>ExecutionTime</execution_time_field>
    <execution_result_field>ExecutionResult</execution_result_field>
    <execution_errors_field>ExecutionNrErrors</execution_errors_field>
    <execution_lines_read_field>ExecutionLinesRead</execution_lines_read_field>
    <execution_lines_written_field>ExecutionLinesWritten</execution_lines_written_field>
    <execution_lines_input_field>ExecutionLinesInput</execution_lines_input_field>
    <execution_lines_output_field>ExecutionLinesOutput</execution_lines_output_field>
    <execution_lines_rejected_field>ExecutionLinesRejected</execution_lines_rejected_field>
    <execution_lines_updated_field>ExecutionLinesUpdated</execution_lines_updated_field>
    <execution_lines_deleted_field>ExecutionLinesDeleted</execution_lines_deleted_field>
    <execution_files_retrieved_field>ExecutionFilesRetrieved</execution_files_retrieved_field>
    <execution_exit_status_field>ExecutionExitStatus</execution_exit_status_field>
    <execution_log_text_field>ExecutionLogText</execution_log_text_field>
    <execution_log_channelid_field>ExecutionLogChannelId</execution_log_channelid_field>
    <result_rows_target_transform />
    <result_files_target_transform />
    <result_files_file_name_field>FileName</result_files_file_name_field>
    <executors_output_transform />
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## ProcessFiles


### XML Template:
```xml
<transform>
    <name>Template ProcessFiles</name>
    <type>ProcessFiles</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <addresultfilenames>N</addresultfilenames>
    <createparentfolder>N</createparentfolder>
    <operation_type>delete</operation_type>
    <overwritetargetfile>N</overwritetargetfile>
    <simulate>N</simulate>
    <sourcefilenamefield>filename</sourcefilenamefield>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## ReservoirSampling


### XML Template:
```xml
<transform>
    <name>Template ReservoirSampling</name>
    <type>ReservoirSampling</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <reservoir_sampling>
      <sample_size>100</sample_size>
      <seed>54321</seed>
    </reservoir_sampling>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## RowsFromResult


### XML Template:
```xml
<transform>
    <name>Template RowsFromResult</name>
    <type>RowsFromResult</type>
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
        <name>key</name>
        <type>String</type>
        <length>-1</length>
        <precision>-1</precision>
      </field>
      <field>
        <name>seq</name>
        <type>Integer</type>
        <length>-1</length>
        <precision>-1</precision>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## RowsToResult


### XML Template:
```xml
<transform>
    <name>Template RowsToResult</name>
    <type>RowsToResult</type>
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

## ScriptValueMod


### XML Template:
```xml
<transform>
    <name>Template ScriptValueMod</name>
    <type>ScriptValueMod</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <optimizationLevel>9</optimizationLevel>
    <jsScripts>
      <jsScript>
        <jsScript_type>0</jsScript_type>
        <jsScript_name>Script 1</jsScript_name>
        <jsScript_script>
var fieldSum = fieldA + fieldB;

var par1 = getVariable("PAR1", "");
var par2 = getVariable("PAR2", "");
</jsScript_script>
      </jsScript>
    </jsScripts>
    <fields>
      <field>
        <name>fieldSum</name>
        <rename>fieldSum</rename>
        <type>Integer</type>
        <length>-1</length>
        <precision>-1</precision>
        <replace>N</replace>
      </field>
      <field>
        <name>par1</name>
        <rename>par1</rename>
        <type>String</type>
        <length>-1</length>
        <precision>-1</precision>
        <replace>N</replace>
      </field>
      <field>
        <name>par2</name>
        <rename>par2</rename>
        <type>String</type>
        <length>-1</length>
        <precision>-1</precision>
        <replace>N</replace>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SetVariable


### XML Template:
```xml
<transform>
    <name>Template SetVariable</name>
    <type>SetVariable</type>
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
        <field_name>A</field_name>
        <variable_name>var_a</variable_name>
        <variable_type>PARENT_WORKFLOW</variable_type>
        <default_value />
      </field>
      <field>
        <field_name>B</field_name>
        <variable_name>var_b</variable_name>
        <variable_type>PARENT_WORKFLOW</variable_type>
        <default_value />
      </field>
      <field>
        <field_name>C</field_name>
        <variable_name>var_c</variable_name>
        <variable_type>PARENT_WORKFLOW</variable_type>
        <default_value />
      </field>
    </fields>
    <use_formatting>Y</use_formatting>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SimpleMapping


### XML Template:
```xml
<transform>
    <name>Template SimpleMapping</name>
    <type>SimpleMapping</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <filename>${PROJECT_HOME}/0048-simple-mapping-child-01.hpl</filename>
    <mappings>
      <input>
        <mapping>
          <connector>
            <child>fieldA</child>
            <parent>a</parent>
          </connector>
          <connector>
            <child>fieldB</child>
            <parent>b</parent>
          </connector>
          <main_path>Y</main_path>
          <rename_on_output>Y</rename_on_output>
        </mapping>
      </input>
      <output>
        <mapping>
          <connector>
            <child>sum</child>
            <parent>fieldSum</parent>
          </connector>
          <connector>
            <child>parameter1</child>
            <parent>par1</parent>
          </connector>
          <connector>
            <child>parameter2</child>
            <parent>par2</parent>
          </connector>
          <main_path>Y</main_path>
          <rename_on_output>N</rename_on_output>
        </mapping>
      </output>
      <parameters>
        <inherit_all_vars>Y</inherit_all_vars>
        <variablemapping>
          <input>val1</input>
          <variable>PAR1</variable>
        </variablemapping>
        <variablemapping>
          <input>val2</input>
          <variable>PAR2</variable>
        </variablemapping>
      </parameters>
    </mappings>
    <runConfiguration>local</runConfiguration>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## SuperScript


### XML Template:
```xml
<transform>
    <name>Template SuperScript</name>
    <type>SuperScript</type>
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
        <length>-1</length>
        <name>sum</name>
        <precision>-1</precision>
        <rename>sum</rename>
        <replace>N</replace>
        <scriptResult>N</scriptResult>
        <type>Integer</type>
      </field>
    </fields>
    <scriptLanguage>Groovy</scriptLanguage>
    <scripts>
      <script>
        <scriptBody>
sum = 0;
previousGroup = "first group test";

</scriptBody>
        <scriptName>startScript</scriptName>
        <scriptType>1</scriptType>
      </script>
      <script>
        <scriptBody>
if (!group.equalsIgnoreCase(previousGroup)) {
  sum=value;
  previousGroup=group;
} else {
  sum+=value;
}

if (nextGroup==null) {
  pipeline_status=CONTINUE_PIPELINE;
} else {
  pipeline_status=SKIP_PIPELINE;
}

</scriptBody>
        <scriptName>buildSum</scriptName>
        <scriptType>0</scriptType>
      </script>
      <script>
        <scriptBody>
// Write the total to the log
//
transform.logBasic("End of script, sum="+sum);

</scriptBody>
        <scriptName>endScript</scriptName>
        <scriptType>2</scriptType>
      </script>
    </scripts>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## TokenReplacementPlugin


### XML Template:
```xml
<transform>
    <name>Template TokenReplacementPlugin</name>
    <type>TokenReplacementPlugin</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <input_type>field</input_type>
    <input_text />
    <input_field_name>input</input_field_name>
    <input_filename />
    <input_filename_in_field>N</input_filename_in_field>
    <input_filename_field />
    <add_input_filename_to_result>N</add_input_filename_to_result>
    <output_type>Field</output_type>
    <output_field_name>output</output_field_name>
    <output_filename />
    <output_filename_in_field>N</output_filename_in_field>
    <output_filename_field />
    <append_output_filename>N</append_output_filename>
    <create_parent_folder>N</create_parent_folder>
    <output_file_format>UNIX</output_file_format>
    <output_file_encoding>UTF-8</output_file_encoding>
    <output_split_every>0</output_split_every>
    <include_transform_nr_in_output_filename>N</include_transform_nr_in_output_filename>
    <include_part_nr_in_output_filename>N</include_part_nr_in_output_filename>
    <include_date_in_output_filename>N</include_date_in_output_filename>
    <include_time_in_output_filename>N</include_time_in_output_filename>
    <specify_date_format_output_filename>N</specify_date_format_output_filename>
    <date_format_output_filename />
    <add_output_filename_to_result>N</add_output_filename_to_result>
    <token_start_string>${</token_start_string>
    <token_end_string>}</token_end_string>
    <fields>
      <field>
        <field_name>tokenValue</field_name>
        <token_name>VARIABLE1</token_name>
      </field>
      <field>
        <field_name>tokenValue</field_name>
        <token_name>VARIABLE2</token_name>
      </field>
    </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## TypeExitEdi2XmlTransform


### XML Template:
```xml
<transform>
    <name>Template TypeExitEdi2XmlTransform</name>
    <type>TypeExitEdi2XmlTransform</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <inputfield>edi</inputfield>
    <outputfield>xml</outputfield>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## UserDefinedJavaClass


### XML Template:
```xml
<transform>
    <name>Template UserDefinedJavaClass</name>
    <type>UserDefinedJavaClass</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <definitions>
      <definition>
        <class_type>TRANSFORM_CLASS</class_type>
        <class_name>Processor</class_name>
        <class_source>import java.util.function.Function;

public class UpperCase implements Function {
	public Object apply( Object obj ) {
 	   if ( obj==null ) return null;
          String upper = obj.toString().toUpperCase();
	   return upper;
	}
}


// Perform the equivalent of processing one row.
public boolean processRow() throws HopException {

	Object[] row = getRow();

	// Return false when finished processing input rows.
	if ( row == null ) {
		setOutputDone();
		return false;
	}

	// Get the output row
	Object[] outputRowData = RowDataUtil.createResizedCopy( row, data.outputRowMeta.size() );
	String string = get( Fields.In, "VALUE" ).getString( row ); 

	UpperCase method = new UpperCase();

	get(Fields.Out, "VALUE").setValue( row, method.apply(string));

	putRow( data.outputRowMeta, row );

	// Return true to represent we have not finsh processing all of the input rows	
	return true;

}

</class_source>
      </definition>
    </definitions>
    <fields>
    </fields>
    <clear_result_fields>N</clear_result_fields>
    <info_transforms />
    <target_transforms />
    <usage_parameters />
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## WorkflowExecutor


### XML Template:
```xml
<transform>
    <name>Template WorkflowExecutor</name>
    <type>WorkflowExecutor</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <run_configuration>local</run_configuration>
    <filename>${PROJECT_HOME}/run-workflow.hwf</filename>
    <group_size>1</group_size>
    <group_field />
    <group_time />
    <parameters>
      <variablemapping>
        <variable>WORKFLOW_FILE</variable>
        <field>filename</field>
        <input />
      </variablemapping>
      <inherit_all_vars>Y</inherit_all_vars>
    </parameters>
    <execution_result_target_transform>Filter Errors</execution_result_target_transform>
    <execution_time_field>ExecutionTime</execution_time_field>
    <execution_result_field>ExecutionResult</execution_result_field>
    <execution_errors_field>ExecutionNrErrors</execution_errors_field>
    <execution_lines_read_field>ExecutionLinesRead</execution_lines_read_field>
    <execution_lines_written_field>ExecutionLinesWritten</execution_lines_written_field>
    <execution_lines_input_field>ExecutionLinesInput</execution_lines_input_field>
    <execution_lines_output_field>ExecutionLinesOutput</execution_lines_output_field>
    <execution_lines_rejected_field>ExecutionLinesRejected</execution_lines_rejected_field>
    <execution_lines_updated_field>ExecutionLinesUpdated</execution_lines_updated_field>
    <execution_lines_deleted_field>ExecutionLinesDeleted</execution_lines_deleted_field>
    <execution_files_retrieved_field>ExecutionFilesRetrieved</execution_files_retrieved_field>
    <execution_exit_status_field>ExecutionExitStatus</execution_exit_status_field>
    <execution_log_text_field>ExecutionLogText</execution_log_text_field>
    <execution_log_channelid_field>ExecutionLogChannelId</execution_log_channelid_field>
    <result_rows_target_transform />
    <result_files_target_transform />
    <result_files_file_name_field>FileName</result_files_file_name_field>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```

## WriteToLog


### XML Template:
```xml
<transform>
    <name>Template WriteToLog</name>
    <type>WriteToLog</type>
    <description />
    <distribute>Y</distribute>
    <custom_distribution />
    <copies>1</copies>
    <partitioning>
      <method>none</method>
      <schema_name />
    </partitioning>
    <loglevel>log_level_basic</loglevel>
    <displayHeader>Y</displayHeader>
    <limitRows>N</limitRows>
    <limitRowsNumber>0</limitRowsNumber>
    <logmessage />
    <fields>
      </fields>
    <attributes />
    <GUI>
      <xloc>100</xloc>
      <yloc>100</yloc>
    </GUI>
  </transform>
  
```


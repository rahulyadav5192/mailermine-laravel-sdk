# ConfigureContactImportRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field_mappings** | **array<string,string>** | CSV column header &#x3D;&gt; contact field. Targets: &#x60;email&#x60; (required), &#x60;first_name&#x60;, &#x60;last_name&#x60;, &#x60;phone&#x60;, &#x60;company&#x60;, &#x60;country&#x60;, &#x60;city&#x60;, &#x60;state&#x60;, &#x60;job_title&#x60;, &#x60;birthday&#x60;, &#x60;audience&#x60;, &#x60;tags&#x60;, &#x60;status&#x60; (also sets the subscription), &#x60;custom:&lt;field-uuid&gt;&#x60;, or &#x60;ignore&#x60; to skip the column. |
**duplicate_strategy** | **string** |  | [optional]
**default_status** | **string** |  | [optional]
**import_source** | **string** |  | [optional]
**timezone** | **string** |  | [optional]
**country** | **string** |  | [optional]
**double_opt_in** | **bool** |  | [optional]
**tag_separator** | **string** |  | [optional]
**create_missing_tags** | **bool** |  | [optional]
**audience_mode** | **string** |  | [optional]
**audience_uuid** | **string** |  | [optional]
**create_missing_audiences** | **bool** |  | [optional]
**new_properties** | **string[]** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)

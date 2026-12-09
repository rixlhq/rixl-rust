# ActivityV1ActivityRecord

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | [optional]
**occurred_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. | [optional]
**action** | Option<**String**> |  | [optional]
**outcome** | Option<**String**> |  | [optional]
**error_code** | Option<**String**> |  | [optional]
**actor_type** | Option<**String**> |  | [optional]
**actor_id** | Option<**String**> |  | [optional]
**actor_label** | Option<**String**> |  | [optional]
**resource_type** | Option<**String**> |  | [optional]
**resource_id** | Option<**String**> |  | [optional]
**project_id** | Option<**String**> |  | [optional]
**request_id** | Option<**String**> |  | [optional]
**client_ip** | Option<**String**> |  | [optional]
**user_agent** | Option<**String**> |  | [optional]
**metadata** | Option<**std::collections::HashMap<String, serde_json::Value>**> | A JSON object whose property values may be any JSON value. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



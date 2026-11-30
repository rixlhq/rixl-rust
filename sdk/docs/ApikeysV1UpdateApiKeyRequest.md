# ApikeysV1UpdateApiKeyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**org_id** | Option<**String**> |  | [optional]
**key_id** | **String** |  | 
**name** | Option<**String**> |  | [optional]
**expiring_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. | [optional]
**policy_ids** | Option<**Vec<String>**> |  | [optional]
**replace_policies** | Option<**bool**> |  | [optional]
**retire_previous_secret** | Option<**bool**> | Stop accepting the previous secret now instead of at its overlap deadline. No-op when no overlap is active. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



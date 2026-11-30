# ApikeysV1RotateApiKeyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**org_id** | Option<**String**> |  | [optional]
**key_id** | **String** |  | 
**overlap_seconds** | Option<**i32**> | Stage the rotation: keep the current secret working for this many seconds (300 to 604800). Rejected while an overlap is already active. Omit to replace the secret immediately. | [optional]
**replace_pending** | Option<**bool**> | During an active overlap, replace the new secret with a fresh one. The previous secret and its deadline are unchanged. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



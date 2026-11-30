# ApikeysV1ApiKey

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | [optional]
**project_id** | Option<**String**> |  | [optional]
**name** | Option<**String**> |  | [optional]
**org_id** | Option<**String**> |  | [optional]
**project_name** | Option<**String**> |  | [optional]
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. | [optional]
**expiring_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. | [optional]
**last_used** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. | [optional]
**secret** | Option<**String**> |  | [optional]
**policy_ids** | Option<**Vec<String>**> |  | [optional]
**permissions** | Option<**Vec<String>**> |  | [optional]
**previous_secret_expires_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When the previous secret stops working. Unset unless a staged rotation overlap is active. | [optional]
**secret_rotated_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When the current secret was issued by a rotation. Unset if the key was never rotated. | [optional]
**secret_state** | Option<[**models::ApikeysV1SecretState**](ApikeysV1SecretState.md)> | Whether only the current secret is valid, or the previous secret is also valid until previous_secret_expires_at. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



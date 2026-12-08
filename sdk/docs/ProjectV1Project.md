# ProjectV1Project

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | [optional]
**org_id** | Option<**String**> |  | [optional]
**name** | Option<**String**> |  | [optional]
**regions** | Option<**Vec<String>**> |  | [optional]
**video_quality** | Option<[**models::CommonV1VideoQuality**](CommonV1VideoQuality.md)> |  | [optional]
**custom_domain** | Option<**String**> |  | [optional]
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. | [optional]
**updated_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. | [optional]
**custom_domain_status** | Option<[**models::ProjectV1CustomDomainStatus**](ProjectV1CustomDomainStatus.md)> | Ownership and activation state of custom_domain; unset when no domain is configured. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



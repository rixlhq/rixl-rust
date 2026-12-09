# BillingV1UsageMetric

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric** | Option<**String**> | storage_bytes or api_requests. | [optional]
**used** | Option<**String**> |  | [optional]
**limit** | Option<**String**> |  | [optional]
**percent** | Option<**f64**> |  | [optional]
**state** | Option<**String**> | ok, warning, reached, unknown or unlimited. used is meaningless when unknown. | [optional]
**as_of** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. | [optional]
**source** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



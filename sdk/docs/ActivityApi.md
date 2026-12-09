# \ActivityApi

All URIs are relative to *https://api.rixl.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_activity**](ActivityApi.md#list_activity) | **GET** /organizations/{org_id}/activity/v1 | ListActivity



## list_activity

> models::ActivityV1ListActivityResponse list_activity(org_id, page_size, page_token, action_prefix, actor_type, actor_id, resource_type, resource_id, occurred_from, occurred_to)
ListActivity

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**org_id** | **String** |  | [required] |
**page_size** | Option<**i32**> |  |  |
**page_token** | Option<**String**> |  |  |
**action_prefix** | Option<**String**> |  |  |
**actor_type** | Option<**String**> |  |  |
**actor_id** | Option<**String**> |  |  |
**resource_type** | Option<**String**> |  |  |
**resource_id** | Option<**String**> |  |  |
**occurred_from** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. |  |
**occurred_to** | Option<**chrono::DateTime<chrono::FixedOffset>**> | A point in time in RFC 3339 format, with up to nanosecond precision. Output uses UTC (`Z`); input may use an offset from UTC. |  |

### Return type

[**models::ActivityV1ListActivityResponse**](activity.v1.ListActivityResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


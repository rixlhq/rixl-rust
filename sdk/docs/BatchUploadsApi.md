# \BatchUploadsApi

All URIs are relative to *https://api.rixl.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_upload_batch**](BatchUploadsApi.md#create_upload_batch) | **POST** /media/v1/projects/{project_id}/uploads/batch | CreateUploadBatch



## create_upload_batch

> models::UploadV1CreateUploadBatchResponse create_upload_batch(project_id, create_upload_batch_request, idempotency_key)
CreateUploadBatch

Creates up to 100 video or image uploads in one call, for migrations from other platforms.  Each item is created exactly as CreateVideoUpload or CreateImageUpload would create it and  reports its own result, so one failed item does not fail the batch. Quota is checked once  for the whole batch. Send an Idempotency-Key to make retries safe.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **String** |  | [required] |
**create_upload_batch_request** | [**CreateUploadBatchRequest**](CreateUploadBatchRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Optional key (1-255 visible ASCII characters) that makes the request safe to retry. The first successful response is stored for 24 hours and a retry with the same key and payload is replayed verbatim — same IDs, URLs and expiry — with the response header `Idempotent-Replayed: true`. Reusing the key with a different payload fails with `400`; while the first request is still in flight a retry fails with `409` and a `Retry-After` header. A request that fails stores nothing, so the key can be reused. Replayed responses still count as billed API requests. |  |

### Return type

[**models::UploadV1CreateUploadBatchResponse**](upload.v1.CreateUploadBatchResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# ImagesV1CreateImageUploadRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**String**> |  | [optional]
**org_id** | Option<**String**> |  | [optional]
**name** | Option<**String**> |  | [optional]
**size** | Option<**String**> | Exact byte size of the image. When set, the upload URL only accepts a body of this length. Images are limited to 50 MiB; larger values are rejected with INVALID_ARGUMENT, and stored objects over the limit are deleted and the upload marked failed. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



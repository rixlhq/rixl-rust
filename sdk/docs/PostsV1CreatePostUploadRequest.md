# PostsV1CreatePostUploadRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**String**> |  | [optional]
**org_id** | Option<**String**> |  | [optional]
**feed_id** | Option<**String**> |  | [optional]
**creator_id** | Option<**String**> |  | [optional]
**description** | Option<**String**> |  | [optional]
**content_type** | Option<[**models::CommonV1MediaType**](CommonV1MediaType.md)> |  | [optional]
**file_name** | Option<**String**> |  | [optional]
**video_quality** | Option<[**models::CommonV1VideoQuality**](CommonV1VideoQuality.md)> |  | [optional]
**size** | Option<**String**> | Exact byte size of the video. When set, the upload URL only accepts a body of this length. Videos are limited to 5,000,000,000 bytes; larger values are rejected with INVALID_ARGUMENT, and stored objects over the limit are deleted and the upload marked failed. | [optional]
**poster_size** | Option<**String**> | Exact byte size of the poster image. When set, the poster upload URL only accepts a body of this length. Posters are limited to 50 MiB; larger values are rejected with INVALID_ARGUMENT. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



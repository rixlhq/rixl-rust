# VideosV1UpdateVideoChaptersRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**String**> |  | [optional]
**video_id** | Option<**String**> |  | [optional]
**chapters** | Option<[**Vec<models::VideosV1Chapter>**](VideosV1Chapter.md)> |  | [optional]
**expected_revision** | Option<**String**> | Revision the edit was based on. If the chapters have changed since, the request fails with ABORTED (HTTP 409) and the current chapters in the error details. Omit to apply the edit to the latest chapters. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



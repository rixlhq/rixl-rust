# VideosV1DeleteVideoChapterRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_id** | Option<**String**> |  | [optional]
**video_id** | Option<**String**> |  | [optional]
**start_time_sec** | Option<**String**> |  | [optional]
**expected_revision** | Option<**String**> | Revision the edit was based on. If the chapters have changed since, the request fails with ABORTED (HTTP 409) and the current chapters in the error details. Omit to apply the edit to the latest chapters. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



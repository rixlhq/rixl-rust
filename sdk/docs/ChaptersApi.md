# \ChaptersApi

All URIs are relative to *https://api.rixl.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_video_chapter**](ChaptersApi.md#delete_video_chapter) | **DELETE** /media/v1/projects/{project_id}/videos/{video_id}/chapters/{start_time_sec} | DeleteVideoChapter
[**get_video_chapters**](ChaptersApi.md#get_video_chapters) | **GET** /media/v1/projects/{project_id}/videos/{video_id}/chapters | GetVideoChapters
[**update_video_chapters**](ChaptersApi.md#update_video_chapters) | **PUT** /media/v1/projects/{project_id}/videos/{video_id}/chapters | UpdateVideoChapters
[**update_video_chapters2**](ChaptersApi.md#update_video_chapters2) | **DELETE** /media/v1/projects/{project_id}/videos/{video_id}/chapters | UpdateVideoChapters



## delete_video_chapter

> models::VideosV1VideoChapters delete_video_chapter(project_id, video_id, start_time_sec, expected_revision)
DeleteVideoChapter

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **String** |  | [required] |
**video_id** | **String** |  | [required] |
**start_time_sec** | **String** |  | [required] |
**expected_revision** | Option<**String**> | Revision the edit was based on. If the chapters have changed since, the request fails with ABORTED (HTTP 409) and the current chapters in the error details. Omit to apply the edit to the latest chapters. |  |

### Return type

[**models::VideosV1VideoChapters**](videos.v1.VideoChapters.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_video_chapters

> models::VideosV1VideoChapters get_video_chapters(project_id, video_id)
GetVideoChapters

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **String** |  | [required] |
**video_id** | **String** |  | [required] |

### Return type

[**models::VideosV1VideoChapters**](videos.v1.VideoChapters.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_video_chapters

> models::VideosV1VideoChapters update_video_chapters(project_id, video_id, update_video_chapters_request)
UpdateVideoChapters

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **String** |  | [required] |
**video_id** | **String** |  | [required] |
**update_video_chapters_request** | [**UpdateVideoChaptersRequest**](UpdateVideoChaptersRequest.md) |  | [required] |

### Return type

[**models::VideosV1VideoChapters**](videos.v1.VideoChapters.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_video_chapters2

> models::VideosV1VideoChapters update_video_chapters2(project_id, video_id, chapters_title, chapters_start_time_sec, expected_revision)
UpdateVideoChapters

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **String** |  | [required] |
**video_id** | **String** |  | [required] |
**chapters_title** | Option<**String**> |  |  |
**chapters_start_time_sec** | Option<**f64**> |  |  |
**expected_revision** | Option<**String**> | Revision the edit was based on. If the chapters have changed since, the request fails with ABORTED (HTTP 409) and the current chapters in the error details. Omit to apply the edit to the latest chapters. |  |

### Return type

[**models::VideosV1VideoChapters**](videos.v1.VideoChapters.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


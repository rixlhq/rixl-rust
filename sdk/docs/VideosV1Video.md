# VideosV1Video

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | [optional]
**duration** | Option<**String**> | A signed duration in seconds, with up to nine fractional digits and an `s` suffix (for example, `3s` or `-0.001s`). | [optional]
**width** | Option<**i32**> |  | [optional]
**height** | Option<**i32**> |  | [optional]
**codec** | Option<**String**> |  | [optional]
**bitrate** | Option<**i32**> |  | [optional]
**framerate** | Option<**String**> |  | [optional]
**hdr** | Option<**bool**> |  | [optional]
**visibility** | Option<[**models::CommonV1Visibility**](CommonV1Visibility.md)> |  | [optional]
**file** | Option<[**models::CommonV1File**](CommonV1File.md)> | file.url is the HLS master; dash_url is the DASH manifest over the same segments. | [optional]
**poster** | Option<[**models::ImagesV1Image**](ImagesV1Image.md)> |  | [optional]
**dash_url** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



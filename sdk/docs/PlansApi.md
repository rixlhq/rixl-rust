# \PlansApi

All URIs are relative to *https://api.rixl.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_entitlements**](PlansApi.md#get_entitlements) | **GET** /billing/v1/entitlements | GetEntitlements
[**get_plan**](PlansApi.md#get_plan) | **GET** /billing/v1/plans/{plan_id} | GetPlan
[**list_plans**](PlansApi.md#list_plans) | **GET** /billing/v1/plans | ListPlans



## get_entitlements

> models::BillingV1PlanEntitlements get_entitlements()
GetEntitlements

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::BillingV1PlanEntitlements**](billing.v1.PlanEntitlements.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_plan

> models::BillingV1GetPlanResponse get_plan(plan_id)
GetPlan

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**plan_id** | **String** | string.prefix = \"price_\"  | [required] |

### Return type

[**models::BillingV1GetPlanResponse**](billing.v1.GetPlanResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_plans

> models::BillingV1ListPlansResponse list_plans(currency, interval, free)
ListPlans

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**currency** | Option<**String**> |  |  |
**interval** | Option<**String**> |  |  |
**free** | Option<**String**> |  |  |

### Return type

[**models::BillingV1ListPlansResponse**](billing.v1.ListPlansResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


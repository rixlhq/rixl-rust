# BillingV1GetPlanResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | [optional]
**name** | Option<**String**> |  | [optional]
**description** | Option<**String**> |  | [optional]
**price** | Option<**String**> |  | [optional]
**currency** | Option<**String**> |  | [optional]
**interval** | Option<**String**> |  | [optional]
**plan_type** | Option<[**models::BillingV1PlanType**](BillingV1PlanType.md)> |  | [optional]
**interval_count** | Option<**i32**> |  | [optional]
**sort_order** | Option<**i32**> |  | [optional]
**features** | Option<**std::collections::HashMap<String, serde_json::Value>**> | A JSON object whose property values may be any JSON value. | [optional]
**stripe_price_id** | Option<**String**> |  | [optional]
**stripe_product_id** | Option<**String**> |  | [optional]
**active** | Option<**bool**> |  | [optional]
**is_public** | Option<**bool**> |  | [optional]
**entitlements** | Option<[**models::BillingV1PlanEntitlements**](BillingV1PlanEntitlements.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



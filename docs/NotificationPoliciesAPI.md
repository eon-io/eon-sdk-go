# \NotificationPoliciesAPI

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateNotificationPolicy**](NotificationPoliciesAPI.md#CreateNotificationPolicy) | **Post** /v1/projects/{projectId}/notification-policies | Create Notification Policy
[**DeleteNotificationPolicy**](NotificationPoliciesAPI.md#DeleteNotificationPolicy) | **Delete** /v1/projects/{projectId}/notification-policies/{notificationPolicyId} | Delete Notification Policy
[**GetNotificationPolicy**](NotificationPoliciesAPI.md#GetNotificationPolicy) | **Get** /v1/projects/{projectId}/notification-policies/{notificationPolicyId} | Get Notification Policy
[**ListNotificationPolicies**](NotificationPoliciesAPI.md#ListNotificationPolicies) | **Post** /v1/projects/{projectId}/notification-policies/list | List Notification Policies
[**TestNotificationPolicy**](NotificationPoliciesAPI.md#TestNotificationPolicy) | **Post** /v1/projects/{projectId}/notification-policies/{notificationPolicyId}/test | Test Notification Policy
[**UpdateNotificationPolicy**](NotificationPoliciesAPI.md#UpdateNotificationPolicy) | **Put** /v1/projects/{projectId}/notification-policies/{notificationPolicyId} | Update Notification Policy



## CreateNotificationPolicy

> CreateNotificationPolicyResponse CreateNotificationPolicy(ctx, projectId).CreateNotificationPolicyRequest(createNotificationPolicyRequest).Execute()

Create Notification Policy



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/eon-io/eon-service/services/frontend/api-gateway/sdk/external-go"
)

func main() {
	projectId := "6b3ea428-f6a4-5bb5-8fb2-e4d5d2d920ce" // string | ID of the project whose notification policies you want to create. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console. 
	createNotificationPolicyRequest := *openapiclient.NewCreateNotificationPolicyRequest("SOC Slack alerts", "TODO", []openapiclient.NotificationPolicyEvent{*openapiclient.NewNotificationPolicyEvent(openapiclient.NotificationEventType("BACKUP_JOB_FAILED"))}) // CreateNotificationPolicyRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationPoliciesAPI.CreateNotificationPolicy(context.Background(), projectId).CreateNotificationPolicyRequest(createNotificationPolicyRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationPoliciesAPI.CreateNotificationPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateNotificationPolicy`: CreateNotificationPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `NotificationPoliciesAPI.CreateNotificationPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** | ID of the project whose notification policies you want to create. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console.  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateNotificationPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createNotificationPolicyRequest** | [**CreateNotificationPolicyRequest**](CreateNotificationPolicyRequest.md) |  | 

### Return type

[**CreateNotificationPolicyResponse**](CreateNotificationPolicyResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteNotificationPolicy

> DeleteNotificationPolicyResponse DeleteNotificationPolicy(ctx, projectId, notificationPolicyId).XActionApprovalRequestId(xActionApprovalRequestId).Execute()

Delete Notification Policy



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/eon-io/eon-service/services/frontend/api-gateway/sdk/external-go"
)

func main() {
	projectId := "6b3ea428-f6a4-5bb5-8fb2-e4d5d2d920ce" // string | ID of the project whose notification policies you want to delete. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console. 
	notificationPolicyId := "2c7f3a9e-5b1d-4e8f-a6c2-9d0b1e3f4a57" // string | ID of the notification policy to delete.
	xActionApprovalRequestId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | ID of an approved action request. Applicable only when the method is protected by an action approval policy and the action request has been approved.&nbsp;   When used, the current API request must match the original request parameters. The approved action request can be executed only by the original requester.  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationPoliciesAPI.DeleteNotificationPolicy(context.Background(), projectId, notificationPolicyId).XActionApprovalRequestId(xActionApprovalRequestId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationPoliciesAPI.DeleteNotificationPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteNotificationPolicy`: DeleteNotificationPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `NotificationPoliciesAPI.DeleteNotificationPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** | ID of the project whose notification policies you want to delete. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console.  | 
**notificationPolicyId** | **string** | ID of the notification policy to delete. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteNotificationPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xActionApprovalRequestId** | **string** | ID of an approved action request. Applicable only when the method is protected by an action approval policy and the action request has been approved.&amp;nbsp;   When used, the current API request must match the original request parameters. The approved action request can be executed only by the original requester.  | 

### Return type

[**DeleteNotificationPolicyResponse**](DeleteNotificationPolicyResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetNotificationPolicy

> GetNotificationPolicyResponse GetNotificationPolicy(ctx, projectId, notificationPolicyId).Execute()

Get Notification Policy



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/eon-io/eon-service/services/frontend/api-gateway/sdk/external-go"
)

func main() {
	projectId := "6b3ea428-f6a4-5bb5-8fb2-e4d5d2d920ce" // string | ID of the project whose notification policies you want to retrieve. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console. 
	notificationPolicyId := "2c7f3a9e-5b1d-4e8f-a6c2-9d0b1e3f4a57" // string | ID of the notification policy to retrieve.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationPoliciesAPI.GetNotificationPolicy(context.Background(), projectId, notificationPolicyId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationPoliciesAPI.GetNotificationPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetNotificationPolicy`: GetNotificationPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `NotificationPoliciesAPI.GetNotificationPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** | ID of the project whose notification policies you want to retrieve. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console.  | 
**notificationPolicyId** | **string** | ID of the notification policy to retrieve. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetNotificationPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**GetNotificationPolicyResponse**](GetNotificationPolicyResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListNotificationPolicies

> ListNotificationPoliciesResponse ListNotificationPolicies(ctx, projectId).PageToken(pageToken).PageSize(pageSize).Body(body).Execute()

List Notification Policies



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/eon-io/eon-service/services/frontend/api-gateway/sdk/external-go"
)

func main() {
	projectId := "6b3ea428-f6a4-5bb5-8fb2-e4d5d2d920ce" // string | ID of the project whose notification policies you want to retrieve. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console. 
	pageToken := "Yjk3ODZjNjktZTIwZC00NjAxLWE1MzktZjg2NGExM2IxYTZlfDE=" // string | Cursor that points to the first record of the next page of results. Get this value from the previous response. To preserve the results in the same order, use the same filters in the first request as all subsequent requests.  (optional)
	pageSize := int32(10) // int32 | Maximum number of items to return in the response. (optional) (default to 50)
	body := map[string]interface{}{ ... } // map[string]interface{} |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationPoliciesAPI.ListNotificationPolicies(context.Background(), projectId).PageToken(pageToken).PageSize(pageSize).Body(body).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationPoliciesAPI.ListNotificationPolicies``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListNotificationPolicies`: ListNotificationPoliciesResponse
	fmt.Fprintf(os.Stdout, "Response from `NotificationPoliciesAPI.ListNotificationPolicies`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** | ID of the project whose notification policies you want to retrieve. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console.  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListNotificationPoliciesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pageToken** | **string** | Cursor that points to the first record of the next page of results. Get this value from the previous response. To preserve the results in the same order, use the same filters in the first request as all subsequent requests.  | 
 **pageSize** | **int32** | Maximum number of items to return in the response. | [default to 50]
 **body** | **map[string]interface{}** |  | 

### Return type

[**ListNotificationPoliciesResponse**](ListNotificationPoliciesResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## TestNotificationPolicy

> TestNotificationPolicyResponse TestNotificationPolicy(ctx, projectId, notificationPolicyId).Execute()

Test Notification Policy



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/eon-io/eon-service/services/frontend/api-gateway/sdk/external-go"
)

func main() {
	projectId := "6b3ea428-f6a4-5bb5-8fb2-e4d5d2d920ce" // string | ID of the project whose notification policies you want to test. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console. 
	notificationPolicyId := "2c7f3a9e-5b1d-4e8f-a6c2-9d0b1e3f4a57" // string | ID of the notification policy to test.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationPoliciesAPI.TestNotificationPolicy(context.Background(), projectId, notificationPolicyId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationPoliciesAPI.TestNotificationPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `TestNotificationPolicy`: TestNotificationPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `NotificationPoliciesAPI.TestNotificationPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** | ID of the project whose notification policies you want to test. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console.  | 
**notificationPolicyId** | **string** | ID of the notification policy to test. | 

### Other Parameters

Other parameters are passed through a pointer to a apiTestNotificationPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**TestNotificationPolicyResponse**](TestNotificationPolicyResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateNotificationPolicy

> UpdateNotificationPolicyResponse UpdateNotificationPolicy(ctx, projectId, notificationPolicyId).UpdateNotificationPolicyRequest(updateNotificationPolicyRequest).XActionApprovalRequestId(xActionApprovalRequestId).Execute()

Update Notification Policy



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/eon-io/eon-service/services/frontend/api-gateway/sdk/external-go"
)

func main() {
	projectId := "6b3ea428-f6a4-5bb5-8fb2-e4d5d2d920ce" // string | ID of the project whose notification policies you want to update. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console. 
	notificationPolicyId := "2c7f3a9e-5b1d-4e8f-a6c2-9d0b1e3f4a57" // string | ID of the notification policy to update.
	updateNotificationPolicyRequest := *openapiclient.NewUpdateNotificationPolicyRequest("SOC Slack alerts", "TODO", []openapiclient.NotificationPolicyEvent{*openapiclient.NewNotificationPolicyEvent(openapiclient.NotificationEventType("BACKUP_JOB_FAILED"))}) // UpdateNotificationPolicyRequest | 
	xActionApprovalRequestId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | ID of an approved action request. Applicable only when the method is protected by an action approval policy and the action request has been approved.&nbsp;   When used, the current API request must match the original request parameters. The approved action request can be executed only by the original requester.  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.NotificationPoliciesAPI.UpdateNotificationPolicy(context.Background(), projectId, notificationPolicyId).UpdateNotificationPolicyRequest(updateNotificationPolicyRequest).XActionApprovalRequestId(xActionApprovalRequestId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `NotificationPoliciesAPI.UpdateNotificationPolicy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateNotificationPolicy`: UpdateNotificationPolicyResponse
	fmt.Fprintf(os.Stdout, "Response from `NotificationPoliciesAPI.UpdateNotificationPolicy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**projectId** | **string** | ID of the project whose notification policies you want to update. You can get your project ID from the [API Credentials](https://console.eon.io/global-management/api-credentials) page in your global management console.  | 
**notificationPolicyId** | **string** | ID of the notification policy to update. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateNotificationPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateNotificationPolicyRequest** | [**UpdateNotificationPolicyRequest**](UpdateNotificationPolicyRequest.md) |  | 
 **xActionApprovalRequestId** | **string** | ID of an approved action request. Applicable only when the method is protected by an action approval policy and the action request has been approved.&amp;nbsp;   When used, the current API request must match the original request parameters. The approved action request can be executed only by the original requester.  | 

### Return type

[**UpdateNotificationPolicyResponse**](UpdateNotificationPolicyResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


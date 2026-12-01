# ListNotificationPoliciesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NotificationPolicies** | [**[]NotificationPolicy**](NotificationPolicy.md) |  | 
**NextToken** | Pointer to **string** | Cursor that points to the first record of the next page of results. Pass this value in the next request.  | [optional] 
**TotalCount** | Pointer to **int32** | Total number of notification policies that matched the filter options. | [optional] 

## Methods

### NewListNotificationPoliciesResponse

`func NewListNotificationPoliciesResponse(notificationPolicies []NotificationPolicy, ) *ListNotificationPoliciesResponse`

NewListNotificationPoliciesResponse instantiates a new ListNotificationPoliciesResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListNotificationPoliciesResponseWithDefaults

`func NewListNotificationPoliciesResponseWithDefaults() *ListNotificationPoliciesResponse`

NewListNotificationPoliciesResponseWithDefaults instantiates a new ListNotificationPoliciesResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNotificationPolicies

`func (o *ListNotificationPoliciesResponse) GetNotificationPolicies() []NotificationPolicy`

GetNotificationPolicies returns the NotificationPolicies field if non-nil, zero value otherwise.

### GetNotificationPoliciesOk

`func (o *ListNotificationPoliciesResponse) GetNotificationPoliciesOk() (*[]NotificationPolicy, bool)`

GetNotificationPoliciesOk returns a tuple with the NotificationPolicies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotificationPolicies

`func (o *ListNotificationPoliciesResponse) SetNotificationPolicies(v []NotificationPolicy)`

SetNotificationPolicies sets NotificationPolicies field to given value.


### GetNextToken

`func (o *ListNotificationPoliciesResponse) GetNextToken() string`

GetNextToken returns the NextToken field if non-nil, zero value otherwise.

### GetNextTokenOk

`func (o *ListNotificationPoliciesResponse) GetNextTokenOk() (*string, bool)`

GetNextTokenOk returns a tuple with the NextToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextToken

`func (o *ListNotificationPoliciesResponse) SetNextToken(v string)`

SetNextToken sets NextToken field to given value.

### HasNextToken

`func (o *ListNotificationPoliciesResponse) HasNextToken() bool`

HasNextToken returns a boolean if a field has been set.

### GetTotalCount

`func (o *ListNotificationPoliciesResponse) GetTotalCount() int32`

GetTotalCount returns the TotalCount field if non-nil, zero value otherwise.

### GetTotalCountOk

`func (o *ListNotificationPoliciesResponse) GetTotalCountOk() (*int32, bool)`

GetTotalCountOk returns a tuple with the TotalCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCount

`func (o *ListNotificationPoliciesResponse) SetTotalCount(v int32)`

SetTotalCount sets TotalCount field to given value.

### HasTotalCount

`func (o *ListNotificationPoliciesResponse) HasTotalCount() bool`

HasTotalCount returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



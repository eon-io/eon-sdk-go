# UpdateNotificationPolicyResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NotificationPolicy** | Pointer to [**NullableNotificationPolicy**](NotificationPolicy.md) |  | [optional] 
**ActionApprovalRequest** | Pointer to [**NullableMPARequest**](MPARequest.md) |  | [optional] 

## Methods

### NewUpdateNotificationPolicyResponse

`func NewUpdateNotificationPolicyResponse() *UpdateNotificationPolicyResponse`

NewUpdateNotificationPolicyResponse instantiates a new UpdateNotificationPolicyResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateNotificationPolicyResponseWithDefaults

`func NewUpdateNotificationPolicyResponseWithDefaults() *UpdateNotificationPolicyResponse`

NewUpdateNotificationPolicyResponseWithDefaults instantiates a new UpdateNotificationPolicyResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNotificationPolicy

`func (o *UpdateNotificationPolicyResponse) GetNotificationPolicy() NotificationPolicy`

GetNotificationPolicy returns the NotificationPolicy field if non-nil, zero value otherwise.

### GetNotificationPolicyOk

`func (o *UpdateNotificationPolicyResponse) GetNotificationPolicyOk() (*NotificationPolicy, bool)`

GetNotificationPolicyOk returns a tuple with the NotificationPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotificationPolicy

`func (o *UpdateNotificationPolicyResponse) SetNotificationPolicy(v NotificationPolicy)`

SetNotificationPolicy sets NotificationPolicy field to given value.

### HasNotificationPolicy

`func (o *UpdateNotificationPolicyResponse) HasNotificationPolicy() bool`

HasNotificationPolicy returns a boolean if a field has been set.

### SetNotificationPolicyNil

`func (o *UpdateNotificationPolicyResponse) SetNotificationPolicyNil(b bool)`

 SetNotificationPolicyNil sets the value for NotificationPolicy to be an explicit nil

### UnsetNotificationPolicy
`func (o *UpdateNotificationPolicyResponse) UnsetNotificationPolicy()`

UnsetNotificationPolicy ensures that no value is present for NotificationPolicy, not even an explicit nil
### GetActionApprovalRequest

`func (o *UpdateNotificationPolicyResponse) GetActionApprovalRequest() MPARequest`

GetActionApprovalRequest returns the ActionApprovalRequest field if non-nil, zero value otherwise.

### GetActionApprovalRequestOk

`func (o *UpdateNotificationPolicyResponse) GetActionApprovalRequestOk() (*MPARequest, bool)`

GetActionApprovalRequestOk returns a tuple with the ActionApprovalRequest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActionApprovalRequest

`func (o *UpdateNotificationPolicyResponse) SetActionApprovalRequest(v MPARequest)`

SetActionApprovalRequest sets ActionApprovalRequest field to given value.

### HasActionApprovalRequest

`func (o *UpdateNotificationPolicyResponse) HasActionApprovalRequest() bool`

HasActionApprovalRequest returns a boolean if a field has been set.

### SetActionApprovalRequestNil

`func (o *UpdateNotificationPolicyResponse) SetActionApprovalRequestNil(b bool)`

 SetActionApprovalRequestNil sets the value for ActionApprovalRequest to be an explicit nil

### UnsetActionApprovalRequest
`func (o *UpdateNotificationPolicyResponse) UnsetActionApprovalRequest()`

UnsetActionApprovalRequest ensures that no value is present for ActionApprovalRequest, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



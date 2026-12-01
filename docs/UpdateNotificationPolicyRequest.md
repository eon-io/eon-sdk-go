# UpdateNotificationPolicyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Notification policy display name. | 
**Enabled** | Pointer to **bool** | Whether the notification policy is enabled. | [optional] [default to true]
**Destination** | [**NullableNotificationPolicyDestination**](NotificationPolicyDestination.md) |  | 
**EventTypes** | [**[]NotificationEventType**](NotificationEventType.md) | Events that trigger a notification. | 

## Methods

### NewUpdateNotificationPolicyRequest

`func NewUpdateNotificationPolicyRequest(name string, destination NullableNotificationPolicyDestination, eventTypes []NotificationEventType, ) *UpdateNotificationPolicyRequest`

NewUpdateNotificationPolicyRequest instantiates a new UpdateNotificationPolicyRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateNotificationPolicyRequestWithDefaults

`func NewUpdateNotificationPolicyRequestWithDefaults() *UpdateNotificationPolicyRequest`

NewUpdateNotificationPolicyRequestWithDefaults instantiates a new UpdateNotificationPolicyRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateNotificationPolicyRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateNotificationPolicyRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateNotificationPolicyRequest) SetName(v string)`

SetName sets Name field to given value.


### GetEnabled

`func (o *UpdateNotificationPolicyRequest) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *UpdateNotificationPolicyRequest) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *UpdateNotificationPolicyRequest) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *UpdateNotificationPolicyRequest) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetDestination

`func (o *UpdateNotificationPolicyRequest) GetDestination() NotificationPolicyDestination`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *UpdateNotificationPolicyRequest) GetDestinationOk() (*NotificationPolicyDestination, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *UpdateNotificationPolicyRequest) SetDestination(v NotificationPolicyDestination)`

SetDestination sets Destination field to given value.


### SetDestinationNil

`func (o *UpdateNotificationPolicyRequest) SetDestinationNil(b bool)`

 SetDestinationNil sets the value for Destination to be an explicit nil

### UnsetDestination
`func (o *UpdateNotificationPolicyRequest) UnsetDestination()`

UnsetDestination ensures that no value is present for Destination, not even an explicit nil
### GetEventTypes

`func (o *UpdateNotificationPolicyRequest) GetEventTypes() []NotificationEventType`

GetEventTypes returns the EventTypes field if non-nil, zero value otherwise.

### GetEventTypesOk

`func (o *UpdateNotificationPolicyRequest) GetEventTypesOk() (*[]NotificationEventType, bool)`

GetEventTypesOk returns a tuple with the EventTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventTypes

`func (o *UpdateNotificationPolicyRequest) SetEventTypes(v []NotificationEventType)`

SetEventTypes sets EventTypes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



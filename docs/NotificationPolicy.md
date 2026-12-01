# NotificationPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Notification policy ID. | 
**Name** | **string** | Notification policy display name. | 
**Enabled** | **bool** | Whether the notification policy is enabled. | 
**Destination** | [**NullableNotificationPolicyDestination**](NotificationPolicyDestination.md) |  | 
**EventTypes** | [**[]NotificationEventType**](NotificationEventType.md) | Events that trigger a notification. | 

## Methods

### NewNotificationPolicy

`func NewNotificationPolicy(id string, name string, enabled bool, destination NullableNotificationPolicyDestination, eventTypes []NotificationEventType, ) *NotificationPolicy`

NewNotificationPolicy instantiates a new NotificationPolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationPolicyWithDefaults

`func NewNotificationPolicyWithDefaults() *NotificationPolicy`

NewNotificationPolicyWithDefaults instantiates a new NotificationPolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NotificationPolicy) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NotificationPolicy) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NotificationPolicy) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *NotificationPolicy) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NotificationPolicy) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NotificationPolicy) SetName(v string)`

SetName sets Name field to given value.


### GetEnabled

`func (o *NotificationPolicy) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *NotificationPolicy) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *NotificationPolicy) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetDestination

`func (o *NotificationPolicy) GetDestination() NotificationPolicyDestination`

GetDestination returns the Destination field if non-nil, zero value otherwise.

### GetDestinationOk

`func (o *NotificationPolicy) GetDestinationOk() (*NotificationPolicyDestination, bool)`

GetDestinationOk returns a tuple with the Destination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestination

`func (o *NotificationPolicy) SetDestination(v NotificationPolicyDestination)`

SetDestination sets Destination field to given value.


### SetDestinationNil

`func (o *NotificationPolicy) SetDestinationNil(b bool)`

 SetDestinationNil sets the value for Destination to be an explicit nil

### UnsetDestination
`func (o *NotificationPolicy) UnsetDestination()`

UnsetDestination ensures that no value is present for Destination, not even an explicit nil
### GetEventTypes

`func (o *NotificationPolicy) GetEventTypes() []NotificationEventType`

GetEventTypes returns the EventTypes field if non-nil, zero value otherwise.

### GetEventTypesOk

`func (o *NotificationPolicy) GetEventTypesOk() (*[]NotificationEventType, bool)`

GetEventTypesOk returns a tuple with the EventTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventTypes

`func (o *NotificationPolicy) SetEventTypes(v []NotificationEventType)`

SetEventTypes sets EventTypes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



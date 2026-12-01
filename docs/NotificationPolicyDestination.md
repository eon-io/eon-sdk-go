# NotificationPolicyDestination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | [**NotificationPolicyDestinationType**](NotificationPolicyDestinationType.md) |  | 
**Slack** | Pointer to [**NullableNotificationPolicyDestinationSlack**](NotificationPolicyDestinationSlack.md) |  | [optional] 
**Email** | Pointer to [**NullableNotificationPolicyDestinationEmail**](NotificationPolicyDestinationEmail.md) |  | [optional] 
**Sns** | Pointer to [**NullableNotificationPolicyDestinationSns**](NotificationPolicyDestinationSns.md) |  | [optional] 
**Splunk** | Pointer to [**NullableNotificationPolicyDestinationSplunk**](NotificationPolicyDestinationSplunk.md) |  | [optional] 
**Webhook** | Pointer to [**NullableNotificationPolicyDestinationWebhook**](NotificationPolicyDestinationWebhook.md) |  | [optional] 
**ServiceNow** | Pointer to [**NullableNotificationPolicyDestinationServiceNow**](NotificationPolicyDestinationServiceNow.md) |  | [optional] 
**Datadog** | Pointer to [**NullableNotificationPolicyDestinationDatadog**](NotificationPolicyDestinationDatadog.md) |  | [optional] 

## Methods

### NewNotificationPolicyDestination

`func NewNotificationPolicyDestination(type_ NotificationPolicyDestinationType, ) *NotificationPolicyDestination`

NewNotificationPolicyDestination instantiates a new NotificationPolicyDestination object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationPolicyDestinationWithDefaults

`func NewNotificationPolicyDestinationWithDefaults() *NotificationPolicyDestination`

NewNotificationPolicyDestinationWithDefaults instantiates a new NotificationPolicyDestination object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *NotificationPolicyDestination) GetType() NotificationPolicyDestinationType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *NotificationPolicyDestination) GetTypeOk() (*NotificationPolicyDestinationType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *NotificationPolicyDestination) SetType(v NotificationPolicyDestinationType)`

SetType sets Type field to given value.


### GetSlack

`func (o *NotificationPolicyDestination) GetSlack() NotificationPolicyDestinationSlack`

GetSlack returns the Slack field if non-nil, zero value otherwise.

### GetSlackOk

`func (o *NotificationPolicyDestination) GetSlackOk() (*NotificationPolicyDestinationSlack, bool)`

GetSlackOk returns a tuple with the Slack field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlack

`func (o *NotificationPolicyDestination) SetSlack(v NotificationPolicyDestinationSlack)`

SetSlack sets Slack field to given value.

### HasSlack

`func (o *NotificationPolicyDestination) HasSlack() bool`

HasSlack returns a boolean if a field has been set.

### SetSlackNil

`func (o *NotificationPolicyDestination) SetSlackNil(b bool)`

 SetSlackNil sets the value for Slack to be an explicit nil

### UnsetSlack
`func (o *NotificationPolicyDestination) UnsetSlack()`

UnsetSlack ensures that no value is present for Slack, not even an explicit nil
### GetEmail

`func (o *NotificationPolicyDestination) GetEmail() NotificationPolicyDestinationEmail`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *NotificationPolicyDestination) GetEmailOk() (*NotificationPolicyDestinationEmail, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *NotificationPolicyDestination) SetEmail(v NotificationPolicyDestinationEmail)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *NotificationPolicyDestination) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### SetEmailNil

`func (o *NotificationPolicyDestination) SetEmailNil(b bool)`

 SetEmailNil sets the value for Email to be an explicit nil

### UnsetEmail
`func (o *NotificationPolicyDestination) UnsetEmail()`

UnsetEmail ensures that no value is present for Email, not even an explicit nil
### GetSns

`func (o *NotificationPolicyDestination) GetSns() NotificationPolicyDestinationSns`

GetSns returns the Sns field if non-nil, zero value otherwise.

### GetSnsOk

`func (o *NotificationPolicyDestination) GetSnsOk() (*NotificationPolicyDestinationSns, bool)`

GetSnsOk returns a tuple with the Sns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSns

`func (o *NotificationPolicyDestination) SetSns(v NotificationPolicyDestinationSns)`

SetSns sets Sns field to given value.

### HasSns

`func (o *NotificationPolicyDestination) HasSns() bool`

HasSns returns a boolean if a field has been set.

### SetSnsNil

`func (o *NotificationPolicyDestination) SetSnsNil(b bool)`

 SetSnsNil sets the value for Sns to be an explicit nil

### UnsetSns
`func (o *NotificationPolicyDestination) UnsetSns()`

UnsetSns ensures that no value is present for Sns, not even an explicit nil
### GetSplunk

`func (o *NotificationPolicyDestination) GetSplunk() NotificationPolicyDestinationSplunk`

GetSplunk returns the Splunk field if non-nil, zero value otherwise.

### GetSplunkOk

`func (o *NotificationPolicyDestination) GetSplunkOk() (*NotificationPolicyDestinationSplunk, bool)`

GetSplunkOk returns a tuple with the Splunk field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSplunk

`func (o *NotificationPolicyDestination) SetSplunk(v NotificationPolicyDestinationSplunk)`

SetSplunk sets Splunk field to given value.

### HasSplunk

`func (o *NotificationPolicyDestination) HasSplunk() bool`

HasSplunk returns a boolean if a field has been set.

### SetSplunkNil

`func (o *NotificationPolicyDestination) SetSplunkNil(b bool)`

 SetSplunkNil sets the value for Splunk to be an explicit nil

### UnsetSplunk
`func (o *NotificationPolicyDestination) UnsetSplunk()`

UnsetSplunk ensures that no value is present for Splunk, not even an explicit nil
### GetWebhook

`func (o *NotificationPolicyDestination) GetWebhook() NotificationPolicyDestinationWebhook`

GetWebhook returns the Webhook field if non-nil, zero value otherwise.

### GetWebhookOk

`func (o *NotificationPolicyDestination) GetWebhookOk() (*NotificationPolicyDestinationWebhook, bool)`

GetWebhookOk returns a tuple with the Webhook field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebhook

`func (o *NotificationPolicyDestination) SetWebhook(v NotificationPolicyDestinationWebhook)`

SetWebhook sets Webhook field to given value.

### HasWebhook

`func (o *NotificationPolicyDestination) HasWebhook() bool`

HasWebhook returns a boolean if a field has been set.

### SetWebhookNil

`func (o *NotificationPolicyDestination) SetWebhookNil(b bool)`

 SetWebhookNil sets the value for Webhook to be an explicit nil

### UnsetWebhook
`func (o *NotificationPolicyDestination) UnsetWebhook()`

UnsetWebhook ensures that no value is present for Webhook, not even an explicit nil
### GetServiceNow

`func (o *NotificationPolicyDestination) GetServiceNow() NotificationPolicyDestinationServiceNow`

GetServiceNow returns the ServiceNow field if non-nil, zero value otherwise.

### GetServiceNowOk

`func (o *NotificationPolicyDestination) GetServiceNowOk() (*NotificationPolicyDestinationServiceNow, bool)`

GetServiceNowOk returns a tuple with the ServiceNow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceNow

`func (o *NotificationPolicyDestination) SetServiceNow(v NotificationPolicyDestinationServiceNow)`

SetServiceNow sets ServiceNow field to given value.

### HasServiceNow

`func (o *NotificationPolicyDestination) HasServiceNow() bool`

HasServiceNow returns a boolean if a field has been set.

### SetServiceNowNil

`func (o *NotificationPolicyDestination) SetServiceNowNil(b bool)`

 SetServiceNowNil sets the value for ServiceNow to be an explicit nil

### UnsetServiceNow
`func (o *NotificationPolicyDestination) UnsetServiceNow()`

UnsetServiceNow ensures that no value is present for ServiceNow, not even an explicit nil
### GetDatadog

`func (o *NotificationPolicyDestination) GetDatadog() NotificationPolicyDestinationDatadog`

GetDatadog returns the Datadog field if non-nil, zero value otherwise.

### GetDatadogOk

`func (o *NotificationPolicyDestination) GetDatadogOk() (*NotificationPolicyDestinationDatadog, bool)`

GetDatadogOk returns a tuple with the Datadog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatadog

`func (o *NotificationPolicyDestination) SetDatadog(v NotificationPolicyDestinationDatadog)`

SetDatadog sets Datadog field to given value.

### HasDatadog

`func (o *NotificationPolicyDestination) HasDatadog() bool`

HasDatadog returns a boolean if a field has been set.

### SetDatadogNil

`func (o *NotificationPolicyDestination) SetDatadogNil(b bool)`

 SetDatadogNil sets the value for Datadog to be an explicit nil

### UnsetDatadog
`func (o *NotificationPolicyDestination) UnsetDatadog()`

UnsetDatadog ensures that no value is present for Datadog, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# NotificationPolicyDestinationSlack

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Channel** | **string** | ID of the Slack channel to send notifications to. | 
**Token** | Pointer to **string** | Slack bot user OAuth token. Required on create. On update, omit to keep the current token.  | [optional] 

## Methods

### NewNotificationPolicyDestinationSlack

`func NewNotificationPolicyDestinationSlack(channel string, ) *NotificationPolicyDestinationSlack`

NewNotificationPolicyDestinationSlack instantiates a new NotificationPolicyDestinationSlack object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationPolicyDestinationSlackWithDefaults

`func NewNotificationPolicyDestinationSlackWithDefaults() *NotificationPolicyDestinationSlack`

NewNotificationPolicyDestinationSlackWithDefaults instantiates a new NotificationPolicyDestinationSlack object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetChannel

`func (o *NotificationPolicyDestinationSlack) GetChannel() string`

GetChannel returns the Channel field if non-nil, zero value otherwise.

### GetChannelOk

`func (o *NotificationPolicyDestinationSlack) GetChannelOk() (*string, bool)`

GetChannelOk returns a tuple with the Channel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannel

`func (o *NotificationPolicyDestinationSlack) SetChannel(v string)`

SetChannel sets Channel field to given value.


### GetToken

`func (o *NotificationPolicyDestinationSlack) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *NotificationPolicyDestinationSlack) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *NotificationPolicyDestinationSlack) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *NotificationPolicyDestinationSlack) HasToken() bool`

HasToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



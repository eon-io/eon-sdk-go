# NotificationPolicyDestinationServiceNow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceUrl** | **string** | ServiceNow instance URL. Changing it on update requires sending the credentials for &#x60;authMethod&#x60; again.  | 
**AuthMethod** | Pointer to [**NotificationPolicyServiceNowAuthMethod**](NotificationPolicyServiceNowAuthMethod.md) |  | [optional] 
**Basic** | Pointer to [**NullableNotificationPolicyServiceNowBasicCredentials**](NotificationPolicyServiceNowBasicCredentials.md) |  | [optional] 
**OauthClientCredentials** | Pointer to [**NullableNotificationPolicyServiceNowOAuthClientCredentials**](NotificationPolicyServiceNowOAuthClientCredentials.md) |  | [optional] 

## Methods

### NewNotificationPolicyDestinationServiceNow

`func NewNotificationPolicyDestinationServiceNow(instanceUrl string, ) *NotificationPolicyDestinationServiceNow`

NewNotificationPolicyDestinationServiceNow instantiates a new NotificationPolicyDestinationServiceNow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationPolicyDestinationServiceNowWithDefaults

`func NewNotificationPolicyDestinationServiceNowWithDefaults() *NotificationPolicyDestinationServiceNow`

NewNotificationPolicyDestinationServiceNowWithDefaults instantiates a new NotificationPolicyDestinationServiceNow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetInstanceUrl

`func (o *NotificationPolicyDestinationServiceNow) GetInstanceUrl() string`

GetInstanceUrl returns the InstanceUrl field if non-nil, zero value otherwise.

### GetInstanceUrlOk

`func (o *NotificationPolicyDestinationServiceNow) GetInstanceUrlOk() (*string, bool)`

GetInstanceUrlOk returns a tuple with the InstanceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceUrl

`func (o *NotificationPolicyDestinationServiceNow) SetInstanceUrl(v string)`

SetInstanceUrl sets InstanceUrl field to given value.


### GetAuthMethod

`func (o *NotificationPolicyDestinationServiceNow) GetAuthMethod() NotificationPolicyServiceNowAuthMethod`

GetAuthMethod returns the AuthMethod field if non-nil, zero value otherwise.

### GetAuthMethodOk

`func (o *NotificationPolicyDestinationServiceNow) GetAuthMethodOk() (*NotificationPolicyServiceNowAuthMethod, bool)`

GetAuthMethodOk returns a tuple with the AuthMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthMethod

`func (o *NotificationPolicyDestinationServiceNow) SetAuthMethod(v NotificationPolicyServiceNowAuthMethod)`

SetAuthMethod sets AuthMethod field to given value.

### HasAuthMethod

`func (o *NotificationPolicyDestinationServiceNow) HasAuthMethod() bool`

HasAuthMethod returns a boolean if a field has been set.

### GetBasic

`func (o *NotificationPolicyDestinationServiceNow) GetBasic() NotificationPolicyServiceNowBasicCredentials`

GetBasic returns the Basic field if non-nil, zero value otherwise.

### GetBasicOk

`func (o *NotificationPolicyDestinationServiceNow) GetBasicOk() (*NotificationPolicyServiceNowBasicCredentials, bool)`

GetBasicOk returns a tuple with the Basic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasic

`func (o *NotificationPolicyDestinationServiceNow) SetBasic(v NotificationPolicyServiceNowBasicCredentials)`

SetBasic sets Basic field to given value.

### HasBasic

`func (o *NotificationPolicyDestinationServiceNow) HasBasic() bool`

HasBasic returns a boolean if a field has been set.

### SetBasicNil

`func (o *NotificationPolicyDestinationServiceNow) SetBasicNil(b bool)`

 SetBasicNil sets the value for Basic to be an explicit nil

### UnsetBasic
`func (o *NotificationPolicyDestinationServiceNow) UnsetBasic()`

UnsetBasic ensures that no value is present for Basic, not even an explicit nil
### GetOauthClientCredentials

`func (o *NotificationPolicyDestinationServiceNow) GetOauthClientCredentials() NotificationPolicyServiceNowOAuthClientCredentials`

GetOauthClientCredentials returns the OauthClientCredentials field if non-nil, zero value otherwise.

### GetOauthClientCredentialsOk

`func (o *NotificationPolicyDestinationServiceNow) GetOauthClientCredentialsOk() (*NotificationPolicyServiceNowOAuthClientCredentials, bool)`

GetOauthClientCredentialsOk returns a tuple with the OauthClientCredentials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthClientCredentials

`func (o *NotificationPolicyDestinationServiceNow) SetOauthClientCredentials(v NotificationPolicyServiceNowOAuthClientCredentials)`

SetOauthClientCredentials sets OauthClientCredentials field to given value.

### HasOauthClientCredentials

`func (o *NotificationPolicyDestinationServiceNow) HasOauthClientCredentials() bool`

HasOauthClientCredentials returns a boolean if a field has been set.

### SetOauthClientCredentialsNil

`func (o *NotificationPolicyDestinationServiceNow) SetOauthClientCredentialsNil(b bool)`

 SetOauthClientCredentialsNil sets the value for OauthClientCredentials to be an explicit nil

### UnsetOauthClientCredentials
`func (o *NotificationPolicyDestinationServiceNow) UnsetOauthClientCredentials()`

UnsetOauthClientCredentials ensures that no value is present for OauthClientCredentials, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



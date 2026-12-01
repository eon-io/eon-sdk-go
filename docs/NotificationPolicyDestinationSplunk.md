# NotificationPolicyDestinationSplunk

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | URL of the Splunk HTTP Event Collector (HEC) endpoint. Changing it on update requires sending &#x60;token&#x60; again.  | 
**Token** | Pointer to **string** | Splunk HEC token. Required on create, and on update when &#x60;url&#x60; changes. Otherwise, omit on update to keep the current token.  | [optional] 

## Methods

### NewNotificationPolicyDestinationSplunk

`func NewNotificationPolicyDestinationSplunk(url string, ) *NotificationPolicyDestinationSplunk`

NewNotificationPolicyDestinationSplunk instantiates a new NotificationPolicyDestinationSplunk object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationPolicyDestinationSplunkWithDefaults

`func NewNotificationPolicyDestinationSplunkWithDefaults() *NotificationPolicyDestinationSplunk`

NewNotificationPolicyDestinationSplunkWithDefaults instantiates a new NotificationPolicyDestinationSplunk object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *NotificationPolicyDestinationSplunk) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *NotificationPolicyDestinationSplunk) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *NotificationPolicyDestinationSplunk) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetToken

`func (o *NotificationPolicyDestinationSplunk) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *NotificationPolicyDestinationSplunk) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *NotificationPolicyDestinationSplunk) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *NotificationPolicyDestinationSplunk) HasToken() bool`

HasToken returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



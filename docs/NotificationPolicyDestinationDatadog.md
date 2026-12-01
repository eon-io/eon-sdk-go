# NotificationPolicyDestinationDatadog

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Site** | **string** | Datadog site, such as &#x60;datadoghq.com&#x60;, &#x60;us5.datadoghq.com&#x60; or &#x60;datadoghq.eu&#x60;. | 
**ApiKey** | Pointer to **string** | Datadog API key. Required on create. On update, omit to keep the current key.  | [optional] 

## Methods

### NewNotificationPolicyDestinationDatadog

`func NewNotificationPolicyDestinationDatadog(site string, ) *NotificationPolicyDestinationDatadog`

NewNotificationPolicyDestinationDatadog instantiates a new NotificationPolicyDestinationDatadog object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationPolicyDestinationDatadogWithDefaults

`func NewNotificationPolicyDestinationDatadogWithDefaults() *NotificationPolicyDestinationDatadog`

NewNotificationPolicyDestinationDatadogWithDefaults instantiates a new NotificationPolicyDestinationDatadog object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSite

`func (o *NotificationPolicyDestinationDatadog) GetSite() string`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *NotificationPolicyDestinationDatadog) GetSiteOk() (*string, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *NotificationPolicyDestinationDatadog) SetSite(v string)`

SetSite sets Site field to given value.


### GetApiKey

`func (o *NotificationPolicyDestinationDatadog) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *NotificationPolicyDestinationDatadog) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *NotificationPolicyDestinationDatadog) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.

### HasApiKey

`func (o *NotificationPolicyDestinationDatadog) HasApiKey() bool`

HasApiKey returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



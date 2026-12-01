# NotificationPolicyDestinationWebhook

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | URL of the webhook endpoint. Changing it on update requires a &#x60;value&#x60; for every header.  | 
**Headers** | Pointer to [**[]NotificationPolicyWebhookHeader**](NotificationPolicyWebhookHeader.md) | Custom headers to send with each request, such as &#x60;Authorization&#x60;. Header values are write-only. On update, the list replaces the current headers, like any other field: a header in the list without a &#x60;value&#x60; keeps its current value, and a header left out is removed. Omitting &#x60;headers&#x60; removes them all. When &#x60;url&#x60; changes, every header needs a &#x60;value&#x60;.  | [optional] 

## Methods

### NewNotificationPolicyDestinationWebhook

`func NewNotificationPolicyDestinationWebhook(url string, ) *NotificationPolicyDestinationWebhook`

NewNotificationPolicyDestinationWebhook instantiates a new NotificationPolicyDestinationWebhook object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationPolicyDestinationWebhookWithDefaults

`func NewNotificationPolicyDestinationWebhookWithDefaults() *NotificationPolicyDestinationWebhook`

NewNotificationPolicyDestinationWebhookWithDefaults instantiates a new NotificationPolicyDestinationWebhook object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *NotificationPolicyDestinationWebhook) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *NotificationPolicyDestinationWebhook) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *NotificationPolicyDestinationWebhook) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetHeaders

`func (o *NotificationPolicyDestinationWebhook) GetHeaders() []NotificationPolicyWebhookHeader`

GetHeaders returns the Headers field if non-nil, zero value otherwise.

### GetHeadersOk

`func (o *NotificationPolicyDestinationWebhook) GetHeadersOk() (*[]NotificationPolicyWebhookHeader, bool)`

GetHeadersOk returns a tuple with the Headers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeaders

`func (o *NotificationPolicyDestinationWebhook) SetHeaders(v []NotificationPolicyWebhookHeader)`

SetHeaders sets Headers field to given value.

### HasHeaders

`func (o *NotificationPolicyDestinationWebhook) HasHeaders() bool`

HasHeaders returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



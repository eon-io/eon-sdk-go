# NotificationPolicyWebhookHeader

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Header name, such as &#x60;Authorization&#x60;. Names are case-insensitive and must be unique. A name must be a valid HTTP header name: letters, digits and &#x60;!#$%&amp;&#39;*+-.^_&#x60;|~&#x60;, with no spaces. Names that start with &#x60;X-Eon-&#x60;, &#x60;X-Forwarded-&#x60; or &#x60;X-Auth-Request-&#x60; are reserved and can&#39;t be used.  | 
**Value** | Pointer to **string** | Header value: printable ASCII characters and tabs. Required on create, for a new header and when &#x60;url&#x60; changes. Otherwise, omit on update to keep the current value of the header with this &#x60;name&#x60;.  | [optional] 

## Methods

### NewNotificationPolicyWebhookHeader

`func NewNotificationPolicyWebhookHeader(name string, ) *NotificationPolicyWebhookHeader`

NewNotificationPolicyWebhookHeader instantiates a new NotificationPolicyWebhookHeader object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationPolicyWebhookHeaderWithDefaults

`func NewNotificationPolicyWebhookHeaderWithDefaults() *NotificationPolicyWebhookHeader`

NewNotificationPolicyWebhookHeaderWithDefaults instantiates a new NotificationPolicyWebhookHeader object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *NotificationPolicyWebhookHeader) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NotificationPolicyWebhookHeader) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NotificationPolicyWebhookHeader) SetName(v string)`

SetName sets Name field to given value.


### GetValue

`func (o *NotificationPolicyWebhookHeader) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *NotificationPolicyWebhookHeader) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *NotificationPolicyWebhookHeader) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *NotificationPolicyWebhookHeader) HasValue() bool`

HasValue returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



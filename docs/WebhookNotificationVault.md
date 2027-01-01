# WebhookNotificationVault

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Eon-assigned vault ID. | [optional] 
**Name** | Pointer to **string** | Vault display name. Omitted when Eon couldn&#39;t read the vault. | [optional] 

## Methods

### NewWebhookNotificationVault

`func NewWebhookNotificationVault() *WebhookNotificationVault`

NewWebhookNotificationVault instantiates a new WebhookNotificationVault object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookNotificationVaultWithDefaults

`func NewWebhookNotificationVaultWithDefaults() *WebhookNotificationVault`

NewWebhookNotificationVaultWithDefaults instantiates a new WebhookNotificationVault object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WebhookNotificationVault) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WebhookNotificationVault) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WebhookNotificationVault) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *WebhookNotificationVault) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *WebhookNotificationVault) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *WebhookNotificationVault) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *WebhookNotificationVault) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *WebhookNotificationVault) HasName() bool`

HasName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



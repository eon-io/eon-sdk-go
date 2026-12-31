# WebhookNotificationResource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Eon-assigned resource ID. | [optional] 
**ProviderResourceId** | Pointer to **string** | Cloud-provider-assigned resource ID. | [optional] 
**ResourceName** | Pointer to **string** | Resource display name. | [optional] 
**ResourceType** | Pointer to [**ResourceType**](ResourceType.md) |  | [optional] 
**Region** | Pointer to **string** | Region the resource is in. Omitted for resources that have no region. | [optional] 
**CloudProvider** | Pointer to [**Provider**](Provider.md) |  | [optional] 
**ProviderAccountId** | Pointer to **string** | Cloud-provider-assigned ID of the source account: the AWS account ID, Azure subscription ID, or GCP project ID.  | [optional] 
**SourceAccountName** | Pointer to **string** | Display name of the source account. | [optional] 
**Metadata** | Pointer to [**NullableWebhookResourceMetadata**](WebhookResourceMetadata.md) |  | [optional] 
**Unavailable** | Pointer to **bool** | &#x60;true&#x60; when Eon couldn&#39;t read the resource. The other fields except &#x60;id&#x60; are then omitted. Omitted otherwise.  | [optional] 

## Methods

### NewWebhookNotificationResource

`func NewWebhookNotificationResource() *WebhookNotificationResource`

NewWebhookNotificationResource instantiates a new WebhookNotificationResource object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookNotificationResourceWithDefaults

`func NewWebhookNotificationResourceWithDefaults() *WebhookNotificationResource`

NewWebhookNotificationResourceWithDefaults instantiates a new WebhookNotificationResource object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WebhookNotificationResource) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WebhookNotificationResource) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WebhookNotificationResource) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *WebhookNotificationResource) HasId() bool`

HasId returns a boolean if a field has been set.

### GetProviderResourceId

`func (o *WebhookNotificationResource) GetProviderResourceId() string`

GetProviderResourceId returns the ProviderResourceId field if non-nil, zero value otherwise.

### GetProviderResourceIdOk

`func (o *WebhookNotificationResource) GetProviderResourceIdOk() (*string, bool)`

GetProviderResourceIdOk returns a tuple with the ProviderResourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderResourceId

`func (o *WebhookNotificationResource) SetProviderResourceId(v string)`

SetProviderResourceId sets ProviderResourceId field to given value.

### HasProviderResourceId

`func (o *WebhookNotificationResource) HasProviderResourceId() bool`

HasProviderResourceId returns a boolean if a field has been set.

### GetResourceName

`func (o *WebhookNotificationResource) GetResourceName() string`

GetResourceName returns the ResourceName field if non-nil, zero value otherwise.

### GetResourceNameOk

`func (o *WebhookNotificationResource) GetResourceNameOk() (*string, bool)`

GetResourceNameOk returns a tuple with the ResourceName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceName

`func (o *WebhookNotificationResource) SetResourceName(v string)`

SetResourceName sets ResourceName field to given value.

### HasResourceName

`func (o *WebhookNotificationResource) HasResourceName() bool`

HasResourceName returns a boolean if a field has been set.

### GetResourceType

`func (o *WebhookNotificationResource) GetResourceType() ResourceType`

GetResourceType returns the ResourceType field if non-nil, zero value otherwise.

### GetResourceTypeOk

`func (o *WebhookNotificationResource) GetResourceTypeOk() (*ResourceType, bool)`

GetResourceTypeOk returns a tuple with the ResourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceType

`func (o *WebhookNotificationResource) SetResourceType(v ResourceType)`

SetResourceType sets ResourceType field to given value.

### HasResourceType

`func (o *WebhookNotificationResource) HasResourceType() bool`

HasResourceType returns a boolean if a field has been set.

### GetRegion

`func (o *WebhookNotificationResource) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *WebhookNotificationResource) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *WebhookNotificationResource) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *WebhookNotificationResource) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetCloudProvider

`func (o *WebhookNotificationResource) GetCloudProvider() Provider`

GetCloudProvider returns the CloudProvider field if non-nil, zero value otherwise.

### GetCloudProviderOk

`func (o *WebhookNotificationResource) GetCloudProviderOk() (*Provider, bool)`

GetCloudProviderOk returns a tuple with the CloudProvider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCloudProvider

`func (o *WebhookNotificationResource) SetCloudProvider(v Provider)`

SetCloudProvider sets CloudProvider field to given value.

### HasCloudProvider

`func (o *WebhookNotificationResource) HasCloudProvider() bool`

HasCloudProvider returns a boolean if a field has been set.

### GetProviderAccountId

`func (o *WebhookNotificationResource) GetProviderAccountId() string`

GetProviderAccountId returns the ProviderAccountId field if non-nil, zero value otherwise.

### GetProviderAccountIdOk

`func (o *WebhookNotificationResource) GetProviderAccountIdOk() (*string, bool)`

GetProviderAccountIdOk returns a tuple with the ProviderAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderAccountId

`func (o *WebhookNotificationResource) SetProviderAccountId(v string)`

SetProviderAccountId sets ProviderAccountId field to given value.

### HasProviderAccountId

`func (o *WebhookNotificationResource) HasProviderAccountId() bool`

HasProviderAccountId returns a boolean if a field has been set.

### GetSourceAccountName

`func (o *WebhookNotificationResource) GetSourceAccountName() string`

GetSourceAccountName returns the SourceAccountName field if non-nil, zero value otherwise.

### GetSourceAccountNameOk

`func (o *WebhookNotificationResource) GetSourceAccountNameOk() (*string, bool)`

GetSourceAccountNameOk returns a tuple with the SourceAccountName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAccountName

`func (o *WebhookNotificationResource) SetSourceAccountName(v string)`

SetSourceAccountName sets SourceAccountName field to given value.

### HasSourceAccountName

`func (o *WebhookNotificationResource) HasSourceAccountName() bool`

HasSourceAccountName returns a boolean if a field has been set.

### GetMetadata

`func (o *WebhookNotificationResource) GetMetadata() WebhookResourceMetadata`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *WebhookNotificationResource) GetMetadataOk() (*WebhookResourceMetadata, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *WebhookNotificationResource) SetMetadata(v WebhookResourceMetadata)`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *WebhookNotificationResource) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### SetMetadataNil

`func (o *WebhookNotificationResource) SetMetadataNil(b bool)`

 SetMetadataNil sets the value for Metadata to be an explicit nil

### UnsetMetadata
`func (o *WebhookNotificationResource) UnsetMetadata()`

UnsetMetadata ensures that no value is present for Metadata, not even an explicit nil
### GetUnavailable

`func (o *WebhookNotificationResource) GetUnavailable() bool`

GetUnavailable returns the Unavailable field if non-nil, zero value otherwise.

### GetUnavailableOk

`func (o *WebhookNotificationResource) GetUnavailableOk() (*bool, bool)`

GetUnavailableOk returns a tuple with the Unavailable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnavailable

`func (o *WebhookNotificationResource) SetUnavailable(v bool)`

SetUnavailable sets Unavailable field to given value.

### HasUnavailable

`func (o *WebhookNotificationResource) HasUnavailable() bool`

HasUnavailable returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



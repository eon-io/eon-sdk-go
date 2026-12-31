# WebhookResourceMetadata

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Tags** | Pointer to **map[string]string** | All tags of the resource, as key-value pairs. Omitted when the resource has no tags. | [optional] 

## Methods

### NewWebhookResourceMetadata

`func NewWebhookResourceMetadata() *WebhookResourceMetadata`

NewWebhookResourceMetadata instantiates a new WebhookResourceMetadata object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookResourceMetadataWithDefaults

`func NewWebhookResourceMetadataWithDefaults() *WebhookResourceMetadata`

NewWebhookResourceMetadataWithDefaults instantiates a new WebhookResourceMetadata object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTags

`func (o *WebhookResourceMetadata) GetTags() map[string]string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *WebhookResourceMetadata) GetTagsOk() (*map[string]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *WebhookResourceMetadata) SetTags(v map[string]string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *WebhookResourceMetadata) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



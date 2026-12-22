# UpdateVaultRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Vault display name. | 
**Labels** | Pointer to **[]string** | Deprecated: use &#x60;tags&#x60;. Support for &#x60;labels&#x60; ends on March 31, 2027. Tag keys to set. Keys the vault already has keep their values, new keys get an empty value, and other keys are removed. You can&#39;t set both &#x60;labels&#x60; and &#x60;tags&#x60;.  | [optional] 
**Tags** | Pointer to **map[string]string** | Key-value metadata for filtering and searching for vaults. Doesn&#39;t affect backup behavior, access control, or the tags Eon sets on your cloud resources. Up to 50 tags. Keys are 1-128 characters, case-sensitive, and can&#39;t start with &#x60;eon:&#x60;. A key starts with a letter or a digit, doesn&#39;t end with a space, and contains only letters, digits, spaces, and &#x60;_ . : / + - @&#x60; (pattern &#x60;^[\\p{L}\\p{N}][\\p{L}\\p{N} _.:/+\\-@]*$&#x60;). Values can be empty and are up to 256 characters. Omit to keep the vault&#39;s tags. To remove all tags, send an empty object.  | [optional] 

## Methods

### NewUpdateVaultRequest

`func NewUpdateVaultRequest(name string, ) *UpdateVaultRequest`

NewUpdateVaultRequest instantiates a new UpdateVaultRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateVaultRequestWithDefaults

`func NewUpdateVaultRequestWithDefaults() *UpdateVaultRequest`

NewUpdateVaultRequestWithDefaults instantiates a new UpdateVaultRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateVaultRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateVaultRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateVaultRequest) SetName(v string)`

SetName sets Name field to given value.


### GetLabels

`func (o *UpdateVaultRequest) GetLabels() []string`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *UpdateVaultRequest) GetLabelsOk() (*[]string, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *UpdateVaultRequest) SetLabels(v []string)`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *UpdateVaultRequest) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetTags

`func (o *UpdateVaultRequest) GetTags() map[string]string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *UpdateVaultRequest) GetTagsOk() (*map[string]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *UpdateVaultRequest) SetTags(v map[string]string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *UpdateVaultRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



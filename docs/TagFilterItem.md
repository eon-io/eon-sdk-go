# TagFilterItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** | Tag key, matched exactly. A key that contains &#x60;&#x3D;&#x60; can be matched only without &#x60;value&#x60;. | 
**Value** | Pointer to **NullableString** | Tag value, matched exactly. Omit, or set to null, to match any value of the key. | [optional] 

## Methods

### NewTagFilterItem

`func NewTagFilterItem(key string, ) *TagFilterItem`

NewTagFilterItem instantiates a new TagFilterItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTagFilterItemWithDefaults

`func NewTagFilterItemWithDefaults() *TagFilterItem`

NewTagFilterItemWithDefaults instantiates a new TagFilterItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *TagFilterItem) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *TagFilterItem) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *TagFilterItem) SetKey(v string)`

SetKey sets Key field to given value.


### GetValue

`func (o *TagFilterItem) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *TagFilterItem) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *TagFilterItem) SetValue(v string)`

SetValue sets Value field to given value.

### HasValue

`func (o *TagFilterItem) HasValue() bool`

HasValue returns a boolean if a field has been set.

### SetValueNil

`func (o *TagFilterItem) SetValueNil(b bool)`

 SetValueNil sets the value for Value to be an explicit nil

### UnsetValue
`func (o *TagFilterItem) UnsetValue()`

UnsetValue ensures that no value is present for Value, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



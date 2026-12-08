# TagFilters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ContainsAnyOf** | Pointer to [**[]TagFilterItem**](TagFilterItem.md) | Matches if the item has at least one of these tags. | [optional] 
**ContainsNoneOf** | Pointer to [**[]TagFilterItem**](TagFilterItem.md) | Matches if the item has none of these tags. | [optional] 

## Methods

### NewTagFilters

`func NewTagFilters() *TagFilters`

NewTagFilters instantiates a new TagFilters object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTagFiltersWithDefaults

`func NewTagFiltersWithDefaults() *TagFilters`

NewTagFiltersWithDefaults instantiates a new TagFilters object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContainsAnyOf

`func (o *TagFilters) GetContainsAnyOf() []TagFilterItem`

GetContainsAnyOf returns the ContainsAnyOf field if non-nil, zero value otherwise.

### GetContainsAnyOfOk

`func (o *TagFilters) GetContainsAnyOfOk() (*[]TagFilterItem, bool)`

GetContainsAnyOfOk returns a tuple with the ContainsAnyOf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainsAnyOf

`func (o *TagFilters) SetContainsAnyOf(v []TagFilterItem)`

SetContainsAnyOf sets ContainsAnyOf field to given value.

### HasContainsAnyOf

`func (o *TagFilters) HasContainsAnyOf() bool`

HasContainsAnyOf returns a boolean if a field has been set.

### GetContainsNoneOf

`func (o *TagFilters) GetContainsNoneOf() []TagFilterItem`

GetContainsNoneOf returns the ContainsNoneOf field if non-nil, zero value otherwise.

### GetContainsNoneOfOk

`func (o *TagFilters) GetContainsNoneOfOk() (*[]TagFilterItem, bool)`

GetContainsNoneOfOk returns a tuple with the ContainsNoneOf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContainsNoneOf

`func (o *TagFilters) SetContainsNoneOf(v []TagFilterItem)`

SetContainsNoneOf sets ContainsNoneOf field to given value.

### HasContainsNoneOf

`func (o *TagFilters) HasContainsNoneOf() bool`

HasContainsNoneOf returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# BackupPolicyFilterConditions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Labels** | Pointer to [**BackupPolicyLabelFilters**](BackupPolicyLabelFilters.md) |  | [optional] 
**Tags** | Pointer to [**NullableTagFilters**](TagFilters.md) |  | [optional] 

## Methods

### NewBackupPolicyFilterConditions

`func NewBackupPolicyFilterConditions() *BackupPolicyFilterConditions`

NewBackupPolicyFilterConditions instantiates a new BackupPolicyFilterConditions object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBackupPolicyFilterConditionsWithDefaults

`func NewBackupPolicyFilterConditionsWithDefaults() *BackupPolicyFilterConditions`

NewBackupPolicyFilterConditionsWithDefaults instantiates a new BackupPolicyFilterConditions object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLabels

`func (o *BackupPolicyFilterConditions) GetLabels() BackupPolicyLabelFilters`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *BackupPolicyFilterConditions) GetLabelsOk() (*BackupPolicyLabelFilters, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *BackupPolicyFilterConditions) SetLabels(v BackupPolicyLabelFilters)`

SetLabels sets Labels field to given value.

### HasLabels

`func (o *BackupPolicyFilterConditions) HasLabels() bool`

HasLabels returns a boolean if a field has been set.

### GetTags

`func (o *BackupPolicyFilterConditions) GetTags() TagFilters`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *BackupPolicyFilterConditions) GetTagsOk() (*TagFilters, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *BackupPolicyFilterConditions) SetTags(v TagFilters)`

SetTags sets Tags field to given value.

### HasTags

`func (o *BackupPolicyFilterConditions) HasTags() bool`

HasTags returns a boolean if a field has been set.

### SetTagsNil

`func (o *BackupPolicyFilterConditions) SetTagsNil(b bool)`

 SetTagsNil sets the value for Tags to be an explicit nil

### UnsetTags
`func (o *BackupPolicyFilterConditions) UnsetTags()`

UnsetTags ensures that no value is present for Tags, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# WebhookV1RestoreJobSucceededArguments

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Job ID. | [optional] 
**StartTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 
**EndTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 
**Resource** | Pointer to [**NullableWebhookNotificationResource**](WebhookNotificationResource.md) |  | [optional] 
**Vault** | Pointer to [**NullableWebhookNotificationVault**](WebhookNotificationVault.md) |  | [optional] 
**BackupRegion** | Pointer to **string** | Region the restored backup is stored in. Omitted when Eon couldn&#39;t read the vault. Not sent to every account yet.  | [optional] 
**ProcessingRegion** | Pointer to **string** | Region Eon processed the job in. Omitted when the job ended before Eon chose a region. Not sent to every account yet.  | [optional] 

## Methods

### NewWebhookV1RestoreJobSucceededArguments

`func NewWebhookV1RestoreJobSucceededArguments() *WebhookV1RestoreJobSucceededArguments`

NewWebhookV1RestoreJobSucceededArguments instantiates a new WebhookV1RestoreJobSucceededArguments object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookV1RestoreJobSucceededArgumentsWithDefaults

`func NewWebhookV1RestoreJobSucceededArgumentsWithDefaults() *WebhookV1RestoreJobSucceededArguments`

NewWebhookV1RestoreJobSucceededArgumentsWithDefaults instantiates a new WebhookV1RestoreJobSucceededArguments object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WebhookV1RestoreJobSucceededArguments) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WebhookV1RestoreJobSucceededArguments) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WebhookV1RestoreJobSucceededArguments) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *WebhookV1RestoreJobSucceededArguments) HasId() bool`

HasId returns a boolean if a field has been set.

### GetStartTime

`func (o *WebhookV1RestoreJobSucceededArguments) GetStartTime() WebhookV1ProtobufTimestamp`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *WebhookV1RestoreJobSucceededArguments) GetStartTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *WebhookV1RestoreJobSucceededArguments) SetStartTime(v WebhookV1ProtobufTimestamp)`

SetStartTime sets StartTime field to given value.

### HasStartTime

`func (o *WebhookV1RestoreJobSucceededArguments) HasStartTime() bool`

HasStartTime returns a boolean if a field has been set.

### GetEndTime

`func (o *WebhookV1RestoreJobSucceededArguments) GetEndTime() WebhookV1ProtobufTimestamp`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *WebhookV1RestoreJobSucceededArguments) GetEndTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *WebhookV1RestoreJobSucceededArguments) SetEndTime(v WebhookV1ProtobufTimestamp)`

SetEndTime sets EndTime field to given value.

### HasEndTime

`func (o *WebhookV1RestoreJobSucceededArguments) HasEndTime() bool`

HasEndTime returns a boolean if a field has been set.

### GetResource

`func (o *WebhookV1RestoreJobSucceededArguments) GetResource() WebhookNotificationResource`

GetResource returns the Resource field if non-nil, zero value otherwise.

### GetResourceOk

`func (o *WebhookV1RestoreJobSucceededArguments) GetResourceOk() (*WebhookNotificationResource, bool)`

GetResourceOk returns a tuple with the Resource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResource

`func (o *WebhookV1RestoreJobSucceededArguments) SetResource(v WebhookNotificationResource)`

SetResource sets Resource field to given value.

### HasResource

`func (o *WebhookV1RestoreJobSucceededArguments) HasResource() bool`

HasResource returns a boolean if a field has been set.

### SetResourceNil

`func (o *WebhookV1RestoreJobSucceededArguments) SetResourceNil(b bool)`

 SetResourceNil sets the value for Resource to be an explicit nil

### UnsetResource
`func (o *WebhookV1RestoreJobSucceededArguments) UnsetResource()`

UnsetResource ensures that no value is present for Resource, not even an explicit nil
### GetVault

`func (o *WebhookV1RestoreJobSucceededArguments) GetVault() WebhookNotificationVault`

GetVault returns the Vault field if non-nil, zero value otherwise.

### GetVaultOk

`func (o *WebhookV1RestoreJobSucceededArguments) GetVaultOk() (*WebhookNotificationVault, bool)`

GetVaultOk returns a tuple with the Vault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVault

`func (o *WebhookV1RestoreJobSucceededArguments) SetVault(v WebhookNotificationVault)`

SetVault sets Vault field to given value.

### HasVault

`func (o *WebhookV1RestoreJobSucceededArguments) HasVault() bool`

HasVault returns a boolean if a field has been set.

### SetVaultNil

`func (o *WebhookV1RestoreJobSucceededArguments) SetVaultNil(b bool)`

 SetVaultNil sets the value for Vault to be an explicit nil

### UnsetVault
`func (o *WebhookV1RestoreJobSucceededArguments) UnsetVault()`

UnsetVault ensures that no value is present for Vault, not even an explicit nil
### GetBackupRegion

`func (o *WebhookV1RestoreJobSucceededArguments) GetBackupRegion() string`

GetBackupRegion returns the BackupRegion field if non-nil, zero value otherwise.

### GetBackupRegionOk

`func (o *WebhookV1RestoreJobSucceededArguments) GetBackupRegionOk() (*string, bool)`

GetBackupRegionOk returns a tuple with the BackupRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackupRegion

`func (o *WebhookV1RestoreJobSucceededArguments) SetBackupRegion(v string)`

SetBackupRegion sets BackupRegion field to given value.

### HasBackupRegion

`func (o *WebhookV1RestoreJobSucceededArguments) HasBackupRegion() bool`

HasBackupRegion returns a boolean if a field has been set.

### GetProcessingRegion

`func (o *WebhookV1RestoreJobSucceededArguments) GetProcessingRegion() string`

GetProcessingRegion returns the ProcessingRegion field if non-nil, zero value otherwise.

### GetProcessingRegionOk

`func (o *WebhookV1RestoreJobSucceededArguments) GetProcessingRegionOk() (*string, bool)`

GetProcessingRegionOk returns a tuple with the ProcessingRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessingRegion

`func (o *WebhookV1RestoreJobSucceededArguments) SetProcessingRegion(v string)`

SetProcessingRegion sets ProcessingRegion field to given value.

### HasProcessingRegion

`func (o *WebhookV1RestoreJobSucceededArguments) HasProcessingRegion() bool`

HasProcessingRegion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# WebhookV1BackupJobPartialArguments

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Job ID. | [optional] 
**StartTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 
**EndTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 
**UserMessage** | Pointer to **string** | Explanation of the job outcome. | [optional] 
**Details** | Pointer to [**WebhookV1BackupJobDetails**](WebhookV1BackupJobDetails.md) |  | [optional] 
**Resource** | Pointer to [**NullableWebhookNotificationResource**](WebhookNotificationResource.md) |  | [optional] 
**Vault** | Pointer to [**NullableWebhookNotificationVault**](WebhookNotificationVault.md) |  | [optional] 
**BackupRegion** | Pointer to **string** | Region the backup is stored in. Not sent to every account yet.  | [optional] 
**ProcessingRegion** | Pointer to **string** | Region Eon processed the job in. Omitted when the job ended before Eon chose a region. Not sent to every account yet.  | [optional] 
**SnapshotSizeBytes** | Pointer to **int64** | Data Eon stored for this backup, in bytes. For an incremental backup, only the changes. Omitted when Eon doesn&#39;t measure it. Not sent to every account yet.  | [optional] 

## Methods

### NewWebhookV1BackupJobPartialArguments

`func NewWebhookV1BackupJobPartialArguments() *WebhookV1BackupJobPartialArguments`

NewWebhookV1BackupJobPartialArguments instantiates a new WebhookV1BackupJobPartialArguments object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookV1BackupJobPartialArgumentsWithDefaults

`func NewWebhookV1BackupJobPartialArgumentsWithDefaults() *WebhookV1BackupJobPartialArguments`

NewWebhookV1BackupJobPartialArgumentsWithDefaults instantiates a new WebhookV1BackupJobPartialArguments object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WebhookV1BackupJobPartialArguments) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WebhookV1BackupJobPartialArguments) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WebhookV1BackupJobPartialArguments) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *WebhookV1BackupJobPartialArguments) HasId() bool`

HasId returns a boolean if a field has been set.

### GetStartTime

`func (o *WebhookV1BackupJobPartialArguments) GetStartTime() WebhookV1ProtobufTimestamp`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *WebhookV1BackupJobPartialArguments) GetStartTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *WebhookV1BackupJobPartialArguments) SetStartTime(v WebhookV1ProtobufTimestamp)`

SetStartTime sets StartTime field to given value.

### HasStartTime

`func (o *WebhookV1BackupJobPartialArguments) HasStartTime() bool`

HasStartTime returns a boolean if a field has been set.

### GetEndTime

`func (o *WebhookV1BackupJobPartialArguments) GetEndTime() WebhookV1ProtobufTimestamp`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *WebhookV1BackupJobPartialArguments) GetEndTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *WebhookV1BackupJobPartialArguments) SetEndTime(v WebhookV1ProtobufTimestamp)`

SetEndTime sets EndTime field to given value.

### HasEndTime

`func (o *WebhookV1BackupJobPartialArguments) HasEndTime() bool`

HasEndTime returns a boolean if a field has been set.

### GetUserMessage

`func (o *WebhookV1BackupJobPartialArguments) GetUserMessage() string`

GetUserMessage returns the UserMessage field if non-nil, zero value otherwise.

### GetUserMessageOk

`func (o *WebhookV1BackupJobPartialArguments) GetUserMessageOk() (*string, bool)`

GetUserMessageOk returns a tuple with the UserMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserMessage

`func (o *WebhookV1BackupJobPartialArguments) SetUserMessage(v string)`

SetUserMessage sets UserMessage field to given value.

### HasUserMessage

`func (o *WebhookV1BackupJobPartialArguments) HasUserMessage() bool`

HasUserMessage returns a boolean if a field has been set.

### GetDetails

`func (o *WebhookV1BackupJobPartialArguments) GetDetails() WebhookV1BackupJobDetails`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *WebhookV1BackupJobPartialArguments) GetDetailsOk() (*WebhookV1BackupJobDetails, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *WebhookV1BackupJobPartialArguments) SetDetails(v WebhookV1BackupJobDetails)`

SetDetails sets Details field to given value.

### HasDetails

`func (o *WebhookV1BackupJobPartialArguments) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### GetResource

`func (o *WebhookV1BackupJobPartialArguments) GetResource() WebhookNotificationResource`

GetResource returns the Resource field if non-nil, zero value otherwise.

### GetResourceOk

`func (o *WebhookV1BackupJobPartialArguments) GetResourceOk() (*WebhookNotificationResource, bool)`

GetResourceOk returns a tuple with the Resource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResource

`func (o *WebhookV1BackupJobPartialArguments) SetResource(v WebhookNotificationResource)`

SetResource sets Resource field to given value.

### HasResource

`func (o *WebhookV1BackupJobPartialArguments) HasResource() bool`

HasResource returns a boolean if a field has been set.

### SetResourceNil

`func (o *WebhookV1BackupJobPartialArguments) SetResourceNil(b bool)`

 SetResourceNil sets the value for Resource to be an explicit nil

### UnsetResource
`func (o *WebhookV1BackupJobPartialArguments) UnsetResource()`

UnsetResource ensures that no value is present for Resource, not even an explicit nil
### GetVault

`func (o *WebhookV1BackupJobPartialArguments) GetVault() WebhookNotificationVault`

GetVault returns the Vault field if non-nil, zero value otherwise.

### GetVaultOk

`func (o *WebhookV1BackupJobPartialArguments) GetVaultOk() (*WebhookNotificationVault, bool)`

GetVaultOk returns a tuple with the Vault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVault

`func (o *WebhookV1BackupJobPartialArguments) SetVault(v WebhookNotificationVault)`

SetVault sets Vault field to given value.

### HasVault

`func (o *WebhookV1BackupJobPartialArguments) HasVault() bool`

HasVault returns a boolean if a field has been set.

### SetVaultNil

`func (o *WebhookV1BackupJobPartialArguments) SetVaultNil(b bool)`

 SetVaultNil sets the value for Vault to be an explicit nil

### UnsetVault
`func (o *WebhookV1BackupJobPartialArguments) UnsetVault()`

UnsetVault ensures that no value is present for Vault, not even an explicit nil
### GetBackupRegion

`func (o *WebhookV1BackupJobPartialArguments) GetBackupRegion() string`

GetBackupRegion returns the BackupRegion field if non-nil, zero value otherwise.

### GetBackupRegionOk

`func (o *WebhookV1BackupJobPartialArguments) GetBackupRegionOk() (*string, bool)`

GetBackupRegionOk returns a tuple with the BackupRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBackupRegion

`func (o *WebhookV1BackupJobPartialArguments) SetBackupRegion(v string)`

SetBackupRegion sets BackupRegion field to given value.

### HasBackupRegion

`func (o *WebhookV1BackupJobPartialArguments) HasBackupRegion() bool`

HasBackupRegion returns a boolean if a field has been set.

### GetProcessingRegion

`func (o *WebhookV1BackupJobPartialArguments) GetProcessingRegion() string`

GetProcessingRegion returns the ProcessingRegion field if non-nil, zero value otherwise.

### GetProcessingRegionOk

`func (o *WebhookV1BackupJobPartialArguments) GetProcessingRegionOk() (*string, bool)`

GetProcessingRegionOk returns a tuple with the ProcessingRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessingRegion

`func (o *WebhookV1BackupJobPartialArguments) SetProcessingRegion(v string)`

SetProcessingRegion sets ProcessingRegion field to given value.

### HasProcessingRegion

`func (o *WebhookV1BackupJobPartialArguments) HasProcessingRegion() bool`

HasProcessingRegion returns a boolean if a field has been set.

### GetSnapshotSizeBytes

`func (o *WebhookV1BackupJobPartialArguments) GetSnapshotSizeBytes() int64`

GetSnapshotSizeBytes returns the SnapshotSizeBytes field if non-nil, zero value otherwise.

### GetSnapshotSizeBytesOk

`func (o *WebhookV1BackupJobPartialArguments) GetSnapshotSizeBytesOk() (*int64, bool)`

GetSnapshotSizeBytesOk returns a tuple with the SnapshotSizeBytes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnapshotSizeBytes

`func (o *WebhookV1BackupJobPartialArguments) SetSnapshotSizeBytes(v int64)`

SetSnapshotSizeBytes sets SnapshotSizeBytes field to given value.

### HasSnapshotSizeBytes

`func (o *WebhookV1BackupJobPartialArguments) HasSnapshotSizeBytes() bool`

HasSnapshotSizeBytes returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



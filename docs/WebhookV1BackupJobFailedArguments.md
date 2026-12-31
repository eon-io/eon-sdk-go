# WebhookV1BackupJobFailedArguments

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Job ID. | [optional] 
**StartTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 
**EndTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 
**Details** | Pointer to [**WebhookV1BackupJobDetails**](WebhookV1BackupJobDetails.md) |  | [optional] 
**Resource** | Pointer to [**NullableWebhookNotificationResource**](WebhookNotificationResource.md) |  | [optional] 

## Methods

### NewWebhookV1BackupJobFailedArguments

`func NewWebhookV1BackupJobFailedArguments() *WebhookV1BackupJobFailedArguments`

NewWebhookV1BackupJobFailedArguments instantiates a new WebhookV1BackupJobFailedArguments object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookV1BackupJobFailedArgumentsWithDefaults

`func NewWebhookV1BackupJobFailedArgumentsWithDefaults() *WebhookV1BackupJobFailedArguments`

NewWebhookV1BackupJobFailedArgumentsWithDefaults instantiates a new WebhookV1BackupJobFailedArguments object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WebhookV1BackupJobFailedArguments) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WebhookV1BackupJobFailedArguments) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WebhookV1BackupJobFailedArguments) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *WebhookV1BackupJobFailedArguments) HasId() bool`

HasId returns a boolean if a field has been set.

### GetStartTime

`func (o *WebhookV1BackupJobFailedArguments) GetStartTime() WebhookV1ProtobufTimestamp`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *WebhookV1BackupJobFailedArguments) GetStartTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *WebhookV1BackupJobFailedArguments) SetStartTime(v WebhookV1ProtobufTimestamp)`

SetStartTime sets StartTime field to given value.

### HasStartTime

`func (o *WebhookV1BackupJobFailedArguments) HasStartTime() bool`

HasStartTime returns a boolean if a field has been set.

### GetEndTime

`func (o *WebhookV1BackupJobFailedArguments) GetEndTime() WebhookV1ProtobufTimestamp`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *WebhookV1BackupJobFailedArguments) GetEndTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *WebhookV1BackupJobFailedArguments) SetEndTime(v WebhookV1ProtobufTimestamp)`

SetEndTime sets EndTime field to given value.

### HasEndTime

`func (o *WebhookV1BackupJobFailedArguments) HasEndTime() bool`

HasEndTime returns a boolean if a field has been set.

### GetDetails

`func (o *WebhookV1BackupJobFailedArguments) GetDetails() WebhookV1BackupJobDetails`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *WebhookV1BackupJobFailedArguments) GetDetailsOk() (*WebhookV1BackupJobDetails, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *WebhookV1BackupJobFailedArguments) SetDetails(v WebhookV1BackupJobDetails)`

SetDetails sets Details field to given value.

### HasDetails

`func (o *WebhookV1BackupJobFailedArguments) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### GetResource

`func (o *WebhookV1BackupJobFailedArguments) GetResource() WebhookNotificationResource`

GetResource returns the Resource field if non-nil, zero value otherwise.

### GetResourceOk

`func (o *WebhookV1BackupJobFailedArguments) GetResourceOk() (*WebhookNotificationResource, bool)`

GetResourceOk returns a tuple with the Resource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResource

`func (o *WebhookV1BackupJobFailedArguments) SetResource(v WebhookNotificationResource)`

SetResource sets Resource field to given value.

### HasResource

`func (o *WebhookV1BackupJobFailedArguments) HasResource() bool`

HasResource returns a boolean if a field has been set.

### SetResourceNil

`func (o *WebhookV1BackupJobFailedArguments) SetResourceNil(b bool)`

 SetResourceNil sets the value for Resource to be an explicit nil

### UnsetResource
`func (o *WebhookV1BackupJobFailedArguments) UnsetResource()`

UnsetResource ensures that no value is present for Resource, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



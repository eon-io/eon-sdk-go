# WebhookV1ClassificationJobSkippedArguments

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Job ID. | [optional] 
**StartTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 
**EndTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 
**UserMessage** | Pointer to **string** | Explanation of the job outcome. | [optional] 
**Resource** | Pointer to [**NullableWebhookNotificationResource**](WebhookNotificationResource.md) |  | [optional] 
**ProcessingRegion** | Pointer to **string** | Region Eon processed the job in. Omitted when the job ended before Eon chose a region. Not sent to every account yet.  | [optional] 

## Methods

### NewWebhookV1ClassificationJobSkippedArguments

`func NewWebhookV1ClassificationJobSkippedArguments() *WebhookV1ClassificationJobSkippedArguments`

NewWebhookV1ClassificationJobSkippedArguments instantiates a new WebhookV1ClassificationJobSkippedArguments object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookV1ClassificationJobSkippedArgumentsWithDefaults

`func NewWebhookV1ClassificationJobSkippedArgumentsWithDefaults() *WebhookV1ClassificationJobSkippedArguments`

NewWebhookV1ClassificationJobSkippedArgumentsWithDefaults instantiates a new WebhookV1ClassificationJobSkippedArguments object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WebhookV1ClassificationJobSkippedArguments) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WebhookV1ClassificationJobSkippedArguments) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WebhookV1ClassificationJobSkippedArguments) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *WebhookV1ClassificationJobSkippedArguments) HasId() bool`

HasId returns a boolean if a field has been set.

### GetStartTime

`func (o *WebhookV1ClassificationJobSkippedArguments) GetStartTime() WebhookV1ProtobufTimestamp`

GetStartTime returns the StartTime field if non-nil, zero value otherwise.

### GetStartTimeOk

`func (o *WebhookV1ClassificationJobSkippedArguments) GetStartTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetStartTimeOk returns a tuple with the StartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartTime

`func (o *WebhookV1ClassificationJobSkippedArguments) SetStartTime(v WebhookV1ProtobufTimestamp)`

SetStartTime sets StartTime field to given value.

### HasStartTime

`func (o *WebhookV1ClassificationJobSkippedArguments) HasStartTime() bool`

HasStartTime returns a boolean if a field has been set.

### GetEndTime

`func (o *WebhookV1ClassificationJobSkippedArguments) GetEndTime() WebhookV1ProtobufTimestamp`

GetEndTime returns the EndTime field if non-nil, zero value otherwise.

### GetEndTimeOk

`func (o *WebhookV1ClassificationJobSkippedArguments) GetEndTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetEndTimeOk returns a tuple with the EndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndTime

`func (o *WebhookV1ClassificationJobSkippedArguments) SetEndTime(v WebhookV1ProtobufTimestamp)`

SetEndTime sets EndTime field to given value.

### HasEndTime

`func (o *WebhookV1ClassificationJobSkippedArguments) HasEndTime() bool`

HasEndTime returns a boolean if a field has been set.

### GetUserMessage

`func (o *WebhookV1ClassificationJobSkippedArguments) GetUserMessage() string`

GetUserMessage returns the UserMessage field if non-nil, zero value otherwise.

### GetUserMessageOk

`func (o *WebhookV1ClassificationJobSkippedArguments) GetUserMessageOk() (*string, bool)`

GetUserMessageOk returns a tuple with the UserMessage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserMessage

`func (o *WebhookV1ClassificationJobSkippedArguments) SetUserMessage(v string)`

SetUserMessage sets UserMessage field to given value.

### HasUserMessage

`func (o *WebhookV1ClassificationJobSkippedArguments) HasUserMessage() bool`

HasUserMessage returns a boolean if a field has been set.

### GetResource

`func (o *WebhookV1ClassificationJobSkippedArguments) GetResource() WebhookNotificationResource`

GetResource returns the Resource field if non-nil, zero value otherwise.

### GetResourceOk

`func (o *WebhookV1ClassificationJobSkippedArguments) GetResourceOk() (*WebhookNotificationResource, bool)`

GetResourceOk returns a tuple with the Resource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResource

`func (o *WebhookV1ClassificationJobSkippedArguments) SetResource(v WebhookNotificationResource)`

SetResource sets Resource field to given value.

### HasResource

`func (o *WebhookV1ClassificationJobSkippedArguments) HasResource() bool`

HasResource returns a boolean if a field has been set.

### SetResourceNil

`func (o *WebhookV1ClassificationJobSkippedArguments) SetResourceNil(b bool)`

 SetResourceNil sets the value for Resource to be an explicit nil

### UnsetResource
`func (o *WebhookV1ClassificationJobSkippedArguments) UnsetResource()`

UnsetResource ensures that no value is present for Resource, not even an explicit nil
### GetProcessingRegion

`func (o *WebhookV1ClassificationJobSkippedArguments) GetProcessingRegion() string`

GetProcessingRegion returns the ProcessingRegion field if non-nil, zero value otherwise.

### GetProcessingRegionOk

`func (o *WebhookV1ClassificationJobSkippedArguments) GetProcessingRegionOk() (*string, bool)`

GetProcessingRegionOk returns a tuple with the ProcessingRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProcessingRegion

`func (o *WebhookV1ClassificationJobSkippedArguments) SetProcessingRegion(v string)`

SetProcessingRegion sets ProcessingRegion field to given value.

### HasProcessingRegion

`func (o *WebhookV1ClassificationJobSkippedArguments) HasProcessingRegion() bool`

HasProcessingRegion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# WebhookV1CreditsNotificationArguments

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TotalCredits** | Pointer to **int64** | Total credits in the agreement. | [optional] 
**RemainingCredits** | Pointer to **int64** | Remaining credits. | [optional] 
**UsedCredits** | Pointer to **int64** | Used credits. | [optional] 
**UsagePercentage** | Pointer to **int64** | Percentage of the total credits that&#39;s been used. | [optional] 
**ThresholdPercentage** | Pointer to **int64** | Usage threshold percentage that was crossed. | [optional] 
**AgreementId** | Pointer to **string** | Agreement ID. | [optional] 
**AgreementStartTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) | Start of the agreement. For refunded credits, the refund time. Omitted when not set.  | [optional] 
**AgreementEndTime** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) | Last moment of the agreement. For refunded credits, the time they expire. Omitted when not set.  | [optional] 

## Methods

### NewWebhookV1CreditsNotificationArguments

`func NewWebhookV1CreditsNotificationArguments() *WebhookV1CreditsNotificationArguments`

NewWebhookV1CreditsNotificationArguments instantiates a new WebhookV1CreditsNotificationArguments object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookV1CreditsNotificationArgumentsWithDefaults

`func NewWebhookV1CreditsNotificationArgumentsWithDefaults() *WebhookV1CreditsNotificationArguments`

NewWebhookV1CreditsNotificationArgumentsWithDefaults instantiates a new WebhookV1CreditsNotificationArguments object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotalCredits

`func (o *WebhookV1CreditsNotificationArguments) GetTotalCredits() int64`

GetTotalCredits returns the TotalCredits field if non-nil, zero value otherwise.

### GetTotalCreditsOk

`func (o *WebhookV1CreditsNotificationArguments) GetTotalCreditsOk() (*int64, bool)`

GetTotalCreditsOk returns a tuple with the TotalCredits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalCredits

`func (o *WebhookV1CreditsNotificationArguments) SetTotalCredits(v int64)`

SetTotalCredits sets TotalCredits field to given value.

### HasTotalCredits

`func (o *WebhookV1CreditsNotificationArguments) HasTotalCredits() bool`

HasTotalCredits returns a boolean if a field has been set.

### GetRemainingCredits

`func (o *WebhookV1CreditsNotificationArguments) GetRemainingCredits() int64`

GetRemainingCredits returns the RemainingCredits field if non-nil, zero value otherwise.

### GetRemainingCreditsOk

`func (o *WebhookV1CreditsNotificationArguments) GetRemainingCreditsOk() (*int64, bool)`

GetRemainingCreditsOk returns a tuple with the RemainingCredits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemainingCredits

`func (o *WebhookV1CreditsNotificationArguments) SetRemainingCredits(v int64)`

SetRemainingCredits sets RemainingCredits field to given value.

### HasRemainingCredits

`func (o *WebhookV1CreditsNotificationArguments) HasRemainingCredits() bool`

HasRemainingCredits returns a boolean if a field has been set.

### GetUsedCredits

`func (o *WebhookV1CreditsNotificationArguments) GetUsedCredits() int64`

GetUsedCredits returns the UsedCredits field if non-nil, zero value otherwise.

### GetUsedCreditsOk

`func (o *WebhookV1CreditsNotificationArguments) GetUsedCreditsOk() (*int64, bool)`

GetUsedCreditsOk returns a tuple with the UsedCredits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsedCredits

`func (o *WebhookV1CreditsNotificationArguments) SetUsedCredits(v int64)`

SetUsedCredits sets UsedCredits field to given value.

### HasUsedCredits

`func (o *WebhookV1CreditsNotificationArguments) HasUsedCredits() bool`

HasUsedCredits returns a boolean if a field has been set.

### GetUsagePercentage

`func (o *WebhookV1CreditsNotificationArguments) GetUsagePercentage() int64`

GetUsagePercentage returns the UsagePercentage field if non-nil, zero value otherwise.

### GetUsagePercentageOk

`func (o *WebhookV1CreditsNotificationArguments) GetUsagePercentageOk() (*int64, bool)`

GetUsagePercentageOk returns a tuple with the UsagePercentage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsagePercentage

`func (o *WebhookV1CreditsNotificationArguments) SetUsagePercentage(v int64)`

SetUsagePercentage sets UsagePercentage field to given value.

### HasUsagePercentage

`func (o *WebhookV1CreditsNotificationArguments) HasUsagePercentage() bool`

HasUsagePercentage returns a boolean if a field has been set.

### GetThresholdPercentage

`func (o *WebhookV1CreditsNotificationArguments) GetThresholdPercentage() int64`

GetThresholdPercentage returns the ThresholdPercentage field if non-nil, zero value otherwise.

### GetThresholdPercentageOk

`func (o *WebhookV1CreditsNotificationArguments) GetThresholdPercentageOk() (*int64, bool)`

GetThresholdPercentageOk returns a tuple with the ThresholdPercentage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThresholdPercentage

`func (o *WebhookV1CreditsNotificationArguments) SetThresholdPercentage(v int64)`

SetThresholdPercentage sets ThresholdPercentage field to given value.

### HasThresholdPercentage

`func (o *WebhookV1CreditsNotificationArguments) HasThresholdPercentage() bool`

HasThresholdPercentage returns a boolean if a field has been set.

### GetAgreementId

`func (o *WebhookV1CreditsNotificationArguments) GetAgreementId() string`

GetAgreementId returns the AgreementId field if non-nil, zero value otherwise.

### GetAgreementIdOk

`func (o *WebhookV1CreditsNotificationArguments) GetAgreementIdOk() (*string, bool)`

GetAgreementIdOk returns a tuple with the AgreementId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgreementId

`func (o *WebhookV1CreditsNotificationArguments) SetAgreementId(v string)`

SetAgreementId sets AgreementId field to given value.

### HasAgreementId

`func (o *WebhookV1CreditsNotificationArguments) HasAgreementId() bool`

HasAgreementId returns a boolean if a field has been set.

### GetAgreementStartTime

`func (o *WebhookV1CreditsNotificationArguments) GetAgreementStartTime() WebhookV1ProtobufTimestamp`

GetAgreementStartTime returns the AgreementStartTime field if non-nil, zero value otherwise.

### GetAgreementStartTimeOk

`func (o *WebhookV1CreditsNotificationArguments) GetAgreementStartTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetAgreementStartTimeOk returns a tuple with the AgreementStartTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgreementStartTime

`func (o *WebhookV1CreditsNotificationArguments) SetAgreementStartTime(v WebhookV1ProtobufTimestamp)`

SetAgreementStartTime sets AgreementStartTime field to given value.

### HasAgreementStartTime

`func (o *WebhookV1CreditsNotificationArguments) HasAgreementStartTime() bool`

HasAgreementStartTime returns a boolean if a field has been set.

### GetAgreementEndTime

`func (o *WebhookV1CreditsNotificationArguments) GetAgreementEndTime() WebhookV1ProtobufTimestamp`

GetAgreementEndTime returns the AgreementEndTime field if non-nil, zero value otherwise.

### GetAgreementEndTimeOk

`func (o *WebhookV1CreditsNotificationArguments) GetAgreementEndTimeOk() (*WebhookV1ProtobufTimestamp, bool)`

GetAgreementEndTimeOk returns a tuple with the AgreementEndTime field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgreementEndTime

`func (o *WebhookV1CreditsNotificationArguments) SetAgreementEndTime(v WebhookV1ProtobufTimestamp)`

SetAgreementEndTime sets AgreementEndTime field to given value.

### HasAgreementEndTime

`func (o *WebhookV1CreditsNotificationArguments) HasAgreementEndTime() bool`

HasAgreementEndTime returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



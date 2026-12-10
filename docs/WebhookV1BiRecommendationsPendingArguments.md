# WebhookV1BiRecommendationsPendingArguments

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RunId** | Pointer to **string** |  | [optional] 
**ProjectName** | Pointer to **string** |  | [optional] 
**RunFinishedAt** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 
**NewViews** | Pointer to **int64** |  | [optional] 
**NewSkills** | Pointer to **int64** |  | [optional] 
**OlderPending** | Pointer to **int64** |  | [optional] 
**OldestViewExpiry** | Pointer to [**WebhookV1ProtobufTimestamp**](WebhookV1ProtobufTimestamp.md) |  | [optional] 

## Methods

### NewWebhookV1BiRecommendationsPendingArguments

`func NewWebhookV1BiRecommendationsPendingArguments() *WebhookV1BiRecommendationsPendingArguments`

NewWebhookV1BiRecommendationsPendingArguments instantiates a new WebhookV1BiRecommendationsPendingArguments object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWebhookV1BiRecommendationsPendingArgumentsWithDefaults

`func NewWebhookV1BiRecommendationsPendingArgumentsWithDefaults() *WebhookV1BiRecommendationsPendingArguments`

NewWebhookV1BiRecommendationsPendingArgumentsWithDefaults instantiates a new WebhookV1BiRecommendationsPendingArguments object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRunId

`func (o *WebhookV1BiRecommendationsPendingArguments) GetRunId() string`

GetRunId returns the RunId field if non-nil, zero value otherwise.

### GetRunIdOk

`func (o *WebhookV1BiRecommendationsPendingArguments) GetRunIdOk() (*string, bool)`

GetRunIdOk returns a tuple with the RunId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunId

`func (o *WebhookV1BiRecommendationsPendingArguments) SetRunId(v string)`

SetRunId sets RunId field to given value.

### HasRunId

`func (o *WebhookV1BiRecommendationsPendingArguments) HasRunId() bool`

HasRunId returns a boolean if a field has been set.

### GetProjectName

`func (o *WebhookV1BiRecommendationsPendingArguments) GetProjectName() string`

GetProjectName returns the ProjectName field if non-nil, zero value otherwise.

### GetProjectNameOk

`func (o *WebhookV1BiRecommendationsPendingArguments) GetProjectNameOk() (*string, bool)`

GetProjectNameOk returns a tuple with the ProjectName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectName

`func (o *WebhookV1BiRecommendationsPendingArguments) SetProjectName(v string)`

SetProjectName sets ProjectName field to given value.

### HasProjectName

`func (o *WebhookV1BiRecommendationsPendingArguments) HasProjectName() bool`

HasProjectName returns a boolean if a field has been set.

### GetRunFinishedAt

`func (o *WebhookV1BiRecommendationsPendingArguments) GetRunFinishedAt() WebhookV1ProtobufTimestamp`

GetRunFinishedAt returns the RunFinishedAt field if non-nil, zero value otherwise.

### GetRunFinishedAtOk

`func (o *WebhookV1BiRecommendationsPendingArguments) GetRunFinishedAtOk() (*WebhookV1ProtobufTimestamp, bool)`

GetRunFinishedAtOk returns a tuple with the RunFinishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRunFinishedAt

`func (o *WebhookV1BiRecommendationsPendingArguments) SetRunFinishedAt(v WebhookV1ProtobufTimestamp)`

SetRunFinishedAt sets RunFinishedAt field to given value.

### HasRunFinishedAt

`func (o *WebhookV1BiRecommendationsPendingArguments) HasRunFinishedAt() bool`

HasRunFinishedAt returns a boolean if a field has been set.

### GetNewViews

`func (o *WebhookV1BiRecommendationsPendingArguments) GetNewViews() int64`

GetNewViews returns the NewViews field if non-nil, zero value otherwise.

### GetNewViewsOk

`func (o *WebhookV1BiRecommendationsPendingArguments) GetNewViewsOk() (*int64, bool)`

GetNewViewsOk returns a tuple with the NewViews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewViews

`func (o *WebhookV1BiRecommendationsPendingArguments) SetNewViews(v int64)`

SetNewViews sets NewViews field to given value.

### HasNewViews

`func (o *WebhookV1BiRecommendationsPendingArguments) HasNewViews() bool`

HasNewViews returns a boolean if a field has been set.

### GetNewSkills

`func (o *WebhookV1BiRecommendationsPendingArguments) GetNewSkills() int64`

GetNewSkills returns the NewSkills field if non-nil, zero value otherwise.

### GetNewSkillsOk

`func (o *WebhookV1BiRecommendationsPendingArguments) GetNewSkillsOk() (*int64, bool)`

GetNewSkillsOk returns a tuple with the NewSkills field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewSkills

`func (o *WebhookV1BiRecommendationsPendingArguments) SetNewSkills(v int64)`

SetNewSkills sets NewSkills field to given value.

### HasNewSkills

`func (o *WebhookV1BiRecommendationsPendingArguments) HasNewSkills() bool`

HasNewSkills returns a boolean if a field has been set.

### GetOlderPending

`func (o *WebhookV1BiRecommendationsPendingArguments) GetOlderPending() int64`

GetOlderPending returns the OlderPending field if non-nil, zero value otherwise.

### GetOlderPendingOk

`func (o *WebhookV1BiRecommendationsPendingArguments) GetOlderPendingOk() (*int64, bool)`

GetOlderPendingOk returns a tuple with the OlderPending field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOlderPending

`func (o *WebhookV1BiRecommendationsPendingArguments) SetOlderPending(v int64)`

SetOlderPending sets OlderPending field to given value.

### HasOlderPending

`func (o *WebhookV1BiRecommendationsPendingArguments) HasOlderPending() bool`

HasOlderPending returns a boolean if a field has been set.

### GetOldestViewExpiry

`func (o *WebhookV1BiRecommendationsPendingArguments) GetOldestViewExpiry() WebhookV1ProtobufTimestamp`

GetOldestViewExpiry returns the OldestViewExpiry field if non-nil, zero value otherwise.

### GetOldestViewExpiryOk

`func (o *WebhookV1BiRecommendationsPendingArguments) GetOldestViewExpiryOk() (*WebhookV1ProtobufTimestamp, bool)`

GetOldestViewExpiryOk returns a tuple with the OldestViewExpiry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOldestViewExpiry

`func (o *WebhookV1BiRecommendationsPendingArguments) SetOldestViewExpiry(v WebhookV1ProtobufTimestamp)`

SetOldestViewExpiry sets OldestViewExpiry field to given value.

### HasOldestViewExpiry

`func (o *WebhookV1BiRecommendationsPendingArguments) HasOldestViewExpiry() bool`

HasOldestViewExpiry returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



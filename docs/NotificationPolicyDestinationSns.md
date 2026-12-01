# NotificationPolicyDestinationSns

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TopicArn** | **string** | ARN of the SNS topic to send notifications to. | 

## Methods

### NewNotificationPolicyDestinationSns

`func NewNotificationPolicyDestinationSns(topicArn string, ) *NotificationPolicyDestinationSns`

NewNotificationPolicyDestinationSns instantiates a new NotificationPolicyDestinationSns object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNotificationPolicyDestinationSnsWithDefaults

`func NewNotificationPolicyDestinationSnsWithDefaults() *NotificationPolicyDestinationSns`

NewNotificationPolicyDestinationSnsWithDefaults instantiates a new NotificationPolicyDestinationSns object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTopicArn

`func (o *NotificationPolicyDestinationSns) GetTopicArn() string`

GetTopicArn returns the TopicArn field if non-nil, zero value otherwise.

### GetTopicArnOk

`func (o *NotificationPolicyDestinationSns) GetTopicArnOk() (*string, bool)`

GetTopicArnOk returns a tuple with the TopicArn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopicArn

`func (o *NotificationPolicyDestinationSns) SetTopicArn(v string)`

SetTopicArn sets TopicArn field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



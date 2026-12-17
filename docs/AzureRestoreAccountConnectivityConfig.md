# AzureRestoreAccountConnectivityConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VnetConfigurations** | Pointer to [**[]AzureVnetConnectivityConfig**](AzureVnetConnectivityConfig.md) | VNETs to configure. | [optional] 

## Methods

### NewAzureRestoreAccountConnectivityConfig

`func NewAzureRestoreAccountConnectivityConfig() *AzureRestoreAccountConnectivityConfig`

NewAzureRestoreAccountConnectivityConfig instantiates a new AzureRestoreAccountConnectivityConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureRestoreAccountConnectivityConfigWithDefaults

`func NewAzureRestoreAccountConnectivityConfigWithDefaults() *AzureRestoreAccountConnectivityConfig`

NewAzureRestoreAccountConnectivityConfigWithDefaults instantiates a new AzureRestoreAccountConnectivityConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVnetConfigurations

`func (o *AzureRestoreAccountConnectivityConfig) GetVnetConfigurations() []AzureVnetConnectivityConfig`

GetVnetConfigurations returns the VnetConfigurations field if non-nil, zero value otherwise.

### GetVnetConfigurationsOk

`func (o *AzureRestoreAccountConnectivityConfig) GetVnetConfigurationsOk() (*[]AzureVnetConnectivityConfig, bool)`

GetVnetConfigurationsOk returns a tuple with the VnetConfigurations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVnetConfigurations

`func (o *AzureRestoreAccountConnectivityConfig) SetVnetConfigurations(v []AzureVnetConnectivityConfig)`

SetVnetConfigurations sets VnetConfigurations field to given value.

### HasVnetConfigurations

`func (o *AzureRestoreAccountConnectivityConfig) HasVnetConfigurations() bool`

HasVnetConfigurations returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



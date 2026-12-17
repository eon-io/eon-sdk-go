# ProviderRestoreAccountConnectivityConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Aws** | Pointer to [**NullableAwsRestoreAccountConnectivityConfig**](AwsRestoreAccountConnectivityConfig.md) |  | [optional] 
**Gcp** | Pointer to [**NullableGcpRestoreAccountConnectivityConfig**](GcpRestoreAccountConnectivityConfig.md) |  | [optional] 
**Azure** | Pointer to [**NullableAzureRestoreAccountConnectivityConfig**](AzureRestoreAccountConnectivityConfig.md) |  | [optional] 

## Methods

### NewProviderRestoreAccountConnectivityConfig

`func NewProviderRestoreAccountConnectivityConfig() *ProviderRestoreAccountConnectivityConfig`

NewProviderRestoreAccountConnectivityConfig instantiates a new ProviderRestoreAccountConnectivityConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewProviderRestoreAccountConnectivityConfigWithDefaults

`func NewProviderRestoreAccountConnectivityConfigWithDefaults() *ProviderRestoreAccountConnectivityConfig`

NewProviderRestoreAccountConnectivityConfigWithDefaults instantiates a new ProviderRestoreAccountConnectivityConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAws

`func (o *ProviderRestoreAccountConnectivityConfig) GetAws() AwsRestoreAccountConnectivityConfig`

GetAws returns the Aws field if non-nil, zero value otherwise.

### GetAwsOk

`func (o *ProviderRestoreAccountConnectivityConfig) GetAwsOk() (*AwsRestoreAccountConnectivityConfig, bool)`

GetAwsOk returns a tuple with the Aws field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAws

`func (o *ProviderRestoreAccountConnectivityConfig) SetAws(v AwsRestoreAccountConnectivityConfig)`

SetAws sets Aws field to given value.

### HasAws

`func (o *ProviderRestoreAccountConnectivityConfig) HasAws() bool`

HasAws returns a boolean if a field has been set.

### SetAwsNil

`func (o *ProviderRestoreAccountConnectivityConfig) SetAwsNil(b bool)`

 SetAwsNil sets the value for Aws to be an explicit nil

### UnsetAws
`func (o *ProviderRestoreAccountConnectivityConfig) UnsetAws()`

UnsetAws ensures that no value is present for Aws, not even an explicit nil
### GetGcp

`func (o *ProviderRestoreAccountConnectivityConfig) GetGcp() GcpRestoreAccountConnectivityConfig`

GetGcp returns the Gcp field if non-nil, zero value otherwise.

### GetGcpOk

`func (o *ProviderRestoreAccountConnectivityConfig) GetGcpOk() (*GcpRestoreAccountConnectivityConfig, bool)`

GetGcpOk returns a tuple with the Gcp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGcp

`func (o *ProviderRestoreAccountConnectivityConfig) SetGcp(v GcpRestoreAccountConnectivityConfig)`

SetGcp sets Gcp field to given value.

### HasGcp

`func (o *ProviderRestoreAccountConnectivityConfig) HasGcp() bool`

HasGcp returns a boolean if a field has been set.

### SetGcpNil

`func (o *ProviderRestoreAccountConnectivityConfig) SetGcpNil(b bool)`

 SetGcpNil sets the value for Gcp to be an explicit nil

### UnsetGcp
`func (o *ProviderRestoreAccountConnectivityConfig) UnsetGcp()`

UnsetGcp ensures that no value is present for Gcp, not even an explicit nil
### GetAzure

`func (o *ProviderRestoreAccountConnectivityConfig) GetAzure() AzureRestoreAccountConnectivityConfig`

GetAzure returns the Azure field if non-nil, zero value otherwise.

### GetAzureOk

`func (o *ProviderRestoreAccountConnectivityConfig) GetAzureOk() (*AzureRestoreAccountConnectivityConfig, bool)`

GetAzureOk returns a tuple with the Azure field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAzure

`func (o *ProviderRestoreAccountConnectivityConfig) SetAzure(v AzureRestoreAccountConnectivityConfig)`

SetAzure sets Azure field to given value.

### HasAzure

`func (o *ProviderRestoreAccountConnectivityConfig) HasAzure() bool`

HasAzure returns a boolean if a field has been set.

### SetAzureNil

`func (o *ProviderRestoreAccountConnectivityConfig) SetAzureNil(b bool)`

 SetAzureNil sets the value for Azure to be an explicit nil

### UnsetAzure
`func (o *ProviderRestoreAccountConnectivityConfig) UnsetAzure()`

UnsetAzure ensures that no value is present for Azure, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



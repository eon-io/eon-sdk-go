# AzureVnetConnectivityConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Region** | **string** | Azure region. | 
**VnetName** | **string** | VNET resource name (not the full ARM resource ID). | 
**ResourceGroup** | **string** | Resource group containing the VNET. | 
**SubnetNames** | Pointer to **[]string** | Names of the subnets within the VNET that Eon may use for restore nodes. Can be empty for a configuration saved before subnets were required.  | [optional] 

## Methods

### NewAzureVnetConnectivityConfig

`func NewAzureVnetConnectivityConfig(region string, vnetName string, resourceGroup string, ) *AzureVnetConnectivityConfig`

NewAzureVnetConnectivityConfig instantiates a new AzureVnetConnectivityConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureVnetConnectivityConfigWithDefaults

`func NewAzureVnetConnectivityConfigWithDefaults() *AzureVnetConnectivityConfig`

NewAzureVnetConnectivityConfigWithDefaults instantiates a new AzureVnetConnectivityConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRegion

`func (o *AzureVnetConnectivityConfig) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *AzureVnetConnectivityConfig) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *AzureVnetConnectivityConfig) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetVnetName

`func (o *AzureVnetConnectivityConfig) GetVnetName() string`

GetVnetName returns the VnetName field if non-nil, zero value otherwise.

### GetVnetNameOk

`func (o *AzureVnetConnectivityConfig) GetVnetNameOk() (*string, bool)`

GetVnetNameOk returns a tuple with the VnetName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVnetName

`func (o *AzureVnetConnectivityConfig) SetVnetName(v string)`

SetVnetName sets VnetName field to given value.


### GetResourceGroup

`func (o *AzureVnetConnectivityConfig) GetResourceGroup() string`

GetResourceGroup returns the ResourceGroup field if non-nil, zero value otherwise.

### GetResourceGroupOk

`func (o *AzureVnetConnectivityConfig) GetResourceGroupOk() (*string, bool)`

GetResourceGroupOk returns a tuple with the ResourceGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceGroup

`func (o *AzureVnetConnectivityConfig) SetResourceGroup(v string)`

SetResourceGroup sets ResourceGroup field to given value.


### GetSubnetNames

`func (o *AzureVnetConnectivityConfig) GetSubnetNames() []string`

GetSubnetNames returns the SubnetNames field if non-nil, zero value otherwise.

### GetSubnetNamesOk

`func (o *AzureVnetConnectivityConfig) GetSubnetNamesOk() (*[]string, bool)`

GetSubnetNamesOk returns a tuple with the SubnetNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnetNames

`func (o *AzureVnetConnectivityConfig) SetSubnetNames(v []string)`

SetSubnetNames sets SubnetNames field to given value.

### HasSubnetNames

`func (o *AzureVnetConnectivityConfig) HasSubnetNames() bool`

HasSubnetNames returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



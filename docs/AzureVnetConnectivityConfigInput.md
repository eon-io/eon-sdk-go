# AzureVnetConnectivityConfigInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Region** | **string** | Azure region. | 
**VnetName** | **string** | VNET resource name (not the full ARM resource ID). | 
**ResourceGroup** | **string** | Resource group containing the VNET. | 
**SubnetNames** | **[]string** | Names of the subnets within the VNET that Eon may use for restore nodes. At least one is required. Subnets must not be delegated to an Azure service, because restore nodes are VMs and Azure doesn&#39;t allow a VM&#39;s network interface in a delegated subnet.  | 

## Methods

### NewAzureVnetConnectivityConfigInput

`func NewAzureVnetConnectivityConfigInput(region string, vnetName string, resourceGroup string, subnetNames []string, ) *AzureVnetConnectivityConfigInput`

NewAzureVnetConnectivityConfigInput instantiates a new AzureVnetConnectivityConfigInput object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAzureVnetConnectivityConfigInputWithDefaults

`func NewAzureVnetConnectivityConfigInputWithDefaults() *AzureVnetConnectivityConfigInput`

NewAzureVnetConnectivityConfigInputWithDefaults instantiates a new AzureVnetConnectivityConfigInput object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRegion

`func (o *AzureVnetConnectivityConfigInput) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *AzureVnetConnectivityConfigInput) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *AzureVnetConnectivityConfigInput) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetVnetName

`func (o *AzureVnetConnectivityConfigInput) GetVnetName() string`

GetVnetName returns the VnetName field if non-nil, zero value otherwise.

### GetVnetNameOk

`func (o *AzureVnetConnectivityConfigInput) GetVnetNameOk() (*string, bool)`

GetVnetNameOk returns a tuple with the VnetName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVnetName

`func (o *AzureVnetConnectivityConfigInput) SetVnetName(v string)`

SetVnetName sets VnetName field to given value.


### GetResourceGroup

`func (o *AzureVnetConnectivityConfigInput) GetResourceGroup() string`

GetResourceGroup returns the ResourceGroup field if non-nil, zero value otherwise.

### GetResourceGroupOk

`func (o *AzureVnetConnectivityConfigInput) GetResourceGroupOk() (*string, bool)`

GetResourceGroupOk returns a tuple with the ResourceGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResourceGroup

`func (o *AzureVnetConnectivityConfigInput) SetResourceGroup(v string)`

SetResourceGroup sets ResourceGroup field to given value.


### GetSubnetNames

`func (o *AzureVnetConnectivityConfigInput) GetSubnetNames() []string`

GetSubnetNames returns the SubnetNames field if non-nil, zero value otherwise.

### GetSubnetNamesOk

`func (o *AzureVnetConnectivityConfigInput) GetSubnetNamesOk() (*[]string, bool)`

GetSubnetNamesOk returns a tuple with the SubnetNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnetNames

`func (o *AzureVnetConnectivityConfigInput) SetSubnetNames(v []string)`

SetSubnetNames sets SubnetNames field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# AwsEc2InstanceRestoreTarget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Region** | **string** | Region to restore the instance to. | 
**InstanceType** | Pointer to **string** | Instance type to use for the restored instance. Required for an instance restore. | [optional] 
**SubnetId** | Pointer to **string** | Subnet ID to associate with the restored instance. Required for an instance restore. | [optional] 
**SecurityGroupIds** | Pointer to **[]string** | List of security group IDs to associate with the restored instance. | [optional] 
**PrivateIpAddress** | Pointer to **string** | Primary private IPv4 address for the restored instance. Must fall within the selected subnet&#39;s CIDR range. Omit to let AWS auto-assign an address.  | [optional] 
**RestoreServerNetworkParams** | Pointer to [**AwsRestoreServerNetworkParams**](AwsRestoreServerNetworkParams.md) |  | [optional] 
**Tags** | Pointer to **map[string]string** | Tags to apply to the restored instance as key-value pairs, where key and value are both strings.  **Example:** &#x60;{\&quot;eon_api_restore\&quot;: \&quot;true\&quot;}&#x60;  | [optional] 
**VolumeRestoreParameters** | [**[]RestoreInstanceVolumeInput**](RestoreInstanceVolumeInput.md) | Volumes to restore and attach to the restored instance. Each item in the list corresponds to a volume to be restored, where &#x60;providerVolumeId&#x60; matches the volume&#39;s ID at the time of the snapshot. The root volume must be present in the list.  | 
**StartInstanceAfterRestore** | Pointer to **bool** | Whether to start the EC2 instance after restoring it. If set to &#x60;false&#x60;, the instance remains in a stopped state.  | [optional] [default to true]

## Methods

### NewAwsEc2InstanceRestoreTarget

`func NewAwsEc2InstanceRestoreTarget(region string, volumeRestoreParameters []RestoreInstanceVolumeInput, ) *AwsEc2InstanceRestoreTarget`

NewAwsEc2InstanceRestoreTarget instantiates a new AwsEc2InstanceRestoreTarget object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAwsEc2InstanceRestoreTargetWithDefaults

`func NewAwsEc2InstanceRestoreTargetWithDefaults() *AwsEc2InstanceRestoreTarget`

NewAwsEc2InstanceRestoreTargetWithDefaults instantiates a new AwsEc2InstanceRestoreTarget object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRegion

`func (o *AwsEc2InstanceRestoreTarget) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *AwsEc2InstanceRestoreTarget) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *AwsEc2InstanceRestoreTarget) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetInstanceType

`func (o *AwsEc2InstanceRestoreTarget) GetInstanceType() string`

GetInstanceType returns the InstanceType field if non-nil, zero value otherwise.

### GetInstanceTypeOk

`func (o *AwsEc2InstanceRestoreTarget) GetInstanceTypeOk() (*string, bool)`

GetInstanceTypeOk returns a tuple with the InstanceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstanceType

`func (o *AwsEc2InstanceRestoreTarget) SetInstanceType(v string)`

SetInstanceType sets InstanceType field to given value.

### HasInstanceType

`func (o *AwsEc2InstanceRestoreTarget) HasInstanceType() bool`

HasInstanceType returns a boolean if a field has been set.

### GetSubnetId

`func (o *AwsEc2InstanceRestoreTarget) GetSubnetId() string`

GetSubnetId returns the SubnetId field if non-nil, zero value otherwise.

### GetSubnetIdOk

`func (o *AwsEc2InstanceRestoreTarget) GetSubnetIdOk() (*string, bool)`

GetSubnetIdOk returns a tuple with the SubnetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubnetId

`func (o *AwsEc2InstanceRestoreTarget) SetSubnetId(v string)`

SetSubnetId sets SubnetId field to given value.

### HasSubnetId

`func (o *AwsEc2InstanceRestoreTarget) HasSubnetId() bool`

HasSubnetId returns a boolean if a field has been set.

### GetSecurityGroupIds

`func (o *AwsEc2InstanceRestoreTarget) GetSecurityGroupIds() []string`

GetSecurityGroupIds returns the SecurityGroupIds field if non-nil, zero value otherwise.

### GetSecurityGroupIdsOk

`func (o *AwsEc2InstanceRestoreTarget) GetSecurityGroupIdsOk() (*[]string, bool)`

GetSecurityGroupIdsOk returns a tuple with the SecurityGroupIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecurityGroupIds

`func (o *AwsEc2InstanceRestoreTarget) SetSecurityGroupIds(v []string)`

SetSecurityGroupIds sets SecurityGroupIds field to given value.

### HasSecurityGroupIds

`func (o *AwsEc2InstanceRestoreTarget) HasSecurityGroupIds() bool`

HasSecurityGroupIds returns a boolean if a field has been set.

### GetPrivateIpAddress

`func (o *AwsEc2InstanceRestoreTarget) GetPrivateIpAddress() string`

GetPrivateIpAddress returns the PrivateIpAddress field if non-nil, zero value otherwise.

### GetPrivateIpAddressOk

`func (o *AwsEc2InstanceRestoreTarget) GetPrivateIpAddressOk() (*string, bool)`

GetPrivateIpAddressOk returns a tuple with the PrivateIpAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrivateIpAddress

`func (o *AwsEc2InstanceRestoreTarget) SetPrivateIpAddress(v string)`

SetPrivateIpAddress sets PrivateIpAddress field to given value.

### HasPrivateIpAddress

`func (o *AwsEc2InstanceRestoreTarget) HasPrivateIpAddress() bool`

HasPrivateIpAddress returns a boolean if a field has been set.

### GetRestoreServerNetworkParams

`func (o *AwsEc2InstanceRestoreTarget) GetRestoreServerNetworkParams() AwsRestoreServerNetworkParams`

GetRestoreServerNetworkParams returns the RestoreServerNetworkParams field if non-nil, zero value otherwise.

### GetRestoreServerNetworkParamsOk

`func (o *AwsEc2InstanceRestoreTarget) GetRestoreServerNetworkParamsOk() (*AwsRestoreServerNetworkParams, bool)`

GetRestoreServerNetworkParamsOk returns a tuple with the RestoreServerNetworkParams field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRestoreServerNetworkParams

`func (o *AwsEc2InstanceRestoreTarget) SetRestoreServerNetworkParams(v AwsRestoreServerNetworkParams)`

SetRestoreServerNetworkParams sets RestoreServerNetworkParams field to given value.

### HasRestoreServerNetworkParams

`func (o *AwsEc2InstanceRestoreTarget) HasRestoreServerNetworkParams() bool`

HasRestoreServerNetworkParams returns a boolean if a field has been set.

### GetTags

`func (o *AwsEc2InstanceRestoreTarget) GetTags() map[string]string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *AwsEc2InstanceRestoreTarget) GetTagsOk() (*map[string]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *AwsEc2InstanceRestoreTarget) SetTags(v map[string]string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *AwsEc2InstanceRestoreTarget) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetVolumeRestoreParameters

`func (o *AwsEc2InstanceRestoreTarget) GetVolumeRestoreParameters() []RestoreInstanceVolumeInput`

GetVolumeRestoreParameters returns the VolumeRestoreParameters field if non-nil, zero value otherwise.

### GetVolumeRestoreParametersOk

`func (o *AwsEc2InstanceRestoreTarget) GetVolumeRestoreParametersOk() (*[]RestoreInstanceVolumeInput, bool)`

GetVolumeRestoreParametersOk returns a tuple with the VolumeRestoreParameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVolumeRestoreParameters

`func (o *AwsEc2InstanceRestoreTarget) SetVolumeRestoreParameters(v []RestoreInstanceVolumeInput)`

SetVolumeRestoreParameters sets VolumeRestoreParameters field to given value.


### GetStartInstanceAfterRestore

`func (o *AwsEc2InstanceRestoreTarget) GetStartInstanceAfterRestore() bool`

GetStartInstanceAfterRestore returns the StartInstanceAfterRestore field if non-nil, zero value otherwise.

### GetStartInstanceAfterRestoreOk

`func (o *AwsEc2InstanceRestoreTarget) GetStartInstanceAfterRestoreOk() (*bool, bool)`

GetStartInstanceAfterRestoreOk returns a tuple with the StartInstanceAfterRestore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartInstanceAfterRestore

`func (o *AwsEc2InstanceRestoreTarget) SetStartInstanceAfterRestore(v bool)`

SetStartInstanceAfterRestore sets StartInstanceAfterRestore field to given value.

### HasStartInstanceAfterRestore

`func (o *AwsEc2InstanceRestoreTarget) HasStartInstanceAfterRestore() bool`

HasStartInstanceAfterRestore returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



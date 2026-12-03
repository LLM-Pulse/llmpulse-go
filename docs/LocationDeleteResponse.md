# LocationDeleteResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int32** |  | 
**Deleted** | **bool** |  | 
**Id** | **int32** |  | 
**Label** | **string** |  | 
**DeletedPromptsCount** | **int32** | Number of prompts deleted alongside the location (0 unless delete_prompts&#x3D;true) | 
**RequestId** | **string** |  | 

## Methods

### NewLocationDeleteResponse

`func NewLocationDeleteResponse(projectId int32, deleted bool, id int32, label string, deletedPromptsCount int32, requestId string, ) *LocationDeleteResponse`

NewLocationDeleteResponse instantiates a new LocationDeleteResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLocationDeleteResponseWithDefaults

`func NewLocationDeleteResponseWithDefaults() *LocationDeleteResponse`

NewLocationDeleteResponseWithDefaults instantiates a new LocationDeleteResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *LocationDeleteResponse) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *LocationDeleteResponse) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *LocationDeleteResponse) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetDeleted

`func (o *LocationDeleteResponse) GetDeleted() bool`

GetDeleted returns the Deleted field if non-nil, zero value otherwise.

### GetDeletedOk

`func (o *LocationDeleteResponse) GetDeletedOk() (*bool, bool)`

GetDeletedOk returns a tuple with the Deleted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeleted

`func (o *LocationDeleteResponse) SetDeleted(v bool)`

SetDeleted sets Deleted field to given value.


### GetId

`func (o *LocationDeleteResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *LocationDeleteResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *LocationDeleteResponse) SetId(v int32)`

SetId sets Id field to given value.


### GetLabel

`func (o *LocationDeleteResponse) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *LocationDeleteResponse) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *LocationDeleteResponse) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetDeletedPromptsCount

`func (o *LocationDeleteResponse) GetDeletedPromptsCount() int32`

GetDeletedPromptsCount returns the DeletedPromptsCount field if non-nil, zero value otherwise.

### GetDeletedPromptsCountOk

`func (o *LocationDeleteResponse) GetDeletedPromptsCountOk() (*int32, bool)`

GetDeletedPromptsCountOk returns a tuple with the DeletedPromptsCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedPromptsCount

`func (o *LocationDeleteResponse) SetDeletedPromptsCount(v int32)`

SetDeletedPromptsCount sets DeletedPromptsCount field to given value.


### GetRequestId

`func (o *LocationDeleteResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *LocationDeleteResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *LocationDeleteResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



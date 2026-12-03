# FactCheckFindingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int32** |  | 
**Enabled** | **bool** | Fact Check is on for the project. When false data is empty. | 
**From** | Pointer to **string** |  | [optional] 
**To** | Pointer to **string** |  | [optional] 
**Filters** | Pointer to [**FactCheckFindingsResponseFilters**](FactCheckFindingsResponseFilters.md) |  | [optional] 
**Page** | Pointer to **int32** |  | [optional] 
**PerPage** | Pointer to **int32** |  | [optional] 
**Total** | **int32** |  | 
**Data** | [**[]FactCheckFindingsResponseDataInner**](FactCheckFindingsResponseDataInner.md) |  | 
**RequestId** | Pointer to **string** |  | [optional] 

## Methods

### NewFactCheckFindingsResponse

`func NewFactCheckFindingsResponse(projectId int32, enabled bool, total int32, data []FactCheckFindingsResponseDataInner, ) *FactCheckFindingsResponse`

NewFactCheckFindingsResponse instantiates a new FactCheckFindingsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckFindingsResponseWithDefaults

`func NewFactCheckFindingsResponseWithDefaults() *FactCheckFindingsResponse`

NewFactCheckFindingsResponseWithDefaults instantiates a new FactCheckFindingsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *FactCheckFindingsResponse) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *FactCheckFindingsResponse) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *FactCheckFindingsResponse) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetEnabled

`func (o *FactCheckFindingsResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *FactCheckFindingsResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *FactCheckFindingsResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetFrom

`func (o *FactCheckFindingsResponse) GetFrom() string`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *FactCheckFindingsResponse) GetFromOk() (*string, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *FactCheckFindingsResponse) SetFrom(v string)`

SetFrom sets From field to given value.

### HasFrom

`func (o *FactCheckFindingsResponse) HasFrom() bool`

HasFrom returns a boolean if a field has been set.

### GetTo

`func (o *FactCheckFindingsResponse) GetTo() string`

GetTo returns the To field if non-nil, zero value otherwise.

### GetToOk

`func (o *FactCheckFindingsResponse) GetToOk() (*string, bool)`

GetToOk returns a tuple with the To field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTo

`func (o *FactCheckFindingsResponse) SetTo(v string)`

SetTo sets To field to given value.

### HasTo

`func (o *FactCheckFindingsResponse) HasTo() bool`

HasTo returns a boolean if a field has been set.

### GetFilters

`func (o *FactCheckFindingsResponse) GetFilters() FactCheckFindingsResponseFilters`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *FactCheckFindingsResponse) GetFiltersOk() (*FactCheckFindingsResponseFilters, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *FactCheckFindingsResponse) SetFilters(v FactCheckFindingsResponseFilters)`

SetFilters sets Filters field to given value.

### HasFilters

`func (o *FactCheckFindingsResponse) HasFilters() bool`

HasFilters returns a boolean if a field has been set.

### GetPage

`func (o *FactCheckFindingsResponse) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *FactCheckFindingsResponse) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *FactCheckFindingsResponse) SetPage(v int32)`

SetPage sets Page field to given value.

### HasPage

`func (o *FactCheckFindingsResponse) HasPage() bool`

HasPage returns a boolean if a field has been set.

### GetPerPage

`func (o *FactCheckFindingsResponse) GetPerPage() int32`

GetPerPage returns the PerPage field if non-nil, zero value otherwise.

### GetPerPageOk

`func (o *FactCheckFindingsResponse) GetPerPageOk() (*int32, bool)`

GetPerPageOk returns a tuple with the PerPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPerPage

`func (o *FactCheckFindingsResponse) SetPerPage(v int32)`

SetPerPage sets PerPage field to given value.

### HasPerPage

`func (o *FactCheckFindingsResponse) HasPerPage() bool`

HasPerPage returns a boolean if a field has been set.

### GetTotal

`func (o *FactCheckFindingsResponse) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *FactCheckFindingsResponse) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *FactCheckFindingsResponse) SetTotal(v int32)`

SetTotal sets Total field to given value.


### GetData

`func (o *FactCheckFindingsResponse) GetData() []FactCheckFindingsResponseDataInner`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *FactCheckFindingsResponse) GetDataOk() (*[]FactCheckFindingsResponseDataInner, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *FactCheckFindingsResponse) SetData(v []FactCheckFindingsResponseDataInner)`

SetData sets Data field to given value.


### GetRequestId

`func (o *FactCheckFindingsResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *FactCheckFindingsResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *FactCheckFindingsResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *FactCheckFindingsResponse) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



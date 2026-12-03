# FactCheckFactsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int32** |  | 
**Enabled** | **bool** | Fact Check is on for the project. When false data is empty. | 
**FactSheet** | Pointer to [**NullableFactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**Filters** | Pointer to [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional] 
**MaxFacts** | Pointer to **int32** | The most facts that can be active at once | [optional] 
**FactsStatus** | Pointer to **NullableString** | idle, building, ready or failed, as in GET /fact_check/summary; null while Fact Check is off and for a fact sheet | [optional] 
**FactsRefreshedAt** | Pointer to **NullableTime** |  | [optional] 
**Total** | **int32** |  | 
**Data** | [**[]FactCheckFact**](FactCheckFact.md) |  | 
**RequestId** | Pointer to **string** |  | [optional] 

## Methods

### NewFactCheckFactsResponse

`func NewFactCheckFactsResponse(projectId int32, enabled bool, total int32, data []FactCheckFact, ) *FactCheckFactsResponse`

NewFactCheckFactsResponse instantiates a new FactCheckFactsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckFactsResponseWithDefaults

`func NewFactCheckFactsResponseWithDefaults() *FactCheckFactsResponse`

NewFactCheckFactsResponseWithDefaults instantiates a new FactCheckFactsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *FactCheckFactsResponse) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *FactCheckFactsResponse) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *FactCheckFactsResponse) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetEnabled

`func (o *FactCheckFactsResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *FactCheckFactsResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *FactCheckFactsResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetFactSheet

`func (o *FactCheckFactsResponse) GetFactSheet() FactCheckSheetRef`

GetFactSheet returns the FactSheet field if non-nil, zero value otherwise.

### GetFactSheetOk

`func (o *FactCheckFactsResponse) GetFactSheetOk() (*FactCheckSheetRef, bool)`

GetFactSheetOk returns a tuple with the FactSheet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFactSheet

`func (o *FactCheckFactsResponse) SetFactSheet(v FactCheckSheetRef)`

SetFactSheet sets FactSheet field to given value.

### HasFactSheet

`func (o *FactCheckFactsResponse) HasFactSheet() bool`

HasFactSheet returns a boolean if a field has been set.

### SetFactSheetNil

`func (o *FactCheckFactsResponse) SetFactSheetNil(b bool)`

 SetFactSheetNil sets the value for FactSheet to be an explicit nil

### UnsetFactSheet
`func (o *FactCheckFactsResponse) UnsetFactSheet()`

UnsetFactSheet ensures that no value is present for FactSheet, not even an explicit nil
### GetFilters

`func (o *FactCheckFactsResponse) GetFilters() FactCheckFactsResponseFilters`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *FactCheckFactsResponse) GetFiltersOk() (*FactCheckFactsResponseFilters, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *FactCheckFactsResponse) SetFilters(v FactCheckFactsResponseFilters)`

SetFilters sets Filters field to given value.

### HasFilters

`func (o *FactCheckFactsResponse) HasFilters() bool`

HasFilters returns a boolean if a field has been set.

### GetMaxFacts

`func (o *FactCheckFactsResponse) GetMaxFacts() int32`

GetMaxFacts returns the MaxFacts field if non-nil, zero value otherwise.

### GetMaxFactsOk

`func (o *FactCheckFactsResponse) GetMaxFactsOk() (*int32, bool)`

GetMaxFactsOk returns a tuple with the MaxFacts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxFacts

`func (o *FactCheckFactsResponse) SetMaxFacts(v int32)`

SetMaxFacts sets MaxFacts field to given value.

### HasMaxFacts

`func (o *FactCheckFactsResponse) HasMaxFacts() bool`

HasMaxFacts returns a boolean if a field has been set.

### GetFactsStatus

`func (o *FactCheckFactsResponse) GetFactsStatus() string`

GetFactsStatus returns the FactsStatus field if non-nil, zero value otherwise.

### GetFactsStatusOk

`func (o *FactCheckFactsResponse) GetFactsStatusOk() (*string, bool)`

GetFactsStatusOk returns a tuple with the FactsStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFactsStatus

`func (o *FactCheckFactsResponse) SetFactsStatus(v string)`

SetFactsStatus sets FactsStatus field to given value.

### HasFactsStatus

`func (o *FactCheckFactsResponse) HasFactsStatus() bool`

HasFactsStatus returns a boolean if a field has been set.

### SetFactsStatusNil

`func (o *FactCheckFactsResponse) SetFactsStatusNil(b bool)`

 SetFactsStatusNil sets the value for FactsStatus to be an explicit nil

### UnsetFactsStatus
`func (o *FactCheckFactsResponse) UnsetFactsStatus()`

UnsetFactsStatus ensures that no value is present for FactsStatus, not even an explicit nil
### GetFactsRefreshedAt

`func (o *FactCheckFactsResponse) GetFactsRefreshedAt() time.Time`

GetFactsRefreshedAt returns the FactsRefreshedAt field if non-nil, zero value otherwise.

### GetFactsRefreshedAtOk

`func (o *FactCheckFactsResponse) GetFactsRefreshedAtOk() (*time.Time, bool)`

GetFactsRefreshedAtOk returns a tuple with the FactsRefreshedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFactsRefreshedAt

`func (o *FactCheckFactsResponse) SetFactsRefreshedAt(v time.Time)`

SetFactsRefreshedAt sets FactsRefreshedAt field to given value.

### HasFactsRefreshedAt

`func (o *FactCheckFactsResponse) HasFactsRefreshedAt() bool`

HasFactsRefreshedAt returns a boolean if a field has been set.

### SetFactsRefreshedAtNil

`func (o *FactCheckFactsResponse) SetFactsRefreshedAtNil(b bool)`

 SetFactsRefreshedAtNil sets the value for FactsRefreshedAt to be an explicit nil

### UnsetFactsRefreshedAt
`func (o *FactCheckFactsResponse) UnsetFactsRefreshedAt()`

UnsetFactsRefreshedAt ensures that no value is present for FactsRefreshedAt, not even an explicit nil
### GetTotal

`func (o *FactCheckFactsResponse) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *FactCheckFactsResponse) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *FactCheckFactsResponse) SetTotal(v int32)`

SetTotal sets Total field to given value.


### GetData

`func (o *FactCheckFactsResponse) GetData() []FactCheckFact`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *FactCheckFactsResponse) GetDataOk() (*[]FactCheckFact, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *FactCheckFactsResponse) SetData(v []FactCheckFact)`

SetData sets Data field to given value.


### GetRequestId

`func (o *FactCheckFactsResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *FactCheckFactsResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *FactCheckFactsResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *FactCheckFactsResponse) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



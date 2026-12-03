# FactCheckSheetsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int32** |  | 
**Enabled** | **bool** | Fact Check is on for the project. When false data is empty. | 
**Filters** | Pointer to [**FactCheckFactsResponseFilters**](FactCheckFactsResponseFilters.md) |  | [optional] 
**Page** | Pointer to **int32** |  | [optional] 
**PerPage** | Pointer to **int32** |  | [optional] 
**Total** | **int32** |  | 
**Data** | [**[]FactCheckSheet**](FactCheckSheet.md) |  | 
**RequestId** | Pointer to **string** |  | [optional] 

## Methods

### NewFactCheckSheetsResponse

`func NewFactCheckSheetsResponse(projectId int32, enabled bool, total int32, data []FactCheckSheet, ) *FactCheckSheetsResponse`

NewFactCheckSheetsResponse instantiates a new FactCheckSheetsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckSheetsResponseWithDefaults

`func NewFactCheckSheetsResponseWithDefaults() *FactCheckSheetsResponse`

NewFactCheckSheetsResponseWithDefaults instantiates a new FactCheckSheetsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *FactCheckSheetsResponse) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *FactCheckSheetsResponse) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *FactCheckSheetsResponse) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetEnabled

`func (o *FactCheckSheetsResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *FactCheckSheetsResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *FactCheckSheetsResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetFilters

`func (o *FactCheckSheetsResponse) GetFilters() FactCheckFactsResponseFilters`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *FactCheckSheetsResponse) GetFiltersOk() (*FactCheckFactsResponseFilters, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *FactCheckSheetsResponse) SetFilters(v FactCheckFactsResponseFilters)`

SetFilters sets Filters field to given value.

### HasFilters

`func (o *FactCheckSheetsResponse) HasFilters() bool`

HasFilters returns a boolean if a field has been set.

### GetPage

`func (o *FactCheckSheetsResponse) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *FactCheckSheetsResponse) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *FactCheckSheetsResponse) SetPage(v int32)`

SetPage sets Page field to given value.

### HasPage

`func (o *FactCheckSheetsResponse) HasPage() bool`

HasPage returns a boolean if a field has been set.

### GetPerPage

`func (o *FactCheckSheetsResponse) GetPerPage() int32`

GetPerPage returns the PerPage field if non-nil, zero value otherwise.

### GetPerPageOk

`func (o *FactCheckSheetsResponse) GetPerPageOk() (*int32, bool)`

GetPerPageOk returns a tuple with the PerPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPerPage

`func (o *FactCheckSheetsResponse) SetPerPage(v int32)`

SetPerPage sets PerPage field to given value.

### HasPerPage

`func (o *FactCheckSheetsResponse) HasPerPage() bool`

HasPerPage returns a boolean if a field has been set.

### GetTotal

`func (o *FactCheckSheetsResponse) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *FactCheckSheetsResponse) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *FactCheckSheetsResponse) SetTotal(v int32)`

SetTotal sets Total field to given value.


### GetData

`func (o *FactCheckSheetsResponse) GetData() []FactCheckSheet`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *FactCheckSheetsResponse) GetDataOk() (*[]FactCheckSheet, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *FactCheckSheetsResponse) SetData(v []FactCheckSheet)`

SetData sets Data field to given value.


### GetRequestId

`func (o *FactCheckSheetsResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *FactCheckSheetsResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *FactCheckSheetsResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *FactCheckSheetsResponse) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



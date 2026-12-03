# LocationMetricsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | Pointer to **int32** |  | [optional] 
**From** | Pointer to **time.Time** |  | [optional] 
**To** | Pointer to **time.Time** |  | [optional] 
**Filters** | Pointer to [**MetricsFiltersEcho**](MetricsFiltersEcho.md) |  | [optional] 
**Kpis** | Pointer to [**LocationMetricsKpis**](LocationMetricsKpis.md) |  | [optional] 
**Data** | Pointer to [**[]LocationMetricsItem**](LocationMetricsItem.md) |  | [optional] 
**RequestId** | Pointer to **string** |  | [optional] 

## Methods

### NewLocationMetricsResponse

`func NewLocationMetricsResponse() *LocationMetricsResponse`

NewLocationMetricsResponse instantiates a new LocationMetricsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLocationMetricsResponseWithDefaults

`func NewLocationMetricsResponseWithDefaults() *LocationMetricsResponse`

NewLocationMetricsResponseWithDefaults instantiates a new LocationMetricsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *LocationMetricsResponse) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *LocationMetricsResponse) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *LocationMetricsResponse) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *LocationMetricsResponse) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetFrom

`func (o *LocationMetricsResponse) GetFrom() time.Time`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *LocationMetricsResponse) GetFromOk() (*time.Time, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *LocationMetricsResponse) SetFrom(v time.Time)`

SetFrom sets From field to given value.

### HasFrom

`func (o *LocationMetricsResponse) HasFrom() bool`

HasFrom returns a boolean if a field has been set.

### GetTo

`func (o *LocationMetricsResponse) GetTo() time.Time`

GetTo returns the To field if non-nil, zero value otherwise.

### GetToOk

`func (o *LocationMetricsResponse) GetToOk() (*time.Time, bool)`

GetToOk returns a tuple with the To field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTo

`func (o *LocationMetricsResponse) SetTo(v time.Time)`

SetTo sets To field to given value.

### HasTo

`func (o *LocationMetricsResponse) HasTo() bool`

HasTo returns a boolean if a field has been set.

### GetFilters

`func (o *LocationMetricsResponse) GetFilters() MetricsFiltersEcho`

GetFilters returns the Filters field if non-nil, zero value otherwise.

### GetFiltersOk

`func (o *LocationMetricsResponse) GetFiltersOk() (*MetricsFiltersEcho, bool)`

GetFiltersOk returns a tuple with the Filters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilters

`func (o *LocationMetricsResponse) SetFilters(v MetricsFiltersEcho)`

SetFilters sets Filters field to given value.

### HasFilters

`func (o *LocationMetricsResponse) HasFilters() bool`

HasFilters returns a boolean if a field has been set.

### GetKpis

`func (o *LocationMetricsResponse) GetKpis() LocationMetricsKpis`

GetKpis returns the Kpis field if non-nil, zero value otherwise.

### GetKpisOk

`func (o *LocationMetricsResponse) GetKpisOk() (*LocationMetricsKpis, bool)`

GetKpisOk returns a tuple with the Kpis field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKpis

`func (o *LocationMetricsResponse) SetKpis(v LocationMetricsKpis)`

SetKpis sets Kpis field to given value.

### HasKpis

`func (o *LocationMetricsResponse) HasKpis() bool`

HasKpis returns a boolean if a field has been set.

### GetData

`func (o *LocationMetricsResponse) GetData() []LocationMetricsItem`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *LocationMetricsResponse) GetDataOk() (*[]LocationMetricsItem, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *LocationMetricsResponse) SetData(v []LocationMetricsItem)`

SetData sets Data field to given value.

### HasData

`func (o *LocationMetricsResponse) HasData() bool`

HasData returns a boolean if a field has been set.

### GetRequestId

`func (o *LocationMetricsResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *LocationMetricsResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *LocationMetricsResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *LocationMetricsResponse) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



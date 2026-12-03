# LocationMetricsKpis

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LocationsTracked** | Pointer to **int32** |  | [optional] 
**CountryBaseline** | Pointer to **NullableFloat32** |  | [optional] 
**Strongest** | Pointer to [**NullableLocationMetricsKpiHighlight**](LocationMetricsKpiHighlight.md) |  | [optional] 
**Weakest** | Pointer to [**NullableLocationMetricsKpiHighlight**](LocationMetricsKpiHighlight.md) |  | [optional] 
**LeadingCount** | Pointer to **int32** |  | [optional] 
**LeadingTotal** | Pointer to **int32** |  | [optional] 

## Methods

### NewLocationMetricsKpis

`func NewLocationMetricsKpis() *LocationMetricsKpis`

NewLocationMetricsKpis instantiates a new LocationMetricsKpis object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLocationMetricsKpisWithDefaults

`func NewLocationMetricsKpisWithDefaults() *LocationMetricsKpis`

NewLocationMetricsKpisWithDefaults instantiates a new LocationMetricsKpis object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLocationsTracked

`func (o *LocationMetricsKpis) GetLocationsTracked() int32`

GetLocationsTracked returns the LocationsTracked field if non-nil, zero value otherwise.

### GetLocationsTrackedOk

`func (o *LocationMetricsKpis) GetLocationsTrackedOk() (*int32, bool)`

GetLocationsTrackedOk returns a tuple with the LocationsTracked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocationsTracked

`func (o *LocationMetricsKpis) SetLocationsTracked(v int32)`

SetLocationsTracked sets LocationsTracked field to given value.

### HasLocationsTracked

`func (o *LocationMetricsKpis) HasLocationsTracked() bool`

HasLocationsTracked returns a boolean if a field has been set.

### GetCountryBaseline

`func (o *LocationMetricsKpis) GetCountryBaseline() float32`

GetCountryBaseline returns the CountryBaseline field if non-nil, zero value otherwise.

### GetCountryBaselineOk

`func (o *LocationMetricsKpis) GetCountryBaselineOk() (*float32, bool)`

GetCountryBaselineOk returns a tuple with the CountryBaseline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryBaseline

`func (o *LocationMetricsKpis) SetCountryBaseline(v float32)`

SetCountryBaseline sets CountryBaseline field to given value.

### HasCountryBaseline

`func (o *LocationMetricsKpis) HasCountryBaseline() bool`

HasCountryBaseline returns a boolean if a field has been set.

### SetCountryBaselineNil

`func (o *LocationMetricsKpis) SetCountryBaselineNil(b bool)`

 SetCountryBaselineNil sets the value for CountryBaseline to be an explicit nil

### UnsetCountryBaseline
`func (o *LocationMetricsKpis) UnsetCountryBaseline()`

UnsetCountryBaseline ensures that no value is present for CountryBaseline, not even an explicit nil
### GetStrongest

`func (o *LocationMetricsKpis) GetStrongest() LocationMetricsKpiHighlight`

GetStrongest returns the Strongest field if non-nil, zero value otherwise.

### GetStrongestOk

`func (o *LocationMetricsKpis) GetStrongestOk() (*LocationMetricsKpiHighlight, bool)`

GetStrongestOk returns a tuple with the Strongest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStrongest

`func (o *LocationMetricsKpis) SetStrongest(v LocationMetricsKpiHighlight)`

SetStrongest sets Strongest field to given value.

### HasStrongest

`func (o *LocationMetricsKpis) HasStrongest() bool`

HasStrongest returns a boolean if a field has been set.

### SetStrongestNil

`func (o *LocationMetricsKpis) SetStrongestNil(b bool)`

 SetStrongestNil sets the value for Strongest to be an explicit nil

### UnsetStrongest
`func (o *LocationMetricsKpis) UnsetStrongest()`

UnsetStrongest ensures that no value is present for Strongest, not even an explicit nil
### GetWeakest

`func (o *LocationMetricsKpis) GetWeakest() LocationMetricsKpiHighlight`

GetWeakest returns the Weakest field if non-nil, zero value otherwise.

### GetWeakestOk

`func (o *LocationMetricsKpis) GetWeakestOk() (*LocationMetricsKpiHighlight, bool)`

GetWeakestOk returns a tuple with the Weakest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWeakest

`func (o *LocationMetricsKpis) SetWeakest(v LocationMetricsKpiHighlight)`

SetWeakest sets Weakest field to given value.

### HasWeakest

`func (o *LocationMetricsKpis) HasWeakest() bool`

HasWeakest returns a boolean if a field has been set.

### SetWeakestNil

`func (o *LocationMetricsKpis) SetWeakestNil(b bool)`

 SetWeakestNil sets the value for Weakest to be an explicit nil

### UnsetWeakest
`func (o *LocationMetricsKpis) UnsetWeakest()`

UnsetWeakest ensures that no value is present for Weakest, not even an explicit nil
### GetLeadingCount

`func (o *LocationMetricsKpis) GetLeadingCount() int32`

GetLeadingCount returns the LeadingCount field if non-nil, zero value otherwise.

### GetLeadingCountOk

`func (o *LocationMetricsKpis) GetLeadingCountOk() (*int32, bool)`

GetLeadingCountOk returns a tuple with the LeadingCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLeadingCount

`func (o *LocationMetricsKpis) SetLeadingCount(v int32)`

SetLeadingCount sets LeadingCount field to given value.

### HasLeadingCount

`func (o *LocationMetricsKpis) HasLeadingCount() bool`

HasLeadingCount returns a boolean if a field has been set.

### GetLeadingTotal

`func (o *LocationMetricsKpis) GetLeadingTotal() int32`

GetLeadingTotal returns the LeadingTotal field if non-nil, zero value otherwise.

### GetLeadingTotalOk

`func (o *LocationMetricsKpis) GetLeadingTotalOk() (*int32, bool)`

GetLeadingTotalOk returns a tuple with the LeadingTotal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLeadingTotal

`func (o *LocationMetricsKpis) SetLeadingTotal(v int32)`

SetLeadingTotal sets LeadingTotal field to given value.

### HasLeadingTotal

`func (o *LocationMetricsKpis) HasLeadingTotal() bool`

HasLeadingTotal returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



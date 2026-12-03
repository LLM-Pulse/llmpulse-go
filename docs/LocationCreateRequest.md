# LocationCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int32** |  | 
**Query** | Pointer to **string** | City name to resolve when an unambiguous match exists (alternative to latitude and longitude) | [optional] 
**Label** | Pointer to **string** | Display label unique within the project (required when creating from coordinates; optional override when creating from query) | [optional] 
**Kind** | Pointer to **string** | Location precision. Only city (~10 km) can be created; defaults to city | [optional] 
**Latitude** | Pointer to **float32** | Latitude in decimal degrees (-90 to 90). Required when query is omitted | [optional] 
**Longitude** | Pointer to **float32** | Longitude in decimal degrees (-180 to 180). Required when query is omitted | [optional] 
**CountryCode** | Pointer to **string** | ISO 3166-1 alpha-2 country code (defaults to the project country when creating from coordinates; narrows matches when creating from query) | [optional] 
**Region** | Pointer to **string** | Optional state, province or region name | [optional] 
**City** | Pointer to **string** | Optional city name | [optional] 
**District** | Pointer to **string** | Optional district or neighborhood name (not stored for a city) | [optional] 
**PostalCode** | Pointer to **string** | Optional postal code (not stored for a city) | [optional] 
**Timezone** | Pointer to **string** | Optional IANA timezone identifier (e.g. America/New_York) | [optional] 

## Methods

### NewLocationCreateRequest

`func NewLocationCreateRequest(projectId int32, ) *LocationCreateRequest`

NewLocationCreateRequest instantiates a new LocationCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLocationCreateRequestWithDefaults

`func NewLocationCreateRequestWithDefaults() *LocationCreateRequest`

NewLocationCreateRequestWithDefaults instantiates a new LocationCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *LocationCreateRequest) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *LocationCreateRequest) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *LocationCreateRequest) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetQuery

`func (o *LocationCreateRequest) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *LocationCreateRequest) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *LocationCreateRequest) SetQuery(v string)`

SetQuery sets Query field to given value.

### HasQuery

`func (o *LocationCreateRequest) HasQuery() bool`

HasQuery returns a boolean if a field has been set.

### GetLabel

`func (o *LocationCreateRequest) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *LocationCreateRequest) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *LocationCreateRequest) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *LocationCreateRequest) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### GetKind

`func (o *LocationCreateRequest) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *LocationCreateRequest) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *LocationCreateRequest) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *LocationCreateRequest) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetLatitude

`func (o *LocationCreateRequest) GetLatitude() float32`

GetLatitude returns the Latitude field if non-nil, zero value otherwise.

### GetLatitudeOk

`func (o *LocationCreateRequest) GetLatitudeOk() (*float32, bool)`

GetLatitudeOk returns a tuple with the Latitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatitude

`func (o *LocationCreateRequest) SetLatitude(v float32)`

SetLatitude sets Latitude field to given value.

### HasLatitude

`func (o *LocationCreateRequest) HasLatitude() bool`

HasLatitude returns a boolean if a field has been set.

### GetLongitude

`func (o *LocationCreateRequest) GetLongitude() float32`

GetLongitude returns the Longitude field if non-nil, zero value otherwise.

### GetLongitudeOk

`func (o *LocationCreateRequest) GetLongitudeOk() (*float32, bool)`

GetLongitudeOk returns a tuple with the Longitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongitude

`func (o *LocationCreateRequest) SetLongitude(v float32)`

SetLongitude sets Longitude field to given value.

### HasLongitude

`func (o *LocationCreateRequest) HasLongitude() bool`

HasLongitude returns a boolean if a field has been set.

### GetCountryCode

`func (o *LocationCreateRequest) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *LocationCreateRequest) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *LocationCreateRequest) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.

### HasCountryCode

`func (o *LocationCreateRequest) HasCountryCode() bool`

HasCountryCode returns a boolean if a field has been set.

### GetRegion

`func (o *LocationCreateRequest) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *LocationCreateRequest) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *LocationCreateRequest) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *LocationCreateRequest) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetCity

`func (o *LocationCreateRequest) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *LocationCreateRequest) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *LocationCreateRequest) SetCity(v string)`

SetCity sets City field to given value.

### HasCity

`func (o *LocationCreateRequest) HasCity() bool`

HasCity returns a boolean if a field has been set.

### GetDistrict

`func (o *LocationCreateRequest) GetDistrict() string`

GetDistrict returns the District field if non-nil, zero value otherwise.

### GetDistrictOk

`func (o *LocationCreateRequest) GetDistrictOk() (*string, bool)`

GetDistrictOk returns a tuple with the District field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDistrict

`func (o *LocationCreateRequest) SetDistrict(v string)`

SetDistrict sets District field to given value.

### HasDistrict

`func (o *LocationCreateRequest) HasDistrict() bool`

HasDistrict returns a boolean if a field has been set.

### GetPostalCode

`func (o *LocationCreateRequest) GetPostalCode() string`

GetPostalCode returns the PostalCode field if non-nil, zero value otherwise.

### GetPostalCodeOk

`func (o *LocationCreateRequest) GetPostalCodeOk() (*string, bool)`

GetPostalCodeOk returns a tuple with the PostalCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostalCode

`func (o *LocationCreateRequest) SetPostalCode(v string)`

SetPostalCode sets PostalCode field to given value.

### HasPostalCode

`func (o *LocationCreateRequest) HasPostalCode() bool`

HasPostalCode returns a boolean if a field has been set.

### GetTimezone

`func (o *LocationCreateRequest) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *LocationCreateRequest) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *LocationCreateRequest) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *LocationCreateRequest) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



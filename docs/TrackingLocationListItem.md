# TrackingLocationListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**Label** | **string** | Display label unique within the project | 
**Kind** | **string** | Location precision: city (~10 km), neighborhood (~1.5 km) or point (~300 m) | 
**Latitude** | **float32** | Latitude in decimal degrees (-90 to 90), rounded to 6 decimal places | 
**Longitude** | **float32** | Longitude in decimal degrees (-180 to 180), rounded to 6 decimal places | 
**RadiusM** | **int32** | Radius in meters implied by kind (10000 for city, 1500 for neighborhood, 300 for point) | 
**CountryCode** | **string** | ISO 3166-1 alpha-2 country code | 
**Region** | **NullableString** | State, province or region name | 
**City** | **NullableString** | City name | 
**District** | **NullableString** | District or neighborhood name | 
**PostalCode** | **NullableString** | Postal code | 
**Timezone** | **NullableString** | IANA timezone identifier (e.g. Europe/Madrid) | 
**PromptsCount** | **int32** | Active prompts attached to this location | 

## Methods

### NewTrackingLocationListItem

`func NewTrackingLocationListItem(id int32, label string, kind string, latitude float32, longitude float32, radiusM int32, countryCode string, region NullableString, city NullableString, district NullableString, postalCode NullableString, timezone NullableString, promptsCount int32, ) *TrackingLocationListItem`

NewTrackingLocationListItem instantiates a new TrackingLocationListItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTrackingLocationListItemWithDefaults

`func NewTrackingLocationListItemWithDefaults() *TrackingLocationListItem`

NewTrackingLocationListItemWithDefaults instantiates a new TrackingLocationListItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *TrackingLocationListItem) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *TrackingLocationListItem) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *TrackingLocationListItem) SetId(v int32)`

SetId sets Id field to given value.


### GetLabel

`func (o *TrackingLocationListItem) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *TrackingLocationListItem) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *TrackingLocationListItem) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetKind

`func (o *TrackingLocationListItem) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *TrackingLocationListItem) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *TrackingLocationListItem) SetKind(v string)`

SetKind sets Kind field to given value.


### GetLatitude

`func (o *TrackingLocationListItem) GetLatitude() float32`

GetLatitude returns the Latitude field if non-nil, zero value otherwise.

### GetLatitudeOk

`func (o *TrackingLocationListItem) GetLatitudeOk() (*float32, bool)`

GetLatitudeOk returns a tuple with the Latitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatitude

`func (o *TrackingLocationListItem) SetLatitude(v float32)`

SetLatitude sets Latitude field to given value.


### GetLongitude

`func (o *TrackingLocationListItem) GetLongitude() float32`

GetLongitude returns the Longitude field if non-nil, zero value otherwise.

### GetLongitudeOk

`func (o *TrackingLocationListItem) GetLongitudeOk() (*float32, bool)`

GetLongitudeOk returns a tuple with the Longitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongitude

`func (o *TrackingLocationListItem) SetLongitude(v float32)`

SetLongitude sets Longitude field to given value.


### GetRadiusM

`func (o *TrackingLocationListItem) GetRadiusM() int32`

GetRadiusM returns the RadiusM field if non-nil, zero value otherwise.

### GetRadiusMOk

`func (o *TrackingLocationListItem) GetRadiusMOk() (*int32, bool)`

GetRadiusMOk returns a tuple with the RadiusM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRadiusM

`func (o *TrackingLocationListItem) SetRadiusM(v int32)`

SetRadiusM sets RadiusM field to given value.


### GetCountryCode

`func (o *TrackingLocationListItem) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *TrackingLocationListItem) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *TrackingLocationListItem) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.


### GetRegion

`func (o *TrackingLocationListItem) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *TrackingLocationListItem) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *TrackingLocationListItem) SetRegion(v string)`

SetRegion sets Region field to given value.


### SetRegionNil

`func (o *TrackingLocationListItem) SetRegionNil(b bool)`

 SetRegionNil sets the value for Region to be an explicit nil

### UnsetRegion
`func (o *TrackingLocationListItem) UnsetRegion()`

UnsetRegion ensures that no value is present for Region, not even an explicit nil
### GetCity

`func (o *TrackingLocationListItem) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *TrackingLocationListItem) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *TrackingLocationListItem) SetCity(v string)`

SetCity sets City field to given value.


### SetCityNil

`func (o *TrackingLocationListItem) SetCityNil(b bool)`

 SetCityNil sets the value for City to be an explicit nil

### UnsetCity
`func (o *TrackingLocationListItem) UnsetCity()`

UnsetCity ensures that no value is present for City, not even an explicit nil
### GetDistrict

`func (o *TrackingLocationListItem) GetDistrict() string`

GetDistrict returns the District field if non-nil, zero value otherwise.

### GetDistrictOk

`func (o *TrackingLocationListItem) GetDistrictOk() (*string, bool)`

GetDistrictOk returns a tuple with the District field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDistrict

`func (o *TrackingLocationListItem) SetDistrict(v string)`

SetDistrict sets District field to given value.


### SetDistrictNil

`func (o *TrackingLocationListItem) SetDistrictNil(b bool)`

 SetDistrictNil sets the value for District to be an explicit nil

### UnsetDistrict
`func (o *TrackingLocationListItem) UnsetDistrict()`

UnsetDistrict ensures that no value is present for District, not even an explicit nil
### GetPostalCode

`func (o *TrackingLocationListItem) GetPostalCode() string`

GetPostalCode returns the PostalCode field if non-nil, zero value otherwise.

### GetPostalCodeOk

`func (o *TrackingLocationListItem) GetPostalCodeOk() (*string, bool)`

GetPostalCodeOk returns a tuple with the PostalCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostalCode

`func (o *TrackingLocationListItem) SetPostalCode(v string)`

SetPostalCode sets PostalCode field to given value.


### SetPostalCodeNil

`func (o *TrackingLocationListItem) SetPostalCodeNil(b bool)`

 SetPostalCodeNil sets the value for PostalCode to be an explicit nil

### UnsetPostalCode
`func (o *TrackingLocationListItem) UnsetPostalCode()`

UnsetPostalCode ensures that no value is present for PostalCode, not even an explicit nil
### GetTimezone

`func (o *TrackingLocationListItem) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *TrackingLocationListItem) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *TrackingLocationListItem) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### SetTimezoneNil

`func (o *TrackingLocationListItem) SetTimezoneNil(b bool)`

 SetTimezoneNil sets the value for Timezone to be an explicit nil

### UnsetTimezone
`func (o *TrackingLocationListItem) UnsetTimezone()`

UnsetTimezone ensures that no value is present for Timezone, not even an explicit nil
### GetPromptsCount

`func (o *TrackingLocationListItem) GetPromptsCount() int32`

GetPromptsCount returns the PromptsCount field if non-nil, zero value otherwise.

### GetPromptsCountOk

`func (o *TrackingLocationListItem) GetPromptsCountOk() (*int32, bool)`

GetPromptsCountOk returns a tuple with the PromptsCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromptsCount

`func (o *TrackingLocationListItem) SetPromptsCount(v int32)`

SetPromptsCount sets PromptsCount field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



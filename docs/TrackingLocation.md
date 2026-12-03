# TrackingLocation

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

## Methods

### NewTrackingLocation

`func NewTrackingLocation(id int32, label string, kind string, latitude float32, longitude float32, radiusM int32, countryCode string, region NullableString, city NullableString, district NullableString, postalCode NullableString, timezone NullableString, ) *TrackingLocation`

NewTrackingLocation instantiates a new TrackingLocation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTrackingLocationWithDefaults

`func NewTrackingLocationWithDefaults() *TrackingLocation`

NewTrackingLocationWithDefaults instantiates a new TrackingLocation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *TrackingLocation) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *TrackingLocation) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *TrackingLocation) SetId(v int32)`

SetId sets Id field to given value.


### GetLabel

`func (o *TrackingLocation) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *TrackingLocation) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *TrackingLocation) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetKind

`func (o *TrackingLocation) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *TrackingLocation) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *TrackingLocation) SetKind(v string)`

SetKind sets Kind field to given value.


### GetLatitude

`func (o *TrackingLocation) GetLatitude() float32`

GetLatitude returns the Latitude field if non-nil, zero value otherwise.

### GetLatitudeOk

`func (o *TrackingLocation) GetLatitudeOk() (*float32, bool)`

GetLatitudeOk returns a tuple with the Latitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatitude

`func (o *TrackingLocation) SetLatitude(v float32)`

SetLatitude sets Latitude field to given value.


### GetLongitude

`func (o *TrackingLocation) GetLongitude() float32`

GetLongitude returns the Longitude field if non-nil, zero value otherwise.

### GetLongitudeOk

`func (o *TrackingLocation) GetLongitudeOk() (*float32, bool)`

GetLongitudeOk returns a tuple with the Longitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongitude

`func (o *TrackingLocation) SetLongitude(v float32)`

SetLongitude sets Longitude field to given value.


### GetRadiusM

`func (o *TrackingLocation) GetRadiusM() int32`

GetRadiusM returns the RadiusM field if non-nil, zero value otherwise.

### GetRadiusMOk

`func (o *TrackingLocation) GetRadiusMOk() (*int32, bool)`

GetRadiusMOk returns a tuple with the RadiusM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRadiusM

`func (o *TrackingLocation) SetRadiusM(v int32)`

SetRadiusM sets RadiusM field to given value.


### GetCountryCode

`func (o *TrackingLocation) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *TrackingLocation) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *TrackingLocation) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.


### GetRegion

`func (o *TrackingLocation) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *TrackingLocation) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *TrackingLocation) SetRegion(v string)`

SetRegion sets Region field to given value.


### SetRegionNil

`func (o *TrackingLocation) SetRegionNil(b bool)`

 SetRegionNil sets the value for Region to be an explicit nil

### UnsetRegion
`func (o *TrackingLocation) UnsetRegion()`

UnsetRegion ensures that no value is present for Region, not even an explicit nil
### GetCity

`func (o *TrackingLocation) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *TrackingLocation) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *TrackingLocation) SetCity(v string)`

SetCity sets City field to given value.


### SetCityNil

`func (o *TrackingLocation) SetCityNil(b bool)`

 SetCityNil sets the value for City to be an explicit nil

### UnsetCity
`func (o *TrackingLocation) UnsetCity()`

UnsetCity ensures that no value is present for City, not even an explicit nil
### GetDistrict

`func (o *TrackingLocation) GetDistrict() string`

GetDistrict returns the District field if non-nil, zero value otherwise.

### GetDistrictOk

`func (o *TrackingLocation) GetDistrictOk() (*string, bool)`

GetDistrictOk returns a tuple with the District field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDistrict

`func (o *TrackingLocation) SetDistrict(v string)`

SetDistrict sets District field to given value.


### SetDistrictNil

`func (o *TrackingLocation) SetDistrictNil(b bool)`

 SetDistrictNil sets the value for District to be an explicit nil

### UnsetDistrict
`func (o *TrackingLocation) UnsetDistrict()`

UnsetDistrict ensures that no value is present for District, not even an explicit nil
### GetPostalCode

`func (o *TrackingLocation) GetPostalCode() string`

GetPostalCode returns the PostalCode field if non-nil, zero value otherwise.

### GetPostalCodeOk

`func (o *TrackingLocation) GetPostalCodeOk() (*string, bool)`

GetPostalCodeOk returns a tuple with the PostalCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostalCode

`func (o *TrackingLocation) SetPostalCode(v string)`

SetPostalCode sets PostalCode field to given value.


### SetPostalCodeNil

`func (o *TrackingLocation) SetPostalCodeNil(b bool)`

 SetPostalCodeNil sets the value for PostalCode to be an explicit nil

### UnsetPostalCode
`func (o *TrackingLocation) UnsetPostalCode()`

UnsetPostalCode ensures that no value is present for PostalCode, not even an explicit nil
### GetTimezone

`func (o *TrackingLocation) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *TrackingLocation) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *TrackingLocation) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### SetTimezoneNil

`func (o *TrackingLocation) SetTimezoneNil(b bool)`

 SetTimezoneNil sets the value for Timezone to be an explicit nil

### UnsetTimezone
`func (o *TrackingLocation) UnsetTimezone()`

UnsetTimezone ensures that no value is present for Timezone, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# TrackingLocationCandidate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Label** | **string** |  | 
**Kind** | **string** |  | 
**Latitude** | **float32** |  | 
**Longitude** | **float32** |  | 
**RadiusM** | **int32** |  | 
**CountryCode** | **string** |  | 
**Region** | **NullableString** |  | 
**City** | **NullableString** |  | 
**District** | **NullableString** |  | 
**PostalCode** | **NullableString** |  | 
**Timezone** | **NullableString** |  | 

## Methods

### NewTrackingLocationCandidate

`func NewTrackingLocationCandidate(label string, kind string, latitude float32, longitude float32, radiusM int32, countryCode string, region NullableString, city NullableString, district NullableString, postalCode NullableString, timezone NullableString, ) *TrackingLocationCandidate`

NewTrackingLocationCandidate instantiates a new TrackingLocationCandidate object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTrackingLocationCandidateWithDefaults

`func NewTrackingLocationCandidateWithDefaults() *TrackingLocationCandidate`

NewTrackingLocationCandidateWithDefaults instantiates a new TrackingLocationCandidate object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLabel

`func (o *TrackingLocationCandidate) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *TrackingLocationCandidate) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *TrackingLocationCandidate) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetKind

`func (o *TrackingLocationCandidate) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *TrackingLocationCandidate) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *TrackingLocationCandidate) SetKind(v string)`

SetKind sets Kind field to given value.


### GetLatitude

`func (o *TrackingLocationCandidate) GetLatitude() float32`

GetLatitude returns the Latitude field if non-nil, zero value otherwise.

### GetLatitudeOk

`func (o *TrackingLocationCandidate) GetLatitudeOk() (*float32, bool)`

GetLatitudeOk returns a tuple with the Latitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatitude

`func (o *TrackingLocationCandidate) SetLatitude(v float32)`

SetLatitude sets Latitude field to given value.


### GetLongitude

`func (o *TrackingLocationCandidate) GetLongitude() float32`

GetLongitude returns the Longitude field if non-nil, zero value otherwise.

### GetLongitudeOk

`func (o *TrackingLocationCandidate) GetLongitudeOk() (*float32, bool)`

GetLongitudeOk returns a tuple with the Longitude field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongitude

`func (o *TrackingLocationCandidate) SetLongitude(v float32)`

SetLongitude sets Longitude field to given value.


### GetRadiusM

`func (o *TrackingLocationCandidate) GetRadiusM() int32`

GetRadiusM returns the RadiusM field if non-nil, zero value otherwise.

### GetRadiusMOk

`func (o *TrackingLocationCandidate) GetRadiusMOk() (*int32, bool)`

GetRadiusMOk returns a tuple with the RadiusM field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRadiusM

`func (o *TrackingLocationCandidate) SetRadiusM(v int32)`

SetRadiusM sets RadiusM field to given value.


### GetCountryCode

`func (o *TrackingLocationCandidate) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *TrackingLocationCandidate) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *TrackingLocationCandidate) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.


### GetRegion

`func (o *TrackingLocationCandidate) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *TrackingLocationCandidate) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *TrackingLocationCandidate) SetRegion(v string)`

SetRegion sets Region field to given value.


### SetRegionNil

`func (o *TrackingLocationCandidate) SetRegionNil(b bool)`

 SetRegionNil sets the value for Region to be an explicit nil

### UnsetRegion
`func (o *TrackingLocationCandidate) UnsetRegion()`

UnsetRegion ensures that no value is present for Region, not even an explicit nil
### GetCity

`func (o *TrackingLocationCandidate) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *TrackingLocationCandidate) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *TrackingLocationCandidate) SetCity(v string)`

SetCity sets City field to given value.


### SetCityNil

`func (o *TrackingLocationCandidate) SetCityNil(b bool)`

 SetCityNil sets the value for City to be an explicit nil

### UnsetCity
`func (o *TrackingLocationCandidate) UnsetCity()`

UnsetCity ensures that no value is present for City, not even an explicit nil
### GetDistrict

`func (o *TrackingLocationCandidate) GetDistrict() string`

GetDistrict returns the District field if non-nil, zero value otherwise.

### GetDistrictOk

`func (o *TrackingLocationCandidate) GetDistrictOk() (*string, bool)`

GetDistrictOk returns a tuple with the District field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDistrict

`func (o *TrackingLocationCandidate) SetDistrict(v string)`

SetDistrict sets District field to given value.


### SetDistrictNil

`func (o *TrackingLocationCandidate) SetDistrictNil(b bool)`

 SetDistrictNil sets the value for District to be an explicit nil

### UnsetDistrict
`func (o *TrackingLocationCandidate) UnsetDistrict()`

UnsetDistrict ensures that no value is present for District, not even an explicit nil
### GetPostalCode

`func (o *TrackingLocationCandidate) GetPostalCode() string`

GetPostalCode returns the PostalCode field if non-nil, zero value otherwise.

### GetPostalCodeOk

`func (o *TrackingLocationCandidate) GetPostalCodeOk() (*string, bool)`

GetPostalCodeOk returns a tuple with the PostalCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostalCode

`func (o *TrackingLocationCandidate) SetPostalCode(v string)`

SetPostalCode sets PostalCode field to given value.


### SetPostalCodeNil

`func (o *TrackingLocationCandidate) SetPostalCodeNil(b bool)`

 SetPostalCodeNil sets the value for PostalCode to be an explicit nil

### UnsetPostalCode
`func (o *TrackingLocationCandidate) UnsetPostalCode()`

UnsetPostalCode ensures that no value is present for PostalCode, not even an explicit nil
### GetTimezone

`func (o *TrackingLocationCandidate) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *TrackingLocationCandidate) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *TrackingLocationCandidate) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### SetTimezoneNil

`func (o *TrackingLocationCandidate) SetTimezoneNil(b bool)`

 SetTimezoneNil sets the value for Timezone to be an explicit nil

### UnsetTimezone
`func (o *TrackingLocationCandidate) UnsetTimezone()`

UnsetTimezone ensures that no value is present for Timezone, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



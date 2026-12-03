# LocationsListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int32** |  | 
**Locations** | [**[]TrackingLocationListItem**](TrackingLocationListItem.md) |  | 
**RequestId** | **string** |  | 

## Methods

### NewLocationsListResponse

`func NewLocationsListResponse(projectId int32, locations []TrackingLocationListItem, requestId string, ) *LocationsListResponse`

NewLocationsListResponse instantiates a new LocationsListResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLocationsListResponseWithDefaults

`func NewLocationsListResponseWithDefaults() *LocationsListResponse`

NewLocationsListResponseWithDefaults instantiates a new LocationsListResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *LocationsListResponse) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *LocationsListResponse) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *LocationsListResponse) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetLocations

`func (o *LocationsListResponse) GetLocations() []TrackingLocationListItem`

GetLocations returns the Locations field if non-nil, zero value otherwise.

### GetLocationsOk

`func (o *LocationsListResponse) GetLocationsOk() (*[]TrackingLocationListItem, bool)`

GetLocationsOk returns a tuple with the Locations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocations

`func (o *LocationsListResponse) SetLocations(v []TrackingLocationListItem)`

SetLocations sets Locations field to given value.


### GetRequestId

`func (o *LocationsListResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *LocationsListResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *LocationsListResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



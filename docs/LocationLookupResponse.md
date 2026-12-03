# LocationLookupResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int32** |  | 
**Query** | **string** |  | 
**Candidates** | [**[]TrackingLocationCandidate**](TrackingLocationCandidate.md) |  | 
**RequestId** | **string** |  | 

## Methods

### NewLocationLookupResponse

`func NewLocationLookupResponse(projectId int32, query string, candidates []TrackingLocationCandidate, requestId string, ) *LocationLookupResponse`

NewLocationLookupResponse instantiates a new LocationLookupResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLocationLookupResponseWithDefaults

`func NewLocationLookupResponseWithDefaults() *LocationLookupResponse`

NewLocationLookupResponseWithDefaults instantiates a new LocationLookupResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *LocationLookupResponse) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *LocationLookupResponse) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *LocationLookupResponse) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetQuery

`func (o *LocationLookupResponse) GetQuery() string`

GetQuery returns the Query field if non-nil, zero value otherwise.

### GetQueryOk

`func (o *LocationLookupResponse) GetQueryOk() (*string, bool)`

GetQueryOk returns a tuple with the Query field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuery

`func (o *LocationLookupResponse) SetQuery(v string)`

SetQuery sets Query field to given value.


### GetCandidates

`func (o *LocationLookupResponse) GetCandidates() []TrackingLocationCandidate`

GetCandidates returns the Candidates field if non-nil, zero value otherwise.

### GetCandidatesOk

`func (o *LocationLookupResponse) GetCandidatesOk() (*[]TrackingLocationCandidate, bool)`

GetCandidatesOk returns a tuple with the Candidates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCandidates

`func (o *LocationLookupResponse) SetCandidates(v []TrackingLocationCandidate)`

SetCandidates sets Candidates field to given value.


### GetRequestId

`func (o *LocationLookupResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *LocationLookupResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *LocationLookupResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



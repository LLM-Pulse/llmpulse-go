# FactCheckFindingsResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**Title** | **string** | What the AI answers say | 
**Truth** | Pointer to **NullableString** | What is true, from the brand&#39;s facts | [optional] 
**Topic** | **string** |  | 
**Severity** | **string** |  | 
**Status** | **string** |  | 
**FixedAt** | Pointer to **NullableTime** | When someone marked the source of the error fixed | [optional] 
**Answers** | **int32** | Answers in the window that repeat it | 
**Share** | **float32** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**LastSeenAt** | Pointer to **NullableTime** | The latest answer in the window that repeats it | [optional] 
**OwnSite** | Pointer to **bool** | A page of the brand&#39;s own site states it, so the fix is on that site | [optional] 
**FactId** | Pointer to **NullableInt32** | The fact it contradicts (GET /fact_check/facts) | [optional] 
**AppUrl** | Pointer to **string** | The finding&#39;s page in the app | [optional] 

## Methods

### NewFactCheckFindingsResponseDataInner

`func NewFactCheckFindingsResponseDataInner(id int32, title string, topic string, severity string, status string, answers int32, share float32, ) *FactCheckFindingsResponseDataInner`

NewFactCheckFindingsResponseDataInner instantiates a new FactCheckFindingsResponseDataInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckFindingsResponseDataInnerWithDefaults

`func NewFactCheckFindingsResponseDataInnerWithDefaults() *FactCheckFindingsResponseDataInner`

NewFactCheckFindingsResponseDataInnerWithDefaults instantiates a new FactCheckFindingsResponseDataInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FactCheckFindingsResponseDataInner) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FactCheckFindingsResponseDataInner) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FactCheckFindingsResponseDataInner) SetId(v int32)`

SetId sets Id field to given value.


### GetTitle

`func (o *FactCheckFindingsResponseDataInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *FactCheckFindingsResponseDataInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *FactCheckFindingsResponseDataInner) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetTruth

`func (o *FactCheckFindingsResponseDataInner) GetTruth() string`

GetTruth returns the Truth field if non-nil, zero value otherwise.

### GetTruthOk

`func (o *FactCheckFindingsResponseDataInner) GetTruthOk() (*string, bool)`

GetTruthOk returns a tuple with the Truth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruth

`func (o *FactCheckFindingsResponseDataInner) SetTruth(v string)`

SetTruth sets Truth field to given value.

### HasTruth

`func (o *FactCheckFindingsResponseDataInner) HasTruth() bool`

HasTruth returns a boolean if a field has been set.

### SetTruthNil

`func (o *FactCheckFindingsResponseDataInner) SetTruthNil(b bool)`

 SetTruthNil sets the value for Truth to be an explicit nil

### UnsetTruth
`func (o *FactCheckFindingsResponseDataInner) UnsetTruth()`

UnsetTruth ensures that no value is present for Truth, not even an explicit nil
### GetTopic

`func (o *FactCheckFindingsResponseDataInner) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *FactCheckFindingsResponseDataInner) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *FactCheckFindingsResponseDataInner) SetTopic(v string)`

SetTopic sets Topic field to given value.


### GetSeverity

`func (o *FactCheckFindingsResponseDataInner) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *FactCheckFindingsResponseDataInner) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *FactCheckFindingsResponseDataInner) SetSeverity(v string)`

SetSeverity sets Severity field to given value.


### GetStatus

`func (o *FactCheckFindingsResponseDataInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FactCheckFindingsResponseDataInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FactCheckFindingsResponseDataInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetFixedAt

`func (o *FactCheckFindingsResponseDataInner) GetFixedAt() time.Time`

GetFixedAt returns the FixedAt field if non-nil, zero value otherwise.

### GetFixedAtOk

`func (o *FactCheckFindingsResponseDataInner) GetFixedAtOk() (*time.Time, bool)`

GetFixedAtOk returns a tuple with the FixedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixedAt

`func (o *FactCheckFindingsResponseDataInner) SetFixedAt(v time.Time)`

SetFixedAt sets FixedAt field to given value.

### HasFixedAt

`func (o *FactCheckFindingsResponseDataInner) HasFixedAt() bool`

HasFixedAt returns a boolean if a field has been set.

### SetFixedAtNil

`func (o *FactCheckFindingsResponseDataInner) SetFixedAtNil(b bool)`

 SetFixedAtNil sets the value for FixedAt to be an explicit nil

### UnsetFixedAt
`func (o *FactCheckFindingsResponseDataInner) UnsetFixedAt()`

UnsetFixedAt ensures that no value is present for FixedAt, not even an explicit nil
### GetAnswers

`func (o *FactCheckFindingsResponseDataInner) GetAnswers() int32`

GetAnswers returns the Answers field if non-nil, zero value otherwise.

### GetAnswersOk

`func (o *FactCheckFindingsResponseDataInner) GetAnswersOk() (*int32, bool)`

GetAnswersOk returns a tuple with the Answers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswers

`func (o *FactCheckFindingsResponseDataInner) SetAnswers(v int32)`

SetAnswers sets Answers field to given value.


### GetShare

`func (o *FactCheckFindingsResponseDataInner) GetShare() float32`

GetShare returns the Share field if non-nil, zero value otherwise.

### GetShareOk

`func (o *FactCheckFindingsResponseDataInner) GetShareOk() (*float32, bool)`

GetShareOk returns a tuple with the Share field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShare

`func (o *FactCheckFindingsResponseDataInner) SetShare(v float32)`

SetShare sets Share field to given value.


### GetLastSeenAt

`func (o *FactCheckFindingsResponseDataInner) GetLastSeenAt() time.Time`

GetLastSeenAt returns the LastSeenAt field if non-nil, zero value otherwise.

### GetLastSeenAtOk

`func (o *FactCheckFindingsResponseDataInner) GetLastSeenAtOk() (*time.Time, bool)`

GetLastSeenAtOk returns a tuple with the LastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeenAt

`func (o *FactCheckFindingsResponseDataInner) SetLastSeenAt(v time.Time)`

SetLastSeenAt sets LastSeenAt field to given value.

### HasLastSeenAt

`func (o *FactCheckFindingsResponseDataInner) HasLastSeenAt() bool`

HasLastSeenAt returns a boolean if a field has been set.

### SetLastSeenAtNil

`func (o *FactCheckFindingsResponseDataInner) SetLastSeenAtNil(b bool)`

 SetLastSeenAtNil sets the value for LastSeenAt to be an explicit nil

### UnsetLastSeenAt
`func (o *FactCheckFindingsResponseDataInner) UnsetLastSeenAt()`

UnsetLastSeenAt ensures that no value is present for LastSeenAt, not even an explicit nil
### GetOwnSite

`func (o *FactCheckFindingsResponseDataInner) GetOwnSite() bool`

GetOwnSite returns the OwnSite field if non-nil, zero value otherwise.

### GetOwnSiteOk

`func (o *FactCheckFindingsResponseDataInner) GetOwnSiteOk() (*bool, bool)`

GetOwnSiteOk returns a tuple with the OwnSite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnSite

`func (o *FactCheckFindingsResponseDataInner) SetOwnSite(v bool)`

SetOwnSite sets OwnSite field to given value.

### HasOwnSite

`func (o *FactCheckFindingsResponseDataInner) HasOwnSite() bool`

HasOwnSite returns a boolean if a field has been set.

### GetFactId

`func (o *FactCheckFindingsResponseDataInner) GetFactId() int32`

GetFactId returns the FactId field if non-nil, zero value otherwise.

### GetFactIdOk

`func (o *FactCheckFindingsResponseDataInner) GetFactIdOk() (*int32, bool)`

GetFactIdOk returns a tuple with the FactId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFactId

`func (o *FactCheckFindingsResponseDataInner) SetFactId(v int32)`

SetFactId sets FactId field to given value.

### HasFactId

`func (o *FactCheckFindingsResponseDataInner) HasFactId() bool`

HasFactId returns a boolean if a field has been set.

### SetFactIdNil

`func (o *FactCheckFindingsResponseDataInner) SetFactIdNil(b bool)`

 SetFactIdNil sets the value for FactId to be an explicit nil

### UnsetFactId
`func (o *FactCheckFindingsResponseDataInner) UnsetFactId()`

UnsetFactId ensures that no value is present for FactId, not even an explicit nil
### GetAppUrl

`func (o *FactCheckFindingsResponseDataInner) GetAppUrl() string`

GetAppUrl returns the AppUrl field if non-nil, zero value otherwise.

### GetAppUrlOk

`func (o *FactCheckFindingsResponseDataInner) GetAppUrlOk() (*string, bool)`

GetAppUrlOk returns a tuple with the AppUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppUrl

`func (o *FactCheckFindingsResponseDataInner) SetAppUrl(v string)`

SetAppUrl sets AppUrl field to given value.

### HasAppUrl

`func (o *FactCheckFindingsResponseDataInner) HasAppUrl() bool`

HasAppUrl returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



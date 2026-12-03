# FactCheckSummaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int32** |  | 
**Enabled** | **bool** | Fact Check is on for the project. When false every count is zero. | 
**FactSheet** | Pointer to [**NullableFactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**From** | **string** |  | 
**To** | **string** |  | 
**Model** | Pointer to **NullableString** | The AI model the counts are narrowed to, or null for all | [optional] 
**FactsStatus** | Pointer to **NullableString** | The read of the brand&#39;s site: idle before the first read, building while it runs, ready once read, failed when the last read failed; null while Fact Check is off and for a fact sheet | [optional] 
**FactsRefreshedAt** | Pointer to **NullableTime** |  | [optional] 
**FirstResultsAt** | Pointer to **NullableTime** | When the first check against the website finished. Null until then, and for a fact sheet. | [optional] 
**FirstCheck** | Pointer to [**FactCheckSummaryResponseFirstCheck**](FactCheckSummaryResponseFirstCheck.md) |  | [optional] 
**AnswersChecked** | **int32** | Answers checked in the window | 
**AnswersWithError** | Pointer to **int32** | Checked answers holding at least one confirmed error | [optional] 
**Accuracy** | **NullableFloat32** | Percentage of checked answers with no confirmed error, 0 to 100. Null until an answer was checked. | 
**AnswersWaiting** | Pointer to **int32** | Answers queued for a check, project-wide | [optional] 
**FindingsVerifying** | Pointer to **int32** | Findings waiting for the second pass against the live site, project-wide | [optional] 
**Findings** | [**FactCheckSummaryResponseFindings**](FactCheckSummaryResponseFindings.md) |  | 
**PagesStatingErrors** | Pointer to **int32** | Cited pages that state a confirmed error seen in the window | [optional] 
**Granularity** | Pointer to **NullableString** | The tracking period of accuracy_series: day, week or month, from the account tracking cadence; null while Fact Check is off | [optional] 
**AccuracySeries** | [**[]FactCheckSeriesPoint**](FactCheckSeriesPoint.md) | Accuracy per tracking period, only for periods with checked answers | 
**AppUrl** | Pointer to **string** | The Fact Check page in the app | [optional] 
**RequestId** | Pointer to **string** |  | [optional] 

## Methods

### NewFactCheckSummaryResponse

`func NewFactCheckSummaryResponse(projectId int32, enabled bool, from string, to string, answersChecked int32, accuracy NullableFloat32, findings FactCheckSummaryResponseFindings, accuracySeries []FactCheckSeriesPoint, ) *FactCheckSummaryResponse`

NewFactCheckSummaryResponse instantiates a new FactCheckSummaryResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckSummaryResponseWithDefaults

`func NewFactCheckSummaryResponseWithDefaults() *FactCheckSummaryResponse`

NewFactCheckSummaryResponseWithDefaults instantiates a new FactCheckSummaryResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *FactCheckSummaryResponse) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *FactCheckSummaryResponse) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *FactCheckSummaryResponse) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetEnabled

`func (o *FactCheckSummaryResponse) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *FactCheckSummaryResponse) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *FactCheckSummaryResponse) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetFactSheet

`func (o *FactCheckSummaryResponse) GetFactSheet() FactCheckSheetRef`

GetFactSheet returns the FactSheet field if non-nil, zero value otherwise.

### GetFactSheetOk

`func (o *FactCheckSummaryResponse) GetFactSheetOk() (*FactCheckSheetRef, bool)`

GetFactSheetOk returns a tuple with the FactSheet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFactSheet

`func (o *FactCheckSummaryResponse) SetFactSheet(v FactCheckSheetRef)`

SetFactSheet sets FactSheet field to given value.

### HasFactSheet

`func (o *FactCheckSummaryResponse) HasFactSheet() bool`

HasFactSheet returns a boolean if a field has been set.

### SetFactSheetNil

`func (o *FactCheckSummaryResponse) SetFactSheetNil(b bool)`

 SetFactSheetNil sets the value for FactSheet to be an explicit nil

### UnsetFactSheet
`func (o *FactCheckSummaryResponse) UnsetFactSheet()`

UnsetFactSheet ensures that no value is present for FactSheet, not even an explicit nil
### GetFrom

`func (o *FactCheckSummaryResponse) GetFrom() string`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *FactCheckSummaryResponse) GetFromOk() (*string, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *FactCheckSummaryResponse) SetFrom(v string)`

SetFrom sets From field to given value.


### GetTo

`func (o *FactCheckSummaryResponse) GetTo() string`

GetTo returns the To field if non-nil, zero value otherwise.

### GetToOk

`func (o *FactCheckSummaryResponse) GetToOk() (*string, bool)`

GetToOk returns a tuple with the To field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTo

`func (o *FactCheckSummaryResponse) SetTo(v string)`

SetTo sets To field to given value.


### GetModel

`func (o *FactCheckSummaryResponse) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *FactCheckSummaryResponse) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *FactCheckSummaryResponse) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *FactCheckSummaryResponse) HasModel() bool`

HasModel returns a boolean if a field has been set.

### SetModelNil

`func (o *FactCheckSummaryResponse) SetModelNil(b bool)`

 SetModelNil sets the value for Model to be an explicit nil

### UnsetModel
`func (o *FactCheckSummaryResponse) UnsetModel()`

UnsetModel ensures that no value is present for Model, not even an explicit nil
### GetFactsStatus

`func (o *FactCheckSummaryResponse) GetFactsStatus() string`

GetFactsStatus returns the FactsStatus field if non-nil, zero value otherwise.

### GetFactsStatusOk

`func (o *FactCheckSummaryResponse) GetFactsStatusOk() (*string, bool)`

GetFactsStatusOk returns a tuple with the FactsStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFactsStatus

`func (o *FactCheckSummaryResponse) SetFactsStatus(v string)`

SetFactsStatus sets FactsStatus field to given value.

### HasFactsStatus

`func (o *FactCheckSummaryResponse) HasFactsStatus() bool`

HasFactsStatus returns a boolean if a field has been set.

### SetFactsStatusNil

`func (o *FactCheckSummaryResponse) SetFactsStatusNil(b bool)`

 SetFactsStatusNil sets the value for FactsStatus to be an explicit nil

### UnsetFactsStatus
`func (o *FactCheckSummaryResponse) UnsetFactsStatus()`

UnsetFactsStatus ensures that no value is present for FactsStatus, not even an explicit nil
### GetFactsRefreshedAt

`func (o *FactCheckSummaryResponse) GetFactsRefreshedAt() time.Time`

GetFactsRefreshedAt returns the FactsRefreshedAt field if non-nil, zero value otherwise.

### GetFactsRefreshedAtOk

`func (o *FactCheckSummaryResponse) GetFactsRefreshedAtOk() (*time.Time, bool)`

GetFactsRefreshedAtOk returns a tuple with the FactsRefreshedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFactsRefreshedAt

`func (o *FactCheckSummaryResponse) SetFactsRefreshedAt(v time.Time)`

SetFactsRefreshedAt sets FactsRefreshedAt field to given value.

### HasFactsRefreshedAt

`func (o *FactCheckSummaryResponse) HasFactsRefreshedAt() bool`

HasFactsRefreshedAt returns a boolean if a field has been set.

### SetFactsRefreshedAtNil

`func (o *FactCheckSummaryResponse) SetFactsRefreshedAtNil(b bool)`

 SetFactsRefreshedAtNil sets the value for FactsRefreshedAt to be an explicit nil

### UnsetFactsRefreshedAt
`func (o *FactCheckSummaryResponse) UnsetFactsRefreshedAt()`

UnsetFactsRefreshedAt ensures that no value is present for FactsRefreshedAt, not even an explicit nil
### GetFirstResultsAt

`func (o *FactCheckSummaryResponse) GetFirstResultsAt() time.Time`

GetFirstResultsAt returns the FirstResultsAt field if non-nil, zero value otherwise.

### GetFirstResultsAtOk

`func (o *FactCheckSummaryResponse) GetFirstResultsAtOk() (*time.Time, bool)`

GetFirstResultsAtOk returns a tuple with the FirstResultsAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstResultsAt

`func (o *FactCheckSummaryResponse) SetFirstResultsAt(v time.Time)`

SetFirstResultsAt sets FirstResultsAt field to given value.

### HasFirstResultsAt

`func (o *FactCheckSummaryResponse) HasFirstResultsAt() bool`

HasFirstResultsAt returns a boolean if a field has been set.

### SetFirstResultsAtNil

`func (o *FactCheckSummaryResponse) SetFirstResultsAtNil(b bool)`

 SetFirstResultsAtNil sets the value for FirstResultsAt to be an explicit nil

### UnsetFirstResultsAt
`func (o *FactCheckSummaryResponse) UnsetFirstResultsAt()`

UnsetFirstResultsAt ensures that no value is present for FirstResultsAt, not even an explicit nil
### GetFirstCheck

`func (o *FactCheckSummaryResponse) GetFirstCheck() FactCheckSummaryResponseFirstCheck`

GetFirstCheck returns the FirstCheck field if non-nil, zero value otherwise.

### GetFirstCheckOk

`func (o *FactCheckSummaryResponse) GetFirstCheckOk() (*FactCheckSummaryResponseFirstCheck, bool)`

GetFirstCheckOk returns a tuple with the FirstCheck field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstCheck

`func (o *FactCheckSummaryResponse) SetFirstCheck(v FactCheckSummaryResponseFirstCheck)`

SetFirstCheck sets FirstCheck field to given value.

### HasFirstCheck

`func (o *FactCheckSummaryResponse) HasFirstCheck() bool`

HasFirstCheck returns a boolean if a field has been set.

### GetAnswersChecked

`func (o *FactCheckSummaryResponse) GetAnswersChecked() int32`

GetAnswersChecked returns the AnswersChecked field if non-nil, zero value otherwise.

### GetAnswersCheckedOk

`func (o *FactCheckSummaryResponse) GetAnswersCheckedOk() (*int32, bool)`

GetAnswersCheckedOk returns a tuple with the AnswersChecked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswersChecked

`func (o *FactCheckSummaryResponse) SetAnswersChecked(v int32)`

SetAnswersChecked sets AnswersChecked field to given value.


### GetAnswersWithError

`func (o *FactCheckSummaryResponse) GetAnswersWithError() int32`

GetAnswersWithError returns the AnswersWithError field if non-nil, zero value otherwise.

### GetAnswersWithErrorOk

`func (o *FactCheckSummaryResponse) GetAnswersWithErrorOk() (*int32, bool)`

GetAnswersWithErrorOk returns a tuple with the AnswersWithError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswersWithError

`func (o *FactCheckSummaryResponse) SetAnswersWithError(v int32)`

SetAnswersWithError sets AnswersWithError field to given value.

### HasAnswersWithError

`func (o *FactCheckSummaryResponse) HasAnswersWithError() bool`

HasAnswersWithError returns a boolean if a field has been set.

### GetAccuracy

`func (o *FactCheckSummaryResponse) GetAccuracy() float32`

GetAccuracy returns the Accuracy field if non-nil, zero value otherwise.

### GetAccuracyOk

`func (o *FactCheckSummaryResponse) GetAccuracyOk() (*float32, bool)`

GetAccuracyOk returns a tuple with the Accuracy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccuracy

`func (o *FactCheckSummaryResponse) SetAccuracy(v float32)`

SetAccuracy sets Accuracy field to given value.


### SetAccuracyNil

`func (o *FactCheckSummaryResponse) SetAccuracyNil(b bool)`

 SetAccuracyNil sets the value for Accuracy to be an explicit nil

### UnsetAccuracy
`func (o *FactCheckSummaryResponse) UnsetAccuracy()`

UnsetAccuracy ensures that no value is present for Accuracy, not even an explicit nil
### GetAnswersWaiting

`func (o *FactCheckSummaryResponse) GetAnswersWaiting() int32`

GetAnswersWaiting returns the AnswersWaiting field if non-nil, zero value otherwise.

### GetAnswersWaitingOk

`func (o *FactCheckSummaryResponse) GetAnswersWaitingOk() (*int32, bool)`

GetAnswersWaitingOk returns a tuple with the AnswersWaiting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswersWaiting

`func (o *FactCheckSummaryResponse) SetAnswersWaiting(v int32)`

SetAnswersWaiting sets AnswersWaiting field to given value.

### HasAnswersWaiting

`func (o *FactCheckSummaryResponse) HasAnswersWaiting() bool`

HasAnswersWaiting returns a boolean if a field has been set.

### GetFindingsVerifying

`func (o *FactCheckSummaryResponse) GetFindingsVerifying() int32`

GetFindingsVerifying returns the FindingsVerifying field if non-nil, zero value otherwise.

### GetFindingsVerifyingOk

`func (o *FactCheckSummaryResponse) GetFindingsVerifyingOk() (*int32, bool)`

GetFindingsVerifyingOk returns a tuple with the FindingsVerifying field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFindingsVerifying

`func (o *FactCheckSummaryResponse) SetFindingsVerifying(v int32)`

SetFindingsVerifying sets FindingsVerifying field to given value.

### HasFindingsVerifying

`func (o *FactCheckSummaryResponse) HasFindingsVerifying() bool`

HasFindingsVerifying returns a boolean if a field has been set.

### GetFindings

`func (o *FactCheckSummaryResponse) GetFindings() FactCheckSummaryResponseFindings`

GetFindings returns the Findings field if non-nil, zero value otherwise.

### GetFindingsOk

`func (o *FactCheckSummaryResponse) GetFindingsOk() (*FactCheckSummaryResponseFindings, bool)`

GetFindingsOk returns a tuple with the Findings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFindings

`func (o *FactCheckSummaryResponse) SetFindings(v FactCheckSummaryResponseFindings)`

SetFindings sets Findings field to given value.


### GetPagesStatingErrors

`func (o *FactCheckSummaryResponse) GetPagesStatingErrors() int32`

GetPagesStatingErrors returns the PagesStatingErrors field if non-nil, zero value otherwise.

### GetPagesStatingErrorsOk

`func (o *FactCheckSummaryResponse) GetPagesStatingErrorsOk() (*int32, bool)`

GetPagesStatingErrorsOk returns a tuple with the PagesStatingErrors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPagesStatingErrors

`func (o *FactCheckSummaryResponse) SetPagesStatingErrors(v int32)`

SetPagesStatingErrors sets PagesStatingErrors field to given value.

### HasPagesStatingErrors

`func (o *FactCheckSummaryResponse) HasPagesStatingErrors() bool`

HasPagesStatingErrors returns a boolean if a field has been set.

### GetGranularity

`func (o *FactCheckSummaryResponse) GetGranularity() string`

GetGranularity returns the Granularity field if non-nil, zero value otherwise.

### GetGranularityOk

`func (o *FactCheckSummaryResponse) GetGranularityOk() (*string, bool)`

GetGranularityOk returns a tuple with the Granularity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularity

`func (o *FactCheckSummaryResponse) SetGranularity(v string)`

SetGranularity sets Granularity field to given value.

### HasGranularity

`func (o *FactCheckSummaryResponse) HasGranularity() bool`

HasGranularity returns a boolean if a field has been set.

### SetGranularityNil

`func (o *FactCheckSummaryResponse) SetGranularityNil(b bool)`

 SetGranularityNil sets the value for Granularity to be an explicit nil

### UnsetGranularity
`func (o *FactCheckSummaryResponse) UnsetGranularity()`

UnsetGranularity ensures that no value is present for Granularity, not even an explicit nil
### GetAccuracySeries

`func (o *FactCheckSummaryResponse) GetAccuracySeries() []FactCheckSeriesPoint`

GetAccuracySeries returns the AccuracySeries field if non-nil, zero value otherwise.

### GetAccuracySeriesOk

`func (o *FactCheckSummaryResponse) GetAccuracySeriesOk() (*[]FactCheckSeriesPoint, bool)`

GetAccuracySeriesOk returns a tuple with the AccuracySeries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccuracySeries

`func (o *FactCheckSummaryResponse) SetAccuracySeries(v []FactCheckSeriesPoint)`

SetAccuracySeries sets AccuracySeries field to given value.


### GetAppUrl

`func (o *FactCheckSummaryResponse) GetAppUrl() string`

GetAppUrl returns the AppUrl field if non-nil, zero value otherwise.

### GetAppUrlOk

`func (o *FactCheckSummaryResponse) GetAppUrlOk() (*string, bool)`

GetAppUrlOk returns a tuple with the AppUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppUrl

`func (o *FactCheckSummaryResponse) SetAppUrl(v string)`

SetAppUrl sets AppUrl field to given value.

### HasAppUrl

`func (o *FactCheckSummaryResponse) HasAppUrl() bool`

HasAppUrl returns a boolean if a field has been set.

### GetRequestId

`func (o *FactCheckSummaryResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *FactCheckSummaryResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *FactCheckSummaryResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *FactCheckSummaryResponse) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# FactCheckFindingResponse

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
**ProjectId** | **int32** |  | 
**FactSheet** | Pointer to [**NullableFactCheckSheetRef**](FactCheckSheetRef.md) |  | [optional] 
**From** | Pointer to **string** |  | [optional] 
**To** | Pointer to **string** |  | [optional] 
**Explanation** | Pointer to **NullableString** | Why the claim is wrong | [optional] 
**EvidenceQuote** | Pointer to **NullableString** | What the brand&#39;s site says | [optional] 
**EvidenceUrl** | Pointer to **NullableString** |  | [optional] 
**Outdated** | Pointer to **bool** | The claim was true once; the site has since changed | [optional] 
**FirstSeenAt** | Pointer to **NullableTime** |  | [optional] 
**LastSeenAt** | Pointer to **NullableTime** |  | [optional] 
**OwnSite** | Pointer to **bool** | A page of the brand&#39;s own site states it | [optional] 
**Fact** | Pointer to [**NullableFactCheckFindingResponseAllOfFact**](FactCheckFindingResponseAllOfFact.md) |  | [optional] 
**Answers** | **int32** | Answers in the window that repeat it | 
**Share** | **float32** | Percentage of the answers checked in the window that repeat it, 0 to 100 | 
**Models** | [**[]FactCheckFindingResponseAllOfModels**](FactCheckFindingResponseAllOfModels.md) | Answers that repeat it per AI model, all time | 
**Examples** | [**[]FactCheckFindingResponseAllOfExamples**](FactCheckFindingResponseAllOfExamples.md) | The latest answers that repeat it, all time (at most 5) | 
**PagesChecked** | Pointer to **bool** | False while the cited pages are still being read | [optional] 
**Pages** | [**[]FactCheckFindingResponseAllOfPages**](FactCheckFindingResponseAllOfPages.md) | Cited pages that state the error | 
**Granularity** | Pointer to **NullableString** | The tracking period of series: day, week or month; null for a not_error finding | [optional] 
**Series** | [**[]FactCheckSeriesPoint**](FactCheckSeriesPoint.md) | Share of the answers checked that repeat it, per tracking period | 
**FixImpact** | Pointer to [**NullableFactCheckFindingResponseAllOfFixImpact**](FactCheckFindingResponseAllOfFixImpact.md) |  | [optional] 
**AppUrl** | Pointer to **string** |  | [optional] 
**RequestId** | Pointer to **string** |  | [optional] 

## Methods

### NewFactCheckFindingResponse

`func NewFactCheckFindingResponse(id int32, title string, topic string, severity string, status string, projectId int32, answers int32, share float32, models []FactCheckFindingResponseAllOfModels, examples []FactCheckFindingResponseAllOfExamples, pages []FactCheckFindingResponseAllOfPages, series []FactCheckSeriesPoint, ) *FactCheckFindingResponse`

NewFactCheckFindingResponse instantiates a new FactCheckFindingResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckFindingResponseWithDefaults

`func NewFactCheckFindingResponseWithDefaults() *FactCheckFindingResponse`

NewFactCheckFindingResponseWithDefaults instantiates a new FactCheckFindingResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FactCheckFindingResponse) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FactCheckFindingResponse) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FactCheckFindingResponse) SetId(v int32)`

SetId sets Id field to given value.


### GetTitle

`func (o *FactCheckFindingResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *FactCheckFindingResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *FactCheckFindingResponse) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetTruth

`func (o *FactCheckFindingResponse) GetTruth() string`

GetTruth returns the Truth field if non-nil, zero value otherwise.

### GetTruthOk

`func (o *FactCheckFindingResponse) GetTruthOk() (*string, bool)`

GetTruthOk returns a tuple with the Truth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruth

`func (o *FactCheckFindingResponse) SetTruth(v string)`

SetTruth sets Truth field to given value.

### HasTruth

`func (o *FactCheckFindingResponse) HasTruth() bool`

HasTruth returns a boolean if a field has been set.

### SetTruthNil

`func (o *FactCheckFindingResponse) SetTruthNil(b bool)`

 SetTruthNil sets the value for Truth to be an explicit nil

### UnsetTruth
`func (o *FactCheckFindingResponse) UnsetTruth()`

UnsetTruth ensures that no value is present for Truth, not even an explicit nil
### GetTopic

`func (o *FactCheckFindingResponse) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *FactCheckFindingResponse) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *FactCheckFindingResponse) SetTopic(v string)`

SetTopic sets Topic field to given value.


### GetSeverity

`func (o *FactCheckFindingResponse) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *FactCheckFindingResponse) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *FactCheckFindingResponse) SetSeverity(v string)`

SetSeverity sets Severity field to given value.


### GetStatus

`func (o *FactCheckFindingResponse) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FactCheckFindingResponse) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FactCheckFindingResponse) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetFixedAt

`func (o *FactCheckFindingResponse) GetFixedAt() time.Time`

GetFixedAt returns the FixedAt field if non-nil, zero value otherwise.

### GetFixedAtOk

`func (o *FactCheckFindingResponse) GetFixedAtOk() (*time.Time, bool)`

GetFixedAtOk returns a tuple with the FixedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixedAt

`func (o *FactCheckFindingResponse) SetFixedAt(v time.Time)`

SetFixedAt sets FixedAt field to given value.

### HasFixedAt

`func (o *FactCheckFindingResponse) HasFixedAt() bool`

HasFixedAt returns a boolean if a field has been set.

### SetFixedAtNil

`func (o *FactCheckFindingResponse) SetFixedAtNil(b bool)`

 SetFixedAtNil sets the value for FixedAt to be an explicit nil

### UnsetFixedAt
`func (o *FactCheckFindingResponse) UnsetFixedAt()`

UnsetFixedAt ensures that no value is present for FixedAt, not even an explicit nil
### GetProjectId

`func (o *FactCheckFindingResponse) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *FactCheckFindingResponse) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *FactCheckFindingResponse) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetFactSheet

`func (o *FactCheckFindingResponse) GetFactSheet() FactCheckSheetRef`

GetFactSheet returns the FactSheet field if non-nil, zero value otherwise.

### GetFactSheetOk

`func (o *FactCheckFindingResponse) GetFactSheetOk() (*FactCheckSheetRef, bool)`

GetFactSheetOk returns a tuple with the FactSheet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFactSheet

`func (o *FactCheckFindingResponse) SetFactSheet(v FactCheckSheetRef)`

SetFactSheet sets FactSheet field to given value.

### HasFactSheet

`func (o *FactCheckFindingResponse) HasFactSheet() bool`

HasFactSheet returns a boolean if a field has been set.

### SetFactSheetNil

`func (o *FactCheckFindingResponse) SetFactSheetNil(b bool)`

 SetFactSheetNil sets the value for FactSheet to be an explicit nil

### UnsetFactSheet
`func (o *FactCheckFindingResponse) UnsetFactSheet()`

UnsetFactSheet ensures that no value is present for FactSheet, not even an explicit nil
### GetFrom

`func (o *FactCheckFindingResponse) GetFrom() string`

GetFrom returns the From field if non-nil, zero value otherwise.

### GetFromOk

`func (o *FactCheckFindingResponse) GetFromOk() (*string, bool)`

GetFromOk returns a tuple with the From field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrom

`func (o *FactCheckFindingResponse) SetFrom(v string)`

SetFrom sets From field to given value.

### HasFrom

`func (o *FactCheckFindingResponse) HasFrom() bool`

HasFrom returns a boolean if a field has been set.

### GetTo

`func (o *FactCheckFindingResponse) GetTo() string`

GetTo returns the To field if non-nil, zero value otherwise.

### GetToOk

`func (o *FactCheckFindingResponse) GetToOk() (*string, bool)`

GetToOk returns a tuple with the To field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTo

`func (o *FactCheckFindingResponse) SetTo(v string)`

SetTo sets To field to given value.

### HasTo

`func (o *FactCheckFindingResponse) HasTo() bool`

HasTo returns a boolean if a field has been set.

### GetExplanation

`func (o *FactCheckFindingResponse) GetExplanation() string`

GetExplanation returns the Explanation field if non-nil, zero value otherwise.

### GetExplanationOk

`func (o *FactCheckFindingResponse) GetExplanationOk() (*string, bool)`

GetExplanationOk returns a tuple with the Explanation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExplanation

`func (o *FactCheckFindingResponse) SetExplanation(v string)`

SetExplanation sets Explanation field to given value.

### HasExplanation

`func (o *FactCheckFindingResponse) HasExplanation() bool`

HasExplanation returns a boolean if a field has been set.

### SetExplanationNil

`func (o *FactCheckFindingResponse) SetExplanationNil(b bool)`

 SetExplanationNil sets the value for Explanation to be an explicit nil

### UnsetExplanation
`func (o *FactCheckFindingResponse) UnsetExplanation()`

UnsetExplanation ensures that no value is present for Explanation, not even an explicit nil
### GetEvidenceQuote

`func (o *FactCheckFindingResponse) GetEvidenceQuote() string`

GetEvidenceQuote returns the EvidenceQuote field if non-nil, zero value otherwise.

### GetEvidenceQuoteOk

`func (o *FactCheckFindingResponse) GetEvidenceQuoteOk() (*string, bool)`

GetEvidenceQuoteOk returns a tuple with the EvidenceQuote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceQuote

`func (o *FactCheckFindingResponse) SetEvidenceQuote(v string)`

SetEvidenceQuote sets EvidenceQuote field to given value.

### HasEvidenceQuote

`func (o *FactCheckFindingResponse) HasEvidenceQuote() bool`

HasEvidenceQuote returns a boolean if a field has been set.

### SetEvidenceQuoteNil

`func (o *FactCheckFindingResponse) SetEvidenceQuoteNil(b bool)`

 SetEvidenceQuoteNil sets the value for EvidenceQuote to be an explicit nil

### UnsetEvidenceQuote
`func (o *FactCheckFindingResponse) UnsetEvidenceQuote()`

UnsetEvidenceQuote ensures that no value is present for EvidenceQuote, not even an explicit nil
### GetEvidenceUrl

`func (o *FactCheckFindingResponse) GetEvidenceUrl() string`

GetEvidenceUrl returns the EvidenceUrl field if non-nil, zero value otherwise.

### GetEvidenceUrlOk

`func (o *FactCheckFindingResponse) GetEvidenceUrlOk() (*string, bool)`

GetEvidenceUrlOk returns a tuple with the EvidenceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceUrl

`func (o *FactCheckFindingResponse) SetEvidenceUrl(v string)`

SetEvidenceUrl sets EvidenceUrl field to given value.

### HasEvidenceUrl

`func (o *FactCheckFindingResponse) HasEvidenceUrl() bool`

HasEvidenceUrl returns a boolean if a field has been set.

### SetEvidenceUrlNil

`func (o *FactCheckFindingResponse) SetEvidenceUrlNil(b bool)`

 SetEvidenceUrlNil sets the value for EvidenceUrl to be an explicit nil

### UnsetEvidenceUrl
`func (o *FactCheckFindingResponse) UnsetEvidenceUrl()`

UnsetEvidenceUrl ensures that no value is present for EvidenceUrl, not even an explicit nil
### GetOutdated

`func (o *FactCheckFindingResponse) GetOutdated() bool`

GetOutdated returns the Outdated field if non-nil, zero value otherwise.

### GetOutdatedOk

`func (o *FactCheckFindingResponse) GetOutdatedOk() (*bool, bool)`

GetOutdatedOk returns a tuple with the Outdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutdated

`func (o *FactCheckFindingResponse) SetOutdated(v bool)`

SetOutdated sets Outdated field to given value.

### HasOutdated

`func (o *FactCheckFindingResponse) HasOutdated() bool`

HasOutdated returns a boolean if a field has been set.

### GetFirstSeenAt

`func (o *FactCheckFindingResponse) GetFirstSeenAt() time.Time`

GetFirstSeenAt returns the FirstSeenAt field if non-nil, zero value otherwise.

### GetFirstSeenAtOk

`func (o *FactCheckFindingResponse) GetFirstSeenAtOk() (*time.Time, bool)`

GetFirstSeenAtOk returns a tuple with the FirstSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeenAt

`func (o *FactCheckFindingResponse) SetFirstSeenAt(v time.Time)`

SetFirstSeenAt sets FirstSeenAt field to given value.

### HasFirstSeenAt

`func (o *FactCheckFindingResponse) HasFirstSeenAt() bool`

HasFirstSeenAt returns a boolean if a field has been set.

### SetFirstSeenAtNil

`func (o *FactCheckFindingResponse) SetFirstSeenAtNil(b bool)`

 SetFirstSeenAtNil sets the value for FirstSeenAt to be an explicit nil

### UnsetFirstSeenAt
`func (o *FactCheckFindingResponse) UnsetFirstSeenAt()`

UnsetFirstSeenAt ensures that no value is present for FirstSeenAt, not even an explicit nil
### GetLastSeenAt

`func (o *FactCheckFindingResponse) GetLastSeenAt() time.Time`

GetLastSeenAt returns the LastSeenAt field if non-nil, zero value otherwise.

### GetLastSeenAtOk

`func (o *FactCheckFindingResponse) GetLastSeenAtOk() (*time.Time, bool)`

GetLastSeenAtOk returns a tuple with the LastSeenAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeenAt

`func (o *FactCheckFindingResponse) SetLastSeenAt(v time.Time)`

SetLastSeenAt sets LastSeenAt field to given value.

### HasLastSeenAt

`func (o *FactCheckFindingResponse) HasLastSeenAt() bool`

HasLastSeenAt returns a boolean if a field has been set.

### SetLastSeenAtNil

`func (o *FactCheckFindingResponse) SetLastSeenAtNil(b bool)`

 SetLastSeenAtNil sets the value for LastSeenAt to be an explicit nil

### UnsetLastSeenAt
`func (o *FactCheckFindingResponse) UnsetLastSeenAt()`

UnsetLastSeenAt ensures that no value is present for LastSeenAt, not even an explicit nil
### GetOwnSite

`func (o *FactCheckFindingResponse) GetOwnSite() bool`

GetOwnSite returns the OwnSite field if non-nil, zero value otherwise.

### GetOwnSiteOk

`func (o *FactCheckFindingResponse) GetOwnSiteOk() (*bool, bool)`

GetOwnSiteOk returns a tuple with the OwnSite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnSite

`func (o *FactCheckFindingResponse) SetOwnSite(v bool)`

SetOwnSite sets OwnSite field to given value.

### HasOwnSite

`func (o *FactCheckFindingResponse) HasOwnSite() bool`

HasOwnSite returns a boolean if a field has been set.

### GetFact

`func (o *FactCheckFindingResponse) GetFact() FactCheckFindingResponseAllOfFact`

GetFact returns the Fact field if non-nil, zero value otherwise.

### GetFactOk

`func (o *FactCheckFindingResponse) GetFactOk() (*FactCheckFindingResponseAllOfFact, bool)`

GetFactOk returns a tuple with the Fact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFact

`func (o *FactCheckFindingResponse) SetFact(v FactCheckFindingResponseAllOfFact)`

SetFact sets Fact field to given value.

### HasFact

`func (o *FactCheckFindingResponse) HasFact() bool`

HasFact returns a boolean if a field has been set.

### SetFactNil

`func (o *FactCheckFindingResponse) SetFactNil(b bool)`

 SetFactNil sets the value for Fact to be an explicit nil

### UnsetFact
`func (o *FactCheckFindingResponse) UnsetFact()`

UnsetFact ensures that no value is present for Fact, not even an explicit nil
### GetAnswers

`func (o *FactCheckFindingResponse) GetAnswers() int32`

GetAnswers returns the Answers field if non-nil, zero value otherwise.

### GetAnswersOk

`func (o *FactCheckFindingResponse) GetAnswersOk() (*int32, bool)`

GetAnswersOk returns a tuple with the Answers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswers

`func (o *FactCheckFindingResponse) SetAnswers(v int32)`

SetAnswers sets Answers field to given value.


### GetShare

`func (o *FactCheckFindingResponse) GetShare() float32`

GetShare returns the Share field if non-nil, zero value otherwise.

### GetShareOk

`func (o *FactCheckFindingResponse) GetShareOk() (*float32, bool)`

GetShareOk returns a tuple with the Share field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShare

`func (o *FactCheckFindingResponse) SetShare(v float32)`

SetShare sets Share field to given value.


### GetModels

`func (o *FactCheckFindingResponse) GetModels() []FactCheckFindingResponseAllOfModels`

GetModels returns the Models field if non-nil, zero value otherwise.

### GetModelsOk

`func (o *FactCheckFindingResponse) GetModelsOk() (*[]FactCheckFindingResponseAllOfModels, bool)`

GetModelsOk returns a tuple with the Models field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModels

`func (o *FactCheckFindingResponse) SetModels(v []FactCheckFindingResponseAllOfModels)`

SetModels sets Models field to given value.


### GetExamples

`func (o *FactCheckFindingResponse) GetExamples() []FactCheckFindingResponseAllOfExamples`

GetExamples returns the Examples field if non-nil, zero value otherwise.

### GetExamplesOk

`func (o *FactCheckFindingResponse) GetExamplesOk() (*[]FactCheckFindingResponseAllOfExamples, bool)`

GetExamplesOk returns a tuple with the Examples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExamples

`func (o *FactCheckFindingResponse) SetExamples(v []FactCheckFindingResponseAllOfExamples)`

SetExamples sets Examples field to given value.


### GetPagesChecked

`func (o *FactCheckFindingResponse) GetPagesChecked() bool`

GetPagesChecked returns the PagesChecked field if non-nil, zero value otherwise.

### GetPagesCheckedOk

`func (o *FactCheckFindingResponse) GetPagesCheckedOk() (*bool, bool)`

GetPagesCheckedOk returns a tuple with the PagesChecked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPagesChecked

`func (o *FactCheckFindingResponse) SetPagesChecked(v bool)`

SetPagesChecked sets PagesChecked field to given value.

### HasPagesChecked

`func (o *FactCheckFindingResponse) HasPagesChecked() bool`

HasPagesChecked returns a boolean if a field has been set.

### GetPages

`func (o *FactCheckFindingResponse) GetPages() []FactCheckFindingResponseAllOfPages`

GetPages returns the Pages field if non-nil, zero value otherwise.

### GetPagesOk

`func (o *FactCheckFindingResponse) GetPagesOk() (*[]FactCheckFindingResponseAllOfPages, bool)`

GetPagesOk returns a tuple with the Pages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPages

`func (o *FactCheckFindingResponse) SetPages(v []FactCheckFindingResponseAllOfPages)`

SetPages sets Pages field to given value.


### GetGranularity

`func (o *FactCheckFindingResponse) GetGranularity() string`

GetGranularity returns the Granularity field if non-nil, zero value otherwise.

### GetGranularityOk

`func (o *FactCheckFindingResponse) GetGranularityOk() (*string, bool)`

GetGranularityOk returns a tuple with the Granularity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGranularity

`func (o *FactCheckFindingResponse) SetGranularity(v string)`

SetGranularity sets Granularity field to given value.

### HasGranularity

`func (o *FactCheckFindingResponse) HasGranularity() bool`

HasGranularity returns a boolean if a field has been set.

### SetGranularityNil

`func (o *FactCheckFindingResponse) SetGranularityNil(b bool)`

 SetGranularityNil sets the value for Granularity to be an explicit nil

### UnsetGranularity
`func (o *FactCheckFindingResponse) UnsetGranularity()`

UnsetGranularity ensures that no value is present for Granularity, not even an explicit nil
### GetSeries

`func (o *FactCheckFindingResponse) GetSeries() []FactCheckSeriesPoint`

GetSeries returns the Series field if non-nil, zero value otherwise.

### GetSeriesOk

`func (o *FactCheckFindingResponse) GetSeriesOk() (*[]FactCheckSeriesPoint, bool)`

GetSeriesOk returns a tuple with the Series field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeries

`func (o *FactCheckFindingResponse) SetSeries(v []FactCheckSeriesPoint)`

SetSeries sets Series field to given value.


### GetFixImpact

`func (o *FactCheckFindingResponse) GetFixImpact() FactCheckFindingResponseAllOfFixImpact`

GetFixImpact returns the FixImpact field if non-nil, zero value otherwise.

### GetFixImpactOk

`func (o *FactCheckFindingResponse) GetFixImpactOk() (*FactCheckFindingResponseAllOfFixImpact, bool)`

GetFixImpactOk returns a tuple with the FixImpact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixImpact

`func (o *FactCheckFindingResponse) SetFixImpact(v FactCheckFindingResponseAllOfFixImpact)`

SetFixImpact sets FixImpact field to given value.

### HasFixImpact

`func (o *FactCheckFindingResponse) HasFixImpact() bool`

HasFixImpact returns a boolean if a field has been set.

### SetFixImpactNil

`func (o *FactCheckFindingResponse) SetFixImpactNil(b bool)`

 SetFixImpactNil sets the value for FixImpact to be an explicit nil

### UnsetFixImpact
`func (o *FactCheckFindingResponse) UnsetFixImpact()`

UnsetFixImpact ensures that no value is present for FixImpact, not even an explicit nil
### GetAppUrl

`func (o *FactCheckFindingResponse) GetAppUrl() string`

GetAppUrl returns the AppUrl field if non-nil, zero value otherwise.

### GetAppUrlOk

`func (o *FactCheckFindingResponse) GetAppUrlOk() (*string, bool)`

GetAppUrlOk returns a tuple with the AppUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppUrl

`func (o *FactCheckFindingResponse) SetAppUrl(v string)`

SetAppUrl sets AppUrl field to given value.

### HasAppUrl

`func (o *FactCheckFindingResponse) HasAppUrl() bool`

HasAppUrl returns a boolean if a field has been set.

### GetRequestId

`func (o *FactCheckFindingResponse) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *FactCheckFindingResponse) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *FactCheckFindingResponse) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *FactCheckFindingResponse) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



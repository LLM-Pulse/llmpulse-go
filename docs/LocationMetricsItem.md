# LocationMetricsItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Location** | Pointer to [**LocationMetricsLocation**](LocationMetricsLocation.md) |  | [optional] 
**Answers** | Pointer to **int32** |  | [optional] 
**Mentions** | Pointer to **int32** |  | [optional] 
**MentionRate** | Pointer to **NullableFloat32** |  | [optional] 
**CountryBaselineMentionRate** | Pointer to **NullableFloat32** |  | [optional] 
**DeltaVsCountryPp** | Pointer to **NullableFloat32** |  | [optional] 
**AiVisibilityScore** | Pointer to **NullableFloat32** |  | [optional] 
**AvgPosition** | Pointer to **NullableFloat32** |  | [optional] 
**Leader** | Pointer to [**NullableLocationMetricsLeader**](LocationMetricsLeader.md) |  | [optional] 
**ModelsAsked** | Pointer to **[]string** |  | [optional] 
**ModelsEnabledCount** | Pointer to **int32** |  | [optional] 
**ByModel** | Pointer to [**[]LocationMetricsByModel**](LocationMetricsByModel.md) |  | [optional] 

## Methods

### NewLocationMetricsItem

`func NewLocationMetricsItem() *LocationMetricsItem`

NewLocationMetricsItem instantiates a new LocationMetricsItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLocationMetricsItemWithDefaults

`func NewLocationMetricsItemWithDefaults() *LocationMetricsItem`

NewLocationMetricsItemWithDefaults instantiates a new LocationMetricsItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLocation

`func (o *LocationMetricsItem) GetLocation() LocationMetricsLocation`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *LocationMetricsItem) GetLocationOk() (*LocationMetricsLocation, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *LocationMetricsItem) SetLocation(v LocationMetricsLocation)`

SetLocation sets Location field to given value.

### HasLocation

`func (o *LocationMetricsItem) HasLocation() bool`

HasLocation returns a boolean if a field has been set.

### GetAnswers

`func (o *LocationMetricsItem) GetAnswers() int32`

GetAnswers returns the Answers field if non-nil, zero value otherwise.

### GetAnswersOk

`func (o *LocationMetricsItem) GetAnswersOk() (*int32, bool)`

GetAnswersOk returns a tuple with the Answers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswers

`func (o *LocationMetricsItem) SetAnswers(v int32)`

SetAnswers sets Answers field to given value.

### HasAnswers

`func (o *LocationMetricsItem) HasAnswers() bool`

HasAnswers returns a boolean if a field has been set.

### GetMentions

`func (o *LocationMetricsItem) GetMentions() int32`

GetMentions returns the Mentions field if non-nil, zero value otherwise.

### GetMentionsOk

`func (o *LocationMetricsItem) GetMentionsOk() (*int32, bool)`

GetMentionsOk returns a tuple with the Mentions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMentions

`func (o *LocationMetricsItem) SetMentions(v int32)`

SetMentions sets Mentions field to given value.

### HasMentions

`func (o *LocationMetricsItem) HasMentions() bool`

HasMentions returns a boolean if a field has been set.

### GetMentionRate

`func (o *LocationMetricsItem) GetMentionRate() float32`

GetMentionRate returns the MentionRate field if non-nil, zero value otherwise.

### GetMentionRateOk

`func (o *LocationMetricsItem) GetMentionRateOk() (*float32, bool)`

GetMentionRateOk returns a tuple with the MentionRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMentionRate

`func (o *LocationMetricsItem) SetMentionRate(v float32)`

SetMentionRate sets MentionRate field to given value.

### HasMentionRate

`func (o *LocationMetricsItem) HasMentionRate() bool`

HasMentionRate returns a boolean if a field has been set.

### SetMentionRateNil

`func (o *LocationMetricsItem) SetMentionRateNil(b bool)`

 SetMentionRateNil sets the value for MentionRate to be an explicit nil

### UnsetMentionRate
`func (o *LocationMetricsItem) UnsetMentionRate()`

UnsetMentionRate ensures that no value is present for MentionRate, not even an explicit nil
### GetCountryBaselineMentionRate

`func (o *LocationMetricsItem) GetCountryBaselineMentionRate() float32`

GetCountryBaselineMentionRate returns the CountryBaselineMentionRate field if non-nil, zero value otherwise.

### GetCountryBaselineMentionRateOk

`func (o *LocationMetricsItem) GetCountryBaselineMentionRateOk() (*float32, bool)`

GetCountryBaselineMentionRateOk returns a tuple with the CountryBaselineMentionRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryBaselineMentionRate

`func (o *LocationMetricsItem) SetCountryBaselineMentionRate(v float32)`

SetCountryBaselineMentionRate sets CountryBaselineMentionRate field to given value.

### HasCountryBaselineMentionRate

`func (o *LocationMetricsItem) HasCountryBaselineMentionRate() bool`

HasCountryBaselineMentionRate returns a boolean if a field has been set.

### SetCountryBaselineMentionRateNil

`func (o *LocationMetricsItem) SetCountryBaselineMentionRateNil(b bool)`

 SetCountryBaselineMentionRateNil sets the value for CountryBaselineMentionRate to be an explicit nil

### UnsetCountryBaselineMentionRate
`func (o *LocationMetricsItem) UnsetCountryBaselineMentionRate()`

UnsetCountryBaselineMentionRate ensures that no value is present for CountryBaselineMentionRate, not even an explicit nil
### GetDeltaVsCountryPp

`func (o *LocationMetricsItem) GetDeltaVsCountryPp() float32`

GetDeltaVsCountryPp returns the DeltaVsCountryPp field if non-nil, zero value otherwise.

### GetDeltaVsCountryPpOk

`func (o *LocationMetricsItem) GetDeltaVsCountryPpOk() (*float32, bool)`

GetDeltaVsCountryPpOk returns a tuple with the DeltaVsCountryPp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeltaVsCountryPp

`func (o *LocationMetricsItem) SetDeltaVsCountryPp(v float32)`

SetDeltaVsCountryPp sets DeltaVsCountryPp field to given value.

### HasDeltaVsCountryPp

`func (o *LocationMetricsItem) HasDeltaVsCountryPp() bool`

HasDeltaVsCountryPp returns a boolean if a field has been set.

### SetDeltaVsCountryPpNil

`func (o *LocationMetricsItem) SetDeltaVsCountryPpNil(b bool)`

 SetDeltaVsCountryPpNil sets the value for DeltaVsCountryPp to be an explicit nil

### UnsetDeltaVsCountryPp
`func (o *LocationMetricsItem) UnsetDeltaVsCountryPp()`

UnsetDeltaVsCountryPp ensures that no value is present for DeltaVsCountryPp, not even an explicit nil
### GetAiVisibilityScore

`func (o *LocationMetricsItem) GetAiVisibilityScore() float32`

GetAiVisibilityScore returns the AiVisibilityScore field if non-nil, zero value otherwise.

### GetAiVisibilityScoreOk

`func (o *LocationMetricsItem) GetAiVisibilityScoreOk() (*float32, bool)`

GetAiVisibilityScoreOk returns a tuple with the AiVisibilityScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiVisibilityScore

`func (o *LocationMetricsItem) SetAiVisibilityScore(v float32)`

SetAiVisibilityScore sets AiVisibilityScore field to given value.

### HasAiVisibilityScore

`func (o *LocationMetricsItem) HasAiVisibilityScore() bool`

HasAiVisibilityScore returns a boolean if a field has been set.

### SetAiVisibilityScoreNil

`func (o *LocationMetricsItem) SetAiVisibilityScoreNil(b bool)`

 SetAiVisibilityScoreNil sets the value for AiVisibilityScore to be an explicit nil

### UnsetAiVisibilityScore
`func (o *LocationMetricsItem) UnsetAiVisibilityScore()`

UnsetAiVisibilityScore ensures that no value is present for AiVisibilityScore, not even an explicit nil
### GetAvgPosition

`func (o *LocationMetricsItem) GetAvgPosition() float32`

GetAvgPosition returns the AvgPosition field if non-nil, zero value otherwise.

### GetAvgPositionOk

`func (o *LocationMetricsItem) GetAvgPositionOk() (*float32, bool)`

GetAvgPositionOk returns a tuple with the AvgPosition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvgPosition

`func (o *LocationMetricsItem) SetAvgPosition(v float32)`

SetAvgPosition sets AvgPosition field to given value.

### HasAvgPosition

`func (o *LocationMetricsItem) HasAvgPosition() bool`

HasAvgPosition returns a boolean if a field has been set.

### SetAvgPositionNil

`func (o *LocationMetricsItem) SetAvgPositionNil(b bool)`

 SetAvgPositionNil sets the value for AvgPosition to be an explicit nil

### UnsetAvgPosition
`func (o *LocationMetricsItem) UnsetAvgPosition()`

UnsetAvgPosition ensures that no value is present for AvgPosition, not even an explicit nil
### GetLeader

`func (o *LocationMetricsItem) GetLeader() LocationMetricsLeader`

GetLeader returns the Leader field if non-nil, zero value otherwise.

### GetLeaderOk

`func (o *LocationMetricsItem) GetLeaderOk() (*LocationMetricsLeader, bool)`

GetLeaderOk returns a tuple with the Leader field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLeader

`func (o *LocationMetricsItem) SetLeader(v LocationMetricsLeader)`

SetLeader sets Leader field to given value.

### HasLeader

`func (o *LocationMetricsItem) HasLeader() bool`

HasLeader returns a boolean if a field has been set.

### SetLeaderNil

`func (o *LocationMetricsItem) SetLeaderNil(b bool)`

 SetLeaderNil sets the value for Leader to be an explicit nil

### UnsetLeader
`func (o *LocationMetricsItem) UnsetLeader()`

UnsetLeader ensures that no value is present for Leader, not even an explicit nil
### GetModelsAsked

`func (o *LocationMetricsItem) GetModelsAsked() []string`

GetModelsAsked returns the ModelsAsked field if non-nil, zero value otherwise.

### GetModelsAskedOk

`func (o *LocationMetricsItem) GetModelsAskedOk() (*[]string, bool)`

GetModelsAskedOk returns a tuple with the ModelsAsked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelsAsked

`func (o *LocationMetricsItem) SetModelsAsked(v []string)`

SetModelsAsked sets ModelsAsked field to given value.

### HasModelsAsked

`func (o *LocationMetricsItem) HasModelsAsked() bool`

HasModelsAsked returns a boolean if a field has been set.

### GetModelsEnabledCount

`func (o *LocationMetricsItem) GetModelsEnabledCount() int32`

GetModelsEnabledCount returns the ModelsEnabledCount field if non-nil, zero value otherwise.

### GetModelsEnabledCountOk

`func (o *LocationMetricsItem) GetModelsEnabledCountOk() (*int32, bool)`

GetModelsEnabledCountOk returns a tuple with the ModelsEnabledCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModelsEnabledCount

`func (o *LocationMetricsItem) SetModelsEnabledCount(v int32)`

SetModelsEnabledCount sets ModelsEnabledCount field to given value.

### HasModelsEnabledCount

`func (o *LocationMetricsItem) HasModelsEnabledCount() bool`

HasModelsEnabledCount returns a boolean if a field has been set.

### GetByModel

`func (o *LocationMetricsItem) GetByModel() []LocationMetricsByModel`

GetByModel returns the ByModel field if non-nil, zero value otherwise.

### GetByModelOk

`func (o *LocationMetricsItem) GetByModelOk() (*[]LocationMetricsByModel, bool)`

GetByModelOk returns a tuple with the ByModel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetByModel

`func (o *LocationMetricsItem) SetByModel(v []LocationMetricsByModel)`

SetByModel sets ByModel field to given value.

### HasByModel

`func (o *LocationMetricsItem) HasByModel() bool`

HasByModel returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



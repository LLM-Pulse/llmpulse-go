# LocationMetricsByModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Model** | Pointer to **string** |  | [optional] 
**Supported** | Pointer to **bool** |  | [optional] 
**Answers** | Pointer to **int32** |  | [optional] 
**Mentions** | Pointer to **int32** |  | [optional] 
**MentionRate** | Pointer to **NullableFloat32** |  | [optional] 

## Methods

### NewLocationMetricsByModel

`func NewLocationMetricsByModel() *LocationMetricsByModel`

NewLocationMetricsByModel instantiates a new LocationMetricsByModel object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLocationMetricsByModelWithDefaults

`func NewLocationMetricsByModelWithDefaults() *LocationMetricsByModel`

NewLocationMetricsByModelWithDefaults instantiates a new LocationMetricsByModel object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetModel

`func (o *LocationMetricsByModel) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *LocationMetricsByModel) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *LocationMetricsByModel) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *LocationMetricsByModel) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetSupported

`func (o *LocationMetricsByModel) GetSupported() bool`

GetSupported returns the Supported field if non-nil, zero value otherwise.

### GetSupportedOk

`func (o *LocationMetricsByModel) GetSupportedOk() (*bool, bool)`

GetSupportedOk returns a tuple with the Supported field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupported

`func (o *LocationMetricsByModel) SetSupported(v bool)`

SetSupported sets Supported field to given value.

### HasSupported

`func (o *LocationMetricsByModel) HasSupported() bool`

HasSupported returns a boolean if a field has been set.

### GetAnswers

`func (o *LocationMetricsByModel) GetAnswers() int32`

GetAnswers returns the Answers field if non-nil, zero value otherwise.

### GetAnswersOk

`func (o *LocationMetricsByModel) GetAnswersOk() (*int32, bool)`

GetAnswersOk returns a tuple with the Answers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswers

`func (o *LocationMetricsByModel) SetAnswers(v int32)`

SetAnswers sets Answers field to given value.

### HasAnswers

`func (o *LocationMetricsByModel) HasAnswers() bool`

HasAnswers returns a boolean if a field has been set.

### GetMentions

`func (o *LocationMetricsByModel) GetMentions() int32`

GetMentions returns the Mentions field if non-nil, zero value otherwise.

### GetMentionsOk

`func (o *LocationMetricsByModel) GetMentionsOk() (*int32, bool)`

GetMentionsOk returns a tuple with the Mentions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMentions

`func (o *LocationMetricsByModel) SetMentions(v int32)`

SetMentions sets Mentions field to given value.

### HasMentions

`func (o *LocationMetricsByModel) HasMentions() bool`

HasMentions returns a boolean if a field has been set.

### GetMentionRate

`func (o *LocationMetricsByModel) GetMentionRate() float32`

GetMentionRate returns the MentionRate field if non-nil, zero value otherwise.

### GetMentionRateOk

`func (o *LocationMetricsByModel) GetMentionRateOk() (*float32, bool)`

GetMentionRateOk returns a tuple with the MentionRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMentionRate

`func (o *LocationMetricsByModel) SetMentionRate(v float32)`

SetMentionRate sets MentionRate field to given value.

### HasMentionRate

`func (o *LocationMetricsByModel) HasMentionRate() bool`

HasMentionRate returns a boolean if a field has been set.

### SetMentionRateNil

`func (o *LocationMetricsByModel) SetMentionRateNil(b bool)`

 SetMentionRateNil sets the value for MentionRate to be an explicit nil

### UnsetMentionRate
`func (o *LocationMetricsByModel) UnsetMentionRate()`

UnsetMentionRate ensures that no value is present for MentionRate, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



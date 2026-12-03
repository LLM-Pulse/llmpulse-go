# FactCheckFindingResponseAllOfExamples

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AnswerId** | Pointer to **int32** |  | [optional] 
**PromptId** | Pointer to **NullableInt32** |  | [optional] 
**Prompt** | Pointer to **NullableString** |  | [optional] 
**Model** | Pointer to **string** |  | [optional] 
**ExecutedAt** | Pointer to **time.Time** |  | [optional] 
**Claim** | Pointer to **string** |  | [optional] 
**Quote** | Pointer to **NullableString** | The words of the answer | [optional] 
**AppUrl** | Pointer to **NullableString** | The answer in the app | [optional] 

## Methods

### NewFactCheckFindingResponseAllOfExamples

`func NewFactCheckFindingResponseAllOfExamples() *FactCheckFindingResponseAllOfExamples`

NewFactCheckFindingResponseAllOfExamples instantiates a new FactCheckFindingResponseAllOfExamples object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckFindingResponseAllOfExamplesWithDefaults

`func NewFactCheckFindingResponseAllOfExamplesWithDefaults() *FactCheckFindingResponseAllOfExamples`

NewFactCheckFindingResponseAllOfExamplesWithDefaults instantiates a new FactCheckFindingResponseAllOfExamples object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAnswerId

`func (o *FactCheckFindingResponseAllOfExamples) GetAnswerId() int32`

GetAnswerId returns the AnswerId field if non-nil, zero value otherwise.

### GetAnswerIdOk

`func (o *FactCheckFindingResponseAllOfExamples) GetAnswerIdOk() (*int32, bool)`

GetAnswerIdOk returns a tuple with the AnswerId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswerId

`func (o *FactCheckFindingResponseAllOfExamples) SetAnswerId(v int32)`

SetAnswerId sets AnswerId field to given value.

### HasAnswerId

`func (o *FactCheckFindingResponseAllOfExamples) HasAnswerId() bool`

HasAnswerId returns a boolean if a field has been set.

### GetPromptId

`func (o *FactCheckFindingResponseAllOfExamples) GetPromptId() int32`

GetPromptId returns the PromptId field if non-nil, zero value otherwise.

### GetPromptIdOk

`func (o *FactCheckFindingResponseAllOfExamples) GetPromptIdOk() (*int32, bool)`

GetPromptIdOk returns a tuple with the PromptId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromptId

`func (o *FactCheckFindingResponseAllOfExamples) SetPromptId(v int32)`

SetPromptId sets PromptId field to given value.

### HasPromptId

`func (o *FactCheckFindingResponseAllOfExamples) HasPromptId() bool`

HasPromptId returns a boolean if a field has been set.

### SetPromptIdNil

`func (o *FactCheckFindingResponseAllOfExamples) SetPromptIdNil(b bool)`

 SetPromptIdNil sets the value for PromptId to be an explicit nil

### UnsetPromptId
`func (o *FactCheckFindingResponseAllOfExamples) UnsetPromptId()`

UnsetPromptId ensures that no value is present for PromptId, not even an explicit nil
### GetPrompt

`func (o *FactCheckFindingResponseAllOfExamples) GetPrompt() string`

GetPrompt returns the Prompt field if non-nil, zero value otherwise.

### GetPromptOk

`func (o *FactCheckFindingResponseAllOfExamples) GetPromptOk() (*string, bool)`

GetPromptOk returns a tuple with the Prompt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompt

`func (o *FactCheckFindingResponseAllOfExamples) SetPrompt(v string)`

SetPrompt sets Prompt field to given value.

### HasPrompt

`func (o *FactCheckFindingResponseAllOfExamples) HasPrompt() bool`

HasPrompt returns a boolean if a field has been set.

### SetPromptNil

`func (o *FactCheckFindingResponseAllOfExamples) SetPromptNil(b bool)`

 SetPromptNil sets the value for Prompt to be an explicit nil

### UnsetPrompt
`func (o *FactCheckFindingResponseAllOfExamples) UnsetPrompt()`

UnsetPrompt ensures that no value is present for Prompt, not even an explicit nil
### GetModel

`func (o *FactCheckFindingResponseAllOfExamples) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *FactCheckFindingResponseAllOfExamples) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *FactCheckFindingResponseAllOfExamples) SetModel(v string)`

SetModel sets Model field to given value.

### HasModel

`func (o *FactCheckFindingResponseAllOfExamples) HasModel() bool`

HasModel returns a boolean if a field has been set.

### GetExecutedAt

`func (o *FactCheckFindingResponseAllOfExamples) GetExecutedAt() time.Time`

GetExecutedAt returns the ExecutedAt field if non-nil, zero value otherwise.

### GetExecutedAtOk

`func (o *FactCheckFindingResponseAllOfExamples) GetExecutedAtOk() (*time.Time, bool)`

GetExecutedAtOk returns a tuple with the ExecutedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutedAt

`func (o *FactCheckFindingResponseAllOfExamples) SetExecutedAt(v time.Time)`

SetExecutedAt sets ExecutedAt field to given value.

### HasExecutedAt

`func (o *FactCheckFindingResponseAllOfExamples) HasExecutedAt() bool`

HasExecutedAt returns a boolean if a field has been set.

### GetClaim

`func (o *FactCheckFindingResponseAllOfExamples) GetClaim() string`

GetClaim returns the Claim field if non-nil, zero value otherwise.

### GetClaimOk

`func (o *FactCheckFindingResponseAllOfExamples) GetClaimOk() (*string, bool)`

GetClaimOk returns a tuple with the Claim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClaim

`func (o *FactCheckFindingResponseAllOfExamples) SetClaim(v string)`

SetClaim sets Claim field to given value.

### HasClaim

`func (o *FactCheckFindingResponseAllOfExamples) HasClaim() bool`

HasClaim returns a boolean if a field has been set.

### GetQuote

`func (o *FactCheckFindingResponseAllOfExamples) GetQuote() string`

GetQuote returns the Quote field if non-nil, zero value otherwise.

### GetQuoteOk

`func (o *FactCheckFindingResponseAllOfExamples) GetQuoteOk() (*string, bool)`

GetQuoteOk returns a tuple with the Quote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuote

`func (o *FactCheckFindingResponseAllOfExamples) SetQuote(v string)`

SetQuote sets Quote field to given value.

### HasQuote

`func (o *FactCheckFindingResponseAllOfExamples) HasQuote() bool`

HasQuote returns a boolean if a field has been set.

### SetQuoteNil

`func (o *FactCheckFindingResponseAllOfExamples) SetQuoteNil(b bool)`

 SetQuoteNil sets the value for Quote to be an explicit nil

### UnsetQuote
`func (o *FactCheckFindingResponseAllOfExamples) UnsetQuote()`

UnsetQuote ensures that no value is present for Quote, not even an explicit nil
### GetAppUrl

`func (o *FactCheckFindingResponseAllOfExamples) GetAppUrl() string`

GetAppUrl returns the AppUrl field if non-nil, zero value otherwise.

### GetAppUrlOk

`func (o *FactCheckFindingResponseAllOfExamples) GetAppUrlOk() (*string, bool)`

GetAppUrlOk returns a tuple with the AppUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppUrl

`func (o *FactCheckFindingResponseAllOfExamples) SetAppUrl(v string)`

SetAppUrl sets AppUrl field to given value.

### HasAppUrl

`func (o *FactCheckFindingResponseAllOfExamples) HasAppUrl() bool`

HasAppUrl returns a boolean if a field has been set.

### SetAppUrlNil

`func (o *FactCheckFindingResponseAllOfExamples) SetAppUrlNil(b bool)`

 SetAppUrlNil sets the value for AppUrl to be an explicit nil

### UnsetAppUrl
`func (o *FactCheckFindingResponseAllOfExamples) UnsetAppUrl()`

UnsetAppUrl ensures that no value is present for AppUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



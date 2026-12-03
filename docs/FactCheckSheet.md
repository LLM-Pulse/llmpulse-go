# FactCheckSheet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** | Pass it as fact_sheet_id to the other Fact Check endpoints | 
**Name** | **string** |  | 
**Period** | Pointer to **NullableString** | The period its facts cover, such as 9M 2026; null when its facts are simply true now | [optional] 
**Status** | **string** | draft: checks nothing yet; active: checks answers; archived: replaced, ended or stopped, keeps its results | 
**ChecksFrom** | **string** | It checks answers from this day | 
**ChecksUntil** | Pointer to **NullableString** | The last day it checks answers, or null to check until another fact sheet replaces it | [optional] 
**Collection** | Pointer to [**NullableFactCheckSheetCollection**](FactCheckSheetCollection.md) |  | [optional] 
**Facts** | **int32** | Accepted facts it checks answers against | 
**AnswersChecked** | **int32** | Answers it checked to date | 
**Errors** | **int32** | Its confirmed errors | 
**CreatedAt** | Pointer to **time.Time** |  | [optional] 
**AppUrl** | Pointer to **string** | The fact sheet&#39;s results in the app | [optional] 

## Methods

### NewFactCheckSheet

`func NewFactCheckSheet(id int32, name string, status string, checksFrom string, facts int32, answersChecked int32, errors int32, ) *FactCheckSheet`

NewFactCheckSheet instantiates a new FactCheckSheet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckSheetWithDefaults

`func NewFactCheckSheetWithDefaults() *FactCheckSheet`

NewFactCheckSheetWithDefaults instantiates a new FactCheckSheet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FactCheckSheet) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FactCheckSheet) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FactCheckSheet) SetId(v int32)`

SetId sets Id field to given value.


### GetName

`func (o *FactCheckSheet) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FactCheckSheet) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FactCheckSheet) SetName(v string)`

SetName sets Name field to given value.


### GetPeriod

`func (o *FactCheckSheet) GetPeriod() string`

GetPeriod returns the Period field if non-nil, zero value otherwise.

### GetPeriodOk

`func (o *FactCheckSheet) GetPeriodOk() (*string, bool)`

GetPeriodOk returns a tuple with the Period field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriod

`func (o *FactCheckSheet) SetPeriod(v string)`

SetPeriod sets Period field to given value.

### HasPeriod

`func (o *FactCheckSheet) HasPeriod() bool`

HasPeriod returns a boolean if a field has been set.

### SetPeriodNil

`func (o *FactCheckSheet) SetPeriodNil(b bool)`

 SetPeriodNil sets the value for Period to be an explicit nil

### UnsetPeriod
`func (o *FactCheckSheet) UnsetPeriod()`

UnsetPeriod ensures that no value is present for Period, not even an explicit nil
### GetStatus

`func (o *FactCheckSheet) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FactCheckSheet) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FactCheckSheet) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetChecksFrom

`func (o *FactCheckSheet) GetChecksFrom() string`

GetChecksFrom returns the ChecksFrom field if non-nil, zero value otherwise.

### GetChecksFromOk

`func (o *FactCheckSheet) GetChecksFromOk() (*string, bool)`

GetChecksFromOk returns a tuple with the ChecksFrom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecksFrom

`func (o *FactCheckSheet) SetChecksFrom(v string)`

SetChecksFrom sets ChecksFrom field to given value.


### GetChecksUntil

`func (o *FactCheckSheet) GetChecksUntil() string`

GetChecksUntil returns the ChecksUntil field if non-nil, zero value otherwise.

### GetChecksUntilOk

`func (o *FactCheckSheet) GetChecksUntilOk() (*string, bool)`

GetChecksUntilOk returns a tuple with the ChecksUntil field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecksUntil

`func (o *FactCheckSheet) SetChecksUntil(v string)`

SetChecksUntil sets ChecksUntil field to given value.

### HasChecksUntil

`func (o *FactCheckSheet) HasChecksUntil() bool`

HasChecksUntil returns a boolean if a field has been set.

### SetChecksUntilNil

`func (o *FactCheckSheet) SetChecksUntilNil(b bool)`

 SetChecksUntilNil sets the value for ChecksUntil to be an explicit nil

### UnsetChecksUntil
`func (o *FactCheckSheet) UnsetChecksUntil()`

UnsetChecksUntil ensures that no value is present for ChecksUntil, not even an explicit nil
### GetCollection

`func (o *FactCheckSheet) GetCollection() FactCheckSheetCollection`

GetCollection returns the Collection field if non-nil, zero value otherwise.

### GetCollectionOk

`func (o *FactCheckSheet) GetCollectionOk() (*FactCheckSheetCollection, bool)`

GetCollectionOk returns a tuple with the Collection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollection

`func (o *FactCheckSheet) SetCollection(v FactCheckSheetCollection)`

SetCollection sets Collection field to given value.

### HasCollection

`func (o *FactCheckSheet) HasCollection() bool`

HasCollection returns a boolean if a field has been set.

### SetCollectionNil

`func (o *FactCheckSheet) SetCollectionNil(b bool)`

 SetCollectionNil sets the value for Collection to be an explicit nil

### UnsetCollection
`func (o *FactCheckSheet) UnsetCollection()`

UnsetCollection ensures that no value is present for Collection, not even an explicit nil
### GetFacts

`func (o *FactCheckSheet) GetFacts() int32`

GetFacts returns the Facts field if non-nil, zero value otherwise.

### GetFactsOk

`func (o *FactCheckSheet) GetFactsOk() (*int32, bool)`

GetFactsOk returns a tuple with the Facts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFacts

`func (o *FactCheckSheet) SetFacts(v int32)`

SetFacts sets Facts field to given value.


### GetAnswersChecked

`func (o *FactCheckSheet) GetAnswersChecked() int32`

GetAnswersChecked returns the AnswersChecked field if non-nil, zero value otherwise.

### GetAnswersCheckedOk

`func (o *FactCheckSheet) GetAnswersCheckedOk() (*int32, bool)`

GetAnswersCheckedOk returns a tuple with the AnswersChecked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnswersChecked

`func (o *FactCheckSheet) SetAnswersChecked(v int32)`

SetAnswersChecked sets AnswersChecked field to given value.


### GetErrors

`func (o *FactCheckSheet) GetErrors() int32`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *FactCheckSheet) GetErrorsOk() (*int32, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *FactCheckSheet) SetErrors(v int32)`

SetErrors sets Errors field to given value.


### GetCreatedAt

`func (o *FactCheckSheet) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *FactCheckSheet) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *FactCheckSheet) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *FactCheckSheet) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetAppUrl

`func (o *FactCheckSheet) GetAppUrl() string`

GetAppUrl returns the AppUrl field if non-nil, zero value otherwise.

### GetAppUrlOk

`func (o *FactCheckSheet) GetAppUrlOk() (*string, bool)`

GetAppUrlOk returns a tuple with the AppUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppUrl

`func (o *FactCheckSheet) SetAppUrl(v string)`

SetAppUrl sets AppUrl field to given value.

### HasAppUrl

`func (o *FactCheckSheet) HasAppUrl() bool`

HasAppUrl returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# FactCheckFindingFields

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

## Methods

### NewFactCheckFindingFields

`func NewFactCheckFindingFields(id int32, title string, topic string, severity string, status string, ) *FactCheckFindingFields`

NewFactCheckFindingFields instantiates a new FactCheckFindingFields object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckFindingFieldsWithDefaults

`func NewFactCheckFindingFieldsWithDefaults() *FactCheckFindingFields`

NewFactCheckFindingFieldsWithDefaults instantiates a new FactCheckFindingFields object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FactCheckFindingFields) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FactCheckFindingFields) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FactCheckFindingFields) SetId(v int32)`

SetId sets Id field to given value.


### GetTitle

`func (o *FactCheckFindingFields) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *FactCheckFindingFields) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *FactCheckFindingFields) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetTruth

`func (o *FactCheckFindingFields) GetTruth() string`

GetTruth returns the Truth field if non-nil, zero value otherwise.

### GetTruthOk

`func (o *FactCheckFindingFields) GetTruthOk() (*string, bool)`

GetTruthOk returns a tuple with the Truth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruth

`func (o *FactCheckFindingFields) SetTruth(v string)`

SetTruth sets Truth field to given value.

### HasTruth

`func (o *FactCheckFindingFields) HasTruth() bool`

HasTruth returns a boolean if a field has been set.

### SetTruthNil

`func (o *FactCheckFindingFields) SetTruthNil(b bool)`

 SetTruthNil sets the value for Truth to be an explicit nil

### UnsetTruth
`func (o *FactCheckFindingFields) UnsetTruth()`

UnsetTruth ensures that no value is present for Truth, not even an explicit nil
### GetTopic

`func (o *FactCheckFindingFields) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *FactCheckFindingFields) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *FactCheckFindingFields) SetTopic(v string)`

SetTopic sets Topic field to given value.


### GetSeverity

`func (o *FactCheckFindingFields) GetSeverity() string`

GetSeverity returns the Severity field if non-nil, zero value otherwise.

### GetSeverityOk

`func (o *FactCheckFindingFields) GetSeverityOk() (*string, bool)`

GetSeverityOk returns a tuple with the Severity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeverity

`func (o *FactCheckFindingFields) SetSeverity(v string)`

SetSeverity sets Severity field to given value.


### GetStatus

`func (o *FactCheckFindingFields) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FactCheckFindingFields) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FactCheckFindingFields) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetFixedAt

`func (o *FactCheckFindingFields) GetFixedAt() time.Time`

GetFixedAt returns the FixedAt field if non-nil, zero value otherwise.

### GetFixedAtOk

`func (o *FactCheckFindingFields) GetFixedAtOk() (*time.Time, bool)`

GetFixedAtOk returns a tuple with the FixedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFixedAt

`func (o *FactCheckFindingFields) SetFixedAt(v time.Time)`

SetFixedAt sets FixedAt field to given value.

### HasFixedAt

`func (o *FactCheckFindingFields) HasFixedAt() bool`

HasFixedAt returns a boolean if a field has been set.

### SetFixedAtNil

`func (o *FactCheckFindingFields) SetFixedAtNil(b bool)`

 SetFixedAtNil sets the value for FixedAt to be an explicit nil

### UnsetFixedAt
`func (o *FactCheckFindingFields) UnsetFixedAt()`

UnsetFixedAt ensures that no value is present for FixedAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



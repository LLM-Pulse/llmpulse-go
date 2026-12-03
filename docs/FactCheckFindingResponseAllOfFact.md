# FactCheckFindingResponseAllOfFact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**Statement** | **string** |  | 
**Topic** | **string** |  | 
**Status** | **string** | active (in use), conflict (waiting for the team to pick a side), off (turned off by the team); a finding&#39;s fact may also be superseded or rejected | 
**Period** | Pointer to **NullableString** | The period a fact sheet&#39;s figure covers; null for a fact that is simply true now and for every fact read from the website | [optional] 
**Origin** | **string** | site or verification: read from the brand&#39;s website; customer_choice, customer_edit, manual: set by the brand&#39;s team | 
**Team** | **bool** | Set by the brand&#39;s team rather than read from the site | 
**SourceUrl** | Pointer to **NullableString** |  | [optional] 
**ObservedOn** | Pointer to **NullableString** | When the site was read for it | [optional] 
**OriginalStatement** | Pointer to **NullableString** | The site&#39;s wording, when the team reworded the fact | [optional] 
**ConflictKey** | Pointer to **NullableString** | Groups a conflict&#39;s options (the team&#39;s fact and what the site says against it) | [optional] 

## Methods

### NewFactCheckFindingResponseAllOfFact

`func NewFactCheckFindingResponseAllOfFact(id int32, statement string, topic string, status string, origin string, team bool, ) *FactCheckFindingResponseAllOfFact`

NewFactCheckFindingResponseAllOfFact instantiates a new FactCheckFindingResponseAllOfFact object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckFindingResponseAllOfFactWithDefaults

`func NewFactCheckFindingResponseAllOfFactWithDefaults() *FactCheckFindingResponseAllOfFact`

NewFactCheckFindingResponseAllOfFactWithDefaults instantiates a new FactCheckFindingResponseAllOfFact object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FactCheckFindingResponseAllOfFact) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FactCheckFindingResponseAllOfFact) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FactCheckFindingResponseAllOfFact) SetId(v int32)`

SetId sets Id field to given value.


### GetStatement

`func (o *FactCheckFindingResponseAllOfFact) GetStatement() string`

GetStatement returns the Statement field if non-nil, zero value otherwise.

### GetStatementOk

`func (o *FactCheckFindingResponseAllOfFact) GetStatementOk() (*string, bool)`

GetStatementOk returns a tuple with the Statement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatement

`func (o *FactCheckFindingResponseAllOfFact) SetStatement(v string)`

SetStatement sets Statement field to given value.


### GetTopic

`func (o *FactCheckFindingResponseAllOfFact) GetTopic() string`

GetTopic returns the Topic field if non-nil, zero value otherwise.

### GetTopicOk

`func (o *FactCheckFindingResponseAllOfFact) GetTopicOk() (*string, bool)`

GetTopicOk returns a tuple with the Topic field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopic

`func (o *FactCheckFindingResponseAllOfFact) SetTopic(v string)`

SetTopic sets Topic field to given value.


### GetStatus

`func (o *FactCheckFindingResponseAllOfFact) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FactCheckFindingResponseAllOfFact) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FactCheckFindingResponseAllOfFact) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetPeriod

`func (o *FactCheckFindingResponseAllOfFact) GetPeriod() string`

GetPeriod returns the Period field if non-nil, zero value otherwise.

### GetPeriodOk

`func (o *FactCheckFindingResponseAllOfFact) GetPeriodOk() (*string, bool)`

GetPeriodOk returns a tuple with the Period field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriod

`func (o *FactCheckFindingResponseAllOfFact) SetPeriod(v string)`

SetPeriod sets Period field to given value.

### HasPeriod

`func (o *FactCheckFindingResponseAllOfFact) HasPeriod() bool`

HasPeriod returns a boolean if a field has been set.

### SetPeriodNil

`func (o *FactCheckFindingResponseAllOfFact) SetPeriodNil(b bool)`

 SetPeriodNil sets the value for Period to be an explicit nil

### UnsetPeriod
`func (o *FactCheckFindingResponseAllOfFact) UnsetPeriod()`

UnsetPeriod ensures that no value is present for Period, not even an explicit nil
### GetOrigin

`func (o *FactCheckFindingResponseAllOfFact) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *FactCheckFindingResponseAllOfFact) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *FactCheckFindingResponseAllOfFact) SetOrigin(v string)`

SetOrigin sets Origin field to given value.


### GetTeam

`func (o *FactCheckFindingResponseAllOfFact) GetTeam() bool`

GetTeam returns the Team field if non-nil, zero value otherwise.

### GetTeamOk

`func (o *FactCheckFindingResponseAllOfFact) GetTeamOk() (*bool, bool)`

GetTeamOk returns a tuple with the Team field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTeam

`func (o *FactCheckFindingResponseAllOfFact) SetTeam(v bool)`

SetTeam sets Team field to given value.


### GetSourceUrl

`func (o *FactCheckFindingResponseAllOfFact) GetSourceUrl() string`

GetSourceUrl returns the SourceUrl field if non-nil, zero value otherwise.

### GetSourceUrlOk

`func (o *FactCheckFindingResponseAllOfFact) GetSourceUrlOk() (*string, bool)`

GetSourceUrlOk returns a tuple with the SourceUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceUrl

`func (o *FactCheckFindingResponseAllOfFact) SetSourceUrl(v string)`

SetSourceUrl sets SourceUrl field to given value.

### HasSourceUrl

`func (o *FactCheckFindingResponseAllOfFact) HasSourceUrl() bool`

HasSourceUrl returns a boolean if a field has been set.

### SetSourceUrlNil

`func (o *FactCheckFindingResponseAllOfFact) SetSourceUrlNil(b bool)`

 SetSourceUrlNil sets the value for SourceUrl to be an explicit nil

### UnsetSourceUrl
`func (o *FactCheckFindingResponseAllOfFact) UnsetSourceUrl()`

UnsetSourceUrl ensures that no value is present for SourceUrl, not even an explicit nil
### GetObservedOn

`func (o *FactCheckFindingResponseAllOfFact) GetObservedOn() string`

GetObservedOn returns the ObservedOn field if non-nil, zero value otherwise.

### GetObservedOnOk

`func (o *FactCheckFindingResponseAllOfFact) GetObservedOnOk() (*string, bool)`

GetObservedOnOk returns a tuple with the ObservedOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObservedOn

`func (o *FactCheckFindingResponseAllOfFact) SetObservedOn(v string)`

SetObservedOn sets ObservedOn field to given value.

### HasObservedOn

`func (o *FactCheckFindingResponseAllOfFact) HasObservedOn() bool`

HasObservedOn returns a boolean if a field has been set.

### SetObservedOnNil

`func (o *FactCheckFindingResponseAllOfFact) SetObservedOnNil(b bool)`

 SetObservedOnNil sets the value for ObservedOn to be an explicit nil

### UnsetObservedOn
`func (o *FactCheckFindingResponseAllOfFact) UnsetObservedOn()`

UnsetObservedOn ensures that no value is present for ObservedOn, not even an explicit nil
### GetOriginalStatement

`func (o *FactCheckFindingResponseAllOfFact) GetOriginalStatement() string`

GetOriginalStatement returns the OriginalStatement field if non-nil, zero value otherwise.

### GetOriginalStatementOk

`func (o *FactCheckFindingResponseAllOfFact) GetOriginalStatementOk() (*string, bool)`

GetOriginalStatementOk returns a tuple with the OriginalStatement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOriginalStatement

`func (o *FactCheckFindingResponseAllOfFact) SetOriginalStatement(v string)`

SetOriginalStatement sets OriginalStatement field to given value.

### HasOriginalStatement

`func (o *FactCheckFindingResponseAllOfFact) HasOriginalStatement() bool`

HasOriginalStatement returns a boolean if a field has been set.

### SetOriginalStatementNil

`func (o *FactCheckFindingResponseAllOfFact) SetOriginalStatementNil(b bool)`

 SetOriginalStatementNil sets the value for OriginalStatement to be an explicit nil

### UnsetOriginalStatement
`func (o *FactCheckFindingResponseAllOfFact) UnsetOriginalStatement()`

UnsetOriginalStatement ensures that no value is present for OriginalStatement, not even an explicit nil
### GetConflictKey

`func (o *FactCheckFindingResponseAllOfFact) GetConflictKey() string`

GetConflictKey returns the ConflictKey field if non-nil, zero value otherwise.

### GetConflictKeyOk

`func (o *FactCheckFindingResponseAllOfFact) GetConflictKeyOk() (*string, bool)`

GetConflictKeyOk returns a tuple with the ConflictKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConflictKey

`func (o *FactCheckFindingResponseAllOfFact) SetConflictKey(v string)`

SetConflictKey sets ConflictKey field to given value.

### HasConflictKey

`func (o *FactCheckFindingResponseAllOfFact) HasConflictKey() bool`

HasConflictKey returns a boolean if a field has been set.

### SetConflictKeyNil

`func (o *FactCheckFindingResponseAllOfFact) SetConflictKeyNil(b bool)`

 SetConflictKeyNil sets the value for ConflictKey to be an explicit nil

### UnsetConflictKey
`func (o *FactCheckFindingResponseAllOfFact) UnsetConflictKey()`

UnsetConflictKey ensures that no value is present for ConflictKey, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



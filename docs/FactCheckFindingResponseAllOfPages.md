# FactCheckFindingResponseAllOfPages

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | Pointer to **string** |  | [optional] 
**Domain** | Pointer to **NullableString** |  | [optional] 
**Title** | Pointer to **NullableString** |  | [optional] 
**Ownership** | Pointer to **string** |  | [optional] 
**Verdict** | Pointer to **string** | states_wrong: the page states the error; both: it states the error and the truth | [optional] 
**CitedIn** | Pointer to **int32** | Answers that cite the page next to the error | [optional] 
**Quote** | Pointer to **NullableString** |  | [optional] 
**Action** | Pointer to **string** |  | [optional] 

## Methods

### NewFactCheckFindingResponseAllOfPages

`func NewFactCheckFindingResponseAllOfPages() *FactCheckFindingResponseAllOfPages`

NewFactCheckFindingResponseAllOfPages instantiates a new FactCheckFindingResponseAllOfPages object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckFindingResponseAllOfPagesWithDefaults

`func NewFactCheckFindingResponseAllOfPagesWithDefaults() *FactCheckFindingResponseAllOfPages`

NewFactCheckFindingResponseAllOfPagesWithDefaults instantiates a new FactCheckFindingResponseAllOfPages object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *FactCheckFindingResponseAllOfPages) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *FactCheckFindingResponseAllOfPages) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *FactCheckFindingResponseAllOfPages) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *FactCheckFindingResponseAllOfPages) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### GetDomain

`func (o *FactCheckFindingResponseAllOfPages) GetDomain() string`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *FactCheckFindingResponseAllOfPages) GetDomainOk() (*string, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *FactCheckFindingResponseAllOfPages) SetDomain(v string)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *FactCheckFindingResponseAllOfPages) HasDomain() bool`

HasDomain returns a boolean if a field has been set.

### SetDomainNil

`func (o *FactCheckFindingResponseAllOfPages) SetDomainNil(b bool)`

 SetDomainNil sets the value for Domain to be an explicit nil

### UnsetDomain
`func (o *FactCheckFindingResponseAllOfPages) UnsetDomain()`

UnsetDomain ensures that no value is present for Domain, not even an explicit nil
### GetTitle

`func (o *FactCheckFindingResponseAllOfPages) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *FactCheckFindingResponseAllOfPages) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *FactCheckFindingResponseAllOfPages) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *FactCheckFindingResponseAllOfPages) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### SetTitleNil

`func (o *FactCheckFindingResponseAllOfPages) SetTitleNil(b bool)`

 SetTitleNil sets the value for Title to be an explicit nil

### UnsetTitle
`func (o *FactCheckFindingResponseAllOfPages) UnsetTitle()`

UnsetTitle ensures that no value is present for Title, not even an explicit nil
### GetOwnership

`func (o *FactCheckFindingResponseAllOfPages) GetOwnership() string`

GetOwnership returns the Ownership field if non-nil, zero value otherwise.

### GetOwnershipOk

`func (o *FactCheckFindingResponseAllOfPages) GetOwnershipOk() (*string, bool)`

GetOwnershipOk returns a tuple with the Ownership field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnership

`func (o *FactCheckFindingResponseAllOfPages) SetOwnership(v string)`

SetOwnership sets Ownership field to given value.

### HasOwnership

`func (o *FactCheckFindingResponseAllOfPages) HasOwnership() bool`

HasOwnership returns a boolean if a field has been set.

### GetVerdict

`func (o *FactCheckFindingResponseAllOfPages) GetVerdict() string`

GetVerdict returns the Verdict field if non-nil, zero value otherwise.

### GetVerdictOk

`func (o *FactCheckFindingResponseAllOfPages) GetVerdictOk() (*string, bool)`

GetVerdictOk returns a tuple with the Verdict field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerdict

`func (o *FactCheckFindingResponseAllOfPages) SetVerdict(v string)`

SetVerdict sets Verdict field to given value.

### HasVerdict

`func (o *FactCheckFindingResponseAllOfPages) HasVerdict() bool`

HasVerdict returns a boolean if a field has been set.

### GetCitedIn

`func (o *FactCheckFindingResponseAllOfPages) GetCitedIn() int32`

GetCitedIn returns the CitedIn field if non-nil, zero value otherwise.

### GetCitedInOk

`func (o *FactCheckFindingResponseAllOfPages) GetCitedInOk() (*int32, bool)`

GetCitedInOk returns a tuple with the CitedIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCitedIn

`func (o *FactCheckFindingResponseAllOfPages) SetCitedIn(v int32)`

SetCitedIn sets CitedIn field to given value.

### HasCitedIn

`func (o *FactCheckFindingResponseAllOfPages) HasCitedIn() bool`

HasCitedIn returns a boolean if a field has been set.

### GetQuote

`func (o *FactCheckFindingResponseAllOfPages) GetQuote() string`

GetQuote returns the Quote field if non-nil, zero value otherwise.

### GetQuoteOk

`func (o *FactCheckFindingResponseAllOfPages) GetQuoteOk() (*string, bool)`

GetQuoteOk returns a tuple with the Quote field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuote

`func (o *FactCheckFindingResponseAllOfPages) SetQuote(v string)`

SetQuote sets Quote field to given value.

### HasQuote

`func (o *FactCheckFindingResponseAllOfPages) HasQuote() bool`

HasQuote returns a boolean if a field has been set.

### SetQuoteNil

`func (o *FactCheckFindingResponseAllOfPages) SetQuoteNil(b bool)`

 SetQuoteNil sets the value for Quote to be an explicit nil

### UnsetQuote
`func (o *FactCheckFindingResponseAllOfPages) UnsetQuote()`

UnsetQuote ensures that no value is present for Quote, not even an explicit nil
### GetAction

`func (o *FactCheckFindingResponseAllOfPages) GetAction() string`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *FactCheckFindingResponseAllOfPages) GetActionOk() (*string, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *FactCheckFindingResponseAllOfPages) SetAction(v string)`

SetAction sets Action field to given value.

### HasAction

`func (o *FactCheckFindingResponseAllOfPages) HasAction() bool`

HasAction returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



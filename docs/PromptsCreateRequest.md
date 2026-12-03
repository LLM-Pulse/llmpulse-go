# PromptsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **int32** |  | 
**Prompts** | **[]string** | Prompt texts (max 100). Each can be up to 2,000 bytes of UTF-8 text (about 2,000 characters in English, fewer with accented letters or non-Latin scripts). A new prompt over that returns ERR_INVALID_PARAM with error.meta.reason prompt_too_long and creates none of the batch; a text the project already tracks still comes back as exists. | 
**CountryCode** | **string** |  | 
**LanguageCode** | **string** |  | 
**LocationIds** | Pointer to **[]int32** | Optional saved tracking location IDs (same country_code as the request) to create prompts for. Each prompt text is created once per target. Currently rolling out; accounts outside the rollout receive 403 ERR_INTEGRATION_UNAVAILABLE. | [optional] 
**IncludeCountry** | Pointer to **bool** | When location_ids is given, whether to also create the country-level prompt without a location (defaults to true). Set false to create prompts only for the selected location_ids. | [optional] [default to true]

## Methods

### NewPromptsCreateRequest

`func NewPromptsCreateRequest(projectId int32, prompts []string, countryCode string, languageCode string, ) *PromptsCreateRequest`

NewPromptsCreateRequest instantiates a new PromptsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPromptsCreateRequestWithDefaults

`func NewPromptsCreateRequestWithDefaults() *PromptsCreateRequest`

NewPromptsCreateRequestWithDefaults instantiates a new PromptsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProjectId

`func (o *PromptsCreateRequest) GetProjectId() int32`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *PromptsCreateRequest) GetProjectIdOk() (*int32, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *PromptsCreateRequest) SetProjectId(v int32)`

SetProjectId sets ProjectId field to given value.


### GetPrompts

`func (o *PromptsCreateRequest) GetPrompts() []string`

GetPrompts returns the Prompts field if non-nil, zero value otherwise.

### GetPromptsOk

`func (o *PromptsCreateRequest) GetPromptsOk() (*[]string, bool)`

GetPromptsOk returns a tuple with the Prompts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrompts

`func (o *PromptsCreateRequest) SetPrompts(v []string)`

SetPrompts sets Prompts field to given value.


### GetCountryCode

`func (o *PromptsCreateRequest) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *PromptsCreateRequest) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *PromptsCreateRequest) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.


### GetLanguageCode

`func (o *PromptsCreateRequest) GetLanguageCode() string`

GetLanguageCode returns the LanguageCode field if non-nil, zero value otherwise.

### GetLanguageCodeOk

`func (o *PromptsCreateRequest) GetLanguageCodeOk() (*string, bool)`

GetLanguageCodeOk returns a tuple with the LanguageCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguageCode

`func (o *PromptsCreateRequest) SetLanguageCode(v string)`

SetLanguageCode sets LanguageCode field to given value.


### GetLocationIds

`func (o *PromptsCreateRequest) GetLocationIds() []int32`

GetLocationIds returns the LocationIds field if non-nil, zero value otherwise.

### GetLocationIdsOk

`func (o *PromptsCreateRequest) GetLocationIdsOk() (*[]int32, bool)`

GetLocationIdsOk returns a tuple with the LocationIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocationIds

`func (o *PromptsCreateRequest) SetLocationIds(v []int32)`

SetLocationIds sets LocationIds field to given value.

### HasLocationIds

`func (o *PromptsCreateRequest) HasLocationIds() bool`

HasLocationIds returns a boolean if a field has been set.

### GetIncludeCountry

`func (o *PromptsCreateRequest) GetIncludeCountry() bool`

GetIncludeCountry returns the IncludeCountry field if non-nil, zero value otherwise.

### GetIncludeCountryOk

`func (o *PromptsCreateRequest) GetIncludeCountryOk() (*bool, bool)`

GetIncludeCountryOk returns a tuple with the IncludeCountry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeCountry

`func (o *PromptsCreateRequest) SetIncludeCountry(v bool)`

SetIncludeCountry sets IncludeCountry field to given value.

### HasIncludeCountry

`func (o *PromptsCreateRequest) HasIncludeCountry() bool`

HasIncludeCountry returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



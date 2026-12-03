# PromptRecord

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**PromptText** | **string** |  | 
**CollectionId** | **NullableInt32** | Primary tag, when the prompt has one | 
**CollectionIds** | **[]int32** | Every tag the prompt belongs to | 
**Tags** | [**[]TagRef**](TagRef.md) |  | 
**CountryCode** | **NullableString** |  | 
**LanguageCode** | **NullableString** |  | 
**Location** | Pointer to [**NullableTrackingLocation**](TrackingLocation.md) |  | [optional] 
**LocationId** | Pointer to **NullableInt32** | Saved tracking location ID, or null for country-level prompts | [optional] 
**LocationLabel** | Pointer to **NullableString** | Saved tracking location label, or null for country-level prompts | [optional] 
**LocationKind** | Pointer to **NullableString** | Saved tracking location kind (city, neighborhood or point), or null for country-level prompts | [optional] 
**PromptType** | **NullableString** | Search intent: informational, navigational, commercial or transactional. Null until the prompt is classified | 
**BrandKind** | **NullableString** | Brand focus: brand, brand_other or non_brand. Null until the prompt is classified | 
**LastExecutedAt** | **NullableTime** | Null until the prompt has run | 
**Tracked** | **bool** | Whether scheduled runs include this prompt. False when its project is paused or beyond the plan&#39;s project limit, when the prompt is beyond the plan&#39;s prompt limit (the oldest prompts up to the limit run), or while a located prompt is waiting for location tracking rollout | 
**UntrackedReason** | **NullableString** | Why tracked is false: pitch_project, paused, project_limit, prompt_limit or location_pending. Null when tracked | 
**AppUrl** | **string** | Opens this prompt in the app. The link names its project, so it opens there for any user with access to that project | 

## Methods

### NewPromptRecord

`func NewPromptRecord(id int32, promptText string, collectionId NullableInt32, collectionIds []int32, tags []TagRef, countryCode NullableString, languageCode NullableString, promptType NullableString, brandKind NullableString, lastExecutedAt NullableTime, tracked bool, untrackedReason NullableString, appUrl string, ) *PromptRecord`

NewPromptRecord instantiates a new PromptRecord object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPromptRecordWithDefaults

`func NewPromptRecordWithDefaults() *PromptRecord`

NewPromptRecordWithDefaults instantiates a new PromptRecord object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *PromptRecord) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PromptRecord) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PromptRecord) SetId(v int32)`

SetId sets Id field to given value.


### GetPromptText

`func (o *PromptRecord) GetPromptText() string`

GetPromptText returns the PromptText field if non-nil, zero value otherwise.

### GetPromptTextOk

`func (o *PromptRecord) GetPromptTextOk() (*string, bool)`

GetPromptTextOk returns a tuple with the PromptText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromptText

`func (o *PromptRecord) SetPromptText(v string)`

SetPromptText sets PromptText field to given value.


### GetCollectionId

`func (o *PromptRecord) GetCollectionId() int32`

GetCollectionId returns the CollectionId field if non-nil, zero value otherwise.

### GetCollectionIdOk

`func (o *PromptRecord) GetCollectionIdOk() (*int32, bool)`

GetCollectionIdOk returns a tuple with the CollectionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollectionId

`func (o *PromptRecord) SetCollectionId(v int32)`

SetCollectionId sets CollectionId field to given value.


### SetCollectionIdNil

`func (o *PromptRecord) SetCollectionIdNil(b bool)`

 SetCollectionIdNil sets the value for CollectionId to be an explicit nil

### UnsetCollectionId
`func (o *PromptRecord) UnsetCollectionId()`

UnsetCollectionId ensures that no value is present for CollectionId, not even an explicit nil
### GetCollectionIds

`func (o *PromptRecord) GetCollectionIds() []int32`

GetCollectionIds returns the CollectionIds field if non-nil, zero value otherwise.

### GetCollectionIdsOk

`func (o *PromptRecord) GetCollectionIdsOk() (*[]int32, bool)`

GetCollectionIdsOk returns a tuple with the CollectionIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollectionIds

`func (o *PromptRecord) SetCollectionIds(v []int32)`

SetCollectionIds sets CollectionIds field to given value.


### GetTags

`func (o *PromptRecord) GetTags() []TagRef`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PromptRecord) GetTagsOk() (*[]TagRef, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PromptRecord) SetTags(v []TagRef)`

SetTags sets Tags field to given value.


### GetCountryCode

`func (o *PromptRecord) GetCountryCode() string`

GetCountryCode returns the CountryCode field if non-nil, zero value otherwise.

### GetCountryCodeOk

`func (o *PromptRecord) GetCountryCodeOk() (*string, bool)`

GetCountryCodeOk returns a tuple with the CountryCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountryCode

`func (o *PromptRecord) SetCountryCode(v string)`

SetCountryCode sets CountryCode field to given value.


### SetCountryCodeNil

`func (o *PromptRecord) SetCountryCodeNil(b bool)`

 SetCountryCodeNil sets the value for CountryCode to be an explicit nil

### UnsetCountryCode
`func (o *PromptRecord) UnsetCountryCode()`

UnsetCountryCode ensures that no value is present for CountryCode, not even an explicit nil
### GetLanguageCode

`func (o *PromptRecord) GetLanguageCode() string`

GetLanguageCode returns the LanguageCode field if non-nil, zero value otherwise.

### GetLanguageCodeOk

`func (o *PromptRecord) GetLanguageCodeOk() (*string, bool)`

GetLanguageCodeOk returns a tuple with the LanguageCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguageCode

`func (o *PromptRecord) SetLanguageCode(v string)`

SetLanguageCode sets LanguageCode field to given value.


### SetLanguageCodeNil

`func (o *PromptRecord) SetLanguageCodeNil(b bool)`

 SetLanguageCodeNil sets the value for LanguageCode to be an explicit nil

### UnsetLanguageCode
`func (o *PromptRecord) UnsetLanguageCode()`

UnsetLanguageCode ensures that no value is present for LanguageCode, not even an explicit nil
### GetLocation

`func (o *PromptRecord) GetLocation() TrackingLocation`

GetLocation returns the Location field if non-nil, zero value otherwise.

### GetLocationOk

`func (o *PromptRecord) GetLocationOk() (*TrackingLocation, bool)`

GetLocationOk returns a tuple with the Location field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocation

`func (o *PromptRecord) SetLocation(v TrackingLocation)`

SetLocation sets Location field to given value.

### HasLocation

`func (o *PromptRecord) HasLocation() bool`

HasLocation returns a boolean if a field has been set.

### SetLocationNil

`func (o *PromptRecord) SetLocationNil(b bool)`

 SetLocationNil sets the value for Location to be an explicit nil

### UnsetLocation
`func (o *PromptRecord) UnsetLocation()`

UnsetLocation ensures that no value is present for Location, not even an explicit nil
### GetLocationId

`func (o *PromptRecord) GetLocationId() int32`

GetLocationId returns the LocationId field if non-nil, zero value otherwise.

### GetLocationIdOk

`func (o *PromptRecord) GetLocationIdOk() (*int32, bool)`

GetLocationIdOk returns a tuple with the LocationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocationId

`func (o *PromptRecord) SetLocationId(v int32)`

SetLocationId sets LocationId field to given value.

### HasLocationId

`func (o *PromptRecord) HasLocationId() bool`

HasLocationId returns a boolean if a field has been set.

### SetLocationIdNil

`func (o *PromptRecord) SetLocationIdNil(b bool)`

 SetLocationIdNil sets the value for LocationId to be an explicit nil

### UnsetLocationId
`func (o *PromptRecord) UnsetLocationId()`

UnsetLocationId ensures that no value is present for LocationId, not even an explicit nil
### GetLocationLabel

`func (o *PromptRecord) GetLocationLabel() string`

GetLocationLabel returns the LocationLabel field if non-nil, zero value otherwise.

### GetLocationLabelOk

`func (o *PromptRecord) GetLocationLabelOk() (*string, bool)`

GetLocationLabelOk returns a tuple with the LocationLabel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocationLabel

`func (o *PromptRecord) SetLocationLabel(v string)`

SetLocationLabel sets LocationLabel field to given value.

### HasLocationLabel

`func (o *PromptRecord) HasLocationLabel() bool`

HasLocationLabel returns a boolean if a field has been set.

### SetLocationLabelNil

`func (o *PromptRecord) SetLocationLabelNil(b bool)`

 SetLocationLabelNil sets the value for LocationLabel to be an explicit nil

### UnsetLocationLabel
`func (o *PromptRecord) UnsetLocationLabel()`

UnsetLocationLabel ensures that no value is present for LocationLabel, not even an explicit nil
### GetLocationKind

`func (o *PromptRecord) GetLocationKind() string`

GetLocationKind returns the LocationKind field if non-nil, zero value otherwise.

### GetLocationKindOk

`func (o *PromptRecord) GetLocationKindOk() (*string, bool)`

GetLocationKindOk returns a tuple with the LocationKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocationKind

`func (o *PromptRecord) SetLocationKind(v string)`

SetLocationKind sets LocationKind field to given value.

### HasLocationKind

`func (o *PromptRecord) HasLocationKind() bool`

HasLocationKind returns a boolean if a field has been set.

### SetLocationKindNil

`func (o *PromptRecord) SetLocationKindNil(b bool)`

 SetLocationKindNil sets the value for LocationKind to be an explicit nil

### UnsetLocationKind
`func (o *PromptRecord) UnsetLocationKind()`

UnsetLocationKind ensures that no value is present for LocationKind, not even an explicit nil
### GetPromptType

`func (o *PromptRecord) GetPromptType() string`

GetPromptType returns the PromptType field if non-nil, zero value otherwise.

### GetPromptTypeOk

`func (o *PromptRecord) GetPromptTypeOk() (*string, bool)`

GetPromptTypeOk returns a tuple with the PromptType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPromptType

`func (o *PromptRecord) SetPromptType(v string)`

SetPromptType sets PromptType field to given value.


### SetPromptTypeNil

`func (o *PromptRecord) SetPromptTypeNil(b bool)`

 SetPromptTypeNil sets the value for PromptType to be an explicit nil

### UnsetPromptType
`func (o *PromptRecord) UnsetPromptType()`

UnsetPromptType ensures that no value is present for PromptType, not even an explicit nil
### GetBrandKind

`func (o *PromptRecord) GetBrandKind() string`

GetBrandKind returns the BrandKind field if non-nil, zero value otherwise.

### GetBrandKindOk

`func (o *PromptRecord) GetBrandKindOk() (*string, bool)`

GetBrandKindOk returns a tuple with the BrandKind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBrandKind

`func (o *PromptRecord) SetBrandKind(v string)`

SetBrandKind sets BrandKind field to given value.


### SetBrandKindNil

`func (o *PromptRecord) SetBrandKindNil(b bool)`

 SetBrandKindNil sets the value for BrandKind to be an explicit nil

### UnsetBrandKind
`func (o *PromptRecord) UnsetBrandKind()`

UnsetBrandKind ensures that no value is present for BrandKind, not even an explicit nil
### GetLastExecutedAt

`func (o *PromptRecord) GetLastExecutedAt() time.Time`

GetLastExecutedAt returns the LastExecutedAt field if non-nil, zero value otherwise.

### GetLastExecutedAtOk

`func (o *PromptRecord) GetLastExecutedAtOk() (*time.Time, bool)`

GetLastExecutedAtOk returns a tuple with the LastExecutedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastExecutedAt

`func (o *PromptRecord) SetLastExecutedAt(v time.Time)`

SetLastExecutedAt sets LastExecutedAt field to given value.


### SetLastExecutedAtNil

`func (o *PromptRecord) SetLastExecutedAtNil(b bool)`

 SetLastExecutedAtNil sets the value for LastExecutedAt to be an explicit nil

### UnsetLastExecutedAt
`func (o *PromptRecord) UnsetLastExecutedAt()`

UnsetLastExecutedAt ensures that no value is present for LastExecutedAt, not even an explicit nil
### GetTracked

`func (o *PromptRecord) GetTracked() bool`

GetTracked returns the Tracked field if non-nil, zero value otherwise.

### GetTrackedOk

`func (o *PromptRecord) GetTrackedOk() (*bool, bool)`

GetTrackedOk returns a tuple with the Tracked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTracked

`func (o *PromptRecord) SetTracked(v bool)`

SetTracked sets Tracked field to given value.


### GetUntrackedReason

`func (o *PromptRecord) GetUntrackedReason() string`

GetUntrackedReason returns the UntrackedReason field if non-nil, zero value otherwise.

### GetUntrackedReasonOk

`func (o *PromptRecord) GetUntrackedReasonOk() (*string, bool)`

GetUntrackedReasonOk returns a tuple with the UntrackedReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUntrackedReason

`func (o *PromptRecord) SetUntrackedReason(v string)`

SetUntrackedReason sets UntrackedReason field to given value.


### SetUntrackedReasonNil

`func (o *PromptRecord) SetUntrackedReasonNil(b bool)`

 SetUntrackedReasonNil sets the value for UntrackedReason to be an explicit nil

### UnsetUntrackedReason
`func (o *PromptRecord) UnsetUntrackedReason()`

UnsetUntrackedReason ensures that no value is present for UntrackedReason, not even an explicit nil
### GetAppUrl

`func (o *PromptRecord) GetAppUrl() string`

GetAppUrl returns the AppUrl field if non-nil, zero value otherwise.

### GetAppUrlOk

`func (o *PromptRecord) GetAppUrlOk() (*string, bool)`

GetAppUrlOk returns a tuple with the AppUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppUrl

`func (o *PromptRecord) SetAppUrl(v string)`

SetAppUrl sets AppUrl field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



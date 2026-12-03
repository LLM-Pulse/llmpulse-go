# FactCheckSheetRef

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | 
**Name** | **string** |  | 
**Period** | Pointer to **NullableString** | The period its facts cover, such as 9M 2026; null when its facts are simply true now | [optional] 
**Status** | **string** |  | 

## Methods

### NewFactCheckSheetRef

`func NewFactCheckSheetRef(id int32, name string, status string, ) *FactCheckSheetRef`

NewFactCheckSheetRef instantiates a new FactCheckSheetRef object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckSheetRefWithDefaults

`func NewFactCheckSheetRefWithDefaults() *FactCheckSheetRef`

NewFactCheckSheetRefWithDefaults instantiates a new FactCheckSheetRef object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *FactCheckSheetRef) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *FactCheckSheetRef) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *FactCheckSheetRef) SetId(v int32)`

SetId sets Id field to given value.


### GetName

`func (o *FactCheckSheetRef) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *FactCheckSheetRef) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *FactCheckSheetRef) SetName(v string)`

SetName sets Name field to given value.


### GetPeriod

`func (o *FactCheckSheetRef) GetPeriod() string`

GetPeriod returns the Period field if non-nil, zero value otherwise.

### GetPeriodOk

`func (o *FactCheckSheetRef) GetPeriodOk() (*string, bool)`

GetPeriodOk returns a tuple with the Period field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeriod

`func (o *FactCheckSheetRef) SetPeriod(v string)`

SetPeriod sets Period field to given value.

### HasPeriod

`func (o *FactCheckSheetRef) HasPeriod() bool`

HasPeriod returns a boolean if a field has been set.

### SetPeriodNil

`func (o *FactCheckSheetRef) SetPeriodNil(b bool)`

 SetPeriodNil sets the value for Period to be an explicit nil

### UnsetPeriod
`func (o *FactCheckSheetRef) UnsetPeriod()`

UnsetPeriod ensures that no value is present for Period, not even an explicit nil
### GetStatus

`func (o *FactCheckSheetRef) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *FactCheckSheetRef) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *FactCheckSheetRef) SetStatus(v string)`

SetStatus sets Status field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



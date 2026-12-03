# FactCheckFixWindow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Checked** | Pointer to **int32** | Answers checked in that span | [optional] 
**Share** | Pointer to **NullableFloat32** | Percentage of them that repeat the finding; null when none was checked | [optional] 

## Methods

### NewFactCheckFixWindow

`func NewFactCheckFixWindow() *FactCheckFixWindow`

NewFactCheckFixWindow instantiates a new FactCheckFixWindow object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFactCheckFixWindowWithDefaults

`func NewFactCheckFixWindowWithDefaults() *FactCheckFixWindow`

NewFactCheckFixWindowWithDefaults instantiates a new FactCheckFixWindow object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetChecked

`func (o *FactCheckFixWindow) GetChecked() int32`

GetChecked returns the Checked field if non-nil, zero value otherwise.

### GetCheckedOk

`func (o *FactCheckFixWindow) GetCheckedOk() (*int32, bool)`

GetCheckedOk returns a tuple with the Checked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChecked

`func (o *FactCheckFixWindow) SetChecked(v int32)`

SetChecked sets Checked field to given value.

### HasChecked

`func (o *FactCheckFixWindow) HasChecked() bool`

HasChecked returns a boolean if a field has been set.

### GetShare

`func (o *FactCheckFixWindow) GetShare() float32`

GetShare returns the Share field if non-nil, zero value otherwise.

### GetShareOk

`func (o *FactCheckFixWindow) GetShareOk() (*float32, bool)`

GetShareOk returns a tuple with the Share field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetShare

`func (o *FactCheckFixWindow) SetShare(v float32)`

SetShare sets Share field to given value.

### HasShare

`func (o *FactCheckFixWindow) HasShare() bool`

HasShare returns a boolean if a field has been set.

### SetShareNil

`func (o *FactCheckFixWindow) SetShareNil(b bool)`

 SetShareNil sets the value for Share to be an explicit nil

### UnsetShare
`func (o *FactCheckFixWindow) UnsetShare()`

UnsetShare ensures that no value is present for Share, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



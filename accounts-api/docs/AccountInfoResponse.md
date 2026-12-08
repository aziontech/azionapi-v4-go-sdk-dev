# AccountInfoResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**State** | Pointer to **string** |  | [optional] 
**Data** | [**AccountInfo**](AccountInfo.md) |  | 

## Methods

### NewAccountInfoResponse

`func NewAccountInfoResponse(data AccountInfo, ) *AccountInfoResponse`

NewAccountInfoResponse instantiates a new AccountInfoResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAccountInfoResponseWithDefaults

`func NewAccountInfoResponseWithDefaults() *AccountInfoResponse`

NewAccountInfoResponseWithDefaults instantiates a new AccountInfoResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetState

`func (o *AccountInfoResponse) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *AccountInfoResponse) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *AccountInfoResponse) SetState(v string)`

SetState sets State field to given value.

### HasState

`func (o *AccountInfoResponse) HasState() bool`

HasState returns a boolean if a field has been set.

### GetData

`func (o *AccountInfoResponse) GetData() AccountInfo`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *AccountInfoResponse) GetDataOk() (*AccountInfo, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *AccountInfoResponse) SetData(v AccountInfo)`

SetData sets Data field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



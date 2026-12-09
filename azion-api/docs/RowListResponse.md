# RowListResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int64** |  | [optional] 
**Title** | **string** |  | 
**Order** | Pointer to **int64** |  | [optional] 

## Methods

### NewRowListResponse

`func NewRowListResponse(title string, ) *RowListResponse`

NewRowListResponse instantiates a new RowListResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRowListResponseWithDefaults

`func NewRowListResponseWithDefaults() *RowListResponse`

NewRowListResponseWithDefaults instantiates a new RowListResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *RowListResponse) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *RowListResponse) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *RowListResponse) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *RowListResponse) HasId() bool`

HasId returns a boolean if a field has been set.

### GetTitle

`func (o *RowListResponse) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *RowListResponse) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *RowListResponse) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetOrder

`func (o *RowListResponse) GetOrder() int64`

GetOrder returns the Order field if non-nil, zero value otherwise.

### GetOrderOk

`func (o *RowListResponse) GetOrderOk() (*int64, bool)`

GetOrderOk returns a tuple with the Order field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrder

`func (o *RowListResponse) SetOrder(v int64)`

SetOrder sets Order field to given value.

### HasOrder

`func (o *RowListResponse) HasOrder() bool`

HasOrder returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# NamespaceCreateBadRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**State** | **string** | * &#x60;error&#x60; - error | 
**Error** | [**ErrorDetail**](ErrorDetail.md) |  | 
**Errors** | [**[]PlatformError**](PlatformError.md) |  | 

## Methods

### NewNamespaceCreateBadRequest

`func NewNamespaceCreateBadRequest(state string, error_ ErrorDetail, errors []PlatformError, ) *NamespaceCreateBadRequest`

NewNamespaceCreateBadRequest instantiates a new NamespaceCreateBadRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNamespaceCreateBadRequestWithDefaults

`func NewNamespaceCreateBadRequestWithDefaults() *NamespaceCreateBadRequest`

NewNamespaceCreateBadRequestWithDefaults instantiates a new NamespaceCreateBadRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetState

`func (o *NamespaceCreateBadRequest) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *NamespaceCreateBadRequest) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *NamespaceCreateBadRequest) SetState(v string)`

SetState sets State field to given value.


### GetError

`func (o *NamespaceCreateBadRequest) GetError() ErrorDetail`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *NamespaceCreateBadRequest) GetErrorOk() (*ErrorDetail, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *NamespaceCreateBadRequest) SetError(v ErrorDetail)`

SetError sets Error field to given value.


### GetErrors

`func (o *NamespaceCreateBadRequest) GetErrors() []PlatformError`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *NamespaceCreateBadRequest) GetErrorsOk() (*[]PlatformError, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *NamespaceCreateBadRequest) SetErrors(v []PlatformError)`

SetErrors sets Errors field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



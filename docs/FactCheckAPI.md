# \FactCheckAPI

All URIs are relative to *https://api.llmpulse.ai/api/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetFactCheckFinding**](FactCheckAPI.md#GetFactCheckFinding) | **Get** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above)
[**GetFactCheckSummary**](FactCheckAPI.md#GetFactCheckSummary) | **Get** /fact_check/summary | Fact Check summary (Scale plan or above)
[**ListFactCheckFacts**](FactCheckAPI.md#ListFactCheckFacts) | **Get** /fact_check/facts | List Fact Check facts (Scale plan or above)
[**ListFactCheckFindings**](FactCheckAPI.md#ListFactCheckFindings) | **Get** /fact_check/findings | List Fact Check findings (Scale plan or above)
[**ListFactCheckSheets**](FactCheckAPI.md#ListFactCheckSheets) | **Get** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above)



## GetFactCheckFinding

> FactCheckFindingResponse GetFactCheckFinding(ctx, id).ProjectId(projectId).Range_(range_).From(from).To(to).Execute()

Get a Fact Check finding (Scale plan or above)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/LLM-Pulse/llmpulse-go"
)

func main() {
	id := int32(56) // int32 | The finding id from GET /fact_check/findings
	projectId := int32(56) // int32 | Project ID
	range_ := int32(56) // int32 | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
	from := time.Now() // string | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. (optional)
	to := time.Now() // string | End date (YYYY-MM-DD), inclusive. Defaults to today. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FactCheckAPI.GetFactCheckFinding(context.Background(), id).ProjectId(projectId).Range_(range_).From(from).To(to).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FactCheckAPI.GetFactCheckFinding``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetFactCheckFinding`: FactCheckFindingResponse
	fmt.Fprintf(os.Stdout, "Response from `FactCheckAPI.GetFactCheckFinding`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | The finding id from GET /fact_check/findings | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetFactCheckFindingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **projectId** | **int32** | Project ID | 
 **range_** | **int32** | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | 
 **from** | **string** | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | 
 **to** | **string** | End date (YYYY-MM-DD), inclusive. Defaults to today. | 

### Return type

[**FactCheckFindingResponse**](FactCheckFindingResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetFactCheckSummary

> FactCheckSummaryResponse GetFactCheckSummary(ctx).ProjectId(projectId).FactSheetId(factSheetId).Range_(range_).From(from).To(to).Model(model).Execute()

Fact Check summary (Scale plan or above)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/LLM-Pulse/llmpulse-go"
)

func main() {
	projectId := int32(56) // int32 | Project ID
	factSheetId := int32(56) // int32 | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
	range_ := int32(56) // int32 | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
	from := time.Now() // string | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. (optional)
	to := time.Now() // string | End date (YYYY-MM-DD), inclusive. Defaults to today. (optional)
	model := "model_example" // string | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FactCheckAPI.GetFactCheckSummary(context.Background()).ProjectId(projectId).FactSheetId(factSheetId).Range_(range_).From(from).To(to).Model(model).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FactCheckAPI.GetFactCheckSummary``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetFactCheckSummary`: FactCheckSummaryResponse
	fmt.Fprintf(os.Stdout, "Response from `FactCheckAPI.GetFactCheckSummary`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetFactCheckSummaryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **int32** | Project ID | 
 **factSheetId** | **int32** | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | 
 **range_** | **int32** | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | 
 **from** | **string** | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | 
 **to** | **string** | End date (YYYY-MM-DD), inclusive. Defaults to today. | 
 **model** | **string** | Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | 

### Return type

[**FactCheckSummaryResponse**](FactCheckSummaryResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListFactCheckFacts

> FactCheckFactsResponse ListFactCheckFacts(ctx).ProjectId(projectId).FactSheetId(factSheetId).Status(status).Output(output).Execute()

List Fact Check facts (Scale plan or above)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/LLM-Pulse/llmpulse-go"
)

func main() {
	projectId := int32(56) // int32 | Project ID
	factSheetId := int32(56) // int32 | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
	status := "status_example" // string | active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three. (optional)
	output := "output_example" // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FactCheckAPI.ListFactCheckFacts(context.Background()).ProjectId(projectId).FactSheetId(factSheetId).Status(status).Output(output).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FactCheckAPI.ListFactCheckFacts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListFactCheckFacts`: FactCheckFactsResponse
	fmt.Fprintf(os.Stdout, "Response from `FactCheckAPI.ListFactCheckFacts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListFactCheckFactsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **int32** | Project ID | 
 **factSheetId** | **int32** | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | 
 **status** | **string** | active (in use), conflict (waiting for the team to pick a side) or off (turned off). Omit for all three. | 
 **output** | **string** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | 

### Return type

[**FactCheckFactsResponse**](FactCheckFactsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListFactCheckFindings

> FactCheckFindingsResponse ListFactCheckFindings(ctx).ProjectId(projectId).FactSheetId(factSheetId).Range_(range_).From(from).To(to).Status(status).Model(model).Fixed(fixed).Page(page).PerPage(perPage).Output(output).Execute()

List Fact Check findings (Scale plan or above)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/LLM-Pulse/llmpulse-go"
)

func main() {
	projectId := int32(56) // int32 | Project ID
	factSheetId := int32(56) // int32 | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet's results or facts instead of the checks against the brand's website. An id the project does not have returns 404 ERR_NOT_FOUND. (optional)
	range_ := int32(56) // int32 | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. (optional)
	from := time.Now() // string | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. (optional)
	to := time.Now() // string | End date (YYYY-MM-DD), inclusive. Defaults to today. (optional)
	status := "status_example" // string | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. (optional) (default to "confirmed")
	model := "model_example" // string | Filter by one AI model. It must be a model enabled for the API key's user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. (optional)
	fixed := true // bool | true: only findings marked fixed; false: only those not marked fixed. Omit for both. (optional)
	page := int32(56) // int32 |  (optional) (default to 1)
	perPage := int32(56) // int32 |  (optional) (default to 20)
	output := "output_example" // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FactCheckAPI.ListFactCheckFindings(context.Background()).ProjectId(projectId).FactSheetId(factSheetId).Range_(range_).From(from).To(to).Status(status).Model(model).Fixed(fixed).Page(page).PerPage(perPage).Output(output).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FactCheckAPI.ListFactCheckFindings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListFactCheckFindings`: FactCheckFindingsResponse
	fmt.Fprintf(os.Stdout, "Response from `FactCheckAPI.ListFactCheckFindings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListFactCheckFindingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **int32** | Project ID | 
 **factSheetId** | **int32** | A fact sheet id from GET /fact_check/sheets. Reads that fact sheet&#39;s results or facts instead of the checks against the brand&#39;s website. An id the project does not have returns 404 ERR_NOT_FOUND. | 
 **range_** | **int32** | Number of days to look back, today included (alternative to from/to, which win when both are given). At most 1500. A value that is not a plain positive number returns 422 ERR_INVALID_PARAM even beside from/to. | 
 **from** | **string** | Start date (YYYY-MM-DD). Without from and to, the window is the last 30 days, today included; with only to, from is 30 days before today. | 
 **to** | **string** | End date (YYYY-MM-DD), inclusive. Defaults to today. | 
 **status** | **string** | confirmed (default): confirmed errors; partly_true: true only for some plans or cases; not_error: reviewed as correct. | [default to &quot;confirmed&quot;]
 **model** | **string** | Filter by one AI model. It must be a model enabled for the API key&#39;s user: an unknown value, or a model the user has not enabled, returns 422 ERR_INVALID_PARAM with the valid values in the message. | 
 **fixed** | **bool** | true: only findings marked fixed; false: only those not marked fixed. Omit for both. | 
 **page** | **int32** |  | [default to 1]
 **perPage** | **int32** |  | [default to 20]
 **output** | **string** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | 

### Return type

[**FactCheckFindingsResponse**](FactCheckFindingsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListFactCheckSheets

> FactCheckSheetsResponse ListFactCheckSheets(ctx).ProjectId(projectId).Status(status).Page(page).PerPage(perPage).Output(output).Execute()

List Fact Check fact sheets (Scale plan or above)



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/LLM-Pulse/llmpulse-go"
)

func main() {
	projectId := int32(56) // int32 | Project ID
	status := "status_example" // string | draft, active or archived. Omit for all three. (optional)
	page := int32(56) // int32 |  (optional) (default to 1)
	perPage := int32(56) // int32 |  (optional) (default to 20)
	output := "output_example" // string | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. 'flat' returns the same metadata plus 'columns' and 'rows'; 'csv' returns those rows as text/csv. Errors are always returned as JSON. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FactCheckAPI.ListFactCheckSheets(context.Background()).ProjectId(projectId).Status(status).Page(page).PerPage(perPage).Output(output).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FactCheckAPI.ListFactCheckSheets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListFactCheckSheets`: FactCheckSheetsResponse
	fmt.Fprintf(os.Stdout, "Response from `FactCheckAPI.ListFactCheckSheets`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListFactCheckSheetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **projectId** | **int32** | Project ID | 
 **status** | **string** | draft, active or archived. Omit for all three. | 
 **page** | **int32** |  | [default to 1]
 **perPage** | **int32** |  | [default to 20]
 **output** | **string** | Rectangular output for BI tools (Tableau, Excel, Sheets, ELT). Omit for the default nested JSON. &#39;flat&#39; returns the same metadata plus &#39;columns&#39; and &#39;rows&#39;; &#39;csv&#39; returns those rows as text/csv. Errors are always returned as JSON. | 

### Return type

[**FactCheckSheetsResponse**](FactCheckSheetsResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


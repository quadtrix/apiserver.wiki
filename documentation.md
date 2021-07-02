# Documentation

type [APIContentType](#apicontenttype)  
type [APIHandler](#apihandler)  
type [APIHeader](#apiheader)  
type [APIHeaders](#apiheaders)  
type [APIResponse](#apiresponse)  
type [APIResponseType](#apiresponsetype)  
type [APIState](#apistate)  
type [Request](#request)  
type [ServerType](#servertype)  

const [APIContentType](#apicontenttype-1)  
const [APIResponseType](#apiresponsetype-1)  
const [APIState](#apistate-1)  
const [ServerType](#servertype-1)  

func [New(ServerType) *APIServer](#new)  
func [AddCA(file) error](#addca)  
func [SetServerType(ServerType) error](#setservertype)  
func [Listen(APIHandler) error](#listen)  

***
## Types
### APIContentType
    type APIContentType int

Describes the HTTP Content-Type value for an [APIResponse](#apiresponse). See [APIContentType](#apicontenttype-1) in [Constants](#constants) for supported values for this type. Only used when the [ServerType](#servertype) is either `ST_HTTP` or `ST_HTTPS`

### APIHandler
    type APIHandler func(Request) *APIResponse

The `APIHandler` is a prototype that is used to handle requests to your API. Implement it in your code and use it in a call to [Listen](#listen). It receives a [Request](#request) as input and outputs a pointer to an [APIResponse](#apiresponse)

### APIHeader
    type APIHeader struct {
        Key    string
        Values []string
    }

Holds a single header key. Can contain multiple values for a single header. Currently [apiserver](home) only supports a single value per header key.

### APIHeaders
    type APIHeaders []APIHeader

A list of [APIHeader](#apiheader) structs

### APIResponse
    type APIResponse struct {
        ResponseType APIResponseType
        State        APIState
        Headers      APIHeaders
        ContentType  APIContentType
        Body         []byte
        RawData      []byte
    }

The APIResponse struct is used to provide a response to send back to the client. When the [ServerType](#servertype) is either `ST_TCP` or `ST_TCPS`, only the value in `RawData` is used as the response data. Make sure to set the `ResponseType` to `ART_TCP`. When using the [ServerType](#servertype) `ST_HTTP` or `ST_HTTPS`, the `ResponseType` should be `ART_HTTP`. The fields `State`, `Headers`, `ContentType` and `Body` will then be used to build the response.

### APIResponseType


## Constants
### APIContentType
>const APIContentType (
        ACT_JSON APIContentType = "application/json; charset=UTF8"
	ACT_HTML APIContentType = "text/html; charset=UTF8"
	ACT_TEXT APIContentType = "text/plain; charset=UTF8"
)
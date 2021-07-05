# Documentation

type [APIContentType](#apicontenttype)  
type [APIHandler](#apihandler)  
type [APIHeader](#apiheader)  
type [APIHeaders](#apiheaders)  
type [APIResponse](#apiresponse)  
type [APIResponseType](#apiresponsetype)   
type [APIServer](#apiserver)  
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
func [GetServerType() ServerType](#getservertype)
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
    type APIResponseType int

See [APIResponseType constants](#apiresponsetype-1) for the values of this type

### APIServer
    type APIServer struct {
        startTime        time.Time
        stype            ServerType
        running          bool
        locked           bool
        listener         net.Listener
        ListenIP         string
        ListenPort       int
        SSL              bool
        SSLCertFile      string
        SSLKeyFile       string
        ClientCertPolicy tls.ClientAuthType
        certpool         *x509.CertPool
    }

This is the main server struct. It contains a number of unexported variables, some of which are only used internally, others can be set and read using the appropriate Set and Get methods. Create a new `APIServer` by calling the [New](#new) function.

  
### APIState
    type APIState int

`APIState` is used to report the status of an API call to the client. See [APIState constants](#apistate-1) for the values of this type.

### Request
    type Request struct {
        RequestURI  string
        Headers     APIHeaders
        RequestBody []byte
        RawRequest  []byte
    }

This struct represents an API request. Depending on the [ServerType](#servertype) either the entire struct is filled (`ST_HTTP` or `ST_HTTPS`) or only the `RawRequest` property (`ST_TCP` or `ST_TCPS`). Your handler should respect the server type and not assume a property of this struct has a value.

### ServerType
    type ServerType int

This determines the type of server being run. See [ServerType constants](#servertype-1) for the values of this type.

## Constants
### APIContentType
>const APIContentType (
        ACT_JSON APIContentType = "application/json; charset=UTF8"
	ACT_HTML APIContentType = "text/html; charset=UTF8"
	ACT_TEXT APIContentType = "text/plain; charset=UTF8"
)
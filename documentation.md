# Documentation
This documentation is based on release v0.1.1-alpha.2

type [APIContentType](#apicontenttype)  
type [APIContext](#apicontext)   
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
func [(ah APIHeaders) Add(key string, value string) APIHeaders](#apiheadersadd)   
func [(ah APIHeaders) Bytes() []byte](#apiheadersbytes)   
func [(ah APIHeaders) RemoveHeader(key string) (APIHeaders, error)](#apiheadersremoveheader)   
func [(ah APIHeaders) RemoveValue(key string, value string) error](#apiheadersremovevalue)   
func [(as APIServer) AddCA(file) error](#addca)  
func [(as APIServer) GetServerType() ServerType](#getservertype)   
func [(as APIServer) Listen(APIHandler) error](#listen)   
func [(as APIServer) RegisterContext(context string, handler APIHandler) error](#apiserverregistercontext)   
func [(as APIServer) SetServerType(ServerType) error](#setservertype)   

Example: [Simple TCP server](#simple-tcp-server)   
Example: [HTTPS server with extra CA and multiple handlers](#https-server-with-extra-ca-and-multiple-handlers)
***
## Types
### APIContentType
    type APIContentType int

Describes the HTTP Content-Type value for an [APIResponse](#apiresponse). See [APIContentType](#apicontenttype-1) in [Constants](#constants) for supported values for this type. Only used when the [ServerType](#servertype) is either `ST_HTTP` or `ST_HTTPS`

### APIContext
    type APIContext struct {
        uriPrefix string
        handler APIHandler
    }

This type is used to register a context (URI prefix) for handling API calls. There are no exported properties.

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
        startTime          time.Time
        stype              ServerType
        running            bool
        locked             bool
        rc                 bool
        listener           net.Listener
        ListenIP           string
        ListenPort         int
        SSL                bool
        SSLCertFile        string
        SSLKeyFile         string
        ClientCertPolicy   tls.ClientAuthType
        certpool           *x509.CertPool
        registeredContexts []APIContext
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
    const (
        ACT_JSON APIContentType = "application/json; charset=UTF8"
	ACT_HTML APIContentType = "text/html; charset=UTF8"
	ACT_TEXT APIContentType = "text/plain; charset=UTF8"
    )

### APIResponseType
    const (
        ART_TCP  APIResponseType = 0
        ART_HTTP APIResponseType = 1
    )

### APIState
    const (
        APISTATE_OK           APIState = 200
        APISTATE_INPUT_ERROR  APIState = 405
        APISTATE_SERVER_ERROR APIState = 500
    )

### ServerType
    const (
        ST_TCP   ServerType = 0
        ST_HTTP  ServerType = 1
        ST_HTTPS ServerType = 2
        ST_TCPS  ServerType = 3
    )

## Methods
### New
    func New(stype ServerType) *APIServer

Returns a new [APIServer](#apiserver) with the following default properties:   
- `ListenIP` = "0.0.0.0"
- `ListenPort` = 8080
- `ClientCertPolicy` = tls.NoClientCert

The CA pool is also pre-loaded with the CA's registered in the system.

### APIHeaders.Add
    func (ah APIHeaders) Add(key string, value string) APIHeaders
Adds a key: value pair to the [APIHeaders](#apiheaders). If `key` is already present in [APIHeaders](#apiheaders), `value` gets added to the `Values` property. Always assign the result of this call back to `APIHeaders`:

    as.Headers = as.Headers.Add(key, value)

### APIHeaders.Bytes
    func (ah APIHeaders) Bytes() []byte
Returns a byte array representing the API headers.

### APIHeaders.RemoveHeader
    func (ah APIHeaders) RemoveHeader(key string) (APIHeaders, error)
Removes a header from [APIHeaders](#apiheaders), including all values. If the `key` doesn't exist in [APIHeaders](#apiheaders) an error is returned. Assign the result of this call to `APIHeaders` if error is nil:

    tmpheaders, err := as.Headers.RemoveHeader(key)
    if err != nil {
        as.Headers = tmpheaders
    }

### APIHeaders.RemoveValue
    func (ah APIHeaders) RemoveValue(key string, value string) error
Removes a value from a key from [APIHeaders](#apiheaders). If the `key` or `value` doesn't exist in [APIHeaders](#apiheaders) an error is returned.

### APIServer.AddCA
    func (as APIServer) AddCA(file string) error
Adds a CA to the certificate pool. Returns an error when `file` is not accessible or when adding it to the certificate pool fails.

### APIServer.GetServerType
    func (as APIServer) GetServerType() ServerType
Returns the currently set [ServerType](#servertype).

### APIServer.Listen
    func (as APIServer) Listen(handler APIHandler) error
Starts a listener based on the [ServerType](#servertype) and starts accepting requests. This method is blocking until the listener gets stopped. Functionality to stop the listener is currently not implemented. Requests, after pre-processing (again based on the [ServerType](#servertype)) are sent to `handler`, unless `handler == nil`. For [ServerType](#servertype)s `ST_HTTP` and `ST_HTTPS` multiple handlers can be registered by calling [APIServer.RegisterContext](#apiserverregistercontext). In that case, call this function with a nil `handler`.

### APIServer.RegisterContext
    func (as APIServer) RegisterContext(context string, handler APIHandler) error
Registers a context (URI prefix) and handler to handle the requests for that context. Registering contexts is only valid for [ServerType](#servertype)s `ST_HTTP` and `ST_HTTPS`. Overlapping contexts are allowed. The listener will always choose the most specific context to handle the request.

### APIServer.SetServerType
    func (as APIServer) SetServerType(stype ServerType) error
Sets the [ServerType](#servertype). This can only be done on an [APIServer](#apiserver) that isn't running.

## Examples
### Simple TCP server
    func handler(req apiserver.Request) *apiserver.APIResponse {
        ... your handler code ...
    }
    
    func main() {
        as := apiserver.New(apiserver.ST_TCP)
        go as.Listen(handler)
    }

### HTTPS server with extra CA and multiple handlers
    func genericHandler(req apiserver.Request) *apiserver.APIResponse {
        ... your handler code ...
    }
    
    func versionHandler(req apiserver.Request) *apiserver.APIResponse {
        ... your handler code ...
    }
    
    func main() {
        as := apiserver.New(apiserver.ST_HTTPS)
        as.ClientCertPolicy = tls.NoClientCert
        as.ListenIP = "127.0.0.1"
        as.ListenPort = 8888
        as.SSLCertFile = "example.crt"
        as.SSLKeyFile = "example.key"
        err := as.AddCA("example_ca.crt")
        if err != nil {
            log.Println("Error: " + err.Error())
        }
        as.RegisterContext("/", genericHandler)
        as.RegisterContext("/version", versionHandler)
        err = as.Listen(nil)
        if err != nil {
            log.Fatalln(err)
        }
    }
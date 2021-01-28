`go-state-store` is a simple key-value-store for initially developed for a small raspberry PI project to populate the current state.
The store has a client API that can register for update events and read data from the store.
A second API is for manipulation, which this API a process can manipulate the stored values.

The `go-state-store` is in an early development stage and will be improved with the next releases, see the issues for upcoming features.

# API Overview
`go-state-store` provides manipulation and client APIs; both will be presented shortly.

## Manipulation API
The manipulation API listens on port 8081 and only accessible from localhost via the URL `http://localhost:8080/value/{key}` where _key_ is the string key for the store.
According to the HTTP predicates, the API performs different operations:
1. `GET` tries to respond with the currently stored value for the _key_. If for the requested key no value is present the HTTP status code `BadRequest` is returned with an explaining error message
2. `PUT` and `POST` expects the new value for _key_ as a query parameter with the key _value_, response with `BadRequest` if the value is `nil`
3. `DELETE` tries to remove the value for _key_ from the datastore

## Client API
Processes can use the client API to react to state changes within the datastore.
To inform the clients `go-state-store` uses [Websockets](https://en.wikipedia.org/wiki/WebSocket) as defined by RFC 6455.
The WebSocket endpoint listens to `ws://<IP>:8080/updates`, the endpoint is accessible from everywhere.

Clients can read data from the store via the GET endpoint `http://<IP>:8080/get/{key}` where _key_ is the requested string key.
The endpoint answers with the `BadRequest` code if the key is not present.

# The initial idea
The initial idea is scribbled below. A process updates a value for _key_ via the manipulation API. The internal store wraps around [patrickmn/go-cache](github.com/patrickmn/go-cache) and informs the event cache that _key_ has changed. The event cache informs the event publisher every 5s which keys have changed within the last period. The event publisher informs the connected clients via their WebSocket connection which keys have changed. The client can determine if the key is of interest and may fetch the value via a GET.


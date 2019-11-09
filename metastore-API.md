Squad's metastore package is a p2p storage system built using Holochain.

## API
#### `webSocketConnection(uri)`
Create a new websocket connection to the metastore.

Inputs:
 - `uri`: string, websocket url to connect to

Outputs:
 - `squad.connection`: the new websocket connection

#### `on(message, f)`
Set callback to be run when the websocket connection returns a particular message.

Inputs:
 - `message`: string output to look for from the websocket connection
 - `f`: function to run when the `message` is received.

Example:
```
metastore.on('open', () => {
  console.log("TESTING METASTORE API...")
})
```
#### `createDefinition(definition)`
Create a new `definition` metadata entry in the shared metastore.

Inputs:
 - `definition`: [[definition]]

Outputs:
 - [[Holochain address]]: the address of the new definition in the metastore

#### `getDefinition`

#### `getAddress`

#### `getCatalogAddresses`

#### `getAllDefinitionsOfType`

#### `getDefinitionsFromCatalog`
#### `close`

### `networking`
 - #### `createNode`

 - #### `shareDefinitions`

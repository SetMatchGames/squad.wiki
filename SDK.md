Version: ***Pre-alpha***

### High-level functionality
The Squad SDK aims to enable game developers to build games incorporating community-created and curated components, formats, and other game elements. Using the SDK, a game's community can 
 1. submit game elements,
 1. buy them,
 1. curate them (via curation markets), and 
 1. license and profit off their contributions.

(All of this functionality also applies to games themselves.)

The SDK is also being using to build squad.games, a game store and launcher for games submitted in the squad ecosystem (games submitted to the metastore and curation market). 

The SDK is currently implemented only in Javascript (as we are starting with web games), but we hope to implement it in many environments in the future.

## API
#### `runGame(definition)`
Run a game by inputting a game's metadata into the runner associated with the game definition.

Inputs: 
 - `definition`: Game [[definition]]

#### `registerRunner(type_, runner)`
Register a new game runner (e.g. code that takes in game metadata and launches the game).

Inputs:
 - `type_`: string (the name of the runner)
 - `runner`: function (the runner)

### `metastore`

### `curation`

#### `newDefinitionWithBond(definition, addressOfCurve, initialBuyUnits, opts)`
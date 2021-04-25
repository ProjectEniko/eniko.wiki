_A contract which contains details of various citizens of Eniko_

## Object Summary ##
|Type|Access|Name|Description|Details|
|:---|:-----|:---|:----------|:------|
|_**mapping(address => bytes32)**_|private|_first_|The first half of the public key corresponding to the address.||
|_**mapping(address => bytes32)**_|private|_second_|The second half of the public key corresponding to the address.||
|_**mapping(address => bytes32)**_|private|_name_|A friendly name for the citizen.||


## Method Summary ##
_Inherits [EnikoApp](https://github.com/ProjectEniko/eniko/wiki/EnikoApp)._

### Modifiers


#### `limitedAccess()`
_Restricts access to the [ConsequenceFunctions](https://github.com/ProjectEniko/eniko/wiki/ConsequenceFunctions) and [CitizenFunctions](https://github.com/ProjectEniko/eniko/wiki/CitizenFunctions) Eniko Apps_


### Constructor


#### `constructor(address payable eniko_)` (public)

### Getters


#### `getPublicKey(address citizen_) → bytes32 first_, bytes32 second_` (external)





#### `getName(address citizen_) → bytes32 name_` (external)


### Setters


#### `updatePublicKey(address citizen_, bytes32 first_, bytes32 second_)` (external) (limitedAccess)





#### `updateName(address citizen_, bytes32 name_)` (external) (limitedAccess)
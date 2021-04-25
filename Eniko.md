_The main Eniko contract to which everything else belongs_

## Object Summary ##
|Type|Access|Name|Description|Details|
|:---|:-----|:---|:----------|:------|
|_**address**_|private|_purpose_|The unique Purpose from which all Consequences are derived.||
|_**address**_|private|_founder_|The founder of Eniko who has certain privileges until 2.2.22.||
|_**[EnikoApp[](https://github.com/ProjectEniko/eniko/wiki/EnikoApp)]**_|private|_apps_|An array of decentralized apps hosted by Eniko.||

## Method Summary ##


### Modifiers


#### `limitedAccess()`
_Prior to 2.2.22 restricts access to the [BallotFunctions](https://github.com/ProjectEniko/eniko/wiki/BallotFunctions) Eniko App and the founder. After 2.2.22 restricts access to the [BallotFunctions](https://github.com/ProjectEniko/eniko/wiki/BallotFunctions) Eniko App_


### Constructor


#### `constructor()` (public)


### Admin Functions


#### `destroy()` (external) (limitedAccess)





#### `destroyAll()` (external) (limitedAccess)





#### `receive()` (external)





#### `fallback()` (external)

### Getters


#### `getPurpose() → address purpose_` (external)





#### `getFounder() → address founder_` (external)





#### `getAppAddress(uint256 index_) → address address_` (external)





#### `getAppCount() → uint256 count_` (external)


### Setters


#### `setPurpose(address purpose_)` (external) (limitedAccess)





#### `updateAppAddress(uint256 index_, address newAppAddress_) → uint256 finalIndex_` (external) (limitedAccess)
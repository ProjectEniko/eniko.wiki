_A contract containing an array of all ballots of Eniko_

## Object Summary ##
|Type|Access|Name|Description|Details|
|:---|:-----|:---|:----------|:------|
|_**address[]**_|private|_list_|An array of all ballots of Eniko.||

## Method Summary ##


### Modifiers
_Inherits [EnikoApp](https://github.com/ProjectEniko/eniko/wiki/EnikoApp)._

#### `ballotFunctionsOnly()`
_Restricts access to the [BallotFunctions](https://github.com/ProjectEniko/eniko/wiki/BallotFunctions) Eniko App_


### Constructor


#### `constructor(address payable eniko_)` (public)


### Getters


#### `getBallots() → address[] list_` (external)


### Setters


#### `addBallot(address ballot_)` (external) (ballotFunctionsOnly)


#### `removeBallot(address ballot_)` (external) (ballotFunctionsOnly)
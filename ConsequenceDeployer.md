_An Eniko App used to deploy new consequences and add new consequence versions_

## Method Summary ##
_Inherits [EnikoApp](https://github.com/ProjectEniko/eniko/wiki/EnikoApp)._

### Modifiers


#### `limitedAccess()`
_Restricts access to the [ConsequenceFunctions](https://github.com/ProjectEniko/eniko/wiki/ConsequenceFunctions) Eniko App_


### Constructor


#### `constructor(address payable eniko_)` (public)


### Getters


#### `getEniko() → address eniko_` (external)

### Setters

#### `addVersion(address consequence_, string title_, string content_, address author_)` (external) (limitedAccess)





#### `addConsequence(address parent_, string title_, string content_, enum Alexandria.ConsequenceType consequenceType_, address author_)` (external) (limitedAccess)
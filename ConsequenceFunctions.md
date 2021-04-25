_A contract used to create, amend and read consequences_

## Method Summary ##
_Inherits [EnikoApp](https://github.com/ProjectEniko/eniko/wiki/EnikoApp)._

### Constructor


#### `constructor(address payable eniko_)` (public)

### Modifiers

#### `checkConsequenceAccess(contract Consequence consequence_)`
_Checks that the requester has access to the consequence_




#### `consequenceApproval(contract Consequence consequence_, uint256 version_, address onBehalf_)`
_Checks that the requester is a valid approver of the consequence_




#### `ballotFunctionsOnly()`
_Limits access to the [BallotFunctions](https://github.com/ProjectEniko/eniko/wiki/BallotFunctions) Eniko App._

### Getters


#### `getEniko() → address payable eniko_` (external)





#### `getType(address consequence_) → enum Alexandria.ConsequenceType type_` (external)





#### `getAuthor(address consequence_) → address author_` (external)





#### `getCoAuthors(address consequence_) → address[] coauthors_` (external)





#### `getChildren(address consequence_) → address[] children_` (external)





#### `getParent(address consequence_) → address parent_` (external)





#### `getProvisionalParent(address consequence_) → address parent_` (external)





#### `checkAccess(address consequence_) → bool access_` (external)





#### `getTitle(address consequence_, uint256 version_) → string title_` (external)





#### `getContent(address consequence_, uint256 version_) → string content_` (external)





#### `getVersionAuthor(address consequence_, uint256 version_) → address author_` (external)





#### `getPendingApprovers(address consequence_, uint256 version_) → address[] approvers_` (external)





#### `getDecryptionKey(address consequence_, uint256 version_) → bytes32 key_` (external)





#### `getInheritor(address consequence_) → address inheritor_` (external)





#### `getPendingApprovalsCount(address consequence_) → uint256 count_` (external)





#### `getPendingApproval(address consequence_, uint256 index_) → address approval_, uint256 version_, uint256 timestamp_` (external)

### Setters


#### `addDecryptionKey(address consequence_, uint256 version_, address address_, bytes32 encryptedKey_)` (external)





#### `removeDecryptionKey(address consequence_, uint256 version_, address address_)` (external)





#### `addVersion(address consequence_, string title_, string content_, bytes32 pubKeyFirst_, bytes32 pubKeySecond_, bytes32 name_)` (external) (checkConsequenceAccess)





#### `addConsequence(address parent_, string title_, string content_, enum Alexandria.ConsequenceType consequenceType_, bytes32 pubKeyFirst_, bytes32 pubKeySecond_, bytes32 name_)` (external) (checkConsequenceAccess)





#### `approve(address consequence_, uint256 version_, address onBehalf_)` (external) (consequenceApproval)





#### `reject(address consequence_, uint256 version_, address onBehalf_)` (external) (consequenceApproval)





#### `setInheritor(address consequence_, address inheritor_, bytes32 pubKeyFirst_, bytes32 pubKeySecond_, bytes32 name_)` (external)





#### `editTitle(address consequence_, uint256 version_, string title_)` (external)





#### `editContent(address consequence_, uint256 version_, string content_)` (external)





#### `deleteConsequence(address consequence_)` (external)





#### `resetMissedVotes(address consequence_)` (external) (ballotFunctionsOnly)





#### `missedVote(address consequence_)` (external) (ballotFunctionsOnly)
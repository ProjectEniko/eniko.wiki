_A contract defining a specific consequence of the purpose of Eniko_

## Object Summary ##
|Type|Access|Name|Description|Details|
|:---|:-----|:---|:----------|:------|
|_**struct**_||_Approval_|An object to contain the details of a pending approval.|_**address**_ _consequence_ - The consequence to be approved<br>_**uint** version_ - The version of the consequence to be approved<br>_**uint** timestamp_ - The time when the approval was requested|
|_**address payable**_|public|_eniko_|The root eniko contract to which this consequence belongs.||
|_**address**_|public|_author_|The address of the current author of this consequence.||
|_**address[]**_|public|_coAuthors_|Others who have contributed to this consequence.||
|_**address**_|public|_parent_|The address of the consequence or purpose from which this consequence is derived.||
|_**[Alexandria.ConsequenceType](https://github.com/ProjectEniko/eniko/wiki/Alexandria)**_|public|_consequenceType_|The scope of the consequence.||
|_**address[]**_|public|_children_|An array of all consequences which have been derived from this consequence.||
|_**address**_|public|_inheritor_|The address which will inherit this consequence if the author disappears.||
|_**uint**_|public|_missedBallotCount_|The number of ballots that this consequence has failed to take action on.||
|_**[Alexandria.ConsequenceVersion[]](https://github.com/ProjectEniko/eniko/wiki/Alexandria)**_|private|_versions_|An array of versions of the consequence in submission order.||
|_**[Approval[]](https://github.com/ProjectEniko/eniko/wiki/Consequence)**_|private|_pendingApprovals_|The approvals which are currently pending via this consequence.||

## Method Summary ##


### Modifiers


#### `limitedAccess()`
_Restricts access to the [ConsequenceFunctions](https://github.com/ProjectEniko/eniko/wiki/ConsequenceFunctions) and [ConsequenceDeployer](https://github.com/ProjectEniko/eniko/wiki/ConsequenceDeployer) Eniko Apps_


### Constructor


#### `constructor(address payable eniko_)` (public)


### Admin Functions


#### `destroy()` (external)


### Getters


#### `getCoAuthors() → address[] coauthors_` (external)





#### `getCoAuthorsCount() → uint256 count_` (external)





#### `getChildren() → address[] children_` (external)





#### `getChildrenCount() → uint256 count_` (external)





#### `getVersionCount() → uint256 versionCount_` (external)





#### `getTitle(uint256 version_) → string title_` (external)





#### `getContent(uint256 version_) → string content_` (external)





#### `getPendingApprovers(uint256 version_) → address[] pendingApprovers_` (external)





#### `getPendingApproverCount(uint256 version_) → uint256 approverCount_` (external)





#### `getPendingApprover(uint256 version_, uint256 index_) → address approver_` (external)





#### `getDecryptionKey(uint256 version_, address address_) → bytes32 encryptedKey_` (external)





#### `getVersionAuthor(uint256 version_) → address coauthor_` (external)





#### `getOriginalApproverCount(uint256 version_) → uint256 count_` (external)





#### `isRejected(uint256 version_) → bool rejected_` (external)





#### `getPendingApprovalsCount() → uint256 count_` (external)





#### `getPendingApprovalConsequence(uint256 index_) → address consequence_` (external)





#### `getPendingApprovalVersion(uint256 index_) → uint256 version_` (external)





#### `getPendingApprovalTimestamp(uint256 i_) → uint256 timestamp_` (external)


### Setters


#### `setEniko(address payable eniko_)` (external) (limitedAccess)





#### `setAuthor(address author_)` (external) (limitedAccess)





#### `addCoAuthor(address coauthor_)` (external) (limitedAccess)





#### `removeCoAuthor(address coauthor_)` (external) (limitedAccess)





#### `setParent(address parent_)` (external) (limitedAccess)





#### `setType(enum Alexandria.ConsequenceType type_)` (external) (limitedAccess)





#### `addChild(address consequence_)` (external) (limitedAccess)





#### `removeChild(address consequence_)` (external) (limitedAccess)





#### `setInheritor(address inheritor_)` (external) (limitedAccess)





#### `setMissedBallotCount(uint256 count_)` (external) (limitedAccess)





#### `incrementMissedBallotCount()` (external) (limitedAccess)





#### `decrementMissedBallotCount()` (external) (limitedAccess)





#### `addVersion(string title_, string content_, address coauthor_, bool rejected_) → uint256 versionNumber_` (external) (limitedAccess)





#### `setTitle(uint256 version_, string title_)` (external) (limitedAccess)





#### `setContent(uint256 version_, string content_)` (external) (limitedAccess)





#### `addPendingApprover(uint256 version_, address approver_)` (external) (limitedAccess)





#### `removePendingApprover(uint256 version_, address approver_)` (external) (limitedAccess)





#### `setDecryptionKey(uint256 version_, address address_, bytes32 encryptedKey_)` (external) (limitedAccess)





#### `setVersionAuthor(uint256 version_, address author_)` (external) (limitedAccess)





#### `setOriginalApproverCount(uint256 version_, uint256 count_)` (external) (limitedAccess)





#### `setRejected(uint256 version_, bool rejected_)` (external) (limitedAccess)





#### `addNewConsequenceToApprove(address consequence_, uint256 version_, uint256 timestamp_)` (external) (limitedAccess)





#### `removeConsequenceToApprove(address consequence_, uint256 version_)` (external) (limitedAccess)





#### `setPendingApprovalConsequence(uint256 index_, address consequence_)` (external) (limitedAccess)





#### `setPendingApprovalVersion(uint256 index_, uint256 version_)` (external) (limitedAccess)





#### `setPendingApprovalTimestamp(uint256 index_, uint256 timestamp_)` (external) (limitedAccess)
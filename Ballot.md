_A contract defining a specific ballot of Eniko_

## Object Summary ##
|Type|Access|Name|Description|Details|
|:---|:-----|:---|:----------|:------|
|_**address payable**_|public|_eniko_|The root eniko contract to which this ballot belongs.||
|_**string**_|public|_title_|The title of this ballot.||
|_**string**_|public|_details_|A description of this ballot.||
|_**uint**_|public|_enikoApp_|The Eniko App which this ballot proposes to replace. 0 if the ballot does not propose to replace an Eniko App.||
|_**address**_|public|_proposer_|The address which proposed this ballot.||
|_**uint**_|public|_closeTime_|The time at which this ballot will close.||
|_**bool**_|public|_ballotOpen_|A flag to determine whether this ballot is open or not.||
|_**mapping(address => uint)**_|public|_authorVoteCount_|he number of votes (consequences) each author has, used to weight their votes.||
|_**address[]**_|public|_voteOptions_|An array of the real voting options, including abstention.||
|_**mapping(address => [Alexandria.VoterDetails](https://github.com/ProjectEniko/eniko/wiki/Alexandria))**_|private|_voteTree_|A tree including all voters and their selected vote.||

## Method Summary ##


### Modifiers


#### `limitedAccess()`
_Restricts access to the [BallotFunctions](https://github.com/ProjectEniko/eniko/wiki/BallotFunctions) and [BallotDeployer](https://github.com/ProjectEniko/eniko/wiki/BallotDeployer) Eniko Apps_


### Constructor


#### `constructor(address payable eniko_)` (public)


### Admin Functions


#### `destroy()` (external)


### Getters


#### `getVoteOptions() → address[] voteOptions_` (external)





#### `getVoteOptionsCount() → uint256 count_` (external)





#### `getNodeChoice(address node_) → address choice_` (external)





#### `getNodeFollowers(address node_) → address[] followers_` (external)





#### `getNodeFollowersCount(address node_) → uint256 count_` (external)





#### `getNodeFollower(address node_, uint256 index_) → address follower_` (external)





#### `getNodeTitle(address node_) → bytes32 title_` (external)





#### `getNodeExists(address node_) → bool exists_` (external)





#### `getNodeVoteCount(address node_) → uint256 voteCount_` (external)





#### `getNodeTookAction(address node_) → bool tookAction_` (external)


### Setters


#### `setEniko(address payable eniko_)` (external) (limitedAccess)





#### `setTitle(string title_)` (external) (limitedAccess)





#### `setDetails(string details_)` (external) (limitedAccess)





#### `setEnikoApp(uint256 enikoApp_)` (external) (limitedAccess)





#### `setProposer(address proposer_)` (external) (limitedAccess)





#### `setCloseTime(uint256 closeTime_)` (external) (limitedAccess)





#### `setBallotOpen(bool ballotOpen_)` (external) (limitedAccess)





#### `setAuthorVoteCount(address author_, uint256 count_)` (external) (limitedAccess)





#### `incrementAuthorVoteCount(address author_)` (external) (limitedAccess)





#### `decrementAuthorVoteCount(address author_)` (external) (limitedAccess)





#### `addVoteOption(address option_)` (external) (limitedAccess)





#### `removeVoteOption(address option_)` (external) (limitedAccess)





#### `addVoteTreeNode(address node_, bytes32 title_, address[] followers_, address choice_, bool exists_, uint256 voteCount_, bool tookAction_)` (external) (limitedAccess)





#### `setNodeChoice(address node_, address choice_)` (external) (limitedAccess)





#### `addNodeFollower(address node_, address follower_)` (external) (limitedAccess)





#### `removeNodeFollower(address node_, address follower_)` (external) (limitedAccess)





#### `setNodeTitle(address node_, bytes32 title_)` (external) (limitedAccess)





#### `setNodeExists(address node_, bool exists_)` (external) (limitedAccess)





#### `setNodeVoteCount(address node_, uint256 voteCount_)` (external) (limitedAccess)





#### `incrementNodeVoteCount(address node_)` (external) (limitedAccess)





#### `decrementNodeVoteCount(address node_)` (external) (limitedAccess)





#### `setNodeTookAction(address node_, bool tookAction_)` (external) (limitedAccess)
_A contract used to create, amend, read and vote on ballots_

## Method Summary ##
_Inherits [EnikoApp](https://github.com/ProjectEniko/eniko/wiki/EnikoApp)._

### Constructor


#### `constructor(address payable eniko_)` (public)


### Getters


#### `getVoteOptionsCount(address ballot_) → uint256 count_` (external)





#### `getResult(address ballot_, uint256 option_) → uint256 result_` (external)





#### `getVoteOptionTitle(address ballot_, uint256 option_) → bytes32 title_` (external)





#### `getVoteOptionAddress(address ballot_, uint256 option_) → address address_` (external)





#### `getTitle(address ballot_) → string title_` (external)





#### `getDetails(address ballot_) → string details_` (external)





#### `getProposer(address ballot_) → address proposer_` (external)





#### `getCloseTime(address ballot_) → uint256 closeTime_` (external)





#### `isBallotOpen(address ballot_) → bool ballotOpen_` (external)





#### `getBallots() → address[] ballots_` (external)





#### `getCurrentVote(address ballot_, address node_) → address choice_` (external)





#### `getNodeFollowers(address ballot_, address node_) → address[] followers_` (external)





#### `isDescendant(address ballot_, address parent_, address descendant_) → bool isDescendant_` (external)

### Setters


#### `createBallot(string title_, string details_, bytes32[] options_, uint256 enikoApp_, address[] appAddresses_, uint256 length_)` (external)





#### `changeMyVote(address ballot_, address newChoice_, address consequence_)` (external)





#### `manuallyCloseBallot(address ballot_)` (external)





#### `deleteBallot(address ballot_)` (external)
_A contract defining a specific consequence of the purpose of Eniko_

## Object Summary ##
|Type|Access|Name|Description|Details|
|:---|:-----|:---|:----------|:------|
|_**struct**_||_Approval_|An object to contain the details of a pending approval.|_**address**_ _consequence_ - The consequence to be approved<br>_**uint** version_ - The version of the consequence to be approved<br>_**uint** timestamp_ - The time when the approval was requested|
|_**address payable**_|public|_eniko_|The root eniko contract to which this consequence belongs.||
|_**address**_|public|_author_|The address of the current author of the contract.||
|_**address[]**_|public|_coAuthors_|Others who have contributed to this consequence.||
|_**address**_|public|_parent_|The address of the consequence or purpose from which this consequence is derived.||
|_**Alexandria.ConsequenceType**_|public|_consequenceType_|The scope of the consequence.||
|_**address[]**_|public|_children_|An array of all consequences which have been derived from this consequence.||
|_**address**_|public|_inheritor_|The address which will inherit this consequence if the author disappears.||
|_**uint**_|public|_missedBallotCount_|The number of ballots that this consequence has failed to take action on.||
|_**Alexandria.ConsequenceVersion[]**_|private|_versions_|An array of versions of the consequence in submission order.||
|_**Approval[]**_|private|_pendingApprovals_|The approvals which are currently pending via this consequence.||
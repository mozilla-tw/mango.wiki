# General
* each issue should have one of the 3 labels (P0, P1, P2) to specify its priority (we'll treat "no label" = P2)
* each issue should have one of the vertical labels (V-GAME, V-MSRP, ...) to specify its vertical domain

# Planning and Development
2 types of github issues for Sprint Planning
###  1. New Feature
for a brand new feature/user story, PM adds P0, P1, P2 on it (or simply submit P0s to github like we are doing today, and send it to grooming process followed by sprint planning)

### 2. Others (!=New Feature)
* for bug,  failed/reopened feature/fix..., it will get one of the vertical labels, plus the "need triage" label
* PM keeps reviewing all issues within his/her own vertical label and decide if it's P0, P1, or P2
  * for P0, add the P0 label and KEEP the "need triage" label (it becomes a P0 "candidate" at this moment)
  * for others, add either P1 or P2, then REMOVE "need triage"
* during triage we'll review and decide if the P0 candidate turn to a confirmed P0, which will be send to  Sprint Planning 

# Testing
* each CLOSED issue will get one of the 3 labels (Q-verified, Q-verify failed, Q-no-need-verification) to mark its testing status (test fail will bring the issue back to "Planning and Development")

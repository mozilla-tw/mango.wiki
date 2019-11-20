# General

## Mango

Mango is the codename for new Firefox Lite, and  [Mango](https://github.com/mozilla-tw/mango) is the _temporary_ repo for that. Before end of 2019, this will be merged to [FirefoxLite repo](https://github.com/mozilla-tw/FirefoxLite)

Each github issue has at least 2 labels:

* One of the 3 labels to specify its priority (we'll treat "no label" = P2, and add the P2 label from time to time):
  * _**P0**_: you'd rather delay the release the go without this to be fixed/implemented
  * _**P1**_: you believe it's very important in the near future
  * _**P2**_: priority TBD but need to keep it in the radar

* One of the vertical labels to specify its vertical domain:
  * _**V-PLATFORM**_
  * _**V-GAME**_
  * _**V-TRAVEL**_
  * _**V-SHOPPING**_
  * _**V-MSRP**_
  * _**V-BACKEND**_

# Planning and Development
Each Github issue can be categorized into the following two types
###  1. New Feature
PM submit P0 features (with a corresponding vertical label) to Github and bring them to Grooming, like the way we are doing today

### 2. Others (!=New Feature)
* for bugs, or reopened features/fixes..., QA will assign the vertical label, plus the "_**need triage**_" label
* PM keeps reviewing all issues within his/her own vertical and decides if it's P0, P1, or P2
  * for P0, KEEP "_**need triage**_" and add _**P0**_ (it becomes a P0 "candidate" at this moment)
  * for others, REMOVE "_**need triage**_" and add either P1 or P2 
* during triage we'll review and decide if the "P0 candidate" turns into a confirmed P0, which will be followed during Sprint Planning 

# Testing
* each CLOSED issue will get one of the 2 labels to mark its testing status:

  * _**Q-verified**_ 
  * _**Q-no need verification**_
 

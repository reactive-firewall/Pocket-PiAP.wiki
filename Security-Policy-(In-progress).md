## _Paranoia is a virtue_

In security perfection is rarely possible and almost certainly not practical. Defensive security comes down to risk management. `Pocket PiAP` is designed to _aspire_ to the following approach:

### 1. `Pocket PiAP` aims to protect:

#### A. itself
- System Resources _(SR)_
_(Get your hand out of my `Pocket`)_
- System Connectivity _(SC)_
_(Wearing camo and serving human overlords does not mean registering for the bot-net draft)_
- System Data _(SD)_
_(Like a bag of water, `Pockets` are no good with lots of holes)_

#### B. Its clients
- Network Demarcation _(ND)_
_(Pay no attention to the system behind the `pocket`)_
- Network Trust _(NT)_
_(`pockets` should not set your pants on fire with lies)_
- Client Data _(CD)_
_(No one likes a pick-`pocket`)_

#### C. Their Interests

- User Dignity _(UD)_
_(Security should be ethical)_
- Entropy _(RNG)_
_(Seriously how secure is your first guess?)_
- Usability _(UI)_
_(Security should be used)_

### 2. `Pocket PiAP` is thus threatened:

##### Directly...

###### ...by threats to System Resources
 - loss of control of the `Pocket PiAP` (infection)
 - loss of use of the `Pocket PiAP` (dos)
 - loss of the `Pocket PiAP` (theft)
###### ...by threats to System Connectivity
 - loss of control of the `Pocket PiAP`'s connections (hijacking)
 - impersonation of the `Pocket PiAP`'s connections (spoofing)
 - loss of exclusive use of the `Pocket PiAP` (unauthorized access)
###### ...by threats to System Data
 - loss of exclusive use of data on the `Pocket PiAP` (data loss)
 - loss of data verification on the `Pocket PiAP` (data corruption)
 - exposure of data on the `Pocket PiAP` (data leak)

##### Indirectly...

###### ...by direct threats to the Clients
 - directly from by external adversaries (intrusion)
 - directly from by internal adversaries (treachery)
 - by hostile privileged users (abuse)
###### ...by indirect threats to the Clients
 - indirectly from by external adversaries (side-channel)
 - indirectly from by internal adversaries (broken clients)
 - indirectly from environmental factors (cas fortuit)
###### ...by threats to the Network
 - malicious control of network resources (rouge access points)
 - impersonation of indirect network resources (redirection)
 - impersonation of direct network resources (spoofing)
###### ...by threats to the Client Data
 - exposure of data in transit (data leak)
 - exposure of data at rest (data theft)
 - loss of data at rest (data loss)
 - loss of data in transit (data loss)

##### and by _Meta_ ...

###### ...by threats to meta-data
 - exposure of meta-Data (Connecting the dots)
 - persistent creation of meta-data (data mining)
 - exposure of data in protected form (meta-analysis)
 - loss of control of data (data mining)
 
###### ...by threats to assumptions
 - incorrect design for a given assumption (just covering all bases here?)
 - any external points of trust that are untrustworthy (no good options)
 - still in use after becoming obsolete (hardware failure)
 - any successful social engineering of clients (user failure)
 - the unenumerated unknown (that which is not known to be unknown)

### 3. `Pocket PiAP` Risk assessment:

unacceptable risks:
infection
dos*
hijacking
unauthorized access*
data loss*
data leak
data corruption
intrusion
side-channel*
rouge access points*
redirection*
spoofing*

acceptable risks:
theft
data theft*
spoofing*
treachery
abuse
broken clients
cas fortuit
data loss
meta threats

##### 1. Cryptographic Algorithm choices:

##### this part is incomplete

1.1 `Curve25519` is the default Eliptic-curve algorithm to be used by `Pocket PiAP` to defeat integer factorization attacks.
 a. Due to findings that some Eliptic-curve algorithms are known to be insecure [SafeCurves] only likely secure algorithms shall be selected for use by `Pocket PiAP` to protect it's data in transit.
 b. diversity of use with regards to Eliptic-curve algorithms to promote defense in depth is still encouraged.
 c. Eliptic-curve algorithms used for cryptography or `ECC` must meet both ECDLP security and ECC security criteria to be considered theoretically secure for use by `Pocket PiAP`.

### 5. Appendix

#### C. Common Weakness Enumeration Default Mapping of PiAP Security Advisory IDs


[SA-ASR]: https://cwe.mitre.org/data/definitions/399.html (CWE-399: Resource Management Errors)
[SA-ASC]: https://cwe.mitre.org/data/definitions/417.html (CWE-417: Channel and Path Errors)
[SA-ASD]: https://cwe.mitre.org/data/definitions/199.html (CWE-119: Information Management Errors)
[SA-BND]: https://cwe.mitre.org/data/definitions/653.html (CWE-653: Insufficient Compartmentalization)
[SA-BNT]: https://cwe.mitre.org/data/definitions/654.html (CWE-654: Reliance on a Single Factor in a Security Decision)
[SA-BCD]: https://cwe.mitre.org/data/definitions/200.html (CWE-200: Information Exposure)
[SA-CUD]: https://cwe.mitre.org/data/definitions/671.html (CWE-671: Lack of Administrator Control over Security)
[SA-CRNG]: https://cwe.mitre.org/data/definitions/330.html (CWE-330: Use of Insufficiently Random Values)
[SA-CUI]: https://cwe.mitre.org/data/definitions/655.html (CWE-655: Insufficient Psychological Acceptability)
[SafeCurves]: https://safecurves.cr.yp.to (Daniel J. Bernstein and Tanja Lange. SafeCurves: choosing safe curves for elliptic-curve cryptography. https://safecurves.cr.yp.to, accessed June 23 2017)

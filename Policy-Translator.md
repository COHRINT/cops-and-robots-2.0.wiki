# Policy Translator RosServer
The Policy Translator is a RosServer that lives in cops-and-robots-2.0/policy_translator/src/policy_translator_server.py
The policy Translator Server can use different Translators to acquire new goal poses for cops. For CnR 1.5, the MAPTranslator was used (located in cops-and-robots-2.0/src/MAPTranslator.py). The server contains:
* Request / Response interface for goal poses and belief updates. The Policy Translator Server sends to its  Translator (self.pt) the observation queue (self.queue) along with the current belief and current cop position via the getNextPose function (self.pt.getNextPose).  **NOTE:** The belief updates and goal poses will be decoupled in CnR 2.0 to allow for immediate belief map feedback once a human sends an observation from the interface
* Human push callback
* Robot pull callback

## MAPTranslator
The MAPTranslator located in cops-and-robots-2.0/src/MAPTranslator.py, in version_1.5 finds the discretized MAP, the point of highest belief and returns through its getNextPose method, the point of highest belief. In the process the MAPTranslator updates the cop's belief using the most recent human observations and the cop's current pose.

## Human Push and Robot Pull Callbacks
Each of these callbacks maps a certain rosmsg to a likelihood index (index of the likelihood in the likelihoods.npy numpy questions array)) and true/untrue value (The likelihood of Roy to the right of the poster is either True (he's right of the mars poster) or untrue/False (he's left of the Mars poster)) **AND** adds that mapped index and boolean value to the observation queue to be sent __all at once__. See above Request / Response bullet point.
### Human Push
Maps a string from the obs interface to the corresponding likelihood index, located in the voi.obs_mapping dictionary and adds it to the queue **NOTE** For an unknown reason lstrip() was needed to remove the leading white space in the string rosmsg receieved from the observation interface
### Robot Pull
Maps a custom ros Answer msg to its corresponding likelihood index and adds it to the queue. 
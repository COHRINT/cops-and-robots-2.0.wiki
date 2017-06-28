The Questioner class in voi.py computes the value of information (VOI) of a pre-defined list of questions given a belief or list of beliefs as input. The list of weighted questions, the ids of the questions, and the weights are published to a ROS topic to be received by the Observation Interface.

### Questions
In order to compute the weights of the questions, a pre-computed set of likelihoods for each question is utilized. The weights are then computed by performing a VOI calculation. The list of questions is then published.

### VOI
The value of information computation is based on minimizing entropy of the belief, and the code to perform the computation was taken from the original Cops and Robots experiment written by Nick Sweet.

### Human Push Observations
Because likelihoods are only computed for questions with yes/no answers, an additional step has to be made in order to use human push observations in the same way for belief updates. In voi.py there is a large dictionary of mappings between human push observations and yes/no questions with answers. All possible code book statements (not including movement related statements), were manually mapped to a question with a true/false answer in order to use the observations in belief updates.


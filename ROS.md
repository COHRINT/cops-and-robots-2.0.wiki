This page provides an overview of the ROS components of the experiment.

#### Packages
There are two ROS packages contained in the repository: observation_interface, and policy_translator. The policy translator package provides a ROS service which takes a belief in a service request, and responds with a new goal pose and an updated belief based on observations provided through the observation interface.

The observation interface simply publishes to and subscribes to many topics.

#### Messages
There are several message types used in an experiment in addition to the standard message and sensor messages.

##### Observation Interface:
- Answer: contains answer to robot pull question
- PushAnswer: contains human push observation string
- Question: contains all questions, weights and ids
- ObservationRequest (depreciated): request for observation
- ObservationResponse (depreciated): response to observation request

##### Policy Translator:
- Answer: contains answer to robot pull question
- Question: contains all questions, weights and ids
- DiscretePolicyTranslatorRequest: request for a new goal pose, contains flattened discretized belief
- DiscretePolicyTranslatorResponse: response to request, contains goal pose, updated flat discretized belief
- PolicyTranslatorRequest: request for a new goal pose, contains weights, means, and variances of continuous belief
- PolicyTranslatorResponse: response to request, contains goal pose, weights, means, and variances of continuous updated belief
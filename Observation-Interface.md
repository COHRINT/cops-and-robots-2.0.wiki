For Cops and Robots experiments, the Observation Interface application can be used to provided human observations to the experiment. The interface is built using PyQt5 Python 2.7 bindings and exists as a ROS package called 'observation_interface'.

The interface can be roslaunched using the launch file 'interface.launch' also contained in the observation_interface package. The interface itself is made of multiple custom Qt widgets, which will be detailed in the coming sections.

### Robot Pull Questions
The cop robot in the experiment has the ability to ask questions (see VOI and Policy Translator) to which the human can answer 'Yes', 'No', or 'I don't know'. The Robot Pull widget subscribes to a ROS topic to receive these questions, and displays them. When the user selects an answer, the question id and answer are published to a ROS topic to which the policy translator subscribes. 

If 'I don't know' is chosen, nothing is published, and another question is displayed. New questions will be displayed until the entire list of questions has been cycled through, or a new list of questions is received.

### Human Push Observations
Using the push observations widget, the human using the interface can create observation statements using a pre-defined code book, and publish these observations to a ROS topic, which are then received by the policy translator.

The code book currently contains components to construct observations relating to objects, areas in the environment, and movement, however the movement observations are not currently supported by the policy translator.

### Belief Map Display
The map display widget loads and displays an image of the cop's belief, position, and view cone superimposed onto a map of the environment. Currently this image is loaded directly from the directory in the policy translator package, however, there are plans to publish the image data to a ROS topic, from which the interface can grab the data and display it.

### Video Container

The interface displays two types of video feeds. The first feed type is a Raspberry Pi security camera feed, and the second is the cop video feed. These two types both are subclasses of the Video Container widget, differing only in their starting sizes and ROS topic to which they are subscribed.

An instance of the VideoContainer widget contains a VideoCanvas widget onto which the video frames are painted. The VideoCanvas widget only has an overidden paintEvent method.

Because the QImage class does not support the BGR8 image format, the red and blue in the cop's video feed are inverted.
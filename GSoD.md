# Overview
This document describes a list of potential ideas created for the [2020 Google Season of Docs](https://developers.google.com/season-of-docs). However, the ideas are open to everyone with interest on collaborating, and Open Robotics is open to new ideas. If you would like to suggest new projects please message gsod AT osrfoundation.org.

The following list shows a set of ideas that can extend the documentation of the Ignition Robotics open source project led by OSRF.

Ignition Robotics is a suite of tools, libraries, and cloud services designed to iterate quickly on design concepts and robot control strategies. Ignition's leading robotics simulator, Gazebo, plays a central role by providing a robust and proven environment in which to create and test autonomous platforms.

Gazebo has a long history spanning over 16 years, from its humble origins as a research tool to it widespread use in industry and government institutions. Over this time Gazebo has proven itself in various virtual competitions, city and vehicle simulation, and aerial vehicle simulation.

The link between all the Ignition components is their open source nature and its relationship with robotics. Browse through the list and do not hesitate to contact us if you wish to participate in any of the projects. Share with us your thoughts and ideas on any future improvement or project you may have.

# Ignition Robotics projects list

For a general introduction on how to start contributing to Ignition, check out the [documentation](https://ignitionrobotics.org/docs)! If you have any technical questions feel free to ask them at [Gazebo Answers](http://answers.gazebosim.org) or message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org).

### Ignition Robotics on-boarding guide
 * Prerequisites: Linux, Git, Markdown
 * Nice-to-haves: C++, terminal commands
 * Difficulty level: Medium
 * List of potential mentors: Claire Wang, Marya Belanger
 * Detailed description: [Ignition Robotics](https://ignitionrobotics.org/home) has a rich suite of tools and libraries that are under active development. Since its migration to Github, we expect more external contributors along aside internal developers to be involved. While we currently have a [contributing guide](https://ignitionrobotics.org/docs/all/contributing), it is very minimal. This project focuses on expanding the guide to include tools and tips that are used in developing and debugging ignition libraries, how to contribute, code style and programming conventions to follow and etc. A good example of the end-goal would look similar to [ROS 2 Contributing Guide](https://index.ros.org/doc/ros2/Contributing/#id4), with specific structure and design open to suggestions.

### Ignition Physics tutorials and API documentation
 * Prerequisites: Linux, Git, Markdown
 * Nice-to-haves: Physics, doxygen, C++
 * Difficulty level: Hard
 * List of potential mentors: Claire Wang, Steven Peters
 * Detailed Description: [Ignition Physics](https://github.com/ignitionrobotics/ign-physics) is the back-end of Ignition Gazebo simulation. It allows users to use external physics engine to power gazebo simulation. This project focuses on developing a set of tutorials on creating your own physics plugin that uses custom physics engine to power simulation, and improving current [API documentation](https://ignitionrobotics.org/api/physics/2.0/hierarchy.html) as mentioned in this [issue](https://github.com/ignitionrobotics/ign-physics/issues/9). The goal of this project is to help ease the contribution barrier to current physics library, thus expand our support for different physics engines in the long run.

# ROS 2 projects list

For a general introduction on how to start contributing to ROS 2, check out the [documentation](https://index.ros.org/doc/ros2/)! If you have any technical questions feel free to ask them at [ROS Answers](https://answers.ros.org).

### Improve launch front-end support

List of prerequisites: Experience with Linux and version control
Description of programming skills: Python
Difficulty level: Medium
List of potential mentors: Jacob Perron
The [*launch*](https://github.com/ros2/launch) system is heavily used by the community for configuring and executing ROS 2 systems.
It allows users to describe how to execute the many nodes and executables of their system with Python or markup languages like XML or YAML.
You can find more information about launch by checking out [this tutorial](https://index.ros.org/doc/ros2/Tutorials/Launch-Files/Creating-Launch-Files/), [this architecture document](https://github.com/ros2/launch/blob/master/launch/doc/source/architecture.rst), or [this design document](http://design.ros2.org/articles/roslaunch.html), depending on what level of detail you're looking for.
The core implementation of launch is written in Python, and it provides a rich set of features that users can leverage (e.g. events, substitutions, testing extensions).
However, each feature must be independently exposed to the front-end interface so that people can use them in the markup language of their choice.
A base set of features that currently have front-end support can be found [here](http://design.ros2.org/articles/roslaunch_xml.html), but there are many that still need support.
This project is about adding front-end support for missing launch features.
These features include: events, composable nodes, lifecycle nodes, and features related to the [*launch_testing*](https://github.com/ros2/launch/tree/master/launch_testing) framework.
The number of features that are in scope for this project will depend on the skill level of the student.

# Relevant resources

[Ignition Robotics web page](https://ignitionrobotics.org/)

[Ignition Robotics documentation](https://ignitionrobotics.org/docs)


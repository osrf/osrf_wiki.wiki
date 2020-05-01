# Overview
This document describes a list of potential ideas created for the [2020 Google Season of Docs](https://developers.google.com/season-of-docs). However, the ideas are open to everyone with interest on collaborating, and Open Robotics is open to new ideas. If you would like to suggest new projects please message gsod AT osrfoundation.org.

The following list shows a set of ideas that can extend the documentation of some of the open source projects led by OSRF. The ideas are organized into two main projects: [Gazebo](http://gazebosim.org/) and  [ROS](http://ros.org).

**Gazebo** is a multi-robot simulator for outdoor environments. It is capable of simulating a population of robots, sensors and objects, but does so in a three-dimensional world. It generates both realistic sensor feedback and interactions between physically plausible objects.

**ROS** (Robot Operating System) provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more.

The link between all projects is their open source nature and its relationship with robotics. Browse through the list and do not hesitate to contact us if you wish to participate in any of the projects. Share with us your thoughts and ideas on any future improvement or project you may have.

# Gazebo projects list

For a general introduction on how to start contributing to Gazebo, check out the [guided tutorials](http://gazebosim.org/tutorials?cat=guided_a&tut=guided_a1)! If you have any technical questions feel free to ask them at [Gazebo Answers](http://answers.gazebosim.org) or message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org).

### Ignition Gazebo tutorials and API documentation
 * Prerequisites: Linux, mercurial, markdown
 * Nice-to-haves: C++, robotics, doxygen
 * Difficulty level: Medium
 * List of potential mentors: Louise Poubel
 * Detailed description: [Ignition Gazebo](https://bitbucket.org/ignitionrobotics/ign-gazebo/) is the next generation of the Gazebo robot simulator. The project is moving in a fast pace, and we only have a few [tutorials](https://ignitionrobotics.org/api/gazebo/1.1/tutorials.html) so far. This project involves adding new tutorials and improving the existing [C++ API documentation](https://ignitionrobotics.org/api/gazebo/1.1/classes.html) so that downstream users can make the most of the simulator.

### Ignition Robotics on-boarding guide
 * Prerequisites: Linux, Git, Markdown
 * Nice-to-haves: C++, terminal commands
 * Difficulty level: Medium
 * List of potential mentors: Claire Wang
 * Detailed description: [Ignition Robotics](https://ignitionrobotics.org/home) has a rich suite of tools and libraries that are under active development. Since its migration to Github, we expect more external contributors along aside internal developers to be involved. While we currently have a [contributing guide](https://ignitionrobotics.org/docs/all/contributing), it is very minimal. This project focuses on expanding the guide to include tools and tips that are used in developing and debugging ignition libraries, how to contribute, code style and programming conventions to follow and etc. A good example of the end-goal would look similar to [ROS 2 Contributing Guide](https://index.ros.org/doc/ros2/Contributing/#id4), with specific structure and design open to suggestions.

### Ignition Physics tutorials and API documentation
 * Prerequisites: Linux, Git, Markdown
 * Nice-to-haves: Physics, doxygen, C++
 * Difficulty level: Hard
 * List of potential mentors: Claire Wang
 * Detailed Description: [Ignition Physics](https://github.com/ignitionrobotics/ign-physics) is the back-end of Ignition Gazebo simulation. It allows users to use external physics engine to power gazebo simulation. This project focuses on developing a set of tutorials on creating your own physics plugin that uses custom physics engine to power simulation, and improving current [API documentation](https://ignitionrobotics.org/api/physics/2.0/hierarchy.html) as mentioned in this [issue](https://github.com/ignitionrobotics/ign-physics/issues/9). The goal of this project is to help ease the contribution barrier to current physics library, thus expand our support for different physics engines in the long run.

# ROS 2 Projects

### ROS2 documentation

* List of prerequisites: Linux, git, markdown
* Nice-to-haves: C++, robotics, doxygen
 * Difficulty level: Medium
 * List of potential mentors: Kei Okada, Shane Loretz
 * Detailed description: [ROS2](http://www.ros.org/) is the new version of the open source Robot Operating System. The [ROS2 documentation](https://index.ros.org/doc/ros2/) is at its initial stage. This project involves adding new tutorials and improving the existing documentation so that downstream users can make the most of the project.

# Relevant resources
### Gazebo
[Gazebo web page](http://gazebosim.org/)

[Gazebo tutorials](http://gazebosim.org/wiki/Tutorials)

[Gazebo Q&A](http://answers.gazebosim.org/questions/)

[Gazebo mailing list](https://groups.google.com/a/osrfoundation.org/forum/#!forum/gazebo)

[Bitbucket (code and issue tracker)](https://bitbucket.org/osrf/gazebo)

### ROS
[ROS web page](http://www.ros.org/)

[ROS tutorials](http://www.ros.org/wiki/ROS/Tutorials)

[ROS Q&A](http://answers.ros.org/questions/)

[ROS mailing list](https://code.ros.org/mailman/listinfo/ros-users)

[List of code repositories](http://www.ros.org/wiki/Repositories)
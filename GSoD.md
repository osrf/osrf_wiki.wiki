# Overview
This document describes a list of potential ideas created for the [2019 Google Season of Docs](https://developers.google.com/season-of-docs/). However, the ideas are open to everyone with interest on collaborating, and OSRF is open to new ideas. If you would like to suggest new projects please message gsod AT osrfoundation.org.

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

# ROS 2 Projects

### Support creating Windows packages for ROS 2 / ament in Bloom

* List of prerequisites: CMake, Windows
* Description of programming skills: Python
* Difficulty level: Medium
* List of potential mentors: Scott Logan, Steven! Ragnarök
* Detailed description: [Bloom](https://github.com/ros-infrastructure/bloom) is the release creation tool for the ROS ecosystem. From a standard package manifest format bloom can generate debian or rpm metadata for building binary packages on different Linux distributions. In order to bring support for modular binary packages Windows and possible future target platforms (Formulae for Homebrew, PKGBUILDs for Arch Linux, etc) we've come up with a refactoring plan for Bloom which the participant will be implementing and iterating on. The project will be carried out in three phases:
  * Create a proof of concept generating Vcpkg ports or Chocolatey packages for ROS 2, borrowing code from the existing support for Debian.
  * Refactor Bloom internals to re-use distribution agnostic functionality between all distribution generators.
  * Integrate the proof of concept work into the refactored mainline.
  * If time allows, implement generators for additional platforms.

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
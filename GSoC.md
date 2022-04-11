# Overview
This document describes a list of potential ideas created for the [2022 Google Summer of Code](https://summerofcode.withgoogle.com/). However, the ideas are open to everyone with interest on collaborating, and OSRF is open to new ideas. Feel free to use our application template below to request your interest in some of the projects. If you would like to suggest new projects please message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org) or post at [ROS Discourse](https://discourse.ros.org/).

The following list shows a set of ideas that can extend the functionality of some of the open source projects led by OSRF. The ideas are organized into two main projects: Simulation ([Gazebo](http://gazebosim.org/) / [Ignition](https://ignitionrobotics.org)) and [ROS](http://ros.org).

**Gazebo** is a multi-robot simulator for outdoor environments. It is capable of simulating a population of robots, sensors and objects, but does so in a three-dimensional world. It generates both realistic sensor feedback and interactions between physically plausible objects.

**Ignition** is a new simulation framework that started as a refactor of Gazebo's source code, breaking it into smaller reusable libraries and making them more powerful and flexible in the process. Like Gazebo, it simulates robots equipped with sensors and controllers, as well as the surrounding environment.

**ROS** (Robot Operating System) provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more.

<!--The **Open Robotics Middleware Framework (Open-RMF)** is a free, open source, modular software system that enables robotic system interoperability. Open-RMF coordinates multiple fleets of indoor and outdoor robots with typical robotic use cases and integrates them with elevators/lifts, doors and other infrastructure.-->

<!--**MoveIt!** is state of the art software for mobile manipulation, incorporating the latest advances in motion planning, manipulation, 3D perception, kinematics, control and navigation. It provides an easy-to-use platform for developing advanced robotics applications, evaluating new robot designs and building integrated robotics products for industrial, commercial, R&D and other domains.-->

The link between all projects is their open source nature and its relationship with robotics. Browse through the list and do not hesitate to contact us if you wish to participate in any of the projects. Share with us your thoughts and ideas on any future improvement or project you may have.

# Simulation projects list

For a general introduction on how to start contributing to Gazebo and Ignition, check out the [guided tutorials](http://gazebosim.org/tutorials?cat=guided_a&tut=guided_a1)! If you have any technical questions feel free to ask them at [Gazebo Answers](http://answers.gazebosim.org) or message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org).

### Improve maritime support in Ignition
* List of prerequisites: Linux, git
* Description of programming skills: C++
* Difficulty level: Medium
* List of potential mentors: Carlos Agüero, Ian Chen, Arjo Chakravarty
* Expected size: 350h.
* Expected outcome: Create a set of new Ignition systems/plugins containing new functionality for the simulation. E.g.: waves, DVL, etc.
* Detailed description: The goal of this project is to extend the simulation capabilities of Ignition in the maritime domain. Some examples of potential ideas are: wave rendering, support for domain-specific sensors (maritime radars, imaging sonars), reference worlds, etc. See [LRAUV](https://github.com/osrf/lrauv), [MBZIRC](https://github.com/osrf/mbzirc), [VORC](https://github.com/osrf/vorc), or [VRX](https://github.com/osrf/vrx) for examples of maritime projects.

### Add support for loading more mesh formats in Gazebo
* List of prerequisites: Linux, mercurial
* Description of programming skills: C++
* Difficulty level: Medium
* List of potential mentors: Alejandro Hernández, Ian Chen
* Expected size: 350h.
* Expected outcome: Being able to load a model referencing a glTF2 or FBX mesh.
* Detailed description: Gazebo currently supports loading collada, obj, and stl mesh files. The goal of this project is to extend the mesh loader to support other popular mesh formats like glTF2 and FBX. The scope includes first evaluating alternative open source mesh loading libraries out there (e.g. assimp), and determining the best path forward to adding the new mesh loading capability into Gazebo. The student will write unit and integration tests for the new features added, and create a sample world demonstrating loading of various mesh formats.

### RVIZ based on Ignition Rendering Library
 * List of prerequisites: Experience with Linux, rendering, version control and interest in robotics
 * Description of programming skills: C++, Git
 * Difficulty level: Medium
 * List of potential mentors: Alejandro Hernández, Tully Foote
 * Expected size: 350h.
 * Expected outcome: Being able to run RVIZ with more Ignition components in it. 
 * Detailed description: [Ignition](https://ignitionrobotics.org/) is the new generation of the Gazebo simulator. It is a refactor of Gazebo's source code, breaking it into smaller reusable libraries and making them more powerful and flexible in the process. [RVIZ](http://wiki.ros.org/rviz) is a 3D visualization environment for robots using ROS. An ideal candidate would be willing to continue improving [ign-rviz](https://github.com/ignitionrobotics/ign-rviz/).

### Mininet-WiFi Ignition
* List of prerequisites: Linux, git
* Description of programming skills: C++ and python
* Difficulty level: Medium-Hard
* List of potential mentors: Arjo Chakravarty
* Expected size: 350h.
* Expected outcome: Run Ignition with a world configured with some WiFi networks working.
* Detailed description: Robots often move in and out of wifi networks in real world deployments. [Mininet-wifi](https://mininet-wifi.github.io/#:~:text=Mininet%2DWiFi%20is%20a%20fork,the%2080211_hwsim%20wireless%20simulation%20driver.) is a tool which simulates
wireless networks at a kernel level. It would be interesting to see what it takes to integrate ignition with the above mentioned tool or a similar tool. Would be useful for people wanting to test robustness of their robot software in the event of wifi outages.

### Texture Domain Randomization
* List of prerequisites: Linux, git
* Description of programming skills: C++ and python
* Difficulty level: Medium
* List of potential mentors: Arjo Chakravarty, Ian Chen
* Expected size: 350h.
* Expected outcome: Load a world with the new camera sensor, visualize its data, and verify that the data matches the expected textures.
* Detailed description: [Domain randomization](https://lilianweng.github.io/lil-log/2019/05/05/domain-randomization.html) is a technique used in Sim2Real scenarios. This project will focus on creating a camera which randomizes object textures. A stretch goal would be to actually use this in a simple real world object recognition demo.

### Tools for creating new ignition projects
* List of prerequisites: Linux, git
* Description of programming skills: C++ and python
* Difficulty level: Easy
* List of potential mentors: Arjo Chakravarty, Louise Poubel
* Expected size: 175h.
* Expected outcome: Simulate the creation of a new Ignition project. All the boilerplate should be there and we should be able to run the simulation.
* Detailed description: Currently setting up a new ignition gazebo project is a pretty non-trivial task with a lot of boilerplate involved. If you are adding models, worlds and plugins you need to setup a bunch of environment variable. Depending on how you use it significant amount of time must often be spent to setup ignition so that users can add their own worlds and models. This project is pretty open ended but the end product should be something which allows users to immediately create a project folder where they can add their models, worlds and plugins. A possible end product could be something like `ros2 pkg create` but with support for ignition. See Also: https://github.com/ignitionrobotics/ign-cmake/issues/185

# ROS 2 projects list

For a general introduction on how to start contributing to ROS 2, check out the [documentation](https://index.ros.org/doc/ros2/)! If you have any technical questions feel free to ask them at [ROS Answers](https://answers.ros.org) or post at [ROS Discourse](https://discourse.ros.org/).

### Prototype multi-transport support in ROS 2
* List of prerequisites: Linux, ROS 2
* Description of programming skills: C, C++
* Difficulty level: Medium-High
* List of potential mentors: Geoffrey Biggs, Tully Foote
* Expected size: 350h.
* Expected outcome: Create a prototype where shared memory and DDS is supported at the same time.
* Detailed description: Currently ROS 2 supports only a single loaded transport (or "RMW implementation") at a time. This means that support for multiple transports, such as DDS and a shared memory transport at the same time, has to be supported by each RMW implementation. This project aims to understand what would be required to allow per-topic/service selection of the underlying data transport by users of ROS 2 (i.e. node authors).

# Relevant resources
### Gazebo / Ignition
[Ignition web page](https://ignitionrobotics.org)

[Gazebo web page](http://gazebosim.org/)

[Gazebo tutorials](http://gazebosim.org/wiki/Tutorials)

[Gazebo Q&A](http://answers.gazebosim.org/questions/)

[Gazebo mailing list](https://groups.google.com/a/osrfoundation.org/forum/#!forum/gazebo)

[GitHub Ignition (code and issue tracker)](https://github.com/ignitionrobotics)

[GitHub Gazebo (code and issue tracker)](https://github.com/osrf/gazebo)

### ROS
[ROS web page](http://www.ros.org/)

[ROS tutorials](http://www.ros.org/wiki/ROS/Tutorials)

[ROS 2 tutorials](https://index.ros.org/doc/ros2/Tutorials)

[ROS Q&A](http://answers.ros.org/questions/)

<!--[ROS mailing list](https://code.ros.org/mailman/listinfo/ros-users)-->

[List of code repositories](https://index.ros.org/repos)

### RMF
<!--[RMF Core](https://github.com/osrf/rmf_core)

[RMF Presentation at ROSCon 2019](https://vimeo.com/378682748))

[SOSS Github code and issues](https://github.com/osrf/soss) -->

# Application template for students
If you meet the general requirements and are interested in working on one of the OSRF projects during the Google Summer of Code, you can apply by:

 * Sending an email to: gsoc@osrfoundation.org , with the subject line: GSoC Application, and
 * Submit your application through the [Google GSoC web site]([https://summerofcode.withgoogle.com) Your application should include the following information:

### Contact information
 * Your name
 * A phone number
 * An email address where we can reach you for daily communication

### Coursework
Please list relevant technical courses you have taken.  In particular, we are interested in your background in:

 * Robotics
 * Software engineering
 * Computer graphics
 * Physics simulation

### Experience
Please list any experience you’ve had in software development, including relevant class projects, internships, undergraduate or graduate research, and/or contributions to open source projects.  For each example, please include a brief description of the overall project along with the specific contributions you made and when you made them.

In addition to the above information, we are interested in concrete examples of your work, which may include:

 * Sample code: please send an example of code you have written that you are proud of; be prepared to answer questions about it.
 * Publications: if you have participated in undergraduate or graduate research, please include a copy of any relevant publications.
 * Specialized skills: if you have experience/skills in particular areas that you believe would be useful to one of our projects, please let us know.
 * Personal website: if you have a website that discusses your research or other projects, please include a link.
 * References: names and contact information for people you have worked with who can recommend you.

### Statement of intent
In a paragraph or two, describe your interests and background.  Please tell us which of the project ideas you are interested in and why you’d like to work on it.  If you have a proposal for a project not included on our list, please describe the idea clearly and provide a motivation for the work and a timeline for how you plan to accomplish it.
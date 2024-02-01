# Overview
This document describes a list of potential ideas created for the [2023 Google Summer of Code](https://summerofcode.withgoogle.com/). However, the ideas are open to everyone with interest on collaborating, and OSRF is open to new ideas. Feel free to use our application template below to request your interest in some of the projects. If you would like to suggest new projects please message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org) or post at [ROS Discourse](https://discourse.ros.org/).

The following list shows a set of ideas that can extend the functionality of some of the open source projects led by OSRF. The ideas are organized into two main projects: Simulation ([Gazebo](http://gazebosim.org/)) and [ROS](http://ros.org).

**Gazebo** is a multi-robot simulator for outdoor environments. It is capable of simulating a population of robots, sensors and objects, but does so in a three-dimensional world. It generates both realistic sensor feedback and interactions between physically plausible objects.

**ROS** (Robot Operating System) provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more.

<!--The **Open Robotics Middleware Framework (Open-RMF)** is a free, open source, modular software system that enables robotic system interoperability. Open-RMF coordinates multiple fleets of indoor and outdoor robots with typical robotic use cases and integrates them with elevators/lifts, doors and other infrastructure.-->

<!--**MoveIt!** is state of the art software for mobile manipulation, incorporating the latest advances in motion planning, manipulation, 3D perception, kinematics, control and navigation. It provides an easy-to-use platform for developing advanced robotics applications, evaluating new robot designs and building integrated robotics products for industrial, commercial, R&D and other domains.-->

The link between all projects is their open source nature and its relationship with robotics. Browse through the list and do not hesitate to contact us if you wish to participate in any of the projects. Share with us your thoughts and ideas on any future improvement or project you may have.

# Simulation projects list

For a general introduction on how to start contributing to Gazebo, check out the [guided tutorials](https://gazebosim.org/docs)! If you have any technical questions feel free to ask them at [Robotics Stack Exchange](https://robotics.stackexchange.com/) or message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org).

### Improve maritime support in Gazebo
* List of prerequisites: Linux, git
* Description of programming skills: C++
* Difficulty level: Medium
* List of potential mentors: Carlos Agüero, Michael McCarrin
* Expected size: 350h.
* Expected outcome: Create a set of new Gazebo systems/plugins containing new functionality for the simulation. E.g.: waves, DVL, etc.
* Detailed description: The goal of this project is to extend the simulation capabilities of Gazebo in the maritime domain. Some examples of potential ideas are: wave rendering, support for domain-specific sensors (maritime radars, imaging sonars), reference worlds, etc. See [LRAUV](https://github.com/osrf/lrauv), [MBZIRC](https://github.com/osrf/mbzirc), [VORC](https://github.com/osrf/vorc), or [VRX](https://github.com/osrf/vrx) for examples of maritime projects.

### Automatically compute moments of inertia for SDFormat links
* List of prerequisites: Linux, git
* Description of programming skills: C++
* Difficulty level: Medium
* List of potential mentors: Addisu Taddese
* Expected size: 350h.
* Expected outcome: SDFormat gains the ability to compute moments of inertia for links based on collision geometries contained in the link. Users can specify the inertia themselves or indicate that SDFormat should compute it itself.
* Detailed description: Users of Gazebo, especially newcomers, often specify incorrect moments of inertia in SDFormat models. This results in poor simulation and unexpected robot behaviors. The goal of this project is to give users the ability to create models without specifying moments of inertia and have Gazebo behave reasonably well. This would be very convenient for experienced users and would lower the barrier to entry for new users.

# ROS 2 projects list

For a general introduction on how to start contributing to ROS 2, check out the [documentation](https://index.ros.org/doc/ros2/)! If you have any technical questions feel free to ask them at [Robotics Stack Exchange](https://robotics.stackexchange.com/) or post at [ROS Discourse](https://discourse.ros.org/).

### Prototype multi-transport support in ROS 2
* List of prerequisites: Linux, ROS 2
* Description of programming skills: C, C++
* Difficulty level: Medium-High
* List of potential mentors: Geoffrey Biggs
* Expected size: 350h.
* Expected outcome: Create a prototype where shared memory and DDS is supported at the same time.
* Detailed description: Currently ROS 2 supports only a single loaded transport (or "RMW implementation") at a time. This means that support for multiple transports, such as DDS and a shared memory transport at the same time, has to be supported by each RMW implementation. This project aims to understand what would be required to allow per-topic/service selection of the underlying data transport by users of ROS 2 (i.e. node authors and system integrators).

### Prototype a new node lifecycle for ROS 2 nodes
* List of prerequisites: Linux, ROS 2
* Description of programming skills: C, C++, Python (optional)
* Difficulty level: Medium
* List of potential mentors: Geoffrey Biggs
* Expected size: 350h.
* Expected outcome: Create a prototype implementation of a new node lifecycle for ROS 2.
* Detailed description: ROS 2 features a concept new to ROS called a ["node lifecycle"](https://design.ros2.org/articles/node_lifecycle.html). This lifecycle allows nodes to be managed (hence the term "managed nodes") such that they only perform their behaviour when active, can have their configuration steps synchronised, and so on. However the current lifecycle is complicated and arguably not suitable to real-time, safety-critical and deterministic systems. This project aims to prototype a new, simpler lifecycle more appropriate for such systems.

# Relevant resources
### Gazebo

[Gazebo web page](http://gazebosim.org/)

[Gazebo tutorials](http://gazebosim.org/wiki/Tutorials)

[Gazebo Q&A](http://answers.gazebosim.org/questions/)

[Gazebo mailing list](https://groups.google.com/a/osrfoundation.org/forum/#!forum/gazebo)

[GitHub (code and issue tracker)](https://github.com/gazebosim)

### ROS
[ROS web page](http://www.ros.org/)

[ROS tutorials](http://www.ros.org/wiki/ROS/Tutorials)

[ROS 2 tutorials](https://index.ros.org/doc/ros2/Tutorials)

[ROS Q&A](http://answers.ros.org/questions/)

[List of code repositories](https://index.ros.org/repos)

<!--### RMF
[RMF Core](https://github.com/osrf/rmf_core)

[RMF Presentation at ROSCon 2019](https://vimeo.com/378682748))

[SOSS Github code and issues](https://github.com/osrf/soss) -->

# Application template for students

If you meet the general requirements and are interested in working on one of the OSRF projects during the Google Summer of Code, you can apply by:

 * Sending an email to: gsoc@osrfoundation.org , with the subject line: GSoC Application, and
 * Submit your application through the [Google GSoC web site]([https://summerofcode.withgoogle.com). Your application should include the following information:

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
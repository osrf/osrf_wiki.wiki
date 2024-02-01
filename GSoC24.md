# Overview
This document describes a list of potential ideas created for the [2024 Google Summer of Code](https://summerofcode.withgoogle.com/). However, the ideas are open to everyone with interest on collaborating, and OSRF is open to new ideas. Feel free to use our application template below to request your interest in some of the projects. If you would like to suggest new projects please message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org) or post at [ROS Discourse](https://discourse.ros.org/).

The following list shows a set of ideas that can extend the functionality of some of the open source projects led by OSRF. The ideas are organized into two main projects: Simulation ([Gazebo](http://gazebosim.org/)) and [ROS](http://ros.org).

**Gazebo** is a multi-robot simulator for outdoor environments. It is capable of simulating a population of robots, sensors and objects, but does so in a three-dimensional world. It generates both realistic sensor feedback and interactions between physically plausible objects.

**ROS** (Robot Operating System) provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more.

<!--The **Open Robotics Middleware Framework (Open-RMF)** is a free, open source, modular software system that enables robotic system interoperability. Open-RMF coordinates multiple fleets of indoor and outdoor robots with typical robotic use cases and integrates them with elevators/lifts, doors and other infrastructure.-->

<!--**MoveIt!** is state of the art software for mobile manipulation, incorporating the latest advances in motion planning, manipulation, 3D perception, kinematics, control and navigation. It provides an easy-to-use platform for developing advanced robotics applications, evaluating new robot designs and building integrated robotics products for industrial, commercial, R&D and other domains.-->

The link between all projects is their open source nature and its relationship with robotics. Browse through the list and do not hesitate to contact us if you wish to participate in any of the projects. Share with us your thoughts and ideas on any future improvement or project you may have.

# Simulation projects list

For a general introduction on how to start contributing to Gazebo, check out the [guided tutorials](https://gazebosim.org/docs)! If you have any technical questions feel free to ask them at [Gazebo Answers](http://answers.gazebosim.org) or message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org).

## Benchmarking physics engines

- List of prerequisites: Linux, git, have worked with a robotics simulator (e.g. Gazebo-classic, new Gazebo, O3DE, MuJoCo, Drake, etc.) and familiar with the basic concepts of simulation
- Description of programming skills: C++
- Difficulty level: Medium
- List of potential mentors: Mabel Zhang, Steve Peters
- Expected size: 350h.
- Expected outcome: Create or adapt a small set of simple simulation worlds with specific characteristics useful for benchmarking physics engines, represented in [SDFormat](http://sdformat.org/), along with well-documented benchmark cases (e.g. gtest) to test those characteristics. Depending on candidate experience level and possible collaboration, the worlds and tests should be functional in one or two simulators, including at least new [Gazebo](https://gazebosim.org/) (required), but can also include another open source simulator such as O3DE, MuJoCo, or Drake.
- Detailed description: Many open source physics engines and robotics simulators are available, each with advantages and drawbacks. There is no simulator-agnostic benchmark to evaluate or compare the performance of different physics engines (or simulators), which is often desired when developers are choosing the right physics engine (or simulator) for their applications. This project will be part of an effort to create such an open source benchmarking repository, explicitly designed to be portable and extendable to multiple simulators and physics engines, so that new worlds and tests can be created by expert developers of different simulators. It will need to be well-documented.

# ROS 2 projects list

For a general introduction on how to start contributing to ROS 2, check out the [documentation](https://index.ros.org/doc/ros2/)! If you have any technical questions feel free to ask them at [ROS Answers](https://answers.ros.org) or post at [ROS Discourse](https://discourse.ros.org/).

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
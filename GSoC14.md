# Outdated

This is the list of ideas that we prepared for GSoC during 2014. For the current ideas's list visit [this page](https://github.com/osrf/osrf_wiki/wiki/GSoC).

== Overview ==
This document describes a list of potential ideas created for the [[http://www.google-melange.com/gsoc/homepage/google/gsoc2014|2014 Google Summer of Code]]. However, the ideas are opened to everyone with interest on collaborate, and OSRF is open to new ideas. Feel free to use our application template to request your interest in some of the projects. If you would like to suggest a new projects please email the suggestion to gsoc@osrfoundation.org .

The following list shows a set of ideas that can extend the functionality of some of the open source projects led by OSRF. The ideas are organized into three main projects: [Gazebo]([http://gazebosim.org/), [ROS](http://ros.org) and [CloudSim](https://bitbucket.org/osrf/cloudsim).

Gazebo is a multi-robot simulator for outdoor environments. It is capable of simulating a population of robots, sensors and objects, but does so in a three-dimensional world. It generates both realistic sensor feedback and interactions between physically plausible objects.

ROS (Robot Operating System) provides libraries and tools to help software developers create robot applications. It provides hardware abstraction, device drivers, libraries, visualizers, message-passing, package management, and more.

CloudSim is a web application that launches in the cloud pre-configured machines designed to run many of the most common open source robotic tools, such as Gazebo and ROS.

The link between all projects is their open source nature and its relationship with robotics. Browse through the list and do not hesitate to contact us if you wish to participate in any of the projects. Share with us your thoughts and ideas on any future improvement or project you may have.

# Umbrella Organizations 

OSRF is an umbrella organization for a couple of other organizations. 

## Simbios

[Simbios](http://simbios.stanford.edu/), the National Center for Physics-Based Simulations of Biological Structures. Simbios develops two open-source projects related to OSRF’s interests: [OpenSim](http://opensim.stanford.edu) for simulations of human movement and humanoid robotics and [Simbody](http://simtk.org/home/simbody), a rigid body dynamics software package that is incorporated into Gazebo. Check out the [Simbios ideas list](http://wiki.simtk.org/dissemination/SWIdeas?)!

## ROS-Industrial

ROS, an open-source project, provides a common framework for robotics applications. ROS is heavily utilized by the research community for service robotics applications, but its technology can be applied to other application areas, including industrial robotics. ROS capabilities, such as advanced perception and path/grasp planning, can enable industrial robotic applications that were previously technically infeasible or cost prohibitive.
 
The [ROS-Industrial](http://rosindustrial.org/) program:
 
 * Is supported by a community of industrial robotics researchers and professionals.
 * Provides a one-stop location for industry-related ROS software.
 * Possesses software robustness and reliability that meets the needs of industrial applications.
 * Does not replace any one technology entirely, rather it combines the relative strengths of ROS and existing technology, combining ROS high-level functionality with the low-level reliability and safety of an industrial robot controller.
 * Stimulates the development of hardware-agnostic software by standardizing interfaces.
 * Provides an "easy" path to apply cutting-edge research to industrial applications by using a common ROS architecture.
 * Provides simple, easy-to-use, well-documented application programming interfaces.


# Gazebo projects list
## Python library for interacting with Gazebo simulations
 * List of prerequisites: Linux, mercurial, familiarity with transport layers
 * Description of programming skills: write Python, read C++
 * Difficulty level: Medium
 * List of potential mentors: Steve Peters, Jose Luis Rivero
 * Detailed description: The standard way to interact with Gazebo simulations (without ROS) is to write C++ plugins. Gazebo would benefit from having a python library that allows a lower barrier to entry for development and faster debugging cycles. This would involve sending and receiving messages on the Gazebo transport layer (see an [example implementation here](http://answers.gazebosim.org/question/1616/how-can-i-publish-to-a-gazebo-topic-from-python/)). Interactions with scientific python, matplotlib, and iPython notebooks would be useful applications of this library.
 * Communication: [mailing list](http://gazebosim.org/cgi-bin/mailman/listinfo/gazebo-list) and [Q&A webpage](http://answers.gazebosim.org/questions/)

=== Simulate wide-angle lens for vision sensors ===
 * List of prerequisites: Linux, mercurial, basic computer vision and graphics knowledge
 * Description of programming skills: C++
 * Difficulty level: Medium
 * List of potential mentors: Ian Chen, Steve Peters
 * Detailed description: Gazebo currently does support simulation of wide-angle lens cameras like fish-eyes. This project involves using Gazebo's graphics rendering engine OGRE to create wide-angle camera sensors, potentially by stitching multiple camera images together in shaders then adding distortion effects. The results should be validated using computer vision libraries such as opencv.
 * Communication: [mailing list](http://gazebosim.org/cgi-bin/mailman/listinfo/gazebo-list) and [Q&A webpage](http://answers.gazebosim.org/questions/)

=== Gazebo model visualization in WebGL ===
 * List of prerequisites: Linux, mercurial, basic computer graphics knowledge
 * Description of programming skills: javascript
 * Difficulty level: Medium
 * List of potential mentors: Ian Chen, Esteve Fernandez
 * Detailed description: Gazebo has a WebGL-based client named [gzweb](http://gazebosim.org/wiki/Gzweb) that provides visualization of the simulation server in a browser. The project will require extending gzweb to be able to retrieve and visualize models that are stored in the Gazebo model database, also known as [ThePropShop](http://thepropshop.org/). This involves creating an interface to the model database, writing a Simulation Description Format (SDF) parser to read Gazebo models, and loading them into the scene using threejs. 
 * Communication: [mailing list](http://gazebosim.org/cgi-bin/mailman/listinfo/gazebo-list) and [Q&A webpage](http://answers.gazebosim.org/questions/)

=== Distributed resource manager ===
 * List of prerequisites: Linux, mercurial, basic computer graphics knowledge
 * Description of programming skills: C++
 * Difficulty level: Medium
 * List of potential mentors: Ian Chen, Steve Peters, Carlos Agüero
 * Detailed description: Gazebo employs a server and client architecture design and supports multiple clients connecting to the same simulation server. Every client can send messages to the server to spawn a new model composed of simple primitive shapes such as boxes, sphere, and cylinders. On completion, all other connected clients will also be able to see and view information of the new model. However models made from custom trimeshes can not yet be easily distributed due to potentially large volume of mesh and texture data. The project involves creating a resource sharing mechanism in Gazebo that allows custom mesh data to be efficiently distributed over the network to all clients connected to the same simulation server. One main task is to implement single-rate or progressive mesh compression algorithm that supports loseless encoding of mesh data.
 * Communication: [mailing list](http://gazebosim.org/cgi-bin/mailman/listinfo/gazebo-list) and [Q&A webpage](http://answers.gazebosim.org/questions/)

=== Simulate Radar sensor ===
 * List of prerequisites: Linux, mercurial, basic knowledge of Radar
 * Description of programming skills: C++
 * Difficulty level: Medium
 * List of potential mentors: Carlos Agüero, Ian Chen, Steve Peters
 * Detailed description: This project involves implementing a Radar sensor model to complement Gazebo's selection of sensor models that currently includes inertial measurement units (IMU), cameras, laser distance sensors, GPS, Wireless transmitter-receivers, and contact sensors. The sensor should provide output comparable to physical sensors (such as position, velocity, and reflectivity) with realistic noise values. The Radar sensor can then be used to simulate perception for autonomous cars or mobile robots.
 * Communication: [mailing list](http://gazebosim.org/cgi-bin/mailman/listinfo/gazebo-list) and [Q&A webpage](http://answers.gazebosim.org/questions/)

=== Path Planner ===
 * List of prerequisites: Linux, mercurial
 * Description of programming skills: C++
 * Difficulty level: Medium
 * List of potential mentors: Nate Koenig, Steve Peters, Ian Chen, Carlos Agüero, Mark Moll (From Rice University)
 * Detailed description: Simulated models, such as people, animals, and machines, require a means to move about the world. This is currently achieved through plugins that control each model's pose. A path planner, such as A*, could automate model motions and improve realism. This project would require the student to research and implement an appropriate path planning algorithm for simulated models. The algorithm must be efficient, and have convenient programmatic hooks for end users.
 * Communication: [mailing list](http://gazebosim.org/cgi-bin/mailman/listinfo/gazebo-list) and [Q&A webpage](http://answers.gazebosim.org/questions/)

== ROS projects list ==
=== Develop ROS independent library for system dependency resolution ===
 * List of prerequisites: Linux, git
 * Description of programming skills: python
 * Difficulty level: Medium
 * List of potential mentors: Tully Foote, Esteve Fernandez
 * Detailed description: The ROS community spans many different platforms including many variants of Linux and OSX.  To make ROS work on these many platforms installing the system dependencies is a challenge.  For a basic dependency like boost, to install it on Ubuntu, Fedora and OSX takes very different commands to install.  There currently is a tool, [rosdep](http://www.ros.org/wiki/rosdep), which will call apt-get, rpm, zypper, or brew on the appropriate platform allowing a single representation of dependencies.  The ability to resolve dependencies across multiple platforms is much more generic than the current application to robotics.  This project would be to take the existing implementation and turn it into a general tool for system dependencies which can be used by the ROS community as well as externally.
 * Communication: [ros-users mailing list](https://code.ros.org/mailman/listinfo/ros-users), [Q&A webpage](http://answers.ros.org).

=== Improved Industrial Camera Support ===
 * List of prerequisites: Linux, Git, familiarity with ROS, OpenCV
 * Description of programming skills: C++ Python
 * Difficulty level: Medium
 * List of potential mentors: Katherine Scott
 * Detailed description: Professional machine vision cameras are often used in industrial applications like pick and place, metrology, and quality control. The support for these types of cameras in ROS is not as great as it could be. For this project the student will create new ROS nodes to support a variety of common machine vision camera vendors. Furthermore many of these vendors now offer cameras that see in different parts of the spectrum, such as long wave and near wave infrared. The student may also opt to build tools to help integrate these kinds of cameras into ROS.
 * Communication: [ros-users mailing list](https://code.ros.org/mailman/listinfo/ros-users), [Q&A webpage](http://answers.ros.org).

=== Panorama Stitching Support ===
 * List of prerequisites: Linux, Git, familiarity with ROS, OpenCV
 * Description of programming skills: C++ Python OpenGL
 * Difficulty level: Medium
 * List of potential mentors: Katherine Scott
 * Detailed Description: Telepresence robots are increasingly playing a vital role in business and research. Furthermore robotic systems like ROS are often being used to run image acquisition systems for vehicles that perform mapping and reconnaissance. The problem with these robots is that most cameras only have a narrow field of view, which is like looking at the world through a periscope. A tool that allows for the automatic generation of panoramas and stitched fields of view could be valuable for both applications. For this topic students will create nodes and node tools in ROS to assist in the automatic stitching and viewing of various forms of panoramic images. 
 * Communication: [ros-users mailing list](https://code.ros.org/mailman/listinfo/ros-users), [ros-buildsystem SIG](https://groups.google.com/forum/?fromgroups#!forum/ros-sig-buildsystem), [Q&A webpage](http://answers.ros.org).
== CloudSim projects list ==

=== CloudSim for automated testing ===
 * List of prerequisites: Linux, mercurial, gazebo
 * Description of programming skills: c++, python, javascript
 * Difficulty level: Medium
 * List of potential mentors: Hugo Boyer, Jose Luis Rivero
 * Detailed description: This project is to create an alternative to the CloudSim UI that is dedicated to automated simulation testing, and acts as a continuous integration server.  When an appropriate event is detected (code checkin, timer, user action), the system could load a list of tests, deploy a set of machines on the cloud to run the tests in parallel and aggregate the results.  This project also involves writing a plugin to the simulator to drive the test lifecycle (setup, start, success, failure, scoring, teardown). Machine configurations for different types of tests (grasping, vision and sensor input, planning) should also be crafted.
 * Communication: [mailing list](http://gazebosim.org/cgi-bin/mailman/listinfo/gazebo-list) and [Q&A webpage](http://answers.gazebosim.org/questions/)

== ROS-Industrial Projects ==

=== Develop a Cartesian Path Planner Plug-in for MoveIt! ===
 * List of prerequisites: Linux, Git, familiarity with ROS and MoveIt!
 * Description of programming skills: C++
 * Difficulty level: Hard
 * List of potential mentors: Shaun Edwards, Dan Solomon, Jeremy Zoss

A large amount of research has been focused on robotic pick and place operations.  As a result, open source tools for manipulator path planning, such as MoveIt!, have focused on point-to-point collision free planning: the robot may take any collision-free path between waypoints. For most industrial processes, such as deburring, painting, welding, and grinding, robot motion between starting and ending waypoints is not arbitrary, the tool must be constrained (in some degrees of freedom) to stay on the path.  For example, a paint path may be include a fully defined set of Cartesian positions, but allow for some variation in orientation along that path.  The goal of this project would be to develop a generic MoveIt! plug-in that takes a constrained/semi-constrained Cartesian path and/or geometry (surfaces, edges, planes) and returns a robot joint trajectory.  The project would also include converting or wrapping existing ROS-Industrial Cartesian path planners in the plug-in definition and developing a simple user interface to specify or load and execute paths (utilizing existing visualization tools).
Communication: <email> swri-ros-pkg-dev@googlegroups.com , <Q&A> http://answers.ros.org
 
=== Develop a Cartesian Path Planner Introspection Tool ===
 * List of prerequisites: Linux, Git, familiarity with ROS and MoveIt!
 * Description of programming skills: C++
 * Difficulty level: Medium
 * List of potential mentors: Shaun Edwards, Dan Solomon, Jeremy Zoss

Many industrial processes are defined by constrained or semi-constrained Cartesian paths.  Cartesian based path planners convert a constrained/semi-constrained Cartesian path into robot joint trajectories.  The ROS-Industrial planning pipeline includes pre-filtering, graph construction, graph solving, and post-filtering steps.  Each of these steps has associated parameters that affect both the result and pipeline performance.  Currently, there isn’t a way to measure and evaluate each planner and parameter combination.  The goal of this project would be to develop an introspection tool that could be used to evaluate the effect of planner parameters both on the end result and planner performance.

Communication: <email> swri-ros-pkg-dev@googlegroups.com , <Q&A> http://answers.ros.org
 
 
=== Develop an Intuitive Tele-op Interface using 3D Sensing ===
 * List of prerequisites: Linux, Git, familiarity with ROS/ROS-Industrial
 * Description of programming skills: C++
 * Difficulty level: Medium
 * List of potential mentors: Chris Lewis, Dan Solomon, Jeremy Zoss

Robust, low-cost industrial robots have the potential to revolutionize manufacturing; however a flexible, fully autonomous robot that can replace a human worker is still a distant dream. In the interim, the development of a robust, well designed, low-cost human-robot interface for robotic tele-operation is a necessary technology to get robots out of the lab and into the field.  The goal of this project is to enable human tele-operation of an industrial platform using gestures.  The tele-op interfaces shall allow for collision free Cartesian control as well as end-effector(gripper) control.
Communication: <email> swri-ros-pkg-dev@googlegroups.com , <Q&A> http://answers.ros.org
 
=== Low-Cost Robot Kinematics Calibration ===
 * List of prerequisites: Linux, Git, familiarity with ROS/ROS-Industrial
 * Description of programming skills: C++
 * Difficulty level: Hard
 * List of potential mentors: Chris Lewis, Dan Solomon, Jeremy Zoss

Kinematic calibration of a robot is the process by which the robot geometry is accurately measured.  Knowledge of the true robot geometry is critical to path accuracy, as most industrial robots utilize a forward kinematic calculation in order to calculate Cartesian position and velocity.  The cost of kinematic calibration can be quite high due in part to both measurement equipment cost and proprietary methods.  The high cost prevents kinematic calibration from being used in low cost applications, and in particular hobby and research applications. The goal of this project is build upon existing ROS-Industrial calibration libraries to calibrate the kinematic parameters of a robotic manipulator.  The calibration software shall utilize inexpensive cameras and low cost targets.  The software shall optimize kinematic parameters by measuring camera targets at various positions.  This project will focus on the algorithm for optimizing kinematic parameters and won’t require access to hardware. 
 
# Relevant resources
## Gazebo
[Gazebo web page](http://gazebosim.org/)

[Gazebo tutorials](http://gazebosim.org/wiki/Tutorials)

[Gazebo Q&A](http://answers.gazebosim.org/questions/)

[Gazebo mailing list](https://groups.google.com/a/osrfoundation.org/forum/#!forum/gazebo)

[Bitbucket (code and issue tracker)](https://bitbucket.org/osrf/gazebo)

## ROS
[ROS web page](http://www.ros.org/)

[ROS tutorials](http://www.ros.org/wiki/ROS/Tutorials)

[ROS Q&A](http://answers.ros.org/questions/)

[ROS mailing list](https://code.ros.org/mailman/listinfo/ros-users)

[List of code repositories](http://www.ros.org/wiki/Repositories)

## CloudSim
[CloudSim web page](http://gazebosim.org/wiki/CloudSim)

[CloudSim tutorials](http://gazebosim.org/wiki/CloudSim/Tutorials)

[Bitbucket (code and issue tracker)](https://bitbucket.org/osrf/cloudsim)

# Application template for students
If you meet the general requirements and are interested in working on one of the OSRF projects during the Google Summer of Code 2014, you can apply by:

 * Sending an email to: gsoc@osrfoundation.org , with the subject line: GSoC Application, and
 * Submit your application through the [Google Melange web site]([http://www.google-melange.com/gsoc/homepage/google/gsoc2014) Your application should include the following information:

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

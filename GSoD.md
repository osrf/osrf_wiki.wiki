# Overview
This document describes the project proposal created for the [2021 Google Season of Docs](https://developers.google.com/season-of-docs). 
This project is based on the [GSoD exploration document](https://github.com/osrf/osrf_wiki/wiki/GSoD_exploration), where we discussed multiple documentation ideas. If you have any questions please message gsod AT osrfoundation.org.

# Create intermediate tutorials for ROS 2 - Open Robotics

### Who is Open Robotics

Open Robotics is a leader in a global community of robotics engineers, scientists, hobbyists, and entrepreneurs. We’re committed to developing and supporting open source robotics software, in particular the ROS (Robot Operating System) tools and libraries (http://ros.org) and the Gazebo simulator (http://gazebosim.org). This software is used and developed by people in labs and companies around the world, many of whom will come together for the annual ROS Developer Conference, ROSCon (http://roscon.ros.org/). We believe that Google Season of Docs will help to encourage more contributions and further promote a sense of community-driven software. As a bonus, the robotics community will also get new and exciting documentation.

### Details about the intermediate tutorials project for ROS2

ROS 2 currently has a pretty good set of [beginner tutorials](https://docs.ros.org/en/foxy/Tutorials.html#tutorials).  Once a user has gotten through the beginner tutorials, however, ROS 2 is currently lacking a coherent set of guides for some of the intermediate concepts.

The goal of this project is to write technical articles explaining some of the intermediate concepts.  To accomplish this goal, the writer will have to do interviews with members of the ROS 2 development team to understand the technical concept, and then put that concept together into a easy-to-explain article.

At the end of this project, one or more of the following tutorials should be complete:
- [ ] tf2
- [ ] Launch (audrow)
- [ ] rostime
- [ ] QoS settings
- [ ] Executors / spinners
- [ ] Composition
- [ ] Lifecycle Nodes
- [ ] Logging (audrow)
- [ ] RQt*
- [ ] RViz
- [ ] rosdep
- [ ] Build system (ament) (audrow)
- [ ] Docker (audrow)
- [ ] Debugging
- [ ] Testing (audrow)

### Measuring the project's success

In late 2020 we looked at the most viewed and most unanswered questions on [answers.ros.org](http://answers.ros.org). The first chart shows the question tags that were not answered frequently on ROS Answers.

![](https://i.imgur.com/SfGknKo.png)

This plot shows the least frequently answered question tags in 2020. These are areas that could use additional documentation.

![](https://i.imgur.com/LjCMaAq.png)

We also examined the most viewed question tags on ROS answers. This plot shows topics that are searched for / viewed on ROS Answers.

After the projection completition we plan to advertise the new intermediate level tutorials among our community. A few months later (around late 2021), we plan to generate similar plots to confirm that the topics captured in the new tutorials are less frequently asked and, more importantly, the questions associated to these topics are more frequently answered.

### Budget

| Budget item   | Amount        | Running Total  | Notes/justifications
| ------------- |:-------------:| --------------:| ------------------:|
| Technical writer interviews with developers with the developers,<br/>new tutorials, and post-validation with developers | $6000 | $6000          |                    |
| Mentor stipends      | 500      |   $7000          | 2 mentor stipends x 500 each | 

### Additional information

We have quite a few experience generating documentation and tutorials. ROS, one of our main open source projects, uses a wiki that any developer can update when releasing their own packages.

http://wiki.ros.org/

In addition, we autogenerate API documentation from the source code and it is published on http://docs.ros.org/ . 

Other examples are the tutorials that we created for our 3D robotic simulator project, Gazebo:

http://gazebosim.org/tutorials

Most recently, a new documentation system was created for a group of libraries named Ignition Robotics that we also lead:

https://ignitionrobotics.org/docs

All these projects are open source and the documentation is produced in different ways. Sometimes it is an open wiki and other times requires a pull request, review, and multiple approvals.

Open Robotics has successfully participated in multiple editions of the Google Summer of Code program during the years 2013, 2014, 2015, 2016, 2018, 2019, 2020 and 2021. We also participated in the 2020 edition of the Google Season of Docs. We can leverage our previous experience to keep the technical writers involved in our community during and after GSoD, keep the mentors engaged with them, and also make sure that all the technical writers stay on schedule to complete the goals of the project.
# Ignition Robotics

The following list shows a set of ideas that can extend the documentation of the Ignition Robotics open source project led by OSRF.

Ignition Robotics is a suite of tools, libraries, and cloud services designed to iterate quickly on design concepts and robot control strategies. Ignition's leading robotics simulator, Gazebo, plays a central role by providing a robust and proven environment in which to create and test autonomous platforms.

Gazebo has a long history spanning over 16 years, from its humble origins as a research tool to it widespread use in industry and government institutions. Over this time Gazebo has proven itself in various virtual competitions, city and vehicle simulation, and aerial vehicle simulation.

The link between all the Ignition components is their open source nature and its relationship with robotics. Browse through the list and do not hesitate to contact us if you wish to participate in any of the projects. Share with us your thoughts and ideas on any future improvement or project you may have.

## Ignition Robotics projects list

For a general introduction on how to start contributing to Ignition, check out the [documentation](https://ignitionrobotics.org/docs)! If you have any technical questions feel free to ask them at [Gazebo Answers](http://answers.gazebosim.org) or message `@HelloWorld` at [Gazebo Community](https://community.gazebosim.org).

## Relevant resources

[Ignition Robotics web page](https://ignitionrobotics.org/)

[Ignition Robotics documentation](https://ignitionrobotics.org/docs)

# ROS 2

[ROS 2](https://docs.ros.org/en/foxy) is the next generation of the successful ROS project for enabling rapid development and deployment of robots in many fields.  Like ROS before it, ROS 2 serves a wide range of robotics applications and the field moves rapidly.  The project below are some ideas that would improve the ROS 2 documentation both for beginners and for more experienced users.

## Project 1: Migrating https://design.ros2.org content

### Background

From the beginning of ROS 2, it has been driven by a series of design articles explaining why, what, and how certain decisions were made in ROS 2.  These design articles currently live at https://design.ros2.org .

As ROS 2 has matured, however, it has become clear that we had too many documentation sources spread over too many places.  Additionally, some of the content on https://design.ros2.org needs to be updated to reflect the current reality.

### Goal

The goal of this project is to move all of the content currently housed at https://design.ros2.org, and deprecate the site.  The ultimate destination of that content is one of 3 places:

1. Move to https://www.ros.org/reps.  This is the home of [REP](https://www.ros.org/reps/rep-0001.html), which are standards for ROS in general.  While each article is moved, it should be reviewed and updated as appropriate.
1. Move to https://docs.ros.org/en/foxy.  This is the home of tutorials and high-level documentation for ROS 2.  While each article is moved, it should be reviewed and updated as appropriate.
1. Remove outdated/irrelevant content completely.

Besides moving the current content, we'll also want to go through the list of [open PRs](https://github.com/ros2/design/pulls) and move them to an appropriate place.

At the end of the project, the following goals should be complete:
- [ ] All content currently housed at https://github.com/ros2/design have been moved elsewhere.
- [ ] Redirects are in place from https://design.ros2.org/articles/<article> to the new home.
- [ ] All open issues and PRs at https://github.com/ros2/design have been moved elsewhere.
- [ ] The https://github.com/ros2/design repository is archived.

## Project 2: Create intermediate tutorials for ROS 2

### Background

ROS 2 currently has a pretty good set of [beginner tutorials](https://docs.ros.org/en/foxy/Tutorials.html#tutorials).  Once a user has gotten through the beginner tutorials, however, ROS 2 is currently lacking a coherent set of guides for some of the intermediate concepts.

### Goal

The goal of this project is to write technical articles explaining some of the intermediate concepts.  To accomplish this goal, the writer will have to do interviews with members of the ROS 2 development team to understand the technical concept, and then put that concept together into a easy-to-explain article.

At the end of this project, one or more of the following tutorials should be complete:
- [ ] tf2
- [ ] Launch (audrow)
- [ ] rostime
- [ ] QoS settings
- [ ] Executors / spinners
- [ ] Composition
- [ ] Lifecycle Nodes
- [ ] Logging (audrow)
- [ ] RQt*
- [ ] RViz
- [ ] rosdep
- [ ] Build system (ament) (audrow)
- [ ] Docker (audrow)
- [ ] Debugging
- [ ] Testing (audrow)

### Budget

| Budget item   | Amount        | Running Total  | Notes/justifications
| ------------- |:-------------:| --------------:| ------------------:|
| Technical writer interviews with developers with the developers,<br/>new tutorials, and post-validation with developers | $6000 | $6000          |                    |
| Mentor stipends      | 500      |   $7000          | 2 mentor stipends x 500 each | 

## Project 3: Suggested Topics from the Community

In late 2020 we looked at the most viewed and most unanswered questions on [answers.ros.org](http://answers.ros.org). The first chart shows the question tags that were not answered frequently on ROS Answers.

![](https://i.imgur.com/SfGknKo.png)

This plot shows the least frequently answered question tags in 2020. These are areas that could use addtional documentation.

![](https://i.imgur.com/LjCMaAq.png)

We also examined the most viewed question tags on ROS answers. This plot shows topics that are searched for / viewed on ROS Answers. 

# RMF 

[RMF](https://github.com/open-rmf/) (Robotics Middleware Framework) is a collection of reusable, scalable libraries and tools building on top of ROS 2 that enable the interoperability of heterogeneous fleets of any type of robotic systems. RMF utilizes standardized communication protocols to infrastructure, environments and automation where robots are deployed to optimize the use of critical resources (i.e. robots, lifts, doors, passageways, etc). It adds intelligence to the system through resource allocation and prevents conflicts over shared resources.

## Project 1: Tutorials and documentation

### Background

As one of the youngest projects at open robotics documentation is key in getting new people started and interested in the software. Even though there is a ["ROS 2 multi-robots book"](https://osrf.github.io/ros2multirobotbook) that documents the software and explains almost all you need to get started, tutorials always play a key part on getting newcomers onboard in an easy and fast manner. On top of that, due to the fast changes the framework goes through, constant updates to the book and other types of documentation is always needed. 

### Goal

The goal of this project is to provide entry-level and up-to-date documentation for the RMF project. It will consist of creating a set of tutorials that cover how to use RMF in almost every possible aspect. It also includes updating the ["RMF book"](https://osrf.github.io/ros2multirobotbook) with the latest software changes as well as keeping READMEs in the [repos](https://github.com/open-rmf/) and other sources up to date.

At the end of the project, the following goals should be complete:
- [ ] Tutorials for all RMF features
- [ ] Update the ["RMF book"](https://osrf.github.io/ros2multirobotbook) to the latest version of RMF
- [ ] Review READMEs for updates on latest RMF Changes
- [ ] Review and/or write guidelines and policies for RMF contributions
- [ ] Review other types of RMF documentation (man pages, CLI help...)
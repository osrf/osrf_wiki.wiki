# Overview
This document describes the project proposal created for the [2023 Google Season of Docs](https://developers.google.com/season-of-docs/). 
This project is based on the [GSoD exploration document](https://github.com/osrf/osrf_wiki/wiki/GSoD_exploration), where we discussed multiple documentation ideas. If you have any questions please message gsod AT osrfoundation.org.

Looking for GSoD 2022? See [this page](https://github.com/osrf/osrf_wiki/wiki/GSoD22) instead.

# Transition ROS 2 Design Documents to ROS 2 Documentation - Open Source Robotics Foundation

### Who is Open Source Robotics Foundation (OSRF)?

OSRF is a leader in a global community of robotics engineers, scientists, hobbyists, and entrepreneurs. We’re committed to developing and supporting open source robotics software, in particular the ROS (Robot Operating System) tools and libraries (http://ros.org), the Gazebo simulator (http://gazebosim.org), and the Open-RMF system (https://www.open-rmf.org/) that enables robotic system interoperability. This software is used and developed by people in labs and companies around the world, many of whom will come together for the annual ROS Developer Conference, ROSCon (http://roscon.ros.org/). We believe that Google Season of Docs will help to encourage more contributions and further promote a sense of community-driven software. As a bonus, the robotics community will also get new and exciting documentation.

### What is Robot Operating System (ROS)?
The Robot Operating System (ROS) is a set of software libraries and tools that help you build robot applications. From drivers to state-of-the-art algorithms, and with powerful developer tools, ROS is used by tens of thousands of roboticists to develop robotics applications. ROS is used in all manner of robots: educational robots like TurtleBot4, agriculture, manufacturing, logistics, vehicle autonomy, and space exploration.

### Project Details
Robot Operating System (ROS) is currently in the process of transitioning from its first major version, ROS 1, to its second major version ROS 2. This transition process started in earnest in 2017 and should be completed by 2025. As part of the early development of ROS 2 we created a series of [community design documents](http://design.ros2.org/). These design documents were used to drive community discussion and educate the broader ROS community about the ROS 2 effort. As ROS 2 has matured the bulk of our documentation efforts have moved to developing the [ROS 2 documentation](https://docs.ros.org/en/rolling/). As such, the ROS 2 design documents have languished and become partially out dated. The design documents have also become a point of confusion for the broader ROS community, and current ROS 2 implementations may differ from the original design documents. However, many of these design documents still contain information that remains relevant to the ROS community. The ROS team has made the decision to update these documents and move them into existing ROS documentation. We are seeking a GSoD student to assist us with transitioning content from these design documents into the more widely used ROS 2 documentation. 

GSoD students interested in working on this project will work closely with their mentors to develop a plan to transition the ROS 2 design documents to the ROS 2 documentation. A normal week of work will involve meeting with the mentor twice a week to select specific design documents to transition. The mentor will work with the student to outline the necessary changes to the design documents and where the updated document belongs in the broader ROS 2 documentation information architecture. A good student candidate should be familiar with the Github pull request workflow, Markdown and Restructured Text syntax, and elementary HTML syntax. Students should have a strong command of the English language and a clear and concise writing style.

### Evaluation and measuring the project's success

Mentors and GSoD students will meet on a daily basis to discuss their progress, evaluate recent work, and discuss future articles to transition to the ROS 2 documentation. Students will be given regular feedback on their progress by their mentors, who will review and evaluate each document before it is merged into the ROS 2 documentation. Success for this project means making sustained, daily contributions to the ROS 2 Documentation, usually a few articles a day. These new works should borrow heavily form the original ROS 2 design documents but be up to date with the current state of the ROS 2 project in addition to being clear, concise, and easy to read. The newly created documents should also be organized in such a way that they match the current ROS 2 documentation information architecture. 

### Budget

| Budget item   | Amount        | Running Total  | Notes/justifications
| ------------- |:-------------:| --------------:| ------------------:|
| Technical writer interviews with the developers,<br/>new tutorials, and post-validation with developers | $6000 | $6000          |                    |
| Mentor stipends      | 500      |   $7000          | 2 mentor stipends x 500 each | 

### Additional information

We have quite a few experience generating documentation and tutorials. ROS, one of our main open source projects, uses a wiki that any developer can update when releasing their own packages.

http://wiki.ros.org/

In addition, we autogenerate API documentation from the source code and it is published on http://docs.ros.org/ . 

Other examples are the tutorials that we created for our 3D robotic simulator project, Gazebo:

http://gazebosim.org/tutorials


All these projects are open source and the documentation is produced in different ways. Sometimes it is an open wiki and other times requires a pull request, review, and multiple approvals.

OSRF, formerly Open Robotics, has successfully participated in multiple editions of the Google Summer of Code program during the years 2013, 2014, 2015, 2016, 2018, 2019, 2020, 2021 and 2022. We also participated in the 2020, 2021 and 2022 editions of the Google Season of Docs. We can leverage our previous experience to keep the technical writers involved in our community during and after GSoD, keep the mentors engaged with them, and also make sure that all the technical writers stay on schedule to complete the goals of the project.

### Application Template

If you meet the general requirements and are interested in working on the OSRF project during the Google Season of Docs, you can apply by:

 * Sending an email to: gsod@osrfoundation.org , with the subject line: GSoD Application
 * Your application should include the following information:

### Contact Information
 * Your name
 * A phone number
 * An email address where we can reach you for daily communication

### Coursework
Please list relevant technical courses you have taken.  In particular, we are interested in your background in:

 * Robotics
 * Software engineering

### Experience
Please list any experience you’ve had writing technical documentation.  For each example, please include a brief description of the overall project along with the specific contributions you made and when you made them.

In addition to the above information, we are interested in concrete examples of your work, which may include:

 * Documentation samples: please send an example of documentation you have written that you are proud of; be prepared to answer questions about it.
 * Publications: if you have participated in undergraduate or graduate research, please include a copy of any relevant publications.
 * Specialized skills: if you have experience/skills in particular areas that you believe would be useful to one of our projects, please let us know.
 * Personal website: if you have a website that discusses your research or other projects, please include a link.
 * Personal projects: do you have a website, github/gitlab repo, blog post, video, or other work you think we would find interesting and relevant? Please include it in your application. 
 * References: names and contact information for people you have worked with who can recommend you.

### Statement of Intent

In a paragraph or two, describe your interests and background.  Please tell us why you’d like to work on our GSoD project, what topics you would like to cover, and why you think it is important to cover them. 

+++
title = "Conference Season 2026: ROSCon and IROS"
date = "2026-09-28T22:34:37+00:00"
draft = false
author = "Sebastian Castro"
description = "Read about Sebastian's trips to ROSCon and IROS 2026, including invited talks, collaborations, and other observations."
summary = "Read about Sebastian's trips to ROSCon and IROS 2026, including invited talks, collaborations, and other observations."
categories = ["Career", "Robotics", "Software Development"]
tags = ["iros", "roboplan", "Robotics", "roscon"]
thumbnail = "ROSCon26Wrap.png"
featureImage = "ROSCon26Wrap.png"
url = "2026/09/28/conference-season-2026-roscon-and-iros"
+++

This year I got the chance to attend *two* robotics conferences back to back: [ROSCon 2026](https://roscon.ros.org/2026/) in Toronto and (some of) [IROS 2026](https://2026.ieee-iros.org/) in Pittsburgh.

To give you all some background, the second half of this year has been packed with changes.
I landed a great opportunity contracting for NASA's Johnson Space Center, specifically with their [Software, Robotics, and Simulation Division](https://www.nasa.gov/software-robotics-and-simulation-division/).
This kicked me into starting my own one-man company, [Respite Robotics](https://respiterobotics.com/).
While the NASA work keeps me busy, I've also taken on a couple of other advisory/contract roles in the robotics area.

Some combination of going independent with Respite and dishing out for the Claude Max subscription has also led me to dial up my open source involvement, most notably in building out our [RoboPlan](https://github.com/open-planning/roboplan) library.
You'll get more information throughout the post, but this work is in large part why I was invited to both conferences.

With that out of the way, let's talk about the conferences from my perspective!

---

## ROSCon 2026

This was my fourth ROSCon Global event in a row, held very close to home in Toronto.
There were 1000 attendees from all over the world coming together to celebrate and/or trauma bond about the open source robotics experience.

{{< image src="ROSCon26Wrap-1024x576.png" >}}
The annual ROSCon Global group photo.<br>Taken from the [official website](https://roscon.ros.org/2026/).
{{< /image >}}

The first day consisted of hands-on workshops and birds-of-a-feather (BoF) sessions.

- Workshop-wise, in the morning I got to spend time with some of the Prefix.dev guys learning tips and tricks for [Pixi](https://pixi.prefix.dev/latest/) and [RoboStack](https://robostack.github.io/index.html).
  In the afternoon, I joined the `ros2_control` maintainers to learn about new async features and executing policies trained with RL (shout out to [mjlab](https://github.com/mujocolab/mjlab)).
- For BoF sessions, I co-facilitated the [ROS Deliberation Community Group](https://github.com/ros-wg-delib) session with Christian Henkel and attended the [Physical AI Special Interest Group](https://osralliance.org/2026/08/ros-keeps-evolving-via-physical-ai-sig/) to join our deep crew of global collaborators trying to find and address gaps in ROS for the current generation of robotics methods.

The main reason for my attendance was a talk we submitted, named **RoboPlan: Modern Motion Planning in the ROS Ecosystem**.
This was work done with Erik Holum, Sebastian Jahr, and many other collaborators including our latest maintainer Ezra Brooks who did *a lot* in the few weeks before ROSCon.
You can find the slides [at this link](https://docs.google.com/presentation/d/1ScSySuBRClPaI2yrE134JMlqUFraG2DgYt7iiiQbzRk/edit?usp=sharing) and the recording at [this link](https://vimeo.com/1233908509).

By the way, Stephanie Eng not only did a great job as a community liaison (i.e., making the conference aggressively Canadian via Coffee Crisp, ketchup chips, and moose races), but had her own great presentation on [motion planning for mobile manipulators](https://vimeo.com/1233908509) that blended really nicely into ours... almost as if she had a hand in planning the schedule!

{{< image src="roboplan_talk-1024x769.jpg" >}}
The end of my RoboPlan presentation.<br>If you zoom in, you can see all the great contributors (so far).
{{< /image >}}

Additionally, my NASA colleagues were able to get two more talks into the conference:

- **`mujoco_ros2_control`: High fidelity physics simulator for ROS** -- presented by Sai Kishor Kothakota (PAL Robotics) and Erik Holum (NASA).
  I've been working a lot with this tool at NASA and MuJoCo is a delightful simulator for our use case.
- **Introducing iMETRO: NASA's Open Source Facility for Space Robotics Development** -- presented by Nathan Dunkelberger and Emma Zemler (NASA).

I was extremely pleased to see mentions of RoboPlan in a few other talks.
This includes Bence Magyar's `ros2_control` project update, Jennifer Buehler's lightning talk on [PyTrees 2.5](https://github.com/splintered-reality/py_trees/releases#release-2.5.0), and Yadunund Vijay's lightning talk on a hobby project involving an agentic chess-playing robot arm.
Plus, in the near future you might see some RoboPlan usage from a few companies.
Stay tuned!

It's worth pausing here to recognize Jennifer Buehler for being a great collaborator on [PyTrees](https://github.com/splintered-reality/py_trees).
I met Jennifer at the very end of [ROSCon 2025](/2025/10/31/roscon-2025-highlights-from-singapore/), where she approached me saying she was thinking of open-sourcing some work she had done with a previous client.
Fast forward almost a year, not only did we get her work in, but we at NASA adopted it for our own prototyping.
We now have an [`imetro_behavior`](https://github.com/NASA-JSC-Robotics/imetro_behavior) repo containing lots of useful Python behavior tree nodes, and continue to contribute to the repo!

{{< image src="roscon2026_karaoke-1024x768.jpg" >}}
Jennifer and I at some point after Nickelback karaoke 🇨🇦.
{{< /image >}}

It was also interesting to see so many organizations saving announcements to "drop" during ROSCon -- presumably to give us maximum opportunities to gossip in person:

- **Acquisitions:** [RealSense was acquired by Cognex](https://www.cognex.com/en/company/press-releases/cognex-to-acquire-realsense) and [PickNik was acquired by Qualcomm](https://www.qualcomm.com/news/releases/2026/09/qualcomm-to-acquire-picknik-to-advance-the-future-of-open-roboti).
  The PickNik announcement came with a [blog post](https://moveit.ai/2026/09/23/Fifteen-Years-of-MoveIt-and-the-Next-Fifteen.html) that claims the new partnership will continue the open source side of MoveIt.
  As a former MoveIt maintainer, I sincerely hope this translates to PickNik having increased bandwidth for open source stewardship.
- **Open source releases:** [Intrinsic open sourced parts of their core platform](https://www.intrinsic.ai/blog/posts/introducing-intrinsic-core), which was formerly proprietary, and [NVIDIA released Isaac ROS 5.0](https://blogs.nvidia.com/blog/isaac-ros-5-0-agentic-open-source-robotics/).
- **Challenges:** My own organization was part of this trend.
  We just announced the [NASA Deep Space Autonomous Robotics Challenge (DSpARC)](https://deepspaceroboticschallenge.org/), which will go live at the start of 2027.
  By the way, this is what I've been working on!

As always, it was great catching up with old friends and meeting new ones at the conference and at karaoke :)

{{< image src="roscon2026_meetup-1024x771.jpg" >}}
Continuing the tradition of PickNik adjacent friends at the reception!
{{< /image >}}

---

## IROS 2026

After 3 hours of sleep on the final night of ROSCon, it was time to board a flight to Pittsburgh for IROS.
Luckily there was some to recover and explore the city.

{{< image src="iros2026_pittsburgh-1024x768.jpg" />}}

This was a first for me... not my first IROS, but actually my first ever academic conference!
Technically I could have gone 15 years ago with a [paper I published during my Master's in 2011](https://ieeexplore.ieee.org/document/6094955) (why yes, I feel *very* old), but I had left university and started my first job by the time the conference came around.

I was only officially there for the first day, though weather delays getting back home gave me a few extra hours on the second day.
The opportunity to attend was thanks to an invitation by Adam Norton to present at an afternoon workshop titled **[Reproducing Robot Manipulation: Developing Guidelines to Improve Accessibility and Reproducibility of Open-Source](https://www.robot-manipulation.org/events/workshops/iros-2026)**.

My talk was titled **Striking a Balance between Capable and Approachable Robotics Software**, which matures the story from my December 2025 talk ([Robots are complex, but your systems don't have to be](https://youtu.be/6uK5i8woHVY?si=NbB7WYy-LoQ9ZlhB)) and appends the new work on RoboPlan we've done since then.
You can find my slides [at this link](https://docs.google.com/presentation/d/1W46RXTl8_GCpVlg1MhnCCP6F29ysujVKmwoLIHDU8tY/edit?usp=sharing).

{{< image src="iros2026_talk-1024x768.jpg" >}}
I'll probably tell you more about the tension between research and practice over a few beers...
{{< /image >}}

Our NASA project lead, Emma Zemler, was also at this workshop, presenting her own talk titled **NASA Open Source and Our Goal for Reproducing Robot Manipulation via Simulation and Competitions**.
This was another chance for us to promote [DSpARC](https://deepspaceroboticschallenge.org/) at a new venue shortly after the release of our website.

In the morning, I attended a workshop titled [**Compositional and Modular Learning in the Era of Scaling in Robotics**](https://compositional-robotics.github.io/).
This was a fantastic workshop packed with current and former collaborators.
To give you an overview:

- **Omkar Patil**, the main organizer, was a former intern on my team at the RAI Institute.
  **Eric Rosen**, one of my former teammates and Omkar's internship mentor, presented their work titled [You've Got a Golden Ticket: Improving Generative Robot Policies With A Single Noise Vector](https://arxiv.org/abs/2603.15757).
- **Benedict Quartey** had a poster on our work with RAI, titled [Jointly Learning Predicates and Actions Enables Zero-Shot Skill Composition](https://arxiv.org/abs/2605.20648).
  As a fun tidbit, I was walking by the poster while it was unattended and a friend jokingly challenged me to present it to him.
  While fulfilling that request, more people showed up to the poster and I ended up staying there for a few minutes explaining the work.
- **Linfeng Zhao** was also there with a poster on his work, [Retriever: Composing the Perception-Reasoning-Action Loop for Long-Horizon Manipulation](https://arxiv.org/abs/2607.17213).
  I've been meeting with Linfeng for quite some time now as he and his collaborators have worked hard to build a really cool open source tool for multi-rate learning-based robotic systems.
  Go check it out at <https://retriever.systems/>.

{{< image src="iros2026_pacts-1024x768.jpg" />}}

As a bonus shout-out, my favorite poster while walking around was [McVAMP: Vectorizing Projection in Manifold-Constrained Motion Planning for Real-Time Whole Body Control](https://commalab.org/papers/mcvamp/).
Massive props to Shrutheesh Iyer, Zak Kingston, and co. for this fantastic work on the path of solving all of motion planning and leaving nothing to the rest of us.

{{< image src="iros2026_mcvamp-1024x768.jpg" />}}

---

## Conclusion

Not much else to say besides the conference recaps.
I'm extremely grateful that my hard work doing open source on the side has received some recognition on the global stage, because we all need validation every now and then.

I hope that you can all benefit from RoboPlan, PyTrees, the NASA iMETRO stack, `mujoco_ros2_control`, Pixi/RoboStack, etc. in your robotics work.
If you use these tools, make sure to let us know -- or even better, consider contributing and I'll be there to help!

One last thing... please take a look at the [Deep Space Autonomous Robotics Challenge (DSpARC)](https://deepspaceroboticschallenge.org/) and consider signing up.

{{< image src="dsparc_website-1024x703.png" />}}

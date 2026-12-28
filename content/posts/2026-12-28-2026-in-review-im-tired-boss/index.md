+++
title = "2026 in Review: I'm Tired, Boss"
date = "2026-12-28T00:00:00-05:00"
draft = false
author = "Sebastian Castro"
description = "Sebastian summarizes his work in 2026, including a transition to solo contracting for NASA and the maturing of the RoboPlan library. There are also spicy takes about AI progress and how it's affecting robotics and open-source software communities."
summary = "Sebastian summarizes his work in 2026, including a transition to solo contracting for NASA and the maturing of the RoboPlan library. There are also spicy takes about AI progress and how it's affecting robotics and open-source software communities."
categories = ["Career", "Artificial Intelligence", "Software Development"]
tags = ["career", "open source", "robotics", "artificial intelligence", "software development"]
thumbnail = "2026_recap_banner.png"
featureImage = "2026_recap_banner.png"
url = "2026/12/28/2026-in-review-im-tired-boss"
+++

Welcome to another end-of-year recap post!

As the title may indicate, this has been a pretty tough year professionally.
Despite some good things happening, I also experienced a few failures.
I find myself crawling into the holiday period more burnt out and cranky than I've ever been, in part because of these failures, and in part because of external factors.

Let me tell you what's going on.
Buckle up, kids.

---

## The Professional Side

### One Door Closes...

In [last year's recap post](/2025/12/27/2025-in-review-developer-experience/), you may have detected a cry for help.
The "developer experience" dilemma I found myself in at my job came from trying to reconcile the competing goals of two entirely different subcultures (research vs. engineering), at huge emotional expense.
I won't get into details, but the outcome is that I admitted defeat and asked to shut down the small research team I was put in charge of the prior year.
Let's just say nobody was too disappointed (myself included), even if a few offered the obligatory professional platitudes.

With one less research team in the mix, we could hopefully enjoy a little more focus working on our several other projects.
After stepping down, I took on a significant software architecture project to salvage a contentious codebase at the core of our manipulation project.
We gathered a small team of software engineers and kicked off the project with reasonable momentum and excitement.

Now, this was right at the start of 2026.
Coding assistants were getting really good and well-integrated into everyone's work setups.
Up until this point, I was using LLMs as a Stack Overflow replacement: I'd use the web clients to ask things like what to do with an error message, or how to write a small function that did something specific.
Then, I would copy-paste the result and make modifications to my taste.

With this new project, perhaps because my colleagues were ahead of the curve and encouraging me to try, or perhaps because the codebase did not spark joy, I decided to finally let Copilot take the wheel and go along for the ride.
You know, for science.
Unsurprisingly in hindsight, this helped me figure out some really complicated code and I felt unburdened by the fact that I could have an idea and see it work out in record time, even if it wasn't perfect.
Moreover, if the idea didn't work out, there was little reason for anyone to feel attachment to code they painstakingly worked on; testing alternatives, measuring them, and throwing away the worse implementations was suddenly dirt cheap.

You can imagine, though, that the ego bruise of disbanding my team meant that I was also keeping my eyes open for other opportunities.
I was fortunate to get a really nice offer around mid-February to continue doing manipulation research elsewhere, and I was close to taking it.
However, Erik Holum, a friend, former colleague, and [RoboPlan](https://github.com/open-planning/roboplan) collaborator, got word that I was searching and intercepted me just a few days before I would have likely accepted the offer.
He told me that his group, the [Dexterous Robotics Team](https://www.nasa.gov/centers-and-facilities/johnson/reliable-robots-meet-johnsons-dexterous-robotics-team/) at the NASA Johnson Space Center, was looking for someone with my background in manipulation and enthusiasm for software tooling and open source.
Erik was also forthcoming about how working remotely for NASA required setting up your own company, which came with its pros and cons.

So, what was I going to do?

* Stay at my current company under my newly gained technical focus?
* Accept the compelling research offer and change of environment?
* Take the hard pivot and become a solo contractor for NASA?

### ...and Another Door Opens

While I acknowledge the privilege of having these options at hand, I also know that I have worked my butt off for the better part of the last decade to get to this point, perhaps even to the detriment of my health and longevity.

Taking my mental exhaustion into account, considering what I wanted my day-to-day work to look like, and ultimately realizing that the biggest change of pace would be best, I agreed to the NASA gig.
To be frank, what also tipped me to step away from the more researchy side of robotics was the egos I was experiencing both in person and online, particularly in the robot learning community.
I created my own company, [Respite Robotics](https://respiterobotics.com/), a name that should make sense now that you have some background.
The goal was to work on my own terms and try to regain my sanity away from the hype.
Plus, what better place to do this than with **NASA**?

It's certainly been different to be my own boss.
Some days I wonder why I voluntarily chose to take on all this extra paperwork (and I haven't even hit tax season yet), while other days I feel fortunate for the freedom I have to manage my own work hours and projects.
There are great blogs from roboticists in my community sharing their experiences going solo, like [Kimberly McGuire](https://www.mcguirerobotics.com/blog/2026/05/07/one-year-of-freelancing-i-guess-were-doing-this-for-real-now/) and [Mat Sadowski](https://msadowski.github.io/7-years-remote-robotics-consulting/), but I must tell you that my experience has not been quite like theirs.
My NASA setup is virtually a full-time job if I need it to be, which thankfully eliminates the anxiety of having to find clients to keep the lights on.

All in all, this makes me appreciate just how challenging it must be to own a "real" business that lives outside the computer, like a restaurant, art gallery, or even a robotics company that actually does hardware.

Since starting at NASA in June, I've been mostly working on bringing up the [Deep Space Autonomous Robotics Challenge (DSpARC)](https://deepspaceroboticschallenge.org/), whose first simulation phase is about to launch in early 2027.
We've been building on the existing open-source core of the [Integrated Mobile Evaluation Testbed for Robotics Operations (iMETRO)](https://github.com/NASA-JSC-Robotics/iMETRO), which in turn relies on the [Robot Operating System (ROS)](https://www.ros.org/) to ensure interchangeable behavior between simulation and hardware.
Getting to contribute to open source as part of your job is always nice.

Moreover, the simulation side uses [`mujoco_ros2_control`](https://github.com/ros-controls/mujoco_ros2_control), which was originally developed at NASA and was later officially transferred to the `ros2_control` organization, thanks to the support of Sai Kishor at [PAL Robotics](https://pal-robotics.com/).
PAL has been using this MuJoCo-ROS interface for deploying locomotion policies trained with reinforcement learning to their [Kangaroo robot](https://youtu.be/OTRHLt30RiA?si=8PBM16SQAZZ5HLmg).
It's been a real positive that NASA is building out the library to support sensor-rich, multi-robot mobile manipulation setups while PAL is separately tackling the locomotion application.
This keeps either side from overfitting to its own needs, thereby ensuring the tools remain applicable to a broad audience.
In my opinion, this is a great example of a successful open-source collaboration across organizations.

{{< image src="sebas_at_imetro.jpg" >}}
Me sitting at NASA Johnson Space Center's iMETRO facility, operating the ChonkUR L Rail-E (CLR) hardware.
{{< /image >}}

{{< image src="clr_mujoco_rviz.png" >}}
The same CLR hardware being simulated in MuJoCo, with an RViz visualizer for motion planning (RoboPlan btw...)
{{< /image >}}

Now that my professional and open-source paths have somewhat reconverged, I was able to represent both NASA and my new "company" at ROSCon Global 2026 in Toronto and IROS 2026 in Pittsburgh.
See [here](/2026/09/28/conference-season-2026-roscon-and-iros) for the full post.

I've also had the chance to collaborate with nearby Rice University in Houston, which has sent us a handful of rotating interns.
Thanks to this, I got to visit the [Kavraki Lab](https://www.kavrakilab.org/) in October to give an informal talk and see some of the ongoing research.
This also meant getting to meet Professor Lydia Kavraki in person, which was a significant fanboy moment for this motion planning enthusiast.

{{< image src="sebas_at_rice.jpg" >}}
Being a tourist at Rice University during my visit.
{{< /image >}}

### OK, That's Enough Doors!

Since starting Respite, a surprising number of people I've worked with in the past have surfaced to ask for help with software.
While I'm not pressed to find clients in my current arrangement, it's reassuring to know I have a good network if I ever need one.
Relatedly, it's helped with the whole hype-fueled existential crisis about AI wiping out the entire software engineer profession.
If that were truly the case (at least for now...), then surely I wouldn't have all these people reaching out, right?
To me, this confirms that maybe the profession isn't so much being eliminated as it is drastically changing with the introduction of new tools, which is a way less exciting headline.

As requests began piling up, I caved and figured I could maybe squeeze my NASA work to about four days a week, filling in the rest with smaller advisory/consulting projects to help people out and get more diverse experience.
In some cases, things panned out great when the project was time-bound and I was genuinely interested in it.
For example, I was able to visit [MathWorks](https://www.mathworks.com/), where I held my first job(s) out of school, and deliver an introductory workshop on robot learning, covering VLA training with [LeRobot](https://github.com/huggingface/lerobot) and reinforcement learning with [mjlab](https://github.com/mujocolab/mjlab).

Overall, though, this ended up being a critical mistake.
I _severely_ underestimated the cost of context switching.

Despite the plan to have some "respite" and reclaim my time and energy, I found myself with even less of both.
Some days I was jumping from project to project, switching computers and login accounts and calendars and two-factor authentication methods, finding myself on client calls absolutely frazzled, mixing up or outright forgetting critical information.

Turns out you can't say yes to everything or you will end up stretched too thin to be helpful to anyone.
Lesson well learned.

---

## The Open-Source Software Side: RoboPlan Takes Flight

At the end of last year, at [ROSCon Global 2025](https://roscon.ros.org/2025/) in Singapore, we unveiled [RoboPlan](https://github.com/open-planning/roboplan) in a short lightning talk.
At [ROSCon Global 2026](https://roscon.ros.org/2026/) in Toronto, things progressed to the point that we got a full 20-minute talk for it.
You can refer to the [dedicated blog post](/2026/09/28/conference-season-2026-roscon-and-iros) for more information, but here I want to say more about the software's journey over the year.

In January, I spent the bulk of my open-source time being a build engineer.
I took my cues from the [Pinocchio](https://github.com/stack-of-tasks/pinocchio) library, which is not only a core component of RoboPlan but also a constant inspiration for how to make portable software that isn't tied to a single "convenient" ecosystem (looking at you, ROS).
With the help of coding assistants and one-man powerhouse Silvio Traversaro, I was able to get RoboPlan available on [`conda-forge`](https://conda-forge.org/).
This morphed into getting myself more involved with the [RoboStack](https://robostack.github.io/index.html) effort, which entails distributing ROS packages on `conda-forge` to enable easy-to-use, cross-platform ROS projects -- often with the assistance of [Pixi](https://pixi.prefix.dev/latest/).

In parallel, a California-based startup, [Dimensional](https://dimensional.org/#home), decided after benchmarking against alternatives to adopt RoboPlan's Python bindings into their agentic robotics toolkit, [Dimensional OS (DimOS)](https://github.com/dimensionalOS/dimos).
To achieve this, one of their engineers, also assisted by AI agents, figured out how to make RoboPlan `pip install`able in [this pull request](https://github.com/open-planning/roboplan/pull/247).
We've cleaned it up since, but I'm happy to say that Dimensional has continued to take advantage of RoboPlan in their manipulation stack.

This whole time, we were also figuring out how to get some of RoboPlan's more difficult dependencies (namely [`toppra`](https://github.com/hungpham2511/toppra), [`proxsuite`](https://github.com/Simple-Robotics/proxsuite), and [`nanobind`](https://github.com/wjakob/nanobind)) compatible with the ROS build farm on several distros and operating systems.
Thanks to these efforts, `nanobind` is now in decent enough shape that it's [very close](https://github.com/ros2/rclpy/pull/1821) to being adopted in the next release of `rclpy`, the official ROS 2 Python client library.

Once the build stuff was in decent shape, we finally remembered that we're supposed to be doing robotics, and strengthened the actual core of RoboPlan.
To give you some rapid-fire updates:

* At NASA, we've been trying RoboPlan as an alternative to MoveIt and had some good success. Our collision-rich models such as [CLR in a mock habitat](https://github.com/NASA-JSC-Robotics/clr_ws) were a much needed stress test for our planners and have directly led to significant improvements.
* A group at [PAL Robotics](https://pal-robotics.com/), under the leadership of Drew Hoelscher, built some really nice mobile manipulation demos on their [TIAGo Pro](https://pal-robotics.com/robot/tiago-pro/) platform. They've also put effort into the [ROS wrappers](https://github.com/open-planning/roboplan-ros), since PAL is very much a ROS shop.
* Ezra Brooks adopted it at [SoftServe](https://www.softserveinc.com/) and has been getting RISC-V builds working for spaceflight applications. Take a look at their [white paper](https://info.softserveinc.com/put-real-time-motion-planning-onboard).
* Ola Ghattas tried RoboPlan out for the [Hello Robot Stretch 4](https://hello-robot.com/stretch-4/) platform, contributing some key features and fixes along the way to deal with the unique kinematics of this robot.
* Marco Pastorio has been using RoboPlan in his [ManyForge](https://manyforge.org/) manipulation framework.
* Generally, I've heard from several people online that their LLMs recommended RoboPlan for their work, which is a good place to be nowadays!

The plan is to work towards a 1.0 release soon, as we prove out a handful of features deemed necessary for this major release.
This includes support for humanoids (i.e., floating bases with foot contact and center of mass awareness), thread safety to allow for applications related to task and motion planning, and more proof-of-concept examples for online planning and integration with learned policies.
Our collaborator Sebastian Jahr has also been playing with trajectory optimization in the core functionality, since it's always good to get away from the "RRT dance".

Stay tuned, because the core is in solid shape and it's allowed us to move really quickly!

{{< image src="roboplan_2026_recap.png" >}}
Brief highlights of RoboPlan progress in 2026.
<br>
(Left) Dual Franka FR3 inverse kinematics with relative pose constraints.
<br>
(Middle) PAL TIAGo Pro bimanual pick-and-place example, contributed by Drew Hoelscher at PAL Robotics.
<br>
(Right) Unitree G1 sampling-based motion planning with center-of-mass and foot placement constraints.
{{< /image >}}

---

## Why I'm Tired: The Dark Side of AI Progress

Simply put, I feel like the sense of community in robotics and open-source software is taking some dark turns because of the unfettered AI hype cycle.

Let me be clear: I am very much not an anti-AI person.
It's been exciting seeing how data-driven methods have expanded the toolkit and problem space for robotics.
I've thoroughly enjoyed knocking out coding tasks that used to take days or weeks of undivided attention and now take minutes with far less mental toll.

It's the _attitudes_ towards AI progress that I take issue with, and I'm going to rant about it now.

### AI in Robotics

Applying machine learning to robotics (which has cycled through a ridiculous number of buzzword aliases in the last few years) is unmistakably at a peak right now.
Training models to perform locomotion and/or manipulation tasks, whether through demonstrations or with reinforcement learning assisted by massively parallel simulation, is showing really cool results every single week.
The repurposing of vision-language models (VLMs) trained on large-scale data, which already showed similar success in question answering and code generation, has now extended to directly generating -- and iterating on -- skills that work on robots (which also has its own buzzwords).

Without a doubt, more progress means more people being attracted to work in this field, which means more competition and more _money_.
This surge has amplified two toxic behaviors that have made my existence as a roboticist rather unpleasant.

**1. Researchers needing to up their provocative game to stand out.**
There is a proliferation of posts on social media saying things like "\<some traditional approach\> is dead, \<the thing I happen to work on\> is the only way."
I also saw the in-person equivalent of this at my last job, with an unspoken yet pervasive belief that those working on machine learning were the ones who "got it", and everyone else was trapped in the past and to be avoided.
There is also the ongoing flame war between the VLA and agentic robotics camps, where even seasoned, reputable individuals are devolving into infantile gloating when their approach happens to be on the transient cusp of the rapidly swinging pendulum.
It's as if we have forgotten to be scientists in the attempt to appear as relevant as possible.

**2. Overconfident newcomers flooding the airwaves.**
You see this on both sides of the current flame war, by the way.
For every hobbyist who vibe-coded a LeRobot script to train a pick-and-place policy at a hackathon and is now enjoying tons of likes on X with lukewarm "if you aren't training VLAs, ngmi" takes, there's a tech bro armed with tokens who heard a podcast about the latest agentic productivity grift and decided to outsource all market research, business strategy, development efforts, and general expertise to LLMs because they (factually) are good enough to get you started.
That is to say, there are myriad paths for someone to be socially engineered into being insufferable.

As a roboticist from the "classical" camp who is trying to learn and stay up to date, I find it ridiculously difficult to seek substance.
Every other new paper is apparently a "paradigm shift", and there are quite a few papers out there.
The more measured voices, who are solving problems just as meaningful (if not more so), are getting drowned out by the noise.
I'm not saying advocating for yourself and your own work is bad, but it seems we've fallen into a local minimum where discarding humility is the best way to gain visibility, and I do not like it.

{{< image src="robot_learning_hype.png" >}}
\*slaps roof of car\*
<br>
This bad boy can fit so many buzzwords in it.
{{< /image >}}

### AI in Open-Source Software (OSS)

For all the positive things I shared earlier about collaborations and AI-assisted progress in the OSS projects I participate in, I'm noticing that these cases are unfortunately becoming the exception rather than the norm.

OSS has always had a problem with ensuring that contributors are operating under the proper motivation.
It just so happens that working under the _improper_ motivation has become problematically easy.

In the pre-coding assistant world, individuals had to figure out how an OSS codebase actually worked before being able to make a meaningful contribution.
You'd have to be masochistic to slog through somebody else's terrible code (because if someone else wrote it, it's automatically terrible) if you didn't have a good reason to do so.
Yet, some brave and motivated people decided to suffer through it because it would look good on their résumés to have a public record of OSS contributions.

In 2023, right when GPT-4 showed a huge improvement in code generation, the barrier came down a little.
I remember being a reviewer for the [Google Summer of Code (GSoC)](https://summerofcode.withgoogle.com/) program, which as part of its application process communicated a preference for candidates with OSS contribution experience.
People all over the world decided to fire up GPT-4 and check this box because, quite frankly, it took almost no effort to find an open issue in a GitHub repository and copy-paste it into a prompt to try to solve it.
The result was several organizations like ours getting flooded with low-quality submissions full of hallucinations, which mercifully were extremely easy to filter out, and consequently allowed us to disqualify most applicants acting in bad faith.

Fast forward to 2026, where coding assistants have become substantially better.
In the last few weeks, as I was writing this post, it seems like half the world got the same idea: ask an agent to automatically scrape relevant GitHub repositories and not only find existing open issues, but even do its own testing and bug hunting, and get some real improvements into OSS repositories.
They sometimes even have their agents automatically fill in their profile's README (which acts as a portfolio) with all the "contributions" "they" have "worked on".

The problem (or anti-problem?) is that, while I've been flooded with PRs on several repos I work on, all of them have been pretty reasonable.
It would actually benefit me to get all these changes in, unlike the 2023 situation where most of the outputs were easily disposable garbage.

{{< image src="github_ai_spam.png" >}}
I mean... seriously?
{{< /image >}}

Many organizations are now relying on fighting fire with fire... or slop with slop.
OSS repositories are spinning up automatic code review tools like [CodeRabbit](https://www.coderabbit.ai/) or [Greptile](https://www.greptile.com/) to unburden burnt-out maintainers like me.
Others have made drastic changes, like [curl ending its bug-bounty program](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/) or [Zig's strict no-LLM policy](https://ziglang.org/code-of-conduct/#strict-no-llm-no-ai-policy).
I don't think blanket bans are the right answer, but I do now sit here thinking: if a contributor is using AI to generate code that my own AI reviews, then what is even the point?
Why can't I just cut out the middleman altogether and fire up my own Claude Code instance, getting the same outcome with fewer steps?

The guiding principle that I'm converging on is that everyone should feel welcome to take advantage of coding assistants to get things done more efficiently -- I certainly do.
However, motivations for contribution need to be better scrutinized.

* If you are using AI to develop a new feature or bug fix that would help you in your own work, or because you want to learn something new in this particular codebase, I will be happy to work with you.
* If you are firing up agents to pad your portfolio numbers, or simply to play with new toys, but you have no stake in the success of the tools you are contributing to, you are being inconsiderate to real human maintainers on the other side.

To be fair to these people, AI progress has made it significantly harder to stand out, especially as an entry-level engineer.
Companies, in their own hype-fueled efficiency crusades, are similarly making it difficult for someone with little experience to get the on-the-job training they need to become the next generation of senior engineers.
We're already seeing the early effects of this, but I suspect it's going to get worse before we are forced to correct it.

In summary, I am enjoying all the progress, but also think people need to chill out.

Just because you can do something faster doesn't mean that you always should.
There is a time to learn and a time to implement, and these often need to alternate with some balance as we learn new skills and put them into practice.
Ultimately, we're still a bunch of meat bags trying to work together with the tools at our disposal, whether it's coding assistants or intellectual frameworks.
We should never lose sight of the problems we're trying to solve with these tools, or of the fact that no single tool is likely to solve all of them.

---

## Conclusion: Getting Back to 100%

So yeah, I'm tired, boss.

* I'm tired of spreading myself thin with small tasks that I don't really want to do.
* I'm tired of toxic dogmatism about robotics and productivity being shoved down my throat.
* I'm tired of the joy of open source being sucked out of me by strangers slinging slop under bad incentives.

My professional resolution for 2027 is finding a way to shut out the noise and keep my head up, but that's easier said than done.

First, I'd like to redirect my professional efforts to better use -- and participate in -- the current advances in robotics, in a way that demands far more dedicated focus than I've allowed myself lately.
This will mean saying "no" to busy work, even when it might help somebody I know, and to things that seem interesting but just aren't doable given finite time and energy.
Working to please others can pay dividends, but it cannot take the place of work that matters to _you_, or of being in the right headspace to do it well.

Next, it's time to re-evaluate what it means to be a citizen of the open-source software community.
The possibility for meaningful interactions is still there, whether it's collaborating on shared codebases, mentoring motivated newcomers, or simply having strangers tell you how your work benefited them.
At the same time, the barrier to low-effort contributions stripped of any humanity has been lowered dramatically, which is diluting the camaraderie I and many others have enjoyed in this space.
After all, what has kept people like me doing what amounts to unpaid labor is the value derived from connection with real people.
To me, this is an "up or out" situation: either we figure out how to keep being a maintainer sustainable, or we simply accept the enshittification and walk away.

Either way, it's become painfully clear that I've let the last few years bury me under a mountain of small tasks that individually seemed harmless, but together have been killing the joy that robotics originally brought me many years ago.
It took a few AI-powered boosts to tip things over to the point of professional crisis, and so here we are, needing to take drastic action.

---

I've let this post be so candid because it's meant as a cautionary tale for all you readers.

Don't let a thousand small tasks or this week's hype hijack your attention.

Pick a meaningful direction and do it justice.

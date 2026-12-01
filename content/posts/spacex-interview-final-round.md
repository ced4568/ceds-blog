---
title: "From a LinkedIn Message to the Final Round: What Interviewing with SpaceX Taught Me"
slug: "spacex-interview-final-round"
weight: 7
date: 2026-12-02T08:00:00-06:00
draft: false
author: ["Chase Dumphord"]
description: "I made it to the final round for an OT Systems Engineer role at SpaceX and didn't get the job. Here's what the process taught me about what top employers want, and what I'm doing next."
tags: ["career", "interviewing", "spacex", "ot-it", "homelab", "devops", "lessons-learned"]
categories: ["Career"]
---

A few weeks ago, a recruiter reached out to me on LinkedIn about an OT Systems Engineer role supporting SpaceX's new data center campus in the Memphis area. The job: help redesign and build out the operational technology environment for a site that runs some of the largest AI infrastructure in the world. Industrial controls, networking, virtualization, redundancy, security, all of it.

I didn't get the job. But I made it to the final round, and I learned more in those few weeks than I have in a long time. I'm writing this for anyone trying to break into a top-tier company, and as a reminder to myself of what it actually takes.

## How it started

I wasn't actively looking. I'm happy at GE Aerospace, where I work at the OT/IT boundary building data pipelines and dashboards from shop floor equipment. But when a company like SpaceX comes calling, you take the call.

The role was contract-to-hire, paying well into six figures, and it sat right where my career has been heading: the place where industrial controls meet IT infrastructure. PLCs and SCADA on one side, servers, networks, and automation on the other.

## Round one: the question I missed

The first screen was with the recruiting firm. They asked eight or nine technical questions. I missed about three of them, and one of them was the **Purdue Model**.

I've worked in OT environments for over ten years. I know how plant networks are layered. But in the moment, with nerves running high, I couldn't put it into words. It stung.

So that night I studied it until I could explain it in my sleep:

- **Level 0:** the physical process (sensors, drives, valves)
- **Level 1:** the controllers (PLCs)
- **Level 2:** supervisory control (HMI and SCADA)
- **Level 3:** site operations (historians, OT servers, domain controllers)
- **Level 3.5:** the industrial DMZ, the wall between OT and IT
- **Levels 4 and 5:** the business network

More importantly, I tied it to my own work, mapping the CNC machines, inspection PCs, and data agents I deal with every day to each level.

The next day, in the second round, they asked me about the Purdue Model again. This time I nailed it, and I moved on to the next step.

**Lesson:** Missing a question isn't the end. Going home, closing the gap, and coming back stronger the next day is exactly what a hiring manager wants to see.

## The hiring manager asked to see my homelab

The next interview was with the hiring manager, the person I'd actually be reporting to. It went well. Afterward, the recruiter called and said the hiring manager wanted me to present my homelab in the final round: 5 to 10 minutes with diagrams and data flows.

That felt like a huge win. My homelab is something I've been building for years: a Proxmox virtualization cluster, a Kubernetes cluster on Raspberry Pis, segmented VLANs, a full monitoring stack with Prometheus and Grafana, and automation with Terraform and Ansible. A top employer wanted to see it.

## The final round: where I came up short

The final round was the homelab presentation plus a panel interview. And the timing was rough: it landed right after Thanksgiving, and I was out of town for the holiday. I didn't prepare the way I should have.

The good news: the panel was genuinely interested in my homelab. They asked a lot of questions, which told me they were engaged.

The hard part: I couldn't answer all of those questions. Some of my setup is over ten years old, and some of it I built with help from AI. When they dug into the details of how certain pieces worked and why I made certain choices, I didn't always have clear answers.

My homelab itself was fine. What I was missing were clear talking points, and a real understanding of what they were looking for. I showed them what I'd built. I didn't tell them a clear story about how I think.

Looking back, I should have asked to push the presentation back a week. That's a reasonable request, and showing up prepared beats showing up on time.

## The result

A week later, I got the call: they decided not to move forward. The only feedback was that they'd prefer someone with a degree.

I wasn't surprised. And honestly, I was honored that they reached out to me at all.

## What I learned

**1. Know your homelab inside and out.** Every component, every design choice, every data flow. If it's ten years old, refresh your understanding. If AI helped you build it, make sure you understand every line of it, because the panel won't care who wrote the config. They'll care whether you can explain it.

**2. Prepare talking points, not just a demo.** Your system is the evidence. The story is how you think: why you segmented the network the way you did, how you'd recover from a failure, what you'd do differently at scale.

**3. Ask what they're looking for.** Before a presentation, ask the hiring manager what they want to see. It costs nothing and changes everything.

**4. It's okay to ask for more time.** If life gets in the way of preparation, ask to reschedule. A week's delay won't cost you the job. An unprepared presentation might.

**5. Know what top employers want in an OT/IT builder.** For a role building a new system from the ground up, they're looking for someone who can:

- Design around the Purdue Model and IEC 62443 (zones, conduits, a real DMZ)
- Build redundancy at every layer (firewall pairs, network rings, clustered virtualization, dual power)
- Make changes safely in a live environment (staging, maintenance windows, rollback plans)
- Explain all of it clearly to engineers, operators, and leadership

**6. Close the gaps you can control.** I can't change the past, but I can change what's on my resume next time.

## What's next

The degree feedback stuck with me. I've been about halfway to my bachelor's for a while, and this was the push I needed. I've enrolled at WGU in the **Cloud and Network Engineering program (AWS track)**, which lines up with where I want my career to go: DevOps, platform, and cloud engineering.

I'm also going back through my homelab piece by piece, documenting every system, and making sure I can explain all of it without notes.

Going from a LinkedIn message to the final round at SpaceX told me I'm closer than I thought. Next time, I'll be ready.

*If you're preparing for an OT/IT or infrastructure interview at a top company and want to compare notes, reach out. I'm happy to share what I learned.*

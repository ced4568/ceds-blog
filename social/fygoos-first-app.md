# Social posts: Building My First FygoOS App

Post URL (once published): https://cedshomelab.com/posts/fygoos-first-app-prometheus-grafana/

Images are in `static/images/`:

| Use | File |
|---|---|
| Link preview / main image | `fygoos-first-app-cover.png` |
| Best single image for engagement | `fygoos-seven-bugs.png` |
| Real dashboard | `fygoos-monitor-dashboard.png` |
| Diagram: install order | `fygoos-install-order.png` |
| Diagram: architecture | `fygoos-monitor-architecture.png` |

None of these posts carry the affiliate link. They point at the blog post, which has the disclosure.

---

## LinkedIn

Image: `fygoos-seven-bugs.png`

Disclosure: FygoOS gave me a lifetime license as part of their developer program. They did not review this post.

FygoOS found my GitHub and invited me into their developer program.

So I built my first app for their App Center: Prometheus + Grafana monitoring for your NAS. Install it, set a password, and the dashboard is already there.

It worked perfectly on my laptop.

Then I tested it on a real FygoOS VM and it broke 7 different ways:

1. It would not install at all
2. My quick fix left Grafana on admin / admin
3. My scripts were not allowed to touch Docker
4. Container metrics saw zero containers
5. Reinstalling kept the old password
6. "Delete my data" deleted nothing
7. One panel just said "No data"

All seven are fixed. Zero of them showed up on my laptop.

The biggest lesson: "works on my machine" is not a test. And nobody demos uninstall, which is exactly where two of the seven were hiding.

I wrote up how the FygoOS app framework works, the design decisions, and every bug with its fix. The code and the full test log are open.

Link in the comments.

#homelab #selfhosted #grafana #prometheus #devops #nas

**First comment:** https://cedshomelab.com/posts/fygoos-first-app-prometheus-grafana/

---

## X / Twitter (thread)

Image on post 1: `fygoos-seven-bugs.png`. Image on post 3: `fygoos-install-order.png`. Image on post 6: `fygoos-monitor-dashboard.png`.

**1/**
FygoOS found my GitHub and invited me to build apps for their NAS App Center.

First app: Prometheus + Grafana monitoring, one click install.

Worked on my laptop. Broke 7 ways on a real FygoOS VM. 🧵

**2/**
The goal: install it, set a password, open it. A NAS dashboard is already there.

CPU, memory, volumes, disk I/O, network, ZFS, and Docker containers if you want them.

One open port. Nothing privileged.

**3/**
Bug 1: it would not install. At all.

I assumed my install script runs, then the containers get created.

It is the other way around. The containers were looking for a settings file that did not exist yet.

**4/**
Bug 2 is the scary one.

My quick fix got the install working. Grafana came up on admin / admin. On a NAS.

Works great in a demo. Terrible everywhere else.

**5/**
Bug 6: the uninstall form had a "delete my data" switch.

I turned it on. My script got "off". Four times in a row.

Nobody demos uninstall. Test uninstall.

**6/**
All seven fixed. Install, settings, upgrade, uninstall, reboot and adding a storage pool all pass now.

Full write up, with every bug and fix:
https://cedshomelab.com/posts/fygoos-first-app-prometheus-grafana/

Code and test log:
https://github.com/ced4568/fygoos-apps

**7/**
Disclosure: FygoOS gave me a lifetime license as part of their developer program. They did not review any of this.

---

## Bluesky / Mastodon / Threads

Image: `fygoos-seven-bugs.png`

FygoOS invited me to build apps for their NAS App Center. First one: Prometheus + Grafana monitoring, one click install.

Worked on my laptop. Broke 7 ways on a real FygoOS VM, including Grafana coming up on admin / admin.

Every bug and fix, plus the code:
https://cedshomelab.com/posts/fygoos-first-app-prometheus-grafana/

(FygoOS gave me a lifetime license. They did not review the post.)

#homelab #selfhosted #grafana

---

## Facebook

Image: `fygoos-first-app-cover.png`

Disclosure: FygoOS gave me a lifetime license as part of their developer program.

A NAS company found my GitHub and asked me to build apps for them. So I did.

My first FygoOS app is live in the repo: Prometheus + Grafana monitoring for your NAS. Install it, set a password, and the dashboard is already there.

It worked on my laptop. Then I tested it on the real thing and found 7 bugs. All fixed now, and I wrote up every one of them.

https://cedshomelab.com/posts/fygoos-first-app-prometheus-grafana/

---

## Reddit (r/homelab or r/selfhosted)

Check each subreddit's self promotion rules before posting. Post as text, not as a link.

**Title:** I packaged Prometheus + Grafana as a one click NAS app. It broke 7 ways on real hardware that never showed up on my laptop.

**Body:**

I got invited into the FygoOS developer program (disclosure: they gave me a lifetime license) and built a monitoring app for their App Center: Prometheus, Grafana, node-exporter and optional cAdvisor, with a dashboard already provisioned.

Everything passed on my laptop. On a real FygoOS VM:

- The install rolled back, because the OS creates the containers before the app's install script runs
- My quick fix left Grafana on admin / admin
- App scripts run as a locked down user with no Docker access, so my plan B was dead
- cAdvisor found zero containers, because Docker's data lives on the storage volume instead of /var/lib/docker
- Reinstalling over kept data kept the old Grafana password
- The uninstall "delete data" switch reached my script as "off" every time
- A dashboard panel divided two series with different labels and showed "No data"

The fix for most of it was to stop passing settings in when containers are created and have each container read a small settings file when it starts.

Things I would do again: no privileged containers, one published port, container metrics off by default, and a PERMISSIONS.md that lists every mount and what I tried to remove.

Write up: https://cedshomelab.com/posts/fygoos-first-app-prometheus-grafana/
Code and full test log: https://github.com/ced4568/fygoos-apps

Happy to answer questions about packaging for a NAS OS.

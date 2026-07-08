<h3 align="center">Sarat Chandra Sai Danda</h3>
<p align="center"><i>systems & networks, mostly from the kernel side</i></p>

> `whoami` → CSE grad, IIT Hyderabad — currently SWE @ Oracle

I got pulled into systems and networks during my time in a research lab at IIT Hyderabad, where the questions were less "does it work" and more "how fast, and what breaks first." That turned into designing an authentication protocol for drones meant to be faster than TLS, benchmarking packet processing across XDP, a Tofino programmable switch, and a plain old server — and losing a fair number of hours to kernel-bypass networking before it actually clicked.

**Some of what that turned into:**
- 🔐 [`PUF_AUTH`](https://github.com/sarat2225/PUF_AUTH) — lightweight PUF-based authentication protocol for drones (UAVs), a faster alternative to TLS
- ⚡ [`xdp-puf`](https://github.com/sarat2225/xdp-puf) — the XDP (kernel-bypass) data-path implementation behind it, benchmarked against a standard server and a Tofino switch
- 🎯 [`rest-api-object-detection`](https://github.com/sarat2225/rest-api-object-detection) — object detection API running as part of a Kubernetes edge cluster for autonomous UAV/UGV navigation

At Oracle, most of my time goes into developer tooling — code-generation automation, CI/CD with Jenkins, and more recently wiring LLM-based agents into the workflow for code generation, bug fixing, and review.

**Off the clock:** I run Arch *(btw)* — and actually maintain the [dotfiles](https://github.com/sarat2225/arch-hyprland-dotfiles) to prove it. Hyprland, Waybar, Rofi, the usual rabbit hole.

---

**Ask me about:** XDP / kernel-bypass networking, PUF-based authentication, edge computing architectures, or why Arch's package manager is better than whatever you're using (I will fight you on this).

**Fun fact:** built the XDP data-path implementation for the drone auth protocol solo, pre-GPT era — no autocomplete, no copilot, just docs and a lot of `dmesg`. Still the thing I'm most proud of getting right on the first real attempt.

**How to reach me:** [LinkedIn](https://www.linkedin.com/in/sarat-chandra-sai-danda/) · Hyderabad, India

---


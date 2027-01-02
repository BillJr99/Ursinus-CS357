---
layout: textbook
permalink: /Assignments/OverviewFallbacks
title: "CS357: Overview Fallbacks and Frequently Asked Questions"

info:
  coursenum: CS357
  eyebrow: "Assignment"
  numbering: false

tags:
  - intro
  - troubleshooting
---

# Overview Fallbacks and Frequently Asked Questions

This page holds the fallbacks and frequently asked questions for the [Overview assignment]({{ site.baseurl }}/Assignments/Overview). The setup steps, the reflection prompts and the submission requirements stay on that page.

## Fallbacks: When You Cannot Install Locally

**Codespaces.** If your machine cannot run the tools, or you are on a lab machine you cannot install on, GitHub Codespaces runs the same course in a cloud development container: create a codespace on your `cs357-work` repository and run the commands there. Give the first boot ten minutes.

**Shared GPU time.** If your laptop cannot run a local model, use Codespaces or a lab machine and tell me in the first week. If the course gets shared GPU time, I announce it in class.

**Session 5: the course container.** The single container (OpenCode, Oh My Pi, and `herdr`) arrives alongside Local AI in session 5, and nothing in Week 1 assumes it. Then the [Course Container tutorial]({{ site.baseurl }}/Tutorials/CourseContainer) builds it, and the [Docker tutorial]({{ site.baseurl }}/Tutorials/Docker) explains images, ports, volumes, and isolation. Inside it, your code reaches the host Ollama server at `http://host.docker.internal:11434` instead of `localhost`.

## Frequently Asked Questions

**Q: I don't have a machine that can run Ollama. What should I do?**
A: Use a lab machine or a Codespace, or contact the instructor before the due date, and document which machine you used.

**Q: My Python call errors or the model is slow. Is that okay?**
A: Slow is fine for a small model on older hardware. An error is fine if you document it fully: quote it, say what you tried, and say whether it was resolved.

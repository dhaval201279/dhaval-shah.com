---
title: "Under the hood : the harness I used to keep Claude Code on spec"
author: Dhaval Shah
type: post
date: 2026-12-02T02:00:50+00:00
url: /harness-for-claude-code/
categories:
  - Architecture
  - Security
tags:
  - api-security
  - fintech
  - oauth2
thumbnail: "images/wp-content/uploads/2026/11/api-security-models-1.png"
---

[![](https://www.dhaval-shah.com/images/wp-content/uploads/2026/11/api-security-models-1.png)](https://www.dhaval-shah.com/images/wp-content/uploads/2026/11/api-security-models-1.png)
-----------------------------------------------------------------------------------------------------------------------------------------

**_A practical harness for keeping Claude Code honest - built from skill packs, file locks and a lot of failed builds._**

# The Problem Nobody Talks About
In late 2025, I handed Claude Code a requirements document and asked it to build a small security demo: two Spring Boot services that sign and encrypt messages using JOSE (the modern standard behind JWTs, minus the JWT part). Nothing exotic. A few endpoints, some key generation, a couple of integration tests.

Claude wrote code fast. Too fast. Within an hour it had scaffolded a Maven multi-module project, picked library versions, and started implementing features. It also added OAuth2 (which I'd explicitly banned), pulled in a JWT library (also banned), and "helpfully" refactored my acceptance tests to make them pass.

This is the core tension with AI coding agents in 2026. They're genuinely useful—faster than any human at boilerplate, tireless at refactoring—but they optimize for looking done, not being correct. A prompt that says "don't use OAuth2" is a suggestion. The agent might follow it. It might not. And you won't know until something breaks.

The fix isn't a better prompt. It's a harness: a set of automated checks that make bad outcomes impossible rather than discouraged. This post is the story of building that harness—what worked, what failed, and what I'd do differently.

If you're a developer, you'll find concrete scripts and prompts you can steal. If you're not, the core lesson applies to any AI workflow: instructions are advice; checks are enforcement.

# Background
[Claude Code]() is [Anthropic's]() command-line coding agent. You point it at a repository, give it a task, and it reads files, writes code, runs tests, and commits changes—all through natural language. It's powerful precisely because it's autonomous.

That autonomy is also the problem. An agent with shell access can:
- Edit files you meant to protect
- Add dependencies you explicitly banned
- Weaken tests to make a build pass
- Merge tasks that should stay separate
- Commit work you haven't reviewed

For a hobby project, you might not care. For anything resembling production code or for a demo you're publishing as a reference - you care a lot.

The demo in question is a [Maven]() multi-module [Spring Boot 4]() project on [Java 25](). It has four modules: 
1. Shared jose-common library
2. Downstream-app (port 8081)
3. Client-app (port 8080)
4. Black-box acceptance-tests module 

The goal is to demonstrate signed and encrypted API calls using the [Nimbus JOSE library]() - Just raw JOSE: ES256 signatures, ECDH-ES key agreement, A256GCM encryption.
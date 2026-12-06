---
title: "Why I Didn't Need to Install Gradle"
description: "I cloned Apache Iceberg, ran the build, and never installed Gradle. What the Gradle wrapper does, and why it beats installing the build tool by hand."
date: 2026-11-07
lastUpdated: 2026-11-07
tags: ["gradle", "maven", "java", "jvm", "build-tools"]
draft: false
slug: "why-i-didnt-need-to-install-gradle"
---

I started working in the JVM ecosystem about ten years ago. Back then, setting up a new machine meant installing Maven yourself. You downloaded it, put it on your PATH, ran `mvn -v` to check, and pointed it at your projects. I used Maven, not mvnw.

Recently I cloned Apache Iceberg to learn it and ran `./gradlew build`. It worked. I never installed Gradle, and typing `gradle` in my terminal gives "command not found". That made me wonder if I'd skipped a step.

## What was going on

At the top of the Iceberg repo there's a script called `gradlew`, plus a small folder with two more files. Together they're the Gradle wrapper.

- `gradlew` is a short shell script.
- `gradle-wrapper.jar` is a small program the script runs.
- `gradle-wrapper.properties` names the Gradle version the project wants, with a download URL and a checksum.

When I ran the build, the wrapper read that file and saw I didn't have that version. It downloaded it into `~/.gradle`, checked the checksum, and ran the build with it. The next run skips the download.

## Why it makes sense

Build tools change between versions. A build that works on one Gradle version can break on another. If everyone installs their own, then "works on my machine" gets hard to untangle, because the problem might be the tool and not the code.

With the wrapper, the version is written down in the repo. Every developer and the CI server use the same one. Upgrading Gradle becomes a one-line change that goes through code review like any other.

The idea I'd missed is that the build tool is a dependency of the project, so it should be versioned with the project. When I installed Maven by hand, the version was whatever happened to be on my machine. Maven has the same idea now, called mvnw, which I didn't use back then.

## What it doesn't cover

The wrapper handles Gradle only. Java is still my job. Iceberg needs Java 17 or 21, and I had to check that myself.

## Should I install Gradle anyway?

Not for a project with a wrapper, because a global install would never be used. It's handy for starting a new project, or for an older one with no wrapper.

So I didn't need to install Gradle because the project carries the right one with it. The only thing I had to bring was Java.

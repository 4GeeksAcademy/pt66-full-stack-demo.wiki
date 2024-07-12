# Design Document
__A design document by Shane Bell, Sombra, and Grizelle__
_Last Updated: 2023/08/14_

## Overview
**Design Document** is a document to describe the size and shape of a project, before you start building the document.  It is also a roadmap for your project, helping guide you to a completed project.

### Context
There are at least 4 modes of failure for large projects that a **Design Document** can help you with:

> **The Project** is too big, how do we even figure out where to start!

This failure mode isn't really a failure of the project, it's a failure to launch.  A **Design Document** makes you think about your project before embarking on it, and as such: it can help you break a project down into bite-sized chunks.  These chunks can be turned into stories, and can be tossed onto your Kanban boards.  Because your project isn't some gigantic monolith, you have places that you can sink your teeth into, and places where you can make tangible progress.

> **The Project** is really cool, but I can't really explain what we want it to do.  It just is **The Elevator Pitch For The Project**.

This failure mode is when you have unclear objectives, or you haven't set any real objectives.  A **Design Document** can help you avoid this by making you set objectives ahead of time.

> I thought of __X__ thing that would make **The Project** really good!  Let's add it to **The Project**!  What do you mean **The Project** is taking too long?

A design document can be used to contain the scale of a project, and help prevent *scope creep*.  Scope creep is when a project keeps on growing in scale or complexity.

> This one *really* cool feature or **The Project** has some requirements that we never considered, and now the scope of the project is larger than we thought it would be!

This is different from scope creep in that you aren't adding things to your project, your project was just larger than you thought it was.  A **Design Document** can help out by helping you understand the shape of your project and the phases that your project will need to go through to actually build it.

## Goals

The goals of **Design Document** are as follows:
- Describe the reason your users want to use a **Design Document**
- Describe how you will quantify success
- **Design Document** will be successful if:
  - **Design Document** shows its readers the overall shape of a design document.
  - It will do this by example, showing all the sections of a design document, and what a design document can look like.
- **Design Document** will change if the project has to change.  This can happen for a number of reasons, including but not limited to:
  - The needs of the users change.
  - The capabilities of the development team change. [^1]
- Be a living document.  When you embark on a project, you will often find new requirements or new challenges that you didn't forsee.  This document should ~~never~~  ~~sometimes~~ change to reflect the reality of the project. [^2]
- Contain wireframes or sketches of the project, because words are imperfect:

![This will be replaced with a wireframe that looks like this document leter.](https://placekitten.com/210/296) ![This will be replaced with a wireframe that looks like this document leter.](https://placekitten.com/210/297) ![This will be replaced with a wireframe that looks like this document leter.](https://placekitten.com/210/298)

**Design Document** will not:
- Be treated as a reason not to change the project.
  - e.g.: `We can't do this, it isn't in the design document` is a terrible reason to not do something that is needed for the project to succeed.
- Be the project.
  - Your project will not be a 1-1 

[^1]: This was added after Sombra had a vet appointment with a several-day recovery period, where Shane had to check up on her periodically to make sure she wasn't scratching at the surgical glue, and that Grizelle wasn't roughhousing too much.

[^2]: Be careful about this, because a **Design Document*  is not the project.  The maintenance of it should never be more important than the project.

## Milestones

### Start Date: 2023/08/11
### Milestone 1;
  - `Design Document.md` started.
  - ~~*Expected: 2023/08/11*~~ `[Update 2023/08/11]` *Completed: 2023/08/11*
### Milestone 2:
  - `Overview` and `Context` sections written, with placeholder images for the wireframes.
  - ~~*Expected: 2023/08/11*~~ `[Update 2023/08/11]` *Completed: 2023/08/11*
### Milestone 3:
  - `Milestones` section written.
  - *Expected: 2023/08/11*
### Milestone 4:
  - `Existing Solution` and `Proposed Solution` sections written.
  - *Expected: 2023/08/11*
### Milestone 5:
  - `Open Questions` section written.
  - *Expected: 2023/08/11*
### Milestone 6:
  - Replace wireframe placeholders with wireframes of **Design Document**.
  - *Expected: 2023/08/11*  ~~*End Date: 2023/08/14*~~
### End Date: 2023/08/12 ~~*End Date: 2023/08/14*~~ [^Update-01]

[^Update-01]: `[Updated: 2023/08/11] Decided to not spend several days making wireframes.`
    
    `[Updated: 2023/10/14] Fixing a typo, ignore the fact that I am past the deadline.`

## Existing Solution

A Team starts a project without a **Design Document** or similar guiding plan, and starts making what looks like progress in a ton of directions.  Eventually one of the following happens:

- The due date shows up, and your team isn't done.
- You realize that there's a technical challenge that could have been solved by having a plan before embarking on the project. [^3]
- You realize that your project doesn't actually solve the problems that you set out to solve.

[^3]: e.g.: That one class where Shane started showing how to add data to your database *and* write a command for Flask, and didn't do the prework of planning things out.  He ended up in neverending loop hell instead of making the decision at the beginning of the example to restructure the data to make things easier.

## Proposed Solution

*The Team* starts out their project by writing a **Design Document** for *The Project*.  In the process of writing this document,they gain a more concrete understanding of *The Project* and the challenges that they will encounter in their time working on *The Project*.

As the project continues, *The Team* refers back to the **Design Document** to help guide them through their project, making it easy to keep the goal in sight and keep track of their progress through *The Project*.

When the deadline comes, *The Team* has completed *The Project*.  It might not look exactly like *The Project* that was described in their **Design Document** when they set out, but it will be a completed project that meets the needs of their users.

## Open Questions

- When you start writing a **Design Document**, you don't know everything about your project.
- This section is here to cover it, and it is really hard to write that in question form.
- So please imagine that this is as cleverly written as the rest of this document.
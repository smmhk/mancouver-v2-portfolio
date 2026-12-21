# 🎾 Mancouver V2

**From “Who’s free on Saturday?” to four players, one court, and a confirmed time.**

A community tennis app for recreational players in Vancouver, BC. Built by [Mandy Shin](https://github.com/smmhk).

**In development** · Integrated preview tested with sample data · Closed beta planned · December 21, 2026

[Player experience](#how-a-game-comes-together) · [Engineering](#engineering-decisions) · [Verification](#what-ive-verified) · [Beta plan](#what-ill-test-with-players)

## Why I’m building it

I play tennis in Vancouver. When someone asks about a weekend game in a group chat, it’s easy to lose track of who’s interested, who’s committed, and whether there’s still room. For someone new to the group, asking “Can I join?” can feel like the hardest part.

I’m building Mancouver so players can see where they fit in and make plans without having to start a conversation with the entire group.

## How a game comes together

Imagine you have Saturday morning free and want to play doubles.

| Step | What you do | What the group sees |
| --- | --- | --- |
| Find players | Check **Who’s Free?** and propose a game. | A tentative plan that others can respond to. |
| Make a plan | Tap **I’m down** and vote on a time and court. | Who’s interested while the details are still open. |
| Confirm | The organizer confirms the session. | The agreed time, court, and remaining spots. |
| Fill a spot | Join a confirmed game with room for one more. | An updated roster. A full session can use a waitlist. |
| Play again | Choose **Run It Back** after the game. | A new invitation for another round. |

### One phrase, two different commitments

In the preview, **I’m down** expresses interest during planning. On a confirmed session with an open spot, it takes a seat. I added visible guidance and distinct screen reader descriptions so players know what will happen before they tap.

That distinction is a question for the beta. If players still hesitate, I’ll try separate labels and compare how often they can join without help.

## Engineering decisions

I own the product design, implementation, and testing. The web app uses **Next.js, React, and TypeScript**, with **Supabase Auth and PostgreSQL** for identity and data. I use **Node.js tests and Playwright** to check business rules and browser interactions.

| Design problem | How I approached it |
| --- | --- |
| Two players try to take the last spot | I tested simultaneous requests using separate database connections to check that a session stays within capacity. |
| A private game has an open spot | The visibility rule also applies to maps, inbox items, and seat counts. I’m verifying those boundaries as database integration progresses. |
| A player loses work when a save fails | I added draft recovery checks to the preview so a failed Lounge post can be edited and retried. |

### How I work with AI

I use AI coding assistants to draft changes, generate test cases, and review implementations independently. I decide how the product should behave and check the results against those decisions.

One review uncovered a risk of losing a draft when someone navigated away while planning a meetup. I added a navigation guard and checked the revised preview through automated regression tests. A separate question remains for live integration. If the server saves a post but the browser misses the confirmation, can the player retry without creating a duplicate?

## What I’ve verified

The December integrated preview runs on **sample data**. The following results come from the Windows validation of that build.

| Check | Result |
| --- | --- |
| Node.js automated tests | **683 / 683** passed |
| Selected Playwright scenarios | **55 / 55** passed across two runs, including one retest |
| Source files compared after merging | **147 / 147** matched the tested package |

Development database integration is underway. Testing with local players and a public release are still ahead. The figures above describe software checks. I haven’t measured adoption or retention yet.

## What I’ll test with players

I plan to invite a small group of Vancouver players to organize real games. I’ll start by giving them a goal and watching where they get stuck before offering help.

- **Clarity** — Can a first-time player tell whether they’ve expressed interest or secured a spot?
- **Coordination** — Can a group agree on a time and court without moving back to the group chat?
- **Repeat use** — Does someone return to organize the next game without a reminder from me?

| Target window | Milestone |
| --- | --- |
| December 2026 | Finish the first beta build and check the core flow against the development database. |
| January–February 2027 | Run a closed beta, observe real games, and simplify the steps that cause confusion. |
| March 2027 | Aim for a wider Vancouver launch if players can organize games independently and the core checks pass. |

---

This repository documents the product and engineering work. The V2 application source is maintained separately in a private repository.

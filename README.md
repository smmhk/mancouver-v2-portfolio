# 🎾 Mancouver V2

**A tennis app for Vancouver players who want to turn “Who’s free on Saturday?” into a game.**

Built by [Mandy Shin](https://github.com/smmhk) · Product design, full-stack development, and testing  
**Pre-beta** · December 21, 2026

> **Where the development happens**  
> I build Mancouver V2 in a separate private GitHub repository. That’s where I maintain the application code, database migrations, automated tests, and pull request history.  
>
> This public portfolio documents the project. The commits you see here reflect updates to this write-up. You can follow a game from invitation to confirmed lineup, explore three engineering decisions, and review my latest preview test results.

**Working today** · Players can plan and join games in an integrated preview using sample data.  
**In progress** · Connecting the core flows to the development database and checking access for different club roles.  
**Next** · Invite local players to organize a game without my help.

[Player experience](#how-a-game-comes-together) · [Development notes](#development-notes) · [Test results](#preview-test-results) · [Beta plan](#what-ill-test-with-players)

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

## Development notes

I use **Next.js, React, and TypeScript** for the web app, **Supabase Auth and PostgreSQL** for identity and data, and **Node.js and Playwright** for automated checks.

### 1. Does “I’m down” reserve a spot?

During planning, tapping **I’m down** signals interest. In a confirmed game, the same tap takes an available spot. That’s a meaningful difference for someone who’s still figuring out their weekend.

I kept the conversational label and added a short explanation beside the action, with distinct descriptions for screen readers. During the beta, I’ll ask players what they expect to happen before they tap. If they hesitate, I’ll try separate labels.

### 2. What happens when two people want the last spot?

A doubles game has three players. Two more see the open spot and try to join at once. Both screens can be up to date when the players tap.

I tested competing requests through separate database connections. I checked that only one player could claim the fourth spot. I also treat visibility as a separate decision. An open spot in an invite-only game should stay hidden from anyone outside the invitation list, including on maps and in availability counts.

### 3. Can a player get a draft back?

During review, I found two ways players could lose work. A Lounge post could fail to save, and a player planning a meetup could navigate away mid-draft. I updated the preview to keep the post available for editing after a failed save and added a navigation warning for unfinished meetup drafts.

One case is still open for database integration. If the server saves a post but the browser misses the confirmation, how can a player retry without posting twice?

### How I use AI

I use AI coding assistants to draft changes, propose edge cases, and review implementations independently. I define the expected behavior and decide which changes to accept. For the draft fixes, I used regression tests to check the revised preview and compared the merged files with the build I tested on Windows.

## Preview test results

I merged the integrated club preview into the private development repository in December 2026. These results cover that **sample-data build**.

| Check | Result | What I checked |
| --- | --- | --- |
| Node.js tests | **683 / 683 passed** | Automated checks for application behavior |
| Selected Playwright scenarios | **55 / 55 passed** | Browser interactions across two runs, including one retest |
| Post-merge comparison | **147 / 147 matched** | Source files on the private repository’s main branch matched the Windows test package |

These are results from my development runs. The test suite and logs stay in the private repository. End-to-end validation with the development database and usability testing with local players are the next milestones.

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

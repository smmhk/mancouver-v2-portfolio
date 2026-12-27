<a id="top"></a>

![Baekseol leaps for a tennis ball on a Vancouver court framed by mountains and maple leaves.](assets/mancouver_official_signature.webp)

# 🎾 Mancouver V2

**Less Coordination. More Connection. More Tennis.**

Three friends are free on Saturday morning. Who can join them for doubles? I’m building Mancouver to help Vancouver tennis players work that out without scrolling back through a group chat.

📍 Vancouver, BC · Pre-beta · Updated December 26, 2026  
**Designed by Me, Built with AI.** — [Mandy Shin](https://github.com/smmhk)

> **🎾 [Try the public demo](https://mancouver-v2-demo.vercel.app/)** · No sign-up needed  
> Try planning a game or joining a doubles match. The demo uses fictional players and simulated replies. No invitations go to real people.

**What’s new in development** · I tested what happens when a host leaves, someone brings guests, or a private game has an open seat. In the latest isolated Windows run, all eight test accounts saw the same data after a restart as they had before it, with different views for different permissions. [See how I checked this](#engineering).

This public repository documents my product decisions and engineering work. The demo shows selected flows. I keep the application source, database migrations, and test logs in a private development repository.

[Why V2](#v1-lessons) · [Game walkthrough](#saturday) · [Engineering](#engineering) · [AI-assisted development](#ai-development) · [Test results](#tests) · [Next steps](#beta)

## 👋 Why I built it

I play tennis in Vancouver. If you’ve ever scrolled back through a group chat to figure out whether “sounds good!” meant *maybe* or *count me in*, you know the problem.

For someone new to the group, even asking “Is there room for me?” can feel awkward. I want players to see an open spot and feel welcome to take it.

<a id="v1-lessons"></a>

## 🎾 What I Learned from V1

I built V1 because I thought a shared place to post tennis sessions would make it easier for friends to play together.

After about six months of using it with friends, I noticed a pattern. We’d figure out who could play, pick a time, and agree on a court in our group chat. Only then would we post the game in Mancouver and hope someone else would join.

My friends seemed to use the app less often than I’d expected. By the time we opened it, we’d already done most of the work.

> **The biggest lesson I learned**  
> Making it easier to share a plan doesn’t necessarily make it easier to make one.

### 🔄 From V1 to V2

I’m building V2 around an earlier moment in the conversation — *“I’m free Saturday morning. Who’s in?”*

| | V1 | V2 design |
| --- | --- | --- |
| **Starting point** | A game we’d already planned | A time someone’s free to play |
| **Finding players** | Post a game and wait for others to join | Check **Who’s Free?** and suggest a game |
| **Coordination** | Settle on a time and court in a group chat | Discuss options and vote in the app |
| **Joining** | Take a spot in a posted game | Express interest first, then claim a spot once the game is confirmed |
| **Getting involved** | Check for open spots | Start a plan or help shape one |
| **Product focus** | Sharing plans | Making plans together |

<a id="saturday"></a>

## ☀️ A Saturday doubles game

| What happens | What the app needs to keep straight |
| --- | --- |
| **Who’s Free?** Two people have Saturday morning in common. | Show the overlap while keeping the rest of each schedule private. |
| **I’m down.** A friend is interested. | A reply helps the group plan. A vote alone doesn’t reserve a seat. |
| **The organizer confirms.** The group agrees on a court and time. | Count players and guests against capacity. Confirming a game in Mancouver doesn’t book a court. |
| **Someone drops out.** Another player wants the spot. | Check the waitlist and who can see the game before offering the seat. |
| **Run It Back.** The group wants to play again. | Start a fresh invitation so everyone can decide again. |

<a id="engineering"></a>

## 🛠️ Under the hood

![System overview. The Next.js, React and TypeScript app uses sample data in the preview. Supabase Auth and PostgreSQL integration is in progress.](assets/architecture.svg)

### 🎾 Two players tap at once. Who gets the last spot?

Both players can see an open spot at the same time. In an isolated PostgreSQL test, two connections competed for the last spot. Only one request got it. The check that matters is the final roster — four players, with no duplicate seats.

### 🔒 Can a club owner see a private match?

I separated the person who manages the club from the person who hosts a game. A club owner can review membership applications. That alone shouldn’t let them read a private match.

In one test, the club owner, an uninvited player, an applicant and a suspended member each requested the same private game. Each request returned HTTP 404, so the response status didn’t reveal that the game existed. I also tested a handoff between hosts, guest responsibility, and what a newly invited player could read in chat.

### 🔁 Does everyone see the right data after a restart?

I used Playwright to open eight browser contexts against a Node.js test service and a disposable PostgreSQL database. The service checked permissions and filtered fields for each player. PostgreSQL enforced row-level security on ten tables in the isolated test schema.

After restarting the service and browser, I compared each account’s view with its own earlier snapshot. All eight matched. The test also rejected stale writes and an old session after a membership change. This scenario serialized writes. The separate last-seat test above covered competing requests.

### 🌧️ What if the forecast changes?

A simulated Vancouver clock let me test the rain rule an hour before play. I checked forecasts on either side of the 80% threshold and included indoor games and outdated forecasts. In the four-game example, two games were cancelled and two stayed on. The test used synthetic forecasts and simulated notification delivery.

<a id="ai-development"></a>

## 🤖 AI-Enabled Development

With V2, I made AI part of the development process from the first design question through the final review. I set the product rules, decide what counts as evidence, and approve each merge.

| Stage | How we work |
| --- | --- |
| Product design | I define the player experience. I ask ChatGPT to challenge assumptions, like who should see an open spot in a private game. |
| Implementation | Codex turns an approved flow into UI, server code, and tests. Database changes require a separate decision. |
| Independent review | I ask a separate AI reviewer to look for ways the implementation could break, then check the findings against code or a reproducible example. |
| Automated testing | I run the Windows checks. Node.js tests cover business rules, Playwright exercises player interactions, and isolated PostgreSQL tests cover competing requests. |
| Approval | I review failures and retests before accepting a change. Connecting the app to a live environment requires separate approval. |
| Learning | I explain key decisions and failure modes in my own words, then check my explanation against the implementation. |
| Measuring impact | I track what was automated, which defects review caught, and how we verified each fix. I haven’t measured time savings yet. |

### Case study · A disappearing draft after 681 passing tests

**The problem.** Imagine typing “Anyone up for doubles?” in the Tennis Lounge. Another player posts first. Your note is now based on an older version of the discussion, so the app rejects it. In the AI-assisted preview, the form cleared your text before it knew whether the save had succeeded.

**How we found it.** All 681 Node.js tests and 43 selected browser scenarios had passed in R5.1. An independent AI reviewer reproduced the rejected write in the test model. Reading the UI code revealed why the player could lose the draft. We held the merge.

**What changed.** In R5.2, the editor keeps the draft available to the same authorized player after a rejected save. The player can review the text and retry against the latest discussion. Losing access clears the view.

**How we verified it.** The reviewer repeated the conflict in the sample-data preview. The outdated write was rejected, the draft survived, and a manual retry created exactly one post. After I approved the merge, a comparison confirmed that all 147 source files matched the tested Windows package.

**A second failure mode.** A save can succeed even when the browser misses the response. I added an isolated test that uses the original request ID to check whether the server recorded the write. I still need to verify retry behaviour with the connected app.

<a id="tests"></a>

## 🧪 What I verified

| Scope | Evidence | Limit |
| --- | --- | --- |
| Earlier sample-data preview (R5.2) | 683 Node.js tests, 55 selected browser scenarios and 147 matching source files | One mobile check timed out and passed on retry with unchanged code. I accepted this revision on automated evidence. |
| December 26 isolated Windows run | Eight account views matched after restart. Access checks and database rollbacks passed. | Synthetic accounts, a temporary database and simulated delivery. No external messages were sent. |
| Usability testing | A test-only tool records clicks, focused time and whether the proposal button appeared on screen. | I still need to observe real players using the app. |

<a id="beta"></a>

## 🌱 What’s next

I’m working toward an English demo covering 41 product scenarios. I’m checking the connected development app separately, including sign-in, club permissions and the full path from a member’s proposal to a confirmed game. A closed beta with local players will follow once those checks and a hands-on review are complete. V2 starts fresh, with no automatic transfer of V1 accounts or activity.

### 💬 Three questions for my first players

- **Before the game** — Can you tell if you’ve actually got a spot?
- **While planning** — Can your group settle on a time and court without switching back to chat?
- **After the game** — Would you come back to organize the next one?

The moment I’m looking forward to most is seeing someone start the next game without a reminder from me. 🐶

[↑ Back to the top](#top)

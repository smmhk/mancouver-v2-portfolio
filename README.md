<a id="top"></a>

![Baekseol leaps for a tennis ball on a Vancouver court framed by mountains and maple leaves.](assets/mancouver_official_signature.webp)

# 🎾 Mancouver V2

**Less Coordination. More Connection. More Tennis.**

A tennis club app for Vancouver friends. It starts with a familiar question: *“Who’s free on Saturday?”*

📍 Vancouver, BC · 🌱 Pre-beta · 🗓️ December 21, 2026  
**Designed by Me, Built with AI.** — [Mandy Shin](https://github.com/smmhk)

> **🎾 [Try the live demo](https://mancouver-v2-demo.vercel.app/)** · No sign-up needed  
> Play as Sam in a fictional Vancouver tennis club. Choose **Plan a game** to invite friends and vote on a time and court, or **Join a game** to take the last spot in doubles.
>
> The demo uses **synthetic data** and simulated replies. It runs entirely in your browser, separate from the development database. No invitations are sent. Refresh the page to start over.

> **🔐 About this repository**  
> This portfolio walks through the product and the engineering decisions behind it. I keep the app code, migrations, pull requests, and test logs in a separate private repository.

[🔄 V1 to V2](#v1-lessons) · [🤖 AI-enabled development](#ai-development) · [🎾 Game walkthrough](#saturday) · [🛠️ Under the hood](#engineering) · [🧪 Test results](#tests) · [🌱 Beta plans](#beta)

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

| | V1 | V2 preview |
| --- | --- | --- |
| **Starting point** | A game we’d already planned | A time someone’s free to play |
| **Finding players** | Post a game and wait for others to join | Check **Who’s Free?** and suggest a game |
| **Coordination** | Settle on a time and court in a group chat | Discuss options and vote in the app |
| **Joining** | Take a spot in a posted game | Express interest first, then claim a spot once the game is confirmed |
| **Getting involved** | Check for open spots | Start a plan or help shape one |
| **Product focus** | Sharing plans | Making plans together |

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

> **One case is still open.** What if the save succeeds but the browser never receives the confirmation? A manual retry could post the same note twice. Before live integration, I want to verify that the server can recognize a repeat submission.

[See the R5.2 test results](#tests)

<a id="saturday"></a>

## ☀️ A Saturday doubles game

Three friends want to play doubles. You’re free Saturday morning. Here’s how you become the fourth player in the **sample-data preview**.

| | Your Saturday | What changes |
| --- | --- | --- |
| 🔍 | **Who’s Free?** | Check who’s free and find a time that works. |
| 🙋 | **I’m down** | Signal interest while the group votes on a time and court. |
| 📍 | **Game confirmed** | The organizer confirms the time and court. You see three players and one open spot. |
| 🎟️ | **One spot left** | Tap **I’m down** to claim the fourth spot. If someone beats you to it, join the waitlist. |
| 🔁 | **Run It Back** | Invite the group to play again. |

> 🐾 **A tiny button with a big job**  
> “I’m down” means *I’m interested* during planning and *save me a spot* once a game is confirmed. The preview includes a short hint and a different screen reader description for each state. In the beta, I’ll ask players what they expect **before** they tap.

<a id="engineering"></a>

## 🛠️ Under the hood

![System overview. The Next.js, React and TypeScript app uses sample data in the preview. Supabase Auth and PostgreSQL integration is in progress.](assets/architecture.svg)

### 🎾 Two players tap at once. Who gets the last spot?

Both players can see an open spot at the same time. In an isolated PostgreSQL test, two connections competed for the last spot. Only one request got it. The check that matters is the final roster — four players, with no duplicate bookings.

### 🔒 What if the game is invite-only?

A player drops out of an invite-only game. The other three can still play, and only the host can invite a replacement. Even a seat count could give the game away. My next privacy check is to verify that an uninvited member gets no trace of the game in map results, inbox items, or counts returned by the server.

<a id="tests"></a>

## 🧪 Preview test results

| 🟢 Node.js | 🟢 Playwright | 🟢 Post-merge check |
| :---: | :---: | :---: |
| **683 / 683** | **55 / 55** | **147 / 147** |
| Automated tests passed | Selected browser scenarios passed | Source files matched |

These results cover the December 2026 **Windows preview with sample data**. The first browser run passed 54 scenarios. A mobile navigation check timed out, then passed on unchanged code. The cause of the timeout is still unknown. All 147 files on the private main branch matched the tested package. I accepted this revision on automated evidence and skipped a separate hands-on walkthrough for it.

**Development integration** — A Windows connection check reached the database server over TLS. That check stopped before login. End-to-end sign-in, club permissions, and hands-on testing with the connected app are still open.

<a id="beta"></a>

## 🌱 From preview to first serve

| Stage | Milestone | Progress |
| --- | --- | --- |
| 🎾 V1 | Built the original app. V2 starts fresh, with no automatic transfer of member accounts or activity. | ✅ Complete |
| 🧩 V2 preview | Brought planning, invitations, and session management together with sample data. | ✅ Tested |
| 🎮 Public demo | Try the planning, invitation, and waitlist flows with synthetic data. | [🟢 Live](https://mancouver-v2-demo.vercel.app/) |
| 🔧 Development database | Connect the core flows and check permissions across club roles. | 🟡 In progress |
| 👥 Closed beta | Invite a small group of local players to organize real games. | 🗓️ Jan–Feb 2027 target |
| 🌷 Wider launch | Open up to more Vancouver players if the core checks pass and groups can organize games independently. | 🗓️ Mar 2027 target |

### 💬 Three questions for my first players

- **Before the game** — Can you tell if you’ve actually got a spot?
- **While planning** — Can your group settle on a time and court without switching back to chat?
- **After the game** — Would you come back to organize the next one?

The moment I’m looking forward to most is seeing someone start the next game without a reminder from me. 🐶

[↑ Back to the top](#top)

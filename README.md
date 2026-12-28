<a id="top"></a>

![Baekseol leaps for a tennis ball on a Vancouver court framed by mountains and maple leaves.](assets/mancouver_official_signature.webp)

# 🎾 Mancouver V2

**Less Coordination. More Connection. More Tennis.**

Three friends are free on Monday evening. Who can join them for doubles? I’m building Mancouver to help Vancouver tennis players work that out without scrolling back through a group chat.

📍 Vancouver, BC · Pre-beta · Updated December 28, 2026  
**Designed by Me, Built with AI.** — [Mandy Shin](https://github.com/smmhk)

> **🎾 [Try the public demo](https://mancouver-v2-demo.vercel.app/)** · No sign-up needed  
> Start with **Who’s Free?**, suggest a time, and see a confirmed match turn into a game ticket. The players and replies are fictional. No real invitations are sent.

I’ve selected **12 interactive features and 12 read-only examples** for this public demo. It runs in your browser without a live database. For a closer look at additional workflows and the design decisions behind them, you can request a **walkthrough of the private demo**. I review requests individually and can arrange a screen share.

This public repository documents my product decisions and engineering work. I keep the application source, database migrations, and test logs in a private development repository.

[Why V2](#v1-lessons) · [Try a game](#saturday) · [Engineering](#engineering) · [AI-assisted development](#ai-development) · [Test results](#tests) · [Next steps](#beta)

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

In V1, the first step was to post a game. In V2, a player can start with something as simple as “I’m free on Monday. Who’s in?”

<a id="saturday"></a>

## 🎾 Try a game in the public demo

| Step | What to try | What you’ll see |
| --- | --- | --- |
| 1 | Open **Weekly hours**, pick a duration, and select **Save hours**. | Your saved availability in Vancouver time. |
| 2 | Return to **Home** and choose **Who’s Free?** | A sample match at Clark Park. The demo uses a fixed time so you can try it with any saved schedule. |
| 3 | Select **Suggest this time** → **I’m down** → **Confirm game**. | A confirmed match in **My Upcoming**. |
| 4 | Open **View ticket** and select **Run It Back**. | A match ticket and a proposal to play again. |

Curious about the rest of the club? Try **Count me in** in the **Lounge**. Open **Explore** for read-only examples such as a chat message, a vote result, and a weather update. Select **Reset demo** to start over.

<a id="engineering"></a>

## 🛠️ Under the hood

The public demo is a standalone HTML file. The diagram below shows the application I’m developing separately. The engineering tests in this section ran in isolated environments.

![Development architecture showing the Next.js, React and TypeScript app, a sample-data preview, and Supabase Auth and PostgreSQL integration in progress.](assets/architecture.svg)

### What happens when two people tap at once?

In an isolated PostgreSQL test, two connections competed for the last available spot. Only one request succeeded. I checked the final roster to confirm there were no duplicate entries.

### Does each player see the right data after a restart?

I used Playwright to open eight browser contexts against a Node.js test service and a disposable PostgreSQL database. I compared each account’s view with its own saved snapshot after restarting the service and browser. All eight matched.

The test also covered row-level security and rejected stale updates. This scenario processed writes one at a time, so I tested concurrent requests separately.

### How do you test a decision that depends on changing data?

I used a simulated clock and synthetic forecasts to test boundary values and stale inputs. I checked the outcomes using simulated notification delivery.

<a id="ai-development"></a>

## 🤖 AI-Enabled Development

With V2, I made AI part of the development process from the first design question through the final review. I set the product rules, decide what counts as evidence, and approve each merge.

| Stage | How we work |
| --- | --- |
| Product design | I decide what a player should be able to do and ask ChatGPT to challenge my assumptions with edge cases. |
| Implementation | Codex turns an approved flow into UI, server code, and tests. Database changes require a separate decision. |
| Independent review | I ask a separate AI reviewer to look for ways the implementation could break, then check the findings against code or a reproducible example. |
| Automated testing | I run the Windows checks. Node.js tests cover business rules, Playwright exercises player interactions, and isolated PostgreSQL tests cover competing requests. |
| Approval | I review failures and retests before accepting a change. Connecting the app to a live environment requires separate approval. |
| Learning | I explain key decisions and failure modes in my own words, then check my explanation against the implementation. |
| Measuring impact | I track what was automated, which defects review caught, and how we verified each fix. I haven’t measured time savings yet. |

### Case study · A disappearing draft after 681 passing tests

**The problem.** In a development preview, a player could write a message, press Save, and lose the text if the server rejected an outdated edit. The editor cleared the text before the save succeeded.

**How we found it.** All 681 Node.js tests and 43 selected browser scenarios had passed in R5.1. An independent AI reviewer reproduced the rejected write in the test model. Reading the UI code revealed why the player could lose the draft.

**What changed.** I held the merge while we updated the editor to preserve the draft after a rejected save.

**How we verified it.** A separate reviewer reproduced the same conflict. The draft survived, and a manual retry created exactly one post. After I approved the merge, we confirmed that all 147 source files matched the tested Windows package.

**A second failure mode.** A save can succeed even when the browser misses the response. I added an isolated test that uses the original request ID to check whether the server recorded the write. I still need to verify retry behaviour with the connected app.

<a id="tests"></a>

## 🧪 What I verified

| Scope | Evidence | Limit |
| --- | --- | --- |
| [Public demo](https://mancouver-v2-demo.vercel.app/) · Dec 28 | **102/102 Playwright checks passed** in Edge on Windows, 51 on desktop and 51 with mobile emulation. All six page loads matched the approved HTML by SHA-256. | Anonymous sessions with fictional data. |
| iPhone Safari · Dec 28 | I completed **8/8 acceptance scenarios** on a physical iPhone, including time selection, match confirmation, and reset. | My own usability review. Testing with local players is still ahead. |
| Release checks · Dec 28 | The public URL stayed the same. Anonymous requests to protected deployments reached Vercel sign-in. | External account approval and revocation remain untested. |
| Earlier development preview | 683 Node.js tests, 55 selected browser scenarios, and 147 matching source files. | One mobile check timed out and passed on retry with unchanged code. |
| Isolated Windows run · Dec 26 | Eight account views matched after restart. Access checks and database rollbacks passed. | Synthetic accounts, a temporary database, and simulated delivery. |

<a id="beta"></a>

## 🌱 What’s next

Before a closed beta, I’ll verify the end-to-end experience in the connected development app. Then I want to watch local players try it and see where they hesitate.

### 💬 Three questions for my first players

- **Before the game** — Can you tell when your match is confirmed?
- **While planning** — Where do you still feel the need to switch back to group chat?
- **After the game** — Would you come back to organize the next one?

The moment I’m looking forward to most is seeing someone start the next game without a reminder from me. 🐶

[↑ Back to the top](#top)

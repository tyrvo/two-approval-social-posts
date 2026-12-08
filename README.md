# Two approvals before a social post goes out

A recipe for a small publisher that posts to Facebook and Instagram only when two different people have said yes, with an off switch and a failure alert.

This is not an app. There is no code in this repository. It is the idea, the logic, a list of safety rules, and a prompt you paste into your AI assistant so it helps you build your own version for your own setup.

## The problem

You post for someone else (a client, a boss, a partner), and their posts need an okay first. Approvals live in chat messages. Scheduling lives in your head. One tired evening a draft that was never approved goes out on their main account.

## The idea: two flags

Every post carries two flags:

1. **Approved**: the owner of the account said yes.
2. **Scheduled**: you, the operator, said "this one goes out at this time".

The publisher posts only when both flags are set. No approval, no post. That is true **by design**: the publisher is written to check both flags. It is not tamper-proof, and anyone who can edit your files or your list can still change a flag. Treat it as a good habit built into the tool, not as a lock.

## How the tool works

1. **Draft.** Posts live as drafts in a list you control (a spreadsheet export, a folder of text files, a small database). Each draft has text, an image if needed, a planned time, and the two flags, both off.
2. **Approve.** The account owner reviews each draft and sets flag one.
3. **Schedule.** You set flag two and the planned time.
4. **Publish.** At the planned time the publisher checks both flags, then posts through the platform's official API.
5. **Log and alert.** One log line per attempt. If a post fails, you get an alert in a place you really read (a chat app, an e-mail).
6. **Off switch.** Before every post the publisher looks for one file, the pause file. If it exists, nothing posts. You create the file to stop everything, and delete it to resume.

## Rules it must never break

- Both flags, every time. A missing flag means skip and log.
- Official APIs only. Do not drive the website with a browser bot. Automating a client's main account that way risks a ban.
- Check the pause file before every post, not only at start-up.
- Never post the same item twice. Record what was posted and check it first.
- Stop on anything unexpected, log it, and alert you. Do not guess.
- Keep secrets (tokens, app keys) in a local file that is never shared, never committed, and never pasted into a chat.
- Keep a log of every attempt, successful or not.

## What you need

- A Facebook Page and an Instagram professional account connected to it, for the account you post for, with the owner's permission.
- Access to Meta's official APIs for those accounts. The setup (an app, permissions, tokens, sometimes a review) changes over time, so read Meta's current developer documentation and its platform terms before you build anything.
- A place to keep drafts and flags.
- A computer that can run a small script on a schedule.
- An AI assistant to help you build it.

## The prompt

Paste this into your AI assistant. It should ask you questions first. Answer honestly, including "I don't know".

````text
You are helping me build a small personal tool that publishes social media posts for an account I manage, but only when two approvals exist. It posts to Facebook and Instagram through their official APIs.

Work in this order and do not skip ahead.

STEP 1 - Questions first. Ask me, a few at a time, in plain language: who approves posts and how they tell me today; where my drafts live; which platforms and account types I post to; how many posts per week; which computer can run a schedule; how comfortable I am with a terminal and code, from 1 to 5. Summarise my answers and ask me to confirm.

STEP 2 - Plan. Propose a short plan in plain English: the files you will create, the two flags (approved by the account owner, scheduled by me), and what the tool does when something is wrong. Ask me to approve it. Explain any term you use.

STEP 3 - Platform access. Walk me through getting official API access one small step at a time. Tell me to check the platform's current developer documentation and terms, because they change. Never ask me to paste a token or key into this chat. Store secrets only in a local file that is never committed, and never print them in logs.

STEP 4 - Build in small pieces and wait for me between pieces: (a) read drafts and flags, (b) the publish check, (c) the official API call, (d) log and alert. Build these rules in from the start:
- A post goes out only if approved is set AND scheduled is set AND the planned time has come. Otherwise skip and log.
- Before every post, check for a pause file. If it exists, post nothing.
- Never post the same item twice. Keep a local record and check it first.
- Dry-run is the default: it only prints what it would post. Real posting needs an explicit switch.
- Stop on anything unexpected, log it, and send me an alert. Do not guess. Use a small, limited number of retries.
- One log line per attempt: time, item, result.
- Official APIs only. No browser automation.

STEP 5 - Tests with fake data only: both flags set, only one flag set, neither, pause file present, already posted, API error. Run them and show me the results. Then a dry run on my real drafts. Do not enable real posting until I say so.

STEP 6 - First real post. One item that I choose, ideally on a test account. Show me how to check it on the platform. Only then widen.

Throughout: explain in plain language, do not add features I did not ask for, say when you are unsure about a platform detail instead of guessing, and remind me that I am responsible for the accounts I post to.
````

## What a human must still check

- That the approval is a real yes from the owner, not an assumption.
- The pause file works: create it, and confirm that nothing posts.
- Each post on the platform after the first real run: text, image, time.
- The failure alert reaches you: break something on purpose in a test.
- The platform's current API rules and terms, before every big change.

## Limits and honesty

- Two flags are a design choice, not security.
- Platform APIs, permissions and review steps change. Check the official docs.
- A post that went out cannot be un-seen, even if you delete it.
- I am not affiliated with Facebook, Instagram or Meta. You are responsible for your accounts and the accounts you manage.

## Questions

DM @tyrvo.tools on Instagram.

Licence: CC BY 4.0 (see LICENSE).

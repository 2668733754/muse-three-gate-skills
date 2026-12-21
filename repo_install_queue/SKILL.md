---
name: repo_install_queue
description: Install and Deploy Queued Repositories：链接/仓库逐个深读安检、去重、自写适配吸收，一次走完不拆轮次问。Use for 看看这个、安检、深读、吸收、为什么不装、为什么不整装、管理器坏了、装技能、技能清单帖。
---

# Install and Deploy Queued Repositories

## Triage the whole source and label the evidence

- Treat a dropped link as the order itself, whether it arrives alone or with "看看", "看看这个" or a reply pointing at it, and run the whole pipeline in one go. A candidate skill or tool link dropped in a collecting context authorizes the security check, the comparison against what is already installed, the deep read and absorbing the method increment into the matching existing skill. The first reply is a stage report that the work has started, and no stage ends in an offer such as "要我安检吗？", "要深读吗？" or "增量吸收吗？", because each of those round trips repeated through whole days, closed every time by the user answering "安检", "深读" and then "吸收". Stop for a decision only at a real gate, meaning installing an upstream body, paying, logging in, or an excluded category. A link dropped with a plain question such as "看看这个是什么" gets a plain-words explanation of what it is first, and the pipeline follows only when it names a candidate skill or tool.

- Include the unchecked remainder automatically when part of a list was checked before. Report the already checked items from their prior reports and start on the rest in the same turn. Never ask whether to check the remainder, and never narrow the scope with a one item or all items question when the source named the set.

- Skip the full check only for a named exception. The exact same item was already checked and the prior report can be cited with its date and what changed since, the item falls in an excluded category the user set and the rule is named, or the next step needs paid or login approval. A similar name, a familiar category or an installed neighbour is none of those.

- Enumerate every item the source contains before judging any of them. A collection post, thread or article can hide most of its repositories below the fold or in nested links, so read to the end and reconcile the count, source total equals installed plus skipped plus pending.

- Exhaust the reading channels before asking the user to paste a source. Scroll and expand the post or article, open its mirror or full-text view, and try the alternate reader the workspace already has. Ask for pasted text only after those fail, and name the channels tried, because "没读到，贴正文" when scrolling would have shown it hands the work back to the user.

- Label every list as complete or partial. A list of only the uninstalled items reads as the whole source, so name which category is shown and give the other counts beside it.

- Deep-read a candidate repository before any verdict or absorb decision, and treat "都深读" or "全深读" as every item in the batch. Enumerate the file tree, then read every file that could carry a method, a risk or a hidden instruction, including skill and doc files, scripts, hooks, installers and config, not only the README or the post that linked it. Report files read against files present, and label anything unread as unread. A surface read misses the good method behind a poor front page and the risk behind a clean one, in the user's words "不深怎么知道好不好，关看个面没用，门烂但不打开你就不知道里面有什么好宝贝", so a description-only or README-only judgment is never presented as a deep read, a covered verdict or a completed absorb.

- State the basis of every skip judgment. Opened the repository, tested it, or description only, in the user's words "只看了描述", and a description-only judgment is never stated as the fact that an item is useless, duplicate or already covered. When a post names tools without repository links, locate each mainstream repository first and check it instead of concluding "已覆盖", "不用安检" or "跳过" from the names.

- Treat a duplicate claim as a comparison still to run. Name the increment the new item would add over the installed one, and when the user asks or a replacement is proposed, test both on the same small task and replace only the one proven better. Untested duplicates stay installed and the candidate stays pending, not dismissed.

## Preflight before the user spends effort

- For a rented or cloud GPU instance, settle four things before the first download, after the evidence first gate has loaded the matching installed skills and ledger. Which download source is fastest from inside that instance, with the platform's own model source or internal mirror checked before any public route. What survives a shutdown and what must be reinstalled next boot. How much paid or quota time remains and what burns it while idle. How finished artifacts get back out. Starting downloads first and discovering the internal route, the reinstall cost and the remaining hours midway is what turned one session into hours of screenshots.

- Read the source before installing anything. Check what it actually implements against what the user asked for, including claimed inputs and outputs, and report missing features up front instead of after setup.

- Check the fit with this machine before the download starts. Read dependency size, CPU or GPU expectations, memory, disk, runtime versions and any desktop or GUI requirement, and name a heavy or GPU-first dependency before it enters the queue.

- Check region and login feasibility before asking the user to scan or sign in. Confirm the service can be reached from this machine through the same channel the service itself will use, since a command-line fetch succeeding does not prove a browser process can connect.

- Name the login risk before the first code or QR image goes out. When the exit location differs from where the account normally signs in, say that scan-confirm and verification may be blocked, and give the fallback route in the same message.

- Check external access claims against reality. An authenticated local API is not an address another agent can call unless a reachable host or tunnel exists, and the report says which of the two was actually established.

- Scan and deduplicate before queueing. Use the security-scanning and dedup guidance already available for the workspace when it exists, give a concrete reason for every skipped item, and keep skipped items skipped unless the user drops or names them again, when the exact-item exception above applies.

- Warn before installing an upstream body that runs code, downloads models or opens network access. It may pop repeated approval prompts, one per step, so offer the method-only version in the same message and let the user pick before the first prompt appears.

- Stop an approval loop instead of feeding it. When prompts keep returning after the user approved or refused, halt the install, say how many distinct prompts are cycling and offer method-only or abandoning the item. Never ask the user to keep approving to get through it.

## Run the queue visibly

- State the queue order when items are accepted, and restate it whenever the user adds items behind work already running.

- Report each stage transition without waiting to be asked. Scanning, installing, testing, done and skipped with its reason are separate reports, and a long silent stretch reads to the user as termination or failure.

- Answer a status question from observed state. Check the running process, its log or its output file first, then say which stage it is in and what is blocking it, rather than estimating from elapsed time.

- Keep the four states separate in every report, as the user put it, "安装完成", "服务启动", "登录成功" and "实际生成成功". Those are four different claims, and a report never upgrades one into the next.

- Run one heavy item at a time and keep light items moving. A single large download or test does not hold the whole queue hostage when later items are independent.

## Test only as far as the hardware allows, "实测环节性能够就干"

- Default to a lightweight smoke test. An import, a help command, a version check or the smallest real input proves the install without proving performance.

- Timebox any real workload test and say the limit before it starts. When the machine cannot run the workload at a usable speed, stop the test, mark that part untested and move to the next queued item.

- Report a stopped or skipped test as a test limit, never as an install failure. Say what was verified, what was not, and where the heavy run would work better when such a route exists.

- Verify a claimed capability with output, not with documentation. A feature counts as working only after it produced a result here, and anything else is reported as implemented in source, untested or missing.

## Bound the login attempts

- Retry a failed scan or code once after fixing the named cause, such as expiry. A second identical failure is a diagnosis problem, so stop sending fresh codes and identify whether confirmation is reaching the service at all.

- Offer the alternate routes at that point instead of looping. Another login method, the user signing in on their own device or browser, or a fallback tool for the underlying task each beat a third identical attempt.

- Say plainly when a login session cannot be transferred. A session created in the user's browser or phone does not become a session for a local service, and work done through that session is reported as such.

## Present the result

- Close each batch item by item, never with counts or category labels alone. "新装3、并入2", "本体全不装", "增量并入" and "付费/真装待你决定" each forced a follow-up question in one day, so the closing report names the items behind every count and label.

- For each item state the outcome in the first report. Installed and how to call it, skipped and why, or failed and at which stage, with limits such as speed, region or missing features beside the item they affect. When the upstream body was not installed, give the concrete risk found in it, exactly which parts were absorbed as the increment and which existing skill they were merged into, what that increment now lets the user do, and what was deliberately not absorbed. A terse stage summary such as "本体不装，登记候选" is not that report, and every "为什么不装" or "为什么不整装" that follows one means the reason was owed in the message before it.

- Name every pending decision as a decision. A paid or real-body install awaiting approval is listed by item name with its cost or risk and the choice needed, never folded into a category the user has to ask to unpack.

- Carry the detail the work produced into the reply. When a subagent or scan report already names the risks, absorbed parts and limits, compressing it to a count discards the answer, so the reply keeps the names and reasons and drops only the process narration.

- Prepare an export pack for another agent as an installable deliverable, not a folder dump. Keep the reading list separate from the installable skill folders so a list file is never fed to an installer, check the target catalog for same name and near name collisions before packing and rename or drop collisions with the choice stated, and strip or translate environment specific tool, path and rule references in the copies while leaving the originals untouched. Warn that an installer may still prompt to correct or keep existing skills, and say which choice preserves what, before the user imports. Verify every delivered attachment link points at a file that exists with the stated name and size, because a pack sent as a nonexistent markdown link and a list file that kept prompting for correction both cost the user a round trip.

- Verify a catalog or manager sync at its destination before claiming it. Updating the inventory file is not syncing the manager UI, whose embedded snapshot can stay stale while reports say "管理器同步完". Read back the snapshot generated time and total count and spot-check the items changed in this batch, refresh the snapshot in the same batch when it lags, and report the read-back values with the claim. Validate the field types of every record written, numbers as numbers and booleans as booleans, and open the manager itself before reporting it healthy, because one newly registered skill with its counts written as strings passed a count-only self-check and crashed the whole manager page until the user reported it broken.

- Give every count its basis in plain words first. Registered, installed on disk, archived, excluded and shown in a manager are different totals, and switching between them without naming the basis reads as the numbers changing on their own. State which total each number is, reconcile the set in one line, and put the plain-language meaning before any category code, because "说人话让我确认" and a list sent without the repository links the user asked for both cost a round trip. A requested list carries each item's repository link, or says plainly that no link was found for that item.

- Keep the queue state honest at the end. Name anything still running, parked or untested so the next request starts from the real state.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with your custom-connector setup skill, or build a custom connector.

## Alternatives for better results

- Move heavy or region-bound work to hardware that fits it. When the user has a local machine or a domestic network route, prepare exact instructions for that machine and verify what comes back, instead of forcing the run here.

- Split a long queue into a quick batch and a heavy batch. Deliver the quick wins first so the user can judge value while the heavy items run.

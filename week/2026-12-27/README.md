## Safer Agents, Better Capture, and More Useful Learning Tools

This week’s work made tools more dependable across machines, captured more useful evidence, and turned new capabilities into clearer workflows. The strongest lesson: protect the user’s work first, then make the next step easier.

### [sanand0/scripts](https://github.com/sanand0/scripts)

*Cross-platform fixes and safer automation reduce friction; Windows, for once, gets a proper seat at the table.*

- **Commands survive Windows:** Long shell commands now travel through temporary scripts, and audio uploads accept non-ASCII filenames ([9594dd0](https://github.com/sanand0/scripts/commit/9594dd0), [be63e8a](https://github.com/sanand0/scripts/commit/be63e8a), [`mcpserver.py`](https://github.com/sanand0/scripts/blob/main/mcpserver.py)). Takeaway: pass large payloads as files, not fragile command-line arguments.
- **Sync leaves local work alone:** `git-sync` can reconcile commits without clobbering unrelated edits; phone sync also resumes and reports unsafe paths ([a276f0b](https://github.com/sanand0/scripts/commit/a276f0b), [1d1f530](https://github.com/sanand0/scripts/commit/1d1f530), [`services/sync-plutonium.sh`](https://github.com/sanand0/scripts/blob/main/services/sync-plutonium.sh)). Takeaway: distinguish harmless dirty files from real conflicts.
- **New helpers reduce repeat work:** A Concur CLI now guides receipt matching and claim submission, while context search includes Gemini, team sites, and weekly packs ([e0a718c](https://github.com/sanand0/scripts/commit/e0a718c), [02ae129](https://github.com/sanand0/scripts/commit/02ae129), [`context.py`](https://github.com/sanand0/scripts/blob/main/context.py)). Takeaway: put repeatable admin steps behind clear, testable commands.
- **Local access gets safer:** MCP servers gained required authentication and clearer controls across machines; TailDrive can run at Windows startup ([3b4e870](https://github.com/sanand0/scripts/commit/3b4e870), [3c9c12f](https://github.com/sanand0/scripts/commit/3c9c12f), [1f1dbd2](https://github.com/sanand0/scripts/commit/1f1dbd2)). Takeaway: make access limits clear before connecting powerful tools.

### [sanand0/tools](https://github.com/sanand0/tools)

*Browser tools now capture, replay, and record more reliably; yes, another recording mode has arrived.*

- **Rewind live meetings:** A bookmarklet buffers recent Google Meet video and audio, then replays it in a separate window ([72f25a9](https://github.com/sanand0/tools/commit/72f25a9), [`meetreplay.js`](https://github.com/sanand0/tools/blob/main/meetcaptions/meetreplay.js)). Takeaway: keep live playback separate from replay controls.
- **Capture meetings with better context:** Teams captions now save fuller meeting details, while a Calendar bookmarklet configures meeting recording and notes ([2ebcf8c](https://github.com/sanand0/tools/commit/2ebcf8c), [4fa9826](https://github.com/sanand0/tools/commit/4fa9826), [`meetcaptions.js`](https://github.com/sanand0/tools/blob/main/meetcaptions/meetcaptions.js)). Takeaway: save timestamps and context alongside captured text.
- **Make polished recordings:** Studio mode combines screen and camera, with movable layouts and multiple video shapes ([fca73f3](https://github.com/sanand0/tools/commit/fca73f3), [`studio.js`](https://github.com/sanand0/tools/blob/main/record/studio.js)). Takeaway: expose layout changes while recording, not only before.
- **Reconnect phones more reliably:** WebUSB connection retries, handles busy devices, and explains stalled ADB authorization ([58a2e7b](https://github.com/sanand0/tools/commit/58a2e7b), [652b08c](https://github.com/sanand0/tools/commit/652b08c), [`script.js`](https://github.com/sanand0/tools/blob/main/phonetab/script.js)). Takeaway: give common connection failures a clear recovery path.

### [sanand0/blog](https://github.com/sanand0/blog)

*New stories and direct-edit prompts turn weekly review into action; apparently even prompts need a workflow.*

- **Published two fresh stories:** One explores social distance through technology; another shows an agent controlling a robotic arm ([b5ea62c](https://github.com/sanand0/blog/commit/b5ea62c), [561e483](https://github.com/sanand0/blog/commit/561e483), [`posts/2026/technologies-of-social-distance.md`](https://github.com/sanand0/blog/blob/main/posts/2026/technologies-of-social-distance.md)). Takeaway: pair a timely idea with a concrete, memorable example.
- **Turn weekly reviews into durable learning:** New prompts structure questions, mistakes, and people updates around collected evidence ([e9ff359](https://github.com/sanand0/blog/commit/e9ff359), [`pages/prompts/questions-i-am-asked.md`](https://github.com/sanand0/blog/blob/main/pages/prompts/questions-i-am-asked.md)). Takeaway: capture sources before asking a model to summarize.
- **Learn from decisions:** Swipe prompts now ask for hidden predictions and uncertainty, then compare them with actual choices ([5e0a1a1](https://github.com/sanand0/blog/commit/5e0a1a1), [`pages/prompts/decision-queue.md`](https://github.com/sanand0/blog/blob/main/pages/prompts/decision-queue.md)). Takeaway: record confidence before outcomes arrive.
- **Apply changes with guardrails:** Review prompts now direct agents to edit specific files, keep backups, and report each change ([4aa85db](https://github.com/sanand0/blog/commit/4aa85db), [`pages/prompts/pending-actions.md`](https://github.com/sanand0/blog/blob/main/pages/prompts/pending-actions.md)). Takeaway: make edits traceable and easy to undo.

### [sanand0/private-research](https://github.com/sanand0/private-research)

*Research moved from “it seems useful” to measured gaps; spreadsheets, meet your new reviewers.*

- **Measured a Gemini skill:** A benchmark found that the default mode often missed useful work, while deeper reasoning improved answers but still had gaps ([cd0e959](https://github.com/sanand0/private-research/commit/cd0e959), [`straive-hub/README.md`](https://github.com/sanand0/private-research/blob/main/straive-hub/README.md)). Takeaway: write expectations before testing answers.
- **Mapped account limits:** Research documented which Gemini Enterprise tools and permissions were available, plus how skill updates affected users ([c039ad7](https://github.com/sanand0/private-research/commit/c039ad7), [`gcp-straive/README.md`](https://github.com/sanand0/private-research/blob/main/gcp-straive/README.md)). Takeaway: verify access in the real account before designing around it.
- **Tested ChatGPT file APIs:** Reverse engineering measured listing, upload, download, and overwrite behavior for a sync tool ([7363870](https://github.com/sanand0/private-research/commit/7363870), [`chatgpt-spaces/README.md`](https://github.com/sanand0/private-research/blob/main/chatgpt-spaces/README.md)). Takeaway: test destructive edge cases before automating sync.
- **Audited agent permissions:** Experiments showed how command rules treat pipes, substitutions, and multiline input ([97cb758](https://github.com/sanand0/private-research/commit/97cb758), [`antigravity/README.md`](https://github.com/sanand0/private-research/blob/main/antigravity/README.md)). Takeaway: test the exact command shapes your agent will run.

### [sanand0/personal-apps](https://github.com/sanand0/personal-apps)

*The TODO app now protects drafts and makes choices easier; apparently even a text box deserves a crash plan.*

- **Keep drafts through crashes:** Each tab saves text in IndexedDB, and conflicting edits return safely instead of overwriting newer work ([a58a333](https://github.com/sanand0/personal-apps/commit/a58a333), [`todo/sync.js`](https://github.com/sanand0/personal-apps/blob/main/todo/sync.js)). Takeaway: persist drafts as users type, not when they leave.
- **Make task entry comfortable:** Queue is now the starting view, and phone users can expand the editor for longer notes ([a58a333](https://github.com/sanand0/personal-apps/commit/a58a333), [099627a](https://github.com/sanand0/personal-apps/commit/099627a), [`todo/app.js`](https://github.com/sanand0/personal-apps/blob/main/todo/app.js)). Takeaway: design capture around the device and moment of use.
- **Calibrate predictions:** Swipe hides predicted choices until the first vote, then reports accuracy by confidence and category ([bbe8afa](https://github.com/sanand0/personal-apps/commit/bbe8afa), [`swipe_calibration.py`](https://github.com/sanand0/personal-apps/blob/main/swipe_calibration.py)). Takeaway: measure guesses against first choices, before hindsight changes them.
- **Give local models a clear doorway:** The launcher now links to its local-model chat on a separate port ([fef03c6](https://github.com/sanand0/personal-apps/commit/fef03c6), [`acv.py`](https://github.com/sanand0/personal-apps/blob/main/acv.py)). Takeaway: isolate services when their access needs differ.

### [sanand0/innovation-team](https://github.com/sanand0/innovation-team)

*The team’s growing demo library gained clearer sharing and proof of freshness; screenshots now do more than decorate.*

- **Expanded the catalog:** The site added October and November meetings, new demos, use cases, and real screenshots ([cd8e757](https://github.com/sanand0/innovation-team/commit/cd8e757), [b2fb30e](https://github.com/sanand0/innovation-team/commit/b2fb30e), [`README.md`](https://github.com/sanand0/innovation-team/blob/main/README.md)). Takeaway: show practical examples before asking readers to read a long description.
- **Play recordings from Drive:** The site now uses Drive’s player instead of storing compressed video copies, with a separate sharing step ([cdaa75b](https://github.com/sanand0/innovation-team/commit/cdaa75b), [`scripts/share.py`](https://github.com/sanand0/innovation-team/blob/main/scripts/share.py)). Takeaway: keep media access rules explicit when removing duplicate files.
- **Improve Gemini answers:** Check codes reveal which source documents an answer used, and client-ready text keeps copyable links ([f224851](https://github.com/sanand0/innovation-team/commit/f224851), [`scripts/gemini.py`](https://github.com/sanand0/innovation-team/blob/main/scripts/gemini.py)). Takeaway: make freshness visible instead of assuming retrieval worked.
- **Protect private material:** The guide separates internal notes from client text and warns against sharing sensitive meeting content ([f224851](https://github.com/sanand0/innovation-team/commit/f224851), [`gemini/guide.md`](https://github.com/sanand0/innovation-team/blob/main/gemini/guide.md)). Takeaway: label what can leave the team before generating a draft.

### [sanand0/tds](https://github.com/sanand0/tds)

*The new assessment backend centers on stable definitions, signed receipts, and separate access paths; boring foundations are the point.*

- **Build an assessment backend:** A new Worker slice supports runs, student actions, grading, and verifiable receipts ([ac524cb](https://github.com/sanand0/tds/commit/ac524cb), [`src/runs.js`](https://github.com/sanand0/tds/blob/main/src/runs.js)). Takeaway: make each attempt reproducible and independently checkable.
- **Separate public and staff access:** Student and staff API contracts use different routes and credentials ([ac524cb](https://github.com/sanand0/tds/commit/ac524cb), [`contracts/api.js`](https://github.com/sanand0/tds/blob/main/contracts/api.js)). Takeaway: keep administrative powers out of student-facing interfaces.
- **Plan for evidence and recovery:** The backend includes incremental archives, verification, restore tools, and integration tests ([ac524cb](https://github.com/sanand0/tds/commit/ac524cb), [`scripts/backup.py`](https://github.com/sanand0/tds/blob/main/scripts/backup.py)). Takeaway: design recovery before production data accumulates.

### [sanand0/tds-network-games](https://github.com/sanand0/tds-network-games)

*Grading now has clearer receipts and faster exports; even fun games need paperwork.*

- **Settle peer-assigned marks safely:** A new grading route handles incomplete teams, checks totals, and refuses conflicting repeat settlements ([734285a](https://github.com/sanand0/tds-network-games/commit/734285a), [`src/telegram/games/split-marks.ts`](https://github.com/sanand0/tds-network-games/blob/main/src/telegram/games/split-marks.ts)). Takeaway: preview totals and require an expected total before applying grades.
- **Explain results to students:** Settled marks now include a result message that distinguishes valid agreements from lenient cases ([734285a](https://github.com/sanand0/tds-network-games/commit/734285a), [`TELEGRAM.md`](https://github.com/sanand0/tds-network-games/blob/main/TELEGRAM.md)). Takeaway: show the rule behind a result, not only the score.
- **Speed up review exports:** Vote totals now use two indexed scans instead of repeatedly searching every vote per item ([49a3f98](https://github.com/sanand0/tds-network-games/commit/49a3f98), [`src/realtime/cards/review.ts`](https://github.com/sanand0/tds-network-games/blob/main/src/realtime/cards/review.ts)). Takeaway: check query shape before scaling the data.

### [sanand0/talks](https://github.com/sanand0/talks)

*Talks gained both a new course story and an illustrated format; the transcript now has competition.*

- **Published a new course story:** The latest TDS meeting page connects student results, agent use, and course design ([d68d246](https://github.com/sanand0/talks/commit/d68d246), [`2026-12-21-tds-ideation/index.html`](https://github.com/sanand0/talks/blob/main/2026-12-21-tds-ideation/index.html)). Takeaway: lead with the tension in the evidence, not a meeting recap.
- **Added an illustrated talk format:** An earlier talk now pairs cleaned spoken words with generated images and small interactive moments ([d56be85](https://github.com/sanand0/talks/commit/d56be85), [`2026-09-03-convergence-jio-institute-v2/README.md`](https://github.com/sanand0/talks/blob/main/2026-09-03-convergence-jio-institute-v2/README.md)). Takeaway: use images to explain ideas, not merely repeat the spoken words.
- **Kept the audio and sources:** The illustrated story links back to the original recording and documents image costs and corrections ([d56be85](https://github.com/sanand0/talks/commit/d56be85), [`2026-09-03-convergence-jio-institute-v2/index.html`](https://github.com/sanand0/talks/blob/main/2026-09-03-convergence-jio-institute-v2/index.html)). Takeaway: mark editorial changes so readers can compare versions.

### [sanand0/exam](https://github.com/sanand0/exam)

*Exam operations cut logging costs while making supplemental grades safer; less telemetry, more useful records.*

- **Reduce log ingestion:** Worker invocation logs are disabled while console logs and errors remain enabled ([222eb48](https://github.com/sanand0/exam/commit/222eb48), [`cloudflare.config.ts`](https://github.com/sanand0/exam/blob/main/cloudflare.config.ts)). Takeaway: measure logging value against its recurring cost.
- **Support additional grade credits:** GA6 card questions can now receive server-owned marks, with score limits and validation ([f67929f](https://github.com/sanand0/exam/commit/f67929f), [`src/a-ga6-cards-server.js`](https://github.com/sanand0/exam/blob/main/src/a-ga6-cards-server.js)). Takeaway: validate score bounds at the service boundary.
- **Test the credit path:** Tests cover valid card credits, rejected questions, and invalid scores ([f67929f](https://github.com/sanand0/exam/commit/f67929f), [`test/ga6-cards.test.js`](https://github.com/sanand0/exam/blob/main/test/ga6-cards.test.js)). Takeaway: test rejected inputs as deliberately as successful ones.

### [sanand0/skills](https://github.com/sanand0/skills)

*Machine guidance now explains both phone access and tool priority; apparently “use the phone” needed footnotes.*

- **Document wireless phone access:** The phone guide covers screen sharing through Tailscale and reboot recovery steps ([626553d](https://github.com/sanand0/skills/commit/626553d), [`phone-use/wireless-adb.md`](https://github.com/sanand0/skills/blob/main/phone-use/wireless-adb.md)). Takeaway: record verified setup steps and label untested ones.
- **Clarify connection risks:** The guide explains that wireless ADB listens beyond Tailscale and how to close it ([626553d](https://github.com/sanand0/skills/commit/626553d), [`phone-use/SKILL.md`](https://github.com/sanand0/skills/blob/main/phone-use/SKILL.md)). Takeaway: document the exposure as clearly as the convenience.
- **Set a fallback order:** Laptop instructions now prefer the first working connection path and explain which machine owns each file ([42f17a3](https://github.com/sanand0/skills/commit/42f17a3), [`anand-laptops/SKILL.md`](https://github.com/sanand0/skills/blob/main/anand-laptops/SKILL.md)). Takeaway: state fallback order and data ownership together.

### [sanand0/infra](https://github.com/sanand0/infra)

*Phone debugging now works over Tailscale, though the reboot still needs a cable cameo.*

- **Share the phone screen remotely:** ADB and scrcpy now work over Tailscale without shared Wi-Fi or a hotspot ([4e57916](https://github.com/sanand0/infra/commit/4e57916), [`phone-sync/README.md`](https://github.com/sanand0/infra/blob/main/phone-sync/README.md)). Takeaway: test remote access across different networks before relying on it.
- **Recover after reboot:** The documented setup reopens ADB over USB, while cable-free recovery remains untested ([4e57916](https://github.com/sanand0/infra/commit/4e57916), [`phone-sync/prompts.md`](https://github.com/sanand0/infra/blob/main/phone-sync/prompts.md)). Takeaway: distinguish proven recovery from plausible recovery.
- **Share audio separately:** The documented workflow pairs scrcpy video with Bluetooth audio to avoid competing audio streams ([4e57916](https://github.com/sanand0/infra/commit/4e57916), [`phone-sync/README.md`](https://github.com/sanand0/infra/blob/main/phone-sync/README.md)). Takeaway: test each media path separately before combining them.

### [sanand0/anand-chrome-tools](https://github.com/sanand0/anand-chrome-tools)

*Gemini joins local conversation backups; the extension now has one more switch to remember.*

- **Capture Gemini conversations:** A passive observer records conversation lists, opened chats, and streamed replies without extra requests ([d1a1f78](https://github.com/sanand0/anand-chrome-tools/commit/d1a1f78), [`chatgpt-capture.js`](https://github.com/sanand0/anand-chrome-tools/blob/main/chatgpt-capture.js)). Takeaway: observe existing traffic rather than creating new account requests.
- **Keep accounts separate:** Capture uses account identity and conversation IDs to prevent mixing chats from different Gemini accounts ([d1a1f78](https://github.com/sanand0/anand-chrome-tools/commit/d1a1f78), [`palette-core.js`](https://github.com/sanand0/anand-chrome-tools/blob/main/palette-core.js)). Takeaway: make identity part of the storage key.
- **Leave control with users:** Gemini capture stays opt-in and now has its own settings switch and save controls ([d1a1f78](https://github.com/sanand0/anand-chrome-tools/commit/d1a1f78), [`settings.html`](https://github.com/sanand0/anand-chrome-tools/blob/main/settings.html)). Takeaway: make sensitive capture off by default.

### [sanand0/liveform](https://github.com/sanand0/liveform)

*Presenters can reveal questions in sequence with one movable marker; YAML gained a tiny stage manager.*

- **Reveal questions gradually:** `hide_rest: true` hides every later question, even if one says `hidden: false` ([7b16b0c](https://github.com/sanand0/liveform/commit/7b16b0c), [`src/liveform/config.py`](https://github.com/sanand0/liveform/blob/main/src/liveform/config.py)). Takeaway: use one explicit rule to control staged content.
- **Keep responses available:** Hidden questions stay in results while respondents cannot view or answer them early ([7b16b0c](https://github.com/sanand0/liveform/commit/7b16b0c), [`tests/test_server.py`](https://github.com/sanand0/liveform/blob/main/tests/test_server.py)). Takeaway: separate presentation visibility from stored data.
- **Reject unclear settings:** Invalid `hide_rest` values produce warnings and skip the affected question ([7b16b0c](https://github.com/sanand0/liveform/commit/7b16b0c), [`tests/test_config.py`](https://github.com/sanand0/liveform/blob/main/tests/test_config.py)). Takeaway: validate configuration instead of guessing its meaning.

### [gramener/itchat](https://github.com/gramener/itchat)

*The IT bot moved to a newer Cloudflare setup and a newer model; migration day brought a few extra knobs.*

- **Move to the current deploy setup:** The Worker now uses Cloudflare’s `cf` tooling, asset bindings, and updated deployment config ([df9f08b](https://github.com/gramener/itchat/commit/df9f08b), [`cloudflare.config.ts`](https://github.com/gramener/itchat/blob/main/cloudflare.config.ts)). Takeaway: document the actual deploy command after changing infrastructure.
- **Modernize ticket replies:** The chat endpoint now uses OpenAI’s GPT-6 Luna and reports upstream API errors more clearly ([df9f08b](https://github.com/gramener/itchat/commit/df9f08b), [`worker.js`](https://github.com/gramener/itchat/blob/main/worker.js)). Takeaway: surface provider failures instead of returning confusing empty results.
- **Clarify setup and routes:** The README now lists secrets, token setup, and the main request endpoints ([df9f08b](https://github.com/gramener/itchat/commit/df9f08b), [`README.md`](https://github.com/gramener/itchat/blob/main/README.md)). Takeaway: keep setup instructions beside the deployment configuration.

### [sanand0/whatsllm](https://github.com/sanand0/whatsllm)

*An inactive-message webhook gained a voice-call experiment; yes, the phone now has its own test panel.*

- **Prototype WhatsApp calls:** The Worker now records Meta call events and provides routes for connection, answering, polling, and ending calls ([3088d44](https://github.com/sanand0/whatsllm/commit/3088d44), [`worker.js`](https://github.com/sanand0/whatsllm/blob/main/worker.js)). Takeaway: store call state so test failures can be traced.
- **Add a protected test page:** A basic-auth call page can test outbound and inbound voice flows without exposing it publicly ([3088d44](https://github.com/sanand0/whatsllm/commit/3088d44), [`README.md`](https://github.com/sanand0/whatsllm/blob/main/README.md)). Takeaway: protect experimental interfaces with the same care as admin pages.
- **Document the account limitation:** The setup notes explain why the current phone-number tier blocks calling and what approval path remains ([3088d44](https://github.com/sanand0/whatsllm/commit/3088d44), [`README.md`](https://github.com/sanand0/whatsllm/blob/main/README.md)). Takeaway: state external prerequisites before promising a feature.

### [sanand0/generative-ai-group](https://github.com/sanand0/generative-ai-group)

*The weekly podcast weighs capability against evidence; a surprisingly useful plot twist for an AI chat group.*

- **Explore task-specific reliability:** The episode compares reports of dependable agent services with failures on files and images ([d40c859](https://github.com/sanand0/generative-ai-group/commit/d40c859), [`podcast-2026-12-20.md`](https://github.com/sanand0/generative-ai-group/blob/main/2026-12-20/podcast-2026-12-20.md)). Takeaway: judge reliability on the task users actually need.
- **Question speed claims:** The discussion contrasts fast computer-use demos with slower everyday tasks and unclear benchmarks ([d40c859](https://github.com/sanand0/generative-ai-group/commit/d40c859), [`podcast-2026-12-20.md`](https://github.com/sanand0/generative-ai-group/blob/main/2026-12-20/podcast-2026-12-20.md)). Takeaway: ask what a performance number measured.
- **Keep checking the evidence:** The episode covers research screening, privacy risks, and the limits of confident answers ([d40c859](https://github.com/sanand0/generative-ai-group/commit/d40c859), [`podcast-2026-12-20.md`](https://github.com/sanand0/generative-ai-group/blob/main/2026-12-20/podcast-2026-12-20.md)). Takeaway: strong claims still need a way to verify them.

### [sanand0/til](https://github.com/sanand0/til)

*The notes archive gained fresh learning and repository picks; the weekly list is now another place to browse.*

- **Add new learning notes:** The weekly update adds notes on local agent memory, evaluation tools, and other discoveries ([85bcb83](https://github.com/sanand0/til/commit/85bcb83), [`til.md`](https://github.com/sanand0/til/blob/main/til.md)). Takeaway: keep useful discoveries in a dated, searchable file.
- **Refresh model notes:** New entries capture observations about model behavior and emerging tools ([85bcb83](https://github.com/sanand0/til/commit/85bcb83), [`llms.md`](https://github.com/sanand0/til/blob/main/llms.md)). Takeaway: separate model observations from general learning notes.
- **Curate repos with context:** The trending list now includes descriptions that explain why each repository might matter ([85bcb83](https://github.com/sanand0/til/commit/85bcb83), [`trending-repos.tsv`](https://github.com/sanand0/til/blob/main/trending-repos.tsv)). Takeaway: add a plain-language reason to every saved link.

### [sanand0/llmpricing](https://github.com/sanand0/llmpricing)

*The model chart got another data refresh; the price frontier, as ever, refuses to sit still.*

- **Refresh model records:** The model dataset now includes updated price and quality entries ([f84ba0b](https://github.com/sanand0/llmpricing/commit/f84ba0b), [`elo.csv`](https://github.com/sanand0/llmpricing/blob/main/elo.csv)). Takeaway: keep model comparisons tied to current, defensible source data.
- **Show freshness clearly:** The README’s update marker now reflects the latest dataset refresh ([f84ba0b](https://github.com/sanand0/llmpricing/commit/f84ba0b), [`README.md`](https://github.com/sanand0/llmpricing/blob/main/README.md)). Takeaway: date the data so readers can judge its age.
- **Preserve the chart’s purpose:** The refreshed list supports ongoing cost-and-quality comparisons rather than a static model ranking ([f84ba0b](https://github.com/sanand0/llmpricing/commit/f84ba0b), [`README.md`](https://github.com/sanand0/llmpricing/blob/main/README.md)). Takeaway: compare trade-offs, not model names alone.

## Lessons

- **Protect state before adding features:** Durable drafts, safe sync, recoverable receipts, and clear backups all prevent small failures from becoming lost work.
- **Prove what the system saw:** Check codes, benchmarks, first-vote predictions, and source locators make claims easier to verify.
- **Make risky behavior visible:** Clear auth rules, privacy boundaries, and explicit approval steps help users understand what tools can do.
- **Measure the full workflow:** A fast model or clean demo matters less if setup, waiting, permissions, or recovery still frustrate users.
- **Prefer one clear control:** A staged-question marker, a command-line helper, or a reliable fallback can beat a more complex interface.

## Suggestions

- Add a shared set of cross-platform tests for long commands, unusual filenames, interrupted syncs, and recovery after restart.
- Run the Gemini benchmark again after updating its source documents, including checks for working links and correct freshness codes.
- Track prediction calibration over more decisions, and review misses by category before adjusting confidence.
- Test the phone-call flow again after the required account upgrade, then document verified setup separately from pending prerequisites.
- Add concise user-facing setup and recovery notes to the new tools before their next feature grows around undocumented assumptions.
## This week, tools learned to preserve state, clarify evidence, and fail more safely

Small changes matter most when they make tools easier to trust: keep the original safe, show what happened, and make recovery simple. Across exams, archives, media tools, and teaching projects, the strongest work paired useful features with checks that catch mistakes.

### [sanand0/scripts](https://github.com/sanand0/scripts)

_These workflow tools save time while making backups and handoffs safer; apparently, even a clipboard can use a tune-up._

- **Archive Gmail documents:** Added rule-based filing, PDF decryption, duplicate checks, and verified mail actions in [405bbef](https://github.com/sanand0/scripts/commit/405bbef); [daily-activities](https://github.com/sanand0/scripts/blob/main/daily-activities) now runs it. Takeaway: Preview first, then automate only clear rules.
- **Protect chat backups:** Fixed voice transcript rendering and added read-only export checks in [d5b2d71](https://github.com/sanand0/scripts/commit/d5b2d71); improved export-download recovery in [c79c154](https://github.com/sanand0/scripts/commit/c79c154). Takeaway: Keep raw data when repaired output must be checked.
- **Make everyday tools clearer:** Added combined audio routing in [0d58d2d](https://github.com/sanand0/scripts/commit/0d58d2d), safer remote Git syncing in [6e536ca](https://github.com/sanand0/scripts/commit/6e536ca), and a cleaner clipboard action in [a56f5ea](https://github.com/sanand0/scripts/commit/a56f5ea). Takeaway: One clear command beats several clever ones.

### [sanand0/tds-network-games](https://github.com/sanand0/tds-network-games)

_The games gained better student feedback and safer score handling; a leaderboard is not a substitute for a receipt._

- **Add a coordination game:** Students can submit and revise a crowd-size guess, with daily limits, in [436ce93](https://github.com/sanand0/tds-network-games/commit/436ce93). Takeaway: State the deadline and remaining attempts after every answer.
- **Improve Telegram administration:** Added a protected student export and direct plain-text delivery in [da9d90f](https://github.com/sanand0/tds-network-games/commit/da9d90f) and [f8a2e1e](https://github.com/sanand0/tds-network-games/commit/f8a2e1e). Takeaway: Keep private exports narrow and authenticated.
- **Make exam recovery safer:** Added Fun Games score reconciliation and independent checks in [d638dfc](https://github.com/sanand0/tds-network-games/commit/d638dfc); fixed maze refusal messages in [958a84d](https://github.com/sanand0/tds-network-games/commit/958a84d). Takeaway: Test what users see when a request fails.

### [sanand0/ai-chat-viewer](https://github.com/sanand0/ai-chat-viewer)

_This offline chat reader is easier to navigate and listen to; mobile scrolling should not be an extreme sport._

- **Make reading easier on phones:** Fixed scroll jumps and added row menus and swipe actions in [ffdb781](https://github.com/sanand0/ai-chat-viewer/commit/ffdb781). Takeaway: Test gestures on real screen sizes.
- **Improve chat reading and listening:** Added keyboard shortcuts and bookmarkable views in [b9e5d4f](https://github.com/sanand0/ai-chat-viewer/commit/b9e5d4f); improved rich-text handling in [1c22e5c](https://github.com/sanand0/ai-chat-viewer/commit/1c22e5c). Takeaway: Keep normal reading clean while preserving useful detail.
- **Separate deployment from source:** Moved the live copy outside the Git checkout in [094b109](https://github.com/sanand0/ai-chat-viewer/commit/094b109). Takeaway: Deploy artifacts without turning a working checkout into one.

### [sanand0/chatgpt-to-markdown](https://github.com/sanand0/chatgpt-to-markdown)

_The converter now keeps more meaning from exported chats; “audio transcription” should contain actual words._

- **Preserve voice and citations:** Added voice text, asset links, and citation handling in [4ecd1e9](https://github.com/sanand0/chatgpt-to-markdown/commit/4ecd1e9). Takeaway: Preserve source evidence when changing formats.
- **Keep block boundaries:** Added optional rich-block wrappers in [e8d76d7](https://github.com/sanand0/chatgpt-to-markdown/commit/e8d76d7). Takeaway: Mark converted content so later tools can recognize it.
- **Support safe migrations:** Added a compatibility mode for older exports in [25db37d](https://github.com/sanand0/chatgpt-to-markdown/commit/25db37d). Takeaway: Keep old and new output comparable during upgrades.

### [sanand0/tools](https://github.com/sanand0/tools)

_These small browser tools now do more useful work with less fuss; yes, a meeting recorder needs a “stop” button._

- **Record meetings locally:** Added a bookmarklet for meeting video, with recovery-friendly saved parts, in [e86c076](https://github.com/sanand0/tools/commit/e86c076). Takeaway: Save in chunks so a crash loses less.
- **Match chat exports:** Updated the ChatGPT and Claude scrapers to align with the converter in [1287c4c](https://github.com/sanand0/tools/commit/1287c4c). Takeaway: Share one format across export paths.
- **Improve mobile playback:** Added saved playback positions and faster reconnects in [38cbb41](https://github.com/sanand0/tools/commit/38cbb41). Takeaway: Restore user state, but start playback paused.

### [sanand0/aibuilders](https://github.com/sanand0/aibuilders)

_The project can now share a compact knowledge file without mixing it into the public site; two destinations, two jobs._

- **Build a reusable knowledge corpus:** Added a Markdown export alongside the site build in [b8b6225](https://github.com/sanand0/aibuilders/commit/b8b6225). Takeaway: Keep machine-readable exports separate from web pages.
- **Update Drive safely:** The exporter checks account identity, avoids duplicate matches, and verifies the uploaded file. Takeaway: Verify the destination and content before replacing shared files.
- **Keep generated files out of source:** Added the export to ignore rules. Takeaway: Treat generated output as disposable, not hand-edited source.

### [sanand0/datastories](https://github.com/sanand0/datastories)

_This interactive story turns student work into a lesson about choices, not just charts; the spreadsheet was not the hard part._

- **Tell the classroom story:** Added an interactive piece on student teams turning survey data into posters in [a041e53](https://github.com/sanand0/datastories/commit/a041e53). Takeaway: Let the data reveal both results and process.
- **Make evidence explorable:** Added a browser-based narrative with poster examples and audience-specific lessons. Takeaway: Give readers a way to inspect the evidence behind a claim.
- **Keep the source pipeline reproducible:** Added a builder for anonymized story data. Takeaway: Generate public data from checked, private inputs.

### [sanand0/mobile-games](https://github.com/sanand0/mobile-games)

_The new distance lesson makes kilometres feel real; a camera can teach, but it still needs a fallback._

- **Teach distance through play:** Added Milestone, a class activity that estimates step length and walks toward a shared kilometre, in [0c27132](https://github.com/sanand0/mobile-games/commit/0c27132). Takeaway: Turn abstract units into actions students can feel.
- **Measure on the device:** Camera pose and motion sensors estimate steps without uploading video. Takeaway: Do sensitive detection locally when possible.
- **Plan for missing sensors:** The lesson also supports manual steps and stopwatch timing. Takeaway: Design a useful fallback before the first device fails.

### [sanand0/decision-replay](https://github.com/sanand0/decision-replay)

_This local journal puts outcomes before playback; the meeting transcript can stay private, where it belongs._

- **Show decisions at a glance:** Added a local page with summaries and optional step-by-step replay in [f6db2a6](https://github.com/sanand0/decision-replay/commit/f6db2a6). Takeaway: Show the outcome before the evidence trail.
- **Keep private inputs local:** The generated page and case data stay ignored by Git. Takeaway: Make privacy rules part of the build design.
- **Reuse the extraction method:** Added a skill for tracking changed decisions in transcripts in [ae5ccc2](https://github.com/sanand0/decision-replay/commit/ae5ccc2). Takeaway: Separate decision changes from general meeting notes.

### [sanand0/tabnotes](https://github.com/sanand0/tabnotes)

_The tab manager now makes sleeping tabs visible and reversible; browsers do enjoy hiding the thing you need._

- **Show sleep state:** Added a one-click sleep and wake control in [89126ca](https://github.com/sanand0/tabnotes/commit/89126ca). Takeaway: Put frequent actions beside the item they affect.
- **Support batch work:** Added selection actions and a direct delete control. Takeaway: Make bulk actions visible, but confirm destructive ones.
- **Tidy the side panel:** Combined search, filters, and actions in the header. Takeaway: Reduce repeated controls before adding more features.

### [sanand0/infra](https://github.com/sanand0/infra)

_The investigations replaced guesses with measurements; laptops are mysterious, but their logs are less poetic._

- **Find battery drain:** Added browser tracing and a low-power checklist in [66f97f9](https://github.com/sanand0/infra/commit/66f97f9). Takeaway: Measure before changing settings.
- **Record system evidence:** Documented a reboot investigation with a timeline and clear limits in [8843128](https://github.com/sanand0/infra/commit/8843128). Takeaway: Separate evidence from likely causes.
- **Fix setup and storage notes:** Documented terminal and SSH repairs in [8feeeb6](https://github.com/sanand0/infra/commit/8feeeb6), plus a storage cleanup in [dcd6014](https://github.com/sanand0/infra/commit/dcd6014). Takeaway: Write down the repair steps while they are fresh.

### [sanand0/blog](https://github.com/sanand0/blog)

_The blog added a practical public calendar and a fintech essay; a public link need not publish the whole diary._

- **Share availability, not details:** Added a free/busy calendar page in [809f8ec](https://github.com/sanand0/blog/commit/809f8ec). Takeaway: Publish only the calendar information visitors need.
- **Explore agent payments:** Added an essay on spending limits, invoice checks, and scams in [ec4a6c1](https://github.com/sanand0/blog/commit/ec4a6c1). Takeaway: Pair automation with clear spending rules.
- **Improve prompt shortcuts:** Added a downloadable Gboard dictionary and locale support in [e253a8a](https://github.com/sanand0/blog/commit/e253a8a) and [b8d7f3c](https://github.com/sanand0/blog/commit/b8d7f3c). Takeaway: Test generated keyboard files in the target app.

### [sanand0/exam](https://github.com/sanand0/exam)

_The exam tools now preserve valid game scores and speed up review; late saving should not erase earlier work._

- **Keep earned game marks:** Fixed scoring so later exam saves do not zero valid earlier results in [9b10fbf](https://github.com/sanand0/exam/commit/9b10fbf). Takeaway: Check when a result was earned, not just when it was saved.
- **Speed up recording review:** Changed terminal playback to return promptly by default in [1497a6e](https://github.com/sanand0/exam/commit/1497a6e). Takeaway: Make the quick path the default and keep the slower option available.
- **Protect question boundaries:** The score fix applies only to designated game questions. Takeaway: Keep exceptional scoring rules narrow and tested.

### [sanand0/anand-chrome-tools](https://github.com/sanand0/anand-chrome-tools)

_The extension now captures more useful chat data and switches tools more easily; it still cannot read minds._

- **Capture ChatGPT Dots:** Added room-history capture in a format the existing backup tool can read in [b50d17a](https://github.com/sanand0/anand-chrome-tools/commit/b50d17a). Takeaway: Reuse a proven storage format when adding a source.
- **Track confirmed renames:** Added safe rename events for chat backups in [55baa1f](https://github.com/sanand0/anand-chrome-tools/commit/55baa1f). Takeaway: Capture metadata changes separately from transcript content.
- **Switch between chat views:** Added a command to move between original chats and their local reader copies in [93ebe0b](https://github.com/sanand0/anand-chrome-tools/commit/93ebe0b). Takeaway: Make common navigation reversible.

### [sanand0/skills](https://github.com/sanand0/skills)

_The skill library gained clearer review and writing guidance; apparently “be helpful” needed a few more words._

- **Review innovation demos:** Added guidance for giving practical, specific feedback in [588a098](https://github.com/sanand0/skills/commit/588a098). Takeaway: Give the builder a next action, not a score.
- **Handle media requests:** Added a workflow for journalist replies and content reviews in [cb0ce06](https://github.com/sanand0/skills/commit/cb0ce06). Takeaway: Draft from evidence and keep unverified claims visible.
- **Improve machine context:** Updated guidance for locating relevant files and removed outdated command advice in [5f6c12d](https://github.com/sanand0/skills/commit/5f6c12d). Takeaway: Keep shared instructions aligned with real usage.

### [sanand0/localscripts](https://github.com/sanand0/localscripts)

_This separate private utility makes email filing safer; a dry run is still the least exciting, most useful feature._

- **File selected email documents:** Added rule-based Gmail matching and PDF handling in [c72f3fd](https://github.com/sanand0/localscripts/commit/c72f3fd). Takeaway: Match exact senders and document rules before acting.
- **Prevent silent damage:** The tool verifies saved files and keeps originals intact. Takeaway: Never delete or move source mail before confirming the archive.
- **Keep secrets and records local:** Configuration and run logs stay outside the repository. Takeaway: Keep credentials out of version control.

### [sanand0/private-research](https://github.com/sanand0/private-research)

_The research now separates what was found from what remains unknown; that distinction is the point._

- **Check deleted-message retention:** Documented a controlled test and its limits in [3c48e83](https://github.com/sanand0/private-research/commit/3c48e83). Takeaway: A few successful examples do not prove complete coverage.
- **Add a read-only query:** Added a reusable script for reviewing deleted group messages in [b1e4c16](https://github.com/sanand0/private-research/commit/b1e4c16). Takeaway: Prefer read-only inspection for sensitive archives.
- **Keep findings appropriately private:** The investigation avoids publishing message content and identifiers. Takeaway: Share conclusions without exposing private records.

### [sanand0/dot-session-feedback](https://github.com/sanand0/dot-session-feedback)

_The notes turn feedback into a testable next step; “make it clearer” now has homework._

- **Record a baseline:** Added private session notes and an experiment plan in [bea3630](https://github.com/sanand0/dot-session-feedback/commit/bea3630). Takeaway: Record what has not been tested yet.
- **Capture follow-up evidence:** Added feedback on a decision demo in [d046e4e](https://github.com/sanand0/dot-session-feedback/commit/d046e4e). Takeaway: Separate direct feedback from interpretation.
- **Set the next test:** Added a compact opening experiment with a pass condition in [d2e96ab](https://github.com/sanand0/dot-session-feedback/commit/d2e96ab). Takeaway: Change one observable behavior at a time.

### [sanand0/tools-in-data-science-public](https://github.com/sanand0/tools-in-data-science-public)

_The course page now points students to the right project channel; small navigation fixes count too._

- **Link the project:** Connected the project schedule to its Telegram bot in [8632aef](https://github.com/sanand0/tools-in-data-science-public/commit/8632aef). Takeaway: Put the next action beside the deadline.
- **Clarify the exam window:** Updated the maze entry time and save deadline in [ce75461](https://github.com/sanand0/tools-in-data-science-public/commit/ce75461). Takeaway: Distinguish entry deadlines from time spent inside.
- **Explain the timing plainly:** The course note now describes the personal play period. Takeaway: State deadlines in the terms students use.

### [geekofycoder/ai-usage-collector](https://github.com/geekofycoder/ai-usage-collector)

_The sharing tool moved from public downloads to direct distribution; the release page can now enjoy a quieter life._

- **Build binaries directly:** Added a cross-platform build workflow and removed release-based downloads in [d9604db](https://github.com/geekofycoder/ai-usage-collector/commit/d9604db). Takeaway: Match distribution to the actual deployment plan.
- **Simplify deployment setup:** Added a fork-ready Cloudflare Worker build and deployment path in [8015e4e](https://github.com/geekofycoder/ai-usage-collector/commit/8015e4e). Takeaway: Keep development and production setup steps explicit.
- **Improve update errors:** The tool now tells users to request a new binary when the server rejects an old build. Takeaway: Errors should name the next useful action.

### [sanand0/lightwell](https://github.com/sanand0/lightwell)

_The camera extension gained battery controls and clearer quality choices; “full” is still not always the best setting._

- **Add a global power switch:** Users can turn the extension off and restore it later in [c7ad840](https://github.com/sanand0/lightwell/commit/c7ad840). Takeaway: Make resource-heavy features easy to stop.
- **Offer quality choices:** Added full, balanced, and saver modes. Takeaway: Let users trade visual detail for lower resource use.
- **Test real behavior:** Expanded browser tests for toggling, call cleanup, and quality changes. Takeaway: Test the lifecycle, not just the settings menu.

### [sanand0/talks](https://github.com/sanand0/talks)

_The latest course discussion now has a public transcript and supporting media; 108 minutes is a long way to scroll._

- **Publish the session transcript:** Added the recording transcript and source context in [be63870](https://github.com/sanand0/talks/commit/be63870). Takeaway: Pair long recordings with searchable text.
- **Add captions and replay:** Added captions and a story page for the session. Takeaway: Support both watching and scanning.
- **Keep source material visible:** Linked the recording, transcript, captions, and audio from the talk listing. Takeaway: Give each reader a useful format.

### [sanand0/music](https://github.com/sanand0/music)

_The music library gained a new devotional playlist; the playlist is the product, not another player._

- **Create a devotional mix:** Added a 58-track M3U playlist in [75e860e](https://github.com/sanand0/music/commit/75e860e). Takeaway: Keep playlists as portable text files.
- **Refresh the music catalog:** Updated metadata for newly selected tracks. Takeaway: Keep library metadata in sync with actual files.
- **Build a starter queue:** Added a short set of songs to the new queue. Takeaway: Curate a small entry point into a large collection.

### [sanand0/generative-ai-group](https://github.com/sanand0/generative-ai-group)

_The weekly podcast turned a busy chat into a discussion about evidence and judgment; a transcript is still not a verdict._

- **Publish the weekly digest:** Added a new episode script for the week ending 29 Nov in [0d8aff1](https://github.com/sanand0/generative-ai-group/commit/0d8aff1). Takeaway: Give listeners a dated, repeatable release.
- **Connect the themes:** The episode links teaching, proof checking, agent decisions, and model use. Takeaway: Organize a roundup around ideas, not message count.
- **Keep uncertainty audible:** The script distinguishes reported claims from verified findings. Takeaway: Carry source uncertainty into the summary.

### [sanand0/llmpricing](https://github.com/sanand0/llmpricing)

_The model comparison got a fresh data update; a frontier chart still needs a careful legend._

- **Refresh model data:** Updated the model-score data and marked the page current on 29 Nov in [436d070](https://github.com/sanand0/llmpricing/commit/436d070). Takeaway: Show when comparison data was last checked.
- **Recompute comparisons:** The refreshed scores feed the existing cost-and-quality view. Takeaway: Rebuild derived views whenever source data changes.
- **Keep the caveat in view:** The project explains that historical slider views do not equal past invoice prices. Takeaway: Label what a chart does not measure.

### [sanand0/decision-replay](https://github.com/sanand0/decision-replay)

_This private local tool keeps the decision summary up front; playback is optional, not a mandatory tour._

- **Build a compact decision view:** Added a local page with outcomes and evidence replay in [f6db2a6](https://github.com/sanand0/decision-replay/commit/f6db2a6). Takeaway: Lead with the conclusion and let readers inspect details.
- **Add a reusable note-taking skill:** Added guidance for extracting decision changes from meeting transcripts in [ae5ccc2](https://github.com/sanand0/decision-replay/commit/ae5ccc2). Takeaway: Keep decision logs distinct from broad summaries.
- **Protect local inputs:** The builder keeps real transcripts and generated pages out of Git. Takeaway: Make safe defaults easier than accidental publishing.

### [sanand0/aibuilders](https://github.com/sanand0/aibuilders)

_This knowledge site now exports a compact corpus to Drive; generated content gets its own lane._

- **Export structured notes:** Added a self-contained Markdown corpus in [b8b6225](https://github.com/sanand0/aibuilders/commit/b8b6225). Takeaway: Reuse the source data for both web and machine readers.
- **Verify Drive updates:** The exporter checks account, duplicate matches, and file checksum. Takeaway: Check identity and content before overwriting.
- **Separate output from the site:** Added the export to the build pipeline without placing it in the public site. Takeaway: Separate audiences and access rules.

## Lessons

- **Design for recovery:** Keep raw data, save progress safely, and make repair actions clear.
- **Make trust visible:** Show evidence, limits, and failure reasons instead of hiding them behind a score.
- **Use measurements carefully:** A benchmark or a few successful tests can guide decisions, but cannot prove every case.
- **Prefer clear defaults:** Make safe actions easy, and keep destructive or privacy-sensitive actions explicit.

## Suggestions

- Add end-to-end tests for the highest-risk flows: archive verification, exam score preservation, and local export deployment.
- Run the new browser and classroom tools on real phones before relying on simulated tests.
- Add clear retention and recovery notes wherever tools save private conversations, recordings, or student data.
- Review older setup instructions and generated docs after recent workflow changes, so examples match current commands and behavior.
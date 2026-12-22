---
title: "Find the gaps that leave users stuck."
description: "About to share a README, guide, skill, or site? Cold-eye gives your AI agent a repeatable review method. You get a report that quotes the problem, explains where a new user gets stuck, and tells you what to fix before the handoff."
order: 0
---

<section class="stage" id="one-example-illustrative" aria-label="Cold-eye overview">
<img class="eye" src="/art/eye.webp" alt="" width="1100" height="672">
<div class="copy">
<h1><span>Find </span><span>the gaps </span><span>that leave </span><span>users stuck.</span></h1>
<p class="lede">About to share a README, guide, skill, or site? Cold-eye gives your AI agent a repeatable review method. You get a report that quotes the problem, explains where a new user gets stuck, and tells you what to fix before the handoff.</p>
<a class="cta" href="/docs/install">Install Cold-eye</a>
<p>You decide which edits to make. Reviewing leaves the original files unchanged.</p>
</div>
<div class="tests" data-demo="case=sitter" aria-live="polite">
<label class="picker">Try it on <select data-pick="case"><option value="sitter">House-sitter notes</option><option value="recipe">A family recipe</option><option value="setup">A software setup guide</option></select></label>
<div class="test" data-show="case=sitter">
<div>
<h2>House-sitter notes with a step missing</h2>
<p>Let the dog out at 7.</p>
<p class="gap" aria-hidden="true"></p>
<p>Set the alarm when you leave.</p>
</div>
<div>
<h2>What Cold-eye reports</h2>
<p>Missing alarm code. The sitter lets the dog out, then has to guess how to lock up.</p>
</div>
<div>
<h2>After you make the edit</h2>
<p>Let the dog out at 7. The alarm code is on the card inside the pantry door. Set the alarm when you leave.</p>
</div>
</div>
<div class="test" data-show="case=recipe" hidden>
<div>
<h2>A recipe with a step missing</h2>
<p>Mix the dough and chill it for an hour.</p>
<p class="gap" aria-hidden="true"></p>
<p>Bake for 12 minutes.</p>
</div>
<div>
<h2>What Cold-eye reports</h2>
<p>Missing oven temperature. The baker chills the dough, then has to guess how hot the oven should be.</p>
</div>
<div>
<h2>After you make the edit</h2>
<p>Mix the dough and chill it for an hour. Heat the oven to 350°F. Bake for 12 minutes.</p>
</div>
</div>
<div class="test" data-show="case=setup" hidden>
<div>
<h2>A setup guide with a step missing</h2>
<p>Run <code>npm install</code>.</p>
<p class="gap" aria-hidden="true"></p>
<p>Launch the app.</p>
</div>
<div>
<h2>What Cold-eye reports</h2>
<p>Missing launch command. The reader installs the dependencies, then has to guess how to open the app.</p>
</div>
<div>
<h2>After you make the edit</h2>
<p>Run <code>npm install</code>, then <code>npm start</code>. Open the local URL printed in the terminal.</p>
<a href="/samples/setup-guide.cold-eye.md">Read the complete sample report</a>
</div>
</div>
</div>
</section>

The examples above are fictional. They show an illustrative review and the author’s edit, not a recorded tool run.

## What it reads, writes, and changes

| | |
| --- | --- |
| Reads | A finished skill, spec, page, package, site, or repo |
| Writes | `<name>.cold-eye.md` next to a file, or `cold-eye.md` at a system root. Chat only, if you ask |
| Changes | Nothing, unless you separately ask for an edit |

| Verdict | Means |
| --- | --- |
| **holds** | A newcomer can run the job from the file |
| **close** | Almost. A few edits to the file would close the gap |
| **fails a hostile read** | The reader still has to invent too much |

A repo, a package, or a site may get a split verdict: one for the main file read alone, one for all the files read together.

## Clean verdict (illustrative)

Labeled example. A one-page checklist that names the file, the output path, and when to stop.

```markdown
# Cold-eye — clean checklist

**Verdict:** holds

## Ranked changes

None.

## Protect

The four steps, and the line that says write `None.` when nothing is missing.
```

No invented faults. The file already tells a newcomer how to start, what to read, what to write, and when to stop.

## The first-run sample

[Get started](/docs/install) has you run Cold-eye on a four-step sample checklist, [until-ready.md](/samples/until-ready.md). Step 4 says to repeat the review “until ready” and never says what ready means. A run should produce something with this shape:

```markdown
# Cold-eye — review until ready

**Verdict:** fails a hostile read

## Ranked changes

1. **F-001** · test 10 — no_close
   Absent: the procedure, what “ready” means
   Cold reader: keeps repeating with no exit.
   Put: Name the readiness criterion, then hand the file over and stop.
```

How to check your result:

- The finding should point at step 4, the unresolved “until ready” condition.
- The checklist should be unchanged.
- Wording varies by model. Check the shape, not an exact match. A second finding, such as `notes.md` never being described, is fair if it points at the file.
- A corrected copy, [until-ready-fixed.md](/samples/until-ready-fixed.md), defines readiness and says when to stop. It should not get the step 4 finding.
- A failing verdict alone does not prove your agent loaded the skill. Check the agent's skill list, or ask it to quote the first heading of `SKILL.md`.

The repo's [`fixtures/`](https://github.com/Catalyst-Forge-LLC/coldeye/tree/main/fixtures) folder holds more sample subjects. Each has an `expected.md` naming the injected fault and the test that should catch it. The `clean` sample has no fault, so a wording-only finding on it is a miss.

## What it checks

Ten questions, in order. Rank by what a newcomer hits first.

1. Can the reader run the job as steps: start, read, write, stop? Stages and principles are not a procedure.
2. Are required names present: schema, filenames, write-back, and what done looks like? A placeholder the procedure never binds is a guess.
3. Do the files match each other, and does what shipped match the page?
4. If a claimed check needs a second command, is that command next to the claim?
5. Does a definition include a worked example and a do-not-emit case?
6. Would the discovery copy fire on a different job?
7. Are the same rules copied until they drift?
8. Are maintainer notes sitting on a buyer page?
9. Does the procedure say write X while the named tool destroys X?
10. Does the procedure say when to stop?

Leave sentence polish. Cheerleading and unfinished plans are a different review.

Cold-eye is a readiness pass. It is not a code audit, a security audit, or a test run, unless those actions are the subject's own claimed checks. [Detangler](https://detangler.dev) finds structural tangles after edits. [Smell Check](https://smellcheck.dev) reviews prose register. [Misemphasis](https://misemphasis.com) reviews likely readings. A failed contract is not a preference about wording or layout.

Built by [Catalyst Forge LLC](https://catalystforge.com/tools/). MIT.

<script src="/demo.js" defer></script>

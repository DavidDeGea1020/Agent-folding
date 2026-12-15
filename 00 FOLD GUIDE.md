# Fold the new-position build into Jarvis (cr87b_JOBJARVIS)

This replaces Jarvis's old "create a new position" feature with the one we built in Jarvis V2 version control. The update feature is left alone.

**What changes:**
- 10 old create topics are deleted.
- 14 new topics are added.
- One shared topic, Log Hard Stop, gets a 3-line edit (explained in Step 6).
- The CREATING A NEW POSITION section of the agent instructions is replaced, and one line in HARD STOPS changes.

**What doesn't change:**
- the 9 update topics;
- all flows and their inputs and outputs;
- the update part of the instructions.

Both agents live in the same environment. That means they already share the same AI Builder prompts and flows, so the prompts don't need copying.

---

## Step 0. Back up

1. Go to **Solutions** → your Jarvis solution → **Export solution**.
2. Choose **Unmanaged** and keep the file.

This is your rollback if anything goes wrong.

## Step 1. Add the missing tools to Jarvis

Jarvis already uses five of the prompts:
- Readiness Review
- Draft New Position
- Build KSAs
- Title Level Review
- Final Check

It also already uses three of the flows:
- Save New Position Request
- Get Job Title Catalog
- Get JD Details for Codes

Add the 5 it doesn't have yet:

1. Open **Jarvis** → **Tools** → **+ Add a tool**.
2. Add each of these, one at a time:
   - **Prompt:** Interpret Manager Reply
   - **Prompt:** Intake Reply
   - **Prompt:** Find Similar Jobs (the new one we made)
   - **Prompt:** Compare With Similar Jobs (the new one we made)
   - **Agent flow:** Look Up Supervisor
3. For each of the 5, open the tool's details and set it to be used **only when referenced by topics**.
4. Do the same for **Get Job Title Catalog** and **Get JD Details for Codes**, unless an update topic or another tool also uses them.

The old Find Similar Jobs topic used two prompts we no longer need. Leave them in place for now. You can remove them after Step 9 once everything works.

## Step 2. Delete the 10 old create topics

Go to **Topics**. For each topic below: **…** → **Delete** → confirm.

1. Create new position
2. Save new position intake
3. Draft new position
4. Build KSAs
5. Review title and level
6. Find Similar jobs
7. Review new position
8. Confirm New Position
9. Submit New Position
10. Record manager response

**Do not delete:**
- Log Hard Stop
- Start JD Update
- Begin First Section
- Show JD Section
- Draft Section Change
- Save section change
- Review jd update
- Review update title
- Submit JD Update
- Cancel or Switch JD Update

Log Hard Stop will show an error after this step, because it still reads a variable from the deleted topics. That's expected. Step 6 fixes it.

## Step 3. Create the 14 new topics (names only)

For each name below: **Topics** → **+ Add a topic** → **From blank** → rename it to the exact name → **Save**.

1. Create New Position
2. Continue New Position
3. NP Build Draft
4. NP Build KSAs
5. NP Apply Changes
6. NP Show Draft
7. NP Show KSAs
8. NP Final Review
9. NP Title and Comparison
10. NP Submit
11. NP Review Turn
12. NP Intake Turn
13. Show New Position Progress
14. Cancel New Position

Don't set triggers. The YAML sets them.

## Step 4. Check the schema names

The YAML refers to the topics by these schema names. Open each topic's **Details** to see its schema name.

| Topic | Expected schema name |
|---|---|
| Create New Position | cr87b_JOBJARVIS.topic.CreateNewPosition |
| Continue New Position | cr87b_JOBJARVIS.topic.ContinueNewPosition |
| NP Build Draft | cr87b_JOBJARVIS.topic.NPBuildDraft |
| NP Build KSAs | cr87b_JOBJARVIS.topic.NPBuildKSAs |
| NP Apply Changes | cr87b_JOBJARVIS.topic.NPApplyChanges |
| NP Show Draft | cr87b_JOBJARVIS.topic.NPShowDraft |
| NP Show KSAs | cr87b_JOBJARVIS.topic.NPShowKSAs |
| NP Final Review | cr87b_JOBJARVIS.topic.NPFinalReview |
| NP Title and Comparison | cr87b_JOBJARVIS.topic.NPTitleandComparison |
| NP Submit | cr87b_JOBJARVIS.topic.NPSubmit |
| NP Review Turn | cr87b_JOBJARVIS.topic.NPReviewTurn |
| NP Intake Turn | cr87b_JOBJARVIS.topic.NPIntakeTurn |
| Show New Position Progress | cr87b_JOBJARVIS.topic.ShowNewPositionProgress |
| Cancel New Position | cr87b_JOBJARVIS.topic.CancelNewPosition |

The one most likely to differ is **Create New Position**, because an older topic with nearly the same name was just deleted. Copilot Studio may add a suffix to it. If any name differs, send Claude the list and you'll get corrected files. You'll also notice in Step 5: a topic that refers to a wrong name fails to save.

## Step 5. Paste the YAML, in file order 01 → 14

For each topic:
1. Open the topic.
2. Click **…** → **Open code editor**.
3. Select all, then paste the matching file from `topics/`.
4. Click **Save**.

The order matters:
- Topic 01 creates the shared variables.
- Topic 02 creates `NP_Interp`.
- Topic 03 creates `NP_Draft`.
- Topic 04 creates `NP_KSAs`.

The later topics use all of these.

## Step 6. Fix Log Hard Stop (shared with updates)

**Why this is needed:** Log Hard Stop checks whether a new position is in progress by reading `Global.NewPosition` and `Global.NewPositionRequestID`. Those variables only existed in the deleted topics, so the topic now shows an error. Leaving it broken would also break hard-stop logging during updates.

1. Open **Log Hard Stop**.
2. Click **…** → **Open code editor**.
3. Select all, paste `topics/15 Log Hard Stop (edited).yaml`, and click **Save**.

This file is your topic with exactly three changes:
1. **Description:** "during a job description update" now replaces "update or a new position".
2. **The new-position check:** it now reads `Global.NP_Stage` from the new topics.
3. **One node removed:** the step that wrote `Global.NewPositionHardStops`. The new topics log new-position hard stops themselves.

During an update, the topic behaves exactly as before. It still writes to `Global.HardStopLog`.

## Step 7. Replace the agent instructions

1. Go to **Overview** → **Instructions** → **Edit**.
2. Select all, paste `Agent instructions (merged).txt`, and click **Save**.

Compared with your current text, only two things changed:
- **HARD STOPS:** the "Call Log Hard Stop…" sentence now says to call it only during an update.
- **CREATING A NEW POSITION:** the whole section is replaced with the one from the new build.

Every update and general line is unchanged. The text is 7,428 characters, under the 8,000 limit.

## Step 8. Check settings and the topic list

- **Settings → Generative AI:** orchestration is **Generative**.
- **Settings → Security → Authentication:** **Authenticate with Microsoft**. The Save flow needs `System.User.Email`.
- **Topics:**
  - All 14 new topics and Log Hard Stop are **On**.
  - No topic shows an error icon.
  - If another topic that wasn't in your zip (for example a greeting or a system topic) shows an error, it still refers to the old create feature. Send Claude its YAML.

## Step 9. Test

Click **Refresh** before each test.

**New position:** run Test run 6 word for word. You should see the same behaviour as the round 7 build:
- one question per turn, in order;
- the exempt request explained in the same message;
- a separate title-and-comparison turn;
- a final review where changes are applied;
- the card, then the confirmation with a request number.

**Update (smoke test):**
1. Start an update on any existing job and change one section.
2. During the update, ask "make it exempt".

The hard-stop explanation should appear as before, and the update should submit normally. This confirms Log Hard Stop and the update topics still work.

## Step 10. Solution and promotion

1. Go to **Solutions** → Jarvis.
2. Confirm the 14 new topics, the 4 prompts and Look Up Supervisor are in the solution. If not: **Add existing** → **Agent component / AI model / Cloud flow**.
3. Export and import to UAT and QA as usual.

The deleted topics leave the solution with the next export.

## Optional

- **Cancel or Switch JD Update** is an update topic, so I didn't edit it. Its description says "Never use to forget, cancel, or restart a NEW POSITION; that's Create New Position." The new-position topics handle cancel themselves, so this rarely matters. If you want it accurate, change "that's Create New Position" to "that's Cancel New Position". It's a description-only edit with no effect on update logic.
- **Jarvis V2 version control** has the same build and can stay as your test copy, or be retired.

## If you haven't applied round 7 to the prompts yet

The prompts are shared, so round 7's prompt edits only need doing once:
- Interpret Manager Reply
- Intake Reply
- Draft New Position
- Final Check

The topics in this package already include round 7.

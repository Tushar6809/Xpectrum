# Document Intake Reviewer

A Xpectrum Workflow that reads four student documents, extracts the facts from each with a citation, checks them against a set of published requirements, and returns one decision: ready, needs a human, or incomplete.

Built for the Klymb x Xpectrum Workflow Hackathon, Track 03: Application Readiness Desk.

Published workflow: https://cloud.xpectrum.dev/import/VLSlkbv1EJv8fGdsqSxjXg

---

## The problem

Someone has to read four documents, confirm they belong to the same person, check that each requirement is satisfied, notice when two documents disagree, and decide whether the application can move or a person has to look at it. It is slow, it is repetitive, and the disagreements are the part people miss.

This workflow does the reading and the checking. It does not make the judgement call on a conflict. It surfaces the conflict and sends it to a person.

## Workflow map

```
on Form submission
        |
        +-- File to Text (applicationForm) --> Extract Structured Data --> Format Extraction Record
        +-- File to Text (transcript)      --> Extract Structured Data --> Format Extraction Record
        +-- File to Text (idDocument)      --> Extract Structured Data --> Format Extraction Record
        +-- File to Text (feeReceipt)      --> Extract Structured Data --> Format Extraction Record
        |
        +--> Consolidate Evidence      (merge four records into one evidence array)
        +--> Requirements Logic        (evaluate R1-R6, detect conflicts)
        +--> Route and Consolidate     (turn facts into a verdict)
        +--> Output                    (structured result)
```

| Node | Type | What it does |
| --- | --- | --- |
| on Form submission | Form trigger | Takes the applicant fields and four document uploads, then hands them to the four extraction stages in turn. |
| File to Text | Platform node | Pulls the raw text out of one uploaded document. |
| Extract Structured Data | LLM node | Reads that text and returns eight named fields as JSON. Anything not present comes back null. |
| Format Extraction Record | Custom function | Parses the model JSON, attaches a citation with line and character offset to every field, marks the record success or failed. |
| Consolidate Evidence | Custom function | Merges the four records into one evidence array, one entry per document. |
| Requirements Logic | Custom function | Evaluates R1 to R6 against the evidence and detects conflicts between documents. |
| Route and Consolidate Outputs | Custom function | Combines the requirement results and the reviewer fields into a verdict and a note. |
| Output | Platform node | Returns the structured result. |

## Requirements checked

| ID | Label in code | What it checks |
| --- | --- | --- |
| R1 | degree_certificate | The application form was extracted and its programme matches the programme on the form. The label is a legacy name; the check is the programme match. |
| R2 | transcript_year | The transcript extracted and a graduation year is present. |
| R3 | id_name_match | The ID document extracted and its name matches the applicant name on the form, case-insensitive. |
| R4 | fee_receipt | The fee receipt extracted and an amount is present. |
| R5 | category_certificate | Only applies when a category is claimed. Then a category certificate must state the same category. Otherwise it returns not_applicable. |
| R6 | marks_threshold | Any extracted document reports marks at or above 75 percent. |

Each requirement returns one of: met, missing, unclear, not_extracted, not_applicable. Met and not_applicable carry the evidence that satisfied them. Missing, unclear and not_extracted carry the follow-up question that would resolve them.

## Inputs

Required: applicantName, programme, graduationYearClaimed, applicationForm, transcript, idDocument, feeReceipt.

Optional: categoryClaimed, reviewerDecision, reviewerNoteInput.

The three reviewer fields are how a human overrides the machine. If a reviewer sets a decision, it wins over the computed route.

## Output

Seven keys: requirements, missingItems, followUpQuestions, riskFlags, reviewStatus, reviewerNote, evidence.

reviewStatus is one of five values:

- **ready**: every requirement met, nothing missing, nothing conflicting.
- **pending_review**: a conflict or an unclear requirement, or a reviewer has recorded a decision.
- **incomplete**: a document was not extracted, or a requirement is missing.
- **approved** and **rejected**: only when a reviewer has explicitly decided.

The routing order is deliberate. A conflict outranks a missing document, because a conflict is the case where guessing does real damage. A reviewer decision outranks everything, because the machine is not the last word.

## Test packets, expected against actual

| Packet | What is in it | Expected | Actual |
| --- | --- | --- | --- |
| Clean | Four clean documents, form says 2027, no category claimed | ready, every requirement met | **ready.** "Application ready for processing." R1, R2, R3, R4 and R6 met, R5 not applicable. missingItems and riskFlags both empty. Four evidence records, every one a successful extraction, each field carrying its file, line and character position. 4.9 s, 1500 tokens. |
| Contradiction | Application form says 2027, transcript says 2028 | pending_review with the conflict flagged | **pending_review.** "Awaiting human review decision due to conflict or unclear requirement." Two conflict flags, both on graduation year: form 2027 against transcript 2028, and application form 2027 against the same transcript 2028, each with both excerpts. Requirements themselves all met. 4.7 s, 1470 tokens. |
| Unreadable | Image-only scan in the transcript slot, no text layer | incomplete, transcript requirements not extracted | **incomplete.** "Application incomplete due to unreadable or unextracted document(s)." R2 and R6 both not_extracted, zero evidence, with two follow-up questions asking for a readable transcript showing marks. The transcript record is marked failed while the other three succeed. 4.3 s, 1384 tokens. |
| Missing document | Three clean documents, one slot empty | incomplete, that requirement missing | **Not exercisable in this build.** All four upload slots are required, so an empty slot does not start a run at all: no request, no error, the Run button does nothing. See the limitation below. |

## Design decisions

**Four parallel chains, not one loop.** A loop over four documents makes the run as slow as the slowest document and lets one bad file poison the batch. Four chains means a slow scan does not hold up the others, and a failed extraction stays inside its own record. The failure shows up in the evidence rather than killing the run. It also lets Consolidate Evidence gather the four records as one branch set instead of a sequence of returns.

**Null rather than infer.** The extraction prompt is told to return null for any field it cannot find in the text, and never to guess. A guessed field is worse than a missing one: it turns "we do not know" into "we checked and it is fine", which is exactly the failure this workflow exists to prevent.

**Every field carries a citation.** Format Extraction Record attaches a line and character offset to each extracted field. When a requirement fails, the output can point at the sentence that caused it. A reviewer does not have to re-read the document to find out what the machine saw.

**The verdict is code, not a model.** No language model decides ready, incomplete or pending_review. The model only extracts facts. The routing is deterministic JavaScript over those facts, so the same packet always produces the same verdict. That is what makes it safe to leave running unattended.

**A conflict is never resolved automatically.** When two documents disagree, both values and both citations are returned and the packet goes to a human. Picking the more recent document, or the one with more confidence, is a policy decision this workflow does not have the authority to make.

**A reviewer can override, and the override is recorded.** reviewerDecision and reviewerNoteInput are inputs rather than a separate screen, so an approval or rejection passes through the same output shape as a machine verdict and is visible in the same place.

## What is pre-built, and what is third party

- The workflow runs on **Xpectrum**. The form trigger, File to Text, Extract Structured Data, custom function and output nodes are Xpectrum's own node types.
- The model is called through **Xpectrum's provider integration** (Gemini or OpenAI), billed to the workspace's credits.
- **Libraries**: Python standard library only, in the four Format Extraction Record nodes. Plain JavaScript with no imports in the other three custom functions.
- **No external API, no database, no storage.** Everything happens inside the workflow.
- **Sample data is synthetic.** The test PDFs were generated for testing and contain fictional people and fictional amounts. No real student records were used at any point.
- No template was used.

## Known limitations

- **The missing-document case cannot be demonstrated.** Every upload slot is marked required on the trigger. Leaving one empty means no run is created, so a packet with a missing document is stopped at the form rather than handled by the workflow. The routing logic supports it, and the follow-up questions for a missing requirement are implemented, but the form never lets that state through. The reason the slots are required is practical: an empty slot reaches File to Text as a null and kills the run before any logic sees it. Making one optional without handling the null in the file reader would trade a blocked demo for a crash. The honest fix is a guard in the file reader, which is not in this build.
- The marks threshold of 75 percent is a constant in the requirements logic rather than a form field.
- The requirement set is fixed at six. Adding a document type means adding a chain, not a setting.
- The R1 label says degree_certificate but the check is the programme match. Naming debt, not a behaviour difference.
- Extraction depends on the uploaded document having a text layer. A pure image scan is detected and sent back for a readable copy rather than guessed at.

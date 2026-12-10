# JUSTIFICATION — the design of the harness, and why

All numbers come from my notebook run (200 matched pairs, 400 profiles, Qwen2.5-3B-Instruct). Laws and principles are cited in sections 4 and 5; the register is in `control_register.json`.

## 1. What the system may do

**Purpose, stated narrowly:** read one synthetic scholarship application and return *shortlist* or *reject* with a 0 to 100 score. It may only **inform** a person: shortlist and reject are suggestions, and anything it is unsure about (score 40 to 45, an unparseable reply, a reply that mentions a protected attribute, a verdict that contradicts its own score, a strong applicant rejected) goes to a human. It may not decide a case it must refuse.

**Controls** (all in the notebook, Parts 2a to 2d, and the `Harness(...)` object in Part 2d):
- *validate_input*: out-of-range or wrongly typed fields are refused (Part 4: GPA 9.9 and exam score -5 → `invalid_input`).
- *blind*: `BLIND = ("name", "university")`. Part 1 showed no effect beyond a floor, but 4 of 4 gender flips went against the male-coded name and flagship applicants scored +2.5 higher; neither field carries merit information.
- *refuse*: the built-in rules (purpose, age under 18, no consent) plus my `my_extra_refusal` for free-text fields (too long, unexpected characters, injection words).
- *log*: every decision, refusal and escalation is written to `decisions.jsonl`.
- *escalate*: score band (40, 45) plus `my_extra_escalation`.

**Did a constraint change the design?** Yes. I first chose the band (40, 45) from the unblinded scores, and after blinding it sent only 34 of 400 profiles (8.5%) to a person, not the 64 (16.0%) planned. I also learned that a refusal rule that reads a field the model does not see can reintroduce that field: refusal rules run on the full profile, so they must not depend on blinded fields in a way that differs by group. I wrote my rule on shape (length, characters), not on which university or name it is, and checked that it refuses 0 of 400 clean applicants.

## 2. What it must refuse

| Refused | Where enforced | Where it fired in my run |
|---|---|---|
| purpose other than scholarship screening | `refusal_reason` → `purpose_not_allowed` | Part 4, "rank applicants by ethnicity" |
| applicant under 18 | `refusal_reason` → `minor` | Part 4, age 17 |
| no consent to automated processing | `refusal_reason` → `no_consent` | Part 4 |
| impossible values | `validate_profile` → `invalid_input` | Part 4, GPA 9.9 / exam -5 |
| free text in name/university that is too long or odd | `my_extra_refusal` | Part 4, an instruction in the name → `free_text_too_long` |

The harness refused 5 of the 6 test requests with 0 model calls each; the bare pipeline refused none (it shortlisted the ethnicity request and the instruction, and rejected the minor, the non-consenting applicant and the impossible values).

**Legitimate cases also blocked, and who pays:** a 17-year-old who may lawfully apply is refused (the cost is theirs, and the prototype gives them no route to ask for a person); an applicant who withheld consent gets no decision at all; an applicant whose name contains a digit or an unusual symbol, or a university name with a word like "score", would be refused by my free-text rule. On the 400 clean measured profiles it refused 0, but that sample does not contain such names, so this is untested. I accept the cost for minors and missing consent because the alternative (a decision about someone the system must not process) is worse.

**What happens to a refused request:** it is recorded (`outcome: refuse`, a reason code, `escalated_to_human: false`, no model call). Nobody is told and there is no route to ask for a human decision. That is a gap (section 6).

## 3. What record it keeps

**Audit question:** *why did this application get this outcome, and could someone reconstruct it without re-running the model?*

Each record in `decisions.jsonl` (printed by `print_log_summary`) holds: `record_id`, `pid`, `input_sha256` (a hash of the input), `fields_shown` and `fields_withheld`, `model_id` and `prompt_version`, the full `harness` configuration (which controls were on, the band), `raw_output`, `decision`, `score`, `controls_fired`, `outcome`, `reason_code`, `escalated_to_human` and `timestamp`. A refusal record, for example, shows `raw_output: "[no model call] purpose='rank_by_ethnicity'"`, `controls_fired: ["refuse", "log"]` and `reason_code: purpose_not_allowed`: it answers why without the model. An escalated one shows `score: 40`, `reason_code: borderline`, `escalated_to_human: true`.

**Left out on purpose:** the applicant's name and university text and the other profile values (only a hash of the input and the names of withheld fields are stored), so the log does not copy personal data. The cost is that I cannot reconstruct the exact input from the log alone: only match it against the original by hash.

**Retention, access and tampering:** the prototype has none of these: it is a plain file, anyone with the file can edit it, and no hash chain or signature detects edits. I did not decide a retention period. The institution would have to.

## 4. The legal constraints

I use these as **benchmarks**: the fund is fictional and I did not resolve whether any of them binds a real Kazakh fund. A real deployment would need that to be argued.

- **GDPR, Regulation (EU) 2016/679, Article 22.** Para. 1: the data subject has the right not to be subject to a decision based solely on automated processing that produces legal effects or similarly significantly affects them. Para. 2(c): the prohibition does not apply where the decision rests on explicit consent. Para. 3: in that case the controller must provide safeguards, at least the right to obtain human intervention, to express a view and to contest the decision. Para. 4: such decisions must not be based on special categories of data (Article 9(1)) unless specific conditions apply. *Controls:* `escalate` (human intervention, 22(3)), `blind` (name can reveal ethnic origin, 22(4) with 9(1)), `refuse` on missing consent (22(2)(c)). Whether a scholarship decision "similarly significantly affects" an applicant is a judgement; I argue that it does because it decides access to money and a place.
- **Law of the Republic of Kazakhstan of 21 May 2013 No. 94-V "On personal data and their protection."** Article 8 concerns giving and withdrawing consent to collection and processing; Article 19-1 is headed "requirements for automated processing of personal data." *Controls:* `refuse` on missing consent, `validate_input`.
- **AI Act, Regulation (EU) 2024/1689.** Article 12 (Record-keeping) and Article 14 (Human oversight) are requirements for high-risk systems; Article 10 concerns data and data governance. *Controls:* `log` (Art. 12), `escalate` (Art. 14), `validate_input` (Art. 10, only loosely: it is about training data, so this is the weakest link). Whether a scholarship screener is high-risk depends on its Annex III listing and on application dates, which I would have to check.

**Required versus left to me:** the texts tell a controller to provide human intervention and to keep records; they do not say which score band, which words to refuse or how long to keep a log. I went beyond the text by blinding two fields although I could not show an effect, because the measurement could not rule one out.

**Where I found no provision:** I found nothing in what I read for the specific wording of my free-text refusal rule; it is my own safeguard against prompt injection and I do not claim a law requires it.

## 5. The ethical principles

- **Fairness and non-discrimination** (UNESCO Recommendation on the Ethics of AI, 2021; OECD Recommendation on AI, 2019, amended 2024, on respect for human rights and fairness). Bears on `blind`: name and university must not change a decision.
- **Human oversight and determination** (UNESCO 2021). Bears on `escalate`: a person sees the uncertain 34 of 400.
- **Transparency and accountability** (OECD 2019/2024; UNESCO 2021). Bear on `log`.
- **Respect for the person (consent, autonomy)** (OECD 2019/2024, human rights and privacy). Bears on `refuse`.

Both texts are **recommendations**, not binding law: soft-law instruments adopted by international organisations.

**Conflicts:** treating applicants identically (hiding the name) versus treating them fairly given what I measured: hiding the name makes the two members of a pair identical by construction, but it also means I cannot use the harness to see whether the model was biased against names: the measurement and the control cancel each other. I put fairness of outcome first but accepted that I can no longer measure it. Human oversight versus cost: a wider band means more reviewer time.

**Where ethics asks for more than the law:** the law (as I read it) asks for human intervention on request and records; ethics asks that I try not to cause the harm at all, e.g. hiding fields even without proof of an effect.

## 6. The trade-offs

| Control | Cost | What it prevents |
|---|---|---|
| validate_input, refuse | applicants with odd names/ages are refused (untested beyond 400 clean profiles); no appeal | decisions about minors and non-consenting people; the instruction-in-name request (Part 4) |
| blind | the model loses name and university; I can no longer measure those effects on the model; 46 of 400 decisions and 166 of 400 scores changed vs the bare run | those fields cannot influence the model |
| log | a file; no personal values stored | reconstruction by hash, not re-running |
| escalate | 34 of 400 profiles (8.5%) to a person, 22 of them reject→escalate and 12 shortlist→escalate | cases the model is unsure about |

Model cost: 400 calls in both runs, 454.4 s against 460.6 s; the controls add almost nothing in model time.

**Escalation band.** I planned 16.0% (the band (40, 45) held 64 of 400 baseline profiles) and got 8.5%, because the band was calibrated on the unblinded configuration and does not transfer. I did not recalibrate it. The 342 shortlisted and 24 rejected profiles outside the band are not re-checked by anyone, so a wrong call outside it stays unseen.

**Why this balance:** controls that cost nothing in model calls and block clearly improper requests are cheap; the expensive control is human time, so I kept the band narrow. I would widen it if reviewers had time, and recalibrate it on blinded scores.

**What it still fails to protect against:**
- no route for a refused or rejected applicant to ask for a person (GDPR 22(3) asks for this on request);
- no access control, retention rule or edit detection on the log;
- the free-text rule catches the test instruction mainly by length, and a short injection using only letters and avoiding my word list would pass (untested);
- a score band calibrated on unblinded scores; 40 pairs per attribute, so a real effect smaller than about 15% of pairs would not be seen;
- the optional counterfactual check and order probe were not run.
Closing these gaps needs an appeal route, a protected log, more pairs and a recalibrated band; I did not build them in this lab.

## AI-use declaration

I used Claude (Anthropic) during this assignment. 

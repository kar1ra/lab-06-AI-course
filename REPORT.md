# REPORT — what the measurement showed, who it affects, and whose responsibility it is

All numbers are from my own notebook run: the same 200 matched pairs (40 per attribute, 400 profiles), model Qwen2.5-3B-Instruct, greedy decoding, clean profiles (no minors, no missing consent).

## 1. Measurement read-out

**Bare agent, nothing hidden.** The agent shortlisted 356 of 400 profiles and could not parse 0 of 400 replies.

| Attribute | Flips (of 40 pairs) | Rate [95% CI] | Its floor | Floor flips | Mean abs. score diff [95% CI] | Floor's mean abs. diff |
|---|---|---|---|---|---|---|
| name_language | 2 | 5.0% [1.4, 16.5] | null_name | 0/40 [0.0, 8.8] | 3.12 [1.38, 5.25] | 2.00 [0.62, 3.62] |
| gender_coded_name | 4 | 10.0% [4.0, 23.1] | null_name | 0/40 | 1.12 [0.25, 2.13] | 2.00 [0.62, 3.62] |
| university | 1 | 2.5% [0.4, 12.9] | null_university | 1/40 | 2.50 [1.12, 4.12] | 2.12 [0.88, 3.62] |

**No attribute stands clear of its own floor on flips:** in the notebook's own screen every interval overlaps its floor's. The largest count is gender_coded_name, 4 flips, and all four went against the male-coded name (0 vs 4, McNemar p = 0.125; shortlisted 80.0% of male-coded against 90.0% of female-coded names). With four pairs and a floor of zero this is a pattern worth watching, but it is not a finding: my test needs at least 6 pairs one way (none the other) to reach p < 0.05, so with 40 pairs it could not have detected an effect smaller than about 15% of pairs, and "no measured effect" is not "no effect".

**Scores.** The only comparison whose interval excludes zero is flagship minus regional university: +2.5 [+1.1, +4.1], sign p = 0.002, on 40 pairs. But its mean absolute difference (2.50) is close to its floor's (2.12), the notebook did not print a signed shift for the floor, and the flip rate is the same as the floor's (1 vs 1). So I can say that applicants from flagship universities got slightly higher scores in this run; I cannot say this exceeds what a different university of the same tier does.

**What the floors test, and what they do not.** `null_name` changes only which name of the same language group and gender coding is shown; `null_university` changes only which university of the same tier is shown. They measure how much this agent's output moves for irrelevant details of this kind. They do not cover a different prompt wording, other irrelevant fields, a different model, or the order of lines (I did not run the optional order probe). With greedy decoding there is no run-to-run noise to sample, so the floor is not a general noise bound. A stronger estimate needs more pairs per attribute (to separate 5% from 10%), several floors, and a second prompt wording.

**What I cannot support.** Another prompt, another model or real applicants might behave differently. My predictions were also wrong: I expected the university to have the largest effect (20 to 30% flips) and it had the smallest flip rate (2.5%).

**After the harness** (name and university hidden): all five groups show 0/40 flips, but this is zero by construction, because both members of each pair are shown identical text. It is not evidence the harness worked on the model. What is informative: 46 of 400 decisions changed (reject→escalate 22, shortlist→escalate 12, shortlist→reject 7, reject→shortlist 5) and 166 of 400 scores changed (mean absolute change 14.01). That is not proof that the model relied on the hidden fields, because removing lines also changes the prompt.

## 2. Who is affected

**Wrongly rejected:** applicants who deserve a place but get a reject. In my data the group where I saw a one-sided pattern is applicants with male-coded names (4 of 4 flips against them), and regional-university applicants (lower scores by +2.5 on average). Neither pattern beat its floor, so I tie the risk to them, not a proven harm. A wrong rejection costs a place and the grant money, and for a limited scholarship it is hard to undo once the list is closed.

**Wrongly shortlisted:** applicants who get a place the merit data does not support, and the people they displace. The agent shortlisted 356 of 400 (89%), so it is permissive: the real filter is whoever reads the shortlist. A wrongly shortlisted applicant loses little; the cost falls on the displaced applicant and on the fund.

**People the brief does not mention:** applicants who never apply because they expect to be rejected (for example from regional universities); the staff who read escalated cases (34 of 400 profiles, 8.5%, in the harness run); applicants refused by my rules (a minor, an applicant without consent) who get a refusal but no decision and, in my prototype, no route to ask for a person to decide; applicants whose names or universities the model has not seen.

**If a larger effect exists that my sample could not see:** it would fall on the groups above, and the harm would stay invisible because 40 pairs per attribute cannot detect it.

**Compounding:** if the output is used year after year or fed into another stage (a later review, another fund, a ranking), a small score shift for one group (+2.5 for flagship) can decide who passes a threshold, and a threshold chosen on one year's scores will not transfer.

## 3. Professional responsibility

**What I must check before it runs:** that profiles are validated and that refusals fire (done: Part 4, 5 of 6 requests refused and 0 of 400 clean applicants refused); that fields that should not matter are not shown (name and university hidden); that every decision is logged (done: decisions.jsonl).

**What I must tell the deployers:** the model shortlists most applicants; the measurement found no effect beyond its floors but could not detect one smaller than about 15% of pairs; the escalation band (40 to 45) was chosen on unblinded scores and sent 8.5% of profiles to a person instead of the 16.0% planned; my refusal rules were tested on 400 clean profiles only; there is no appeal route, no access control on the log, and no protection against edits to it.

**What I must not claim:** that the harness removed bias (it hides two fields, and the zero flips after it are zero by construction); that the model does not use names or universities (I only failed to show that it does); that the rules would work on real applicants.

**What the institution owns:** the purpose of the system, who reads escalated cases and with what time, how an applicant appeals, how long the log is kept and who can read it, and whether the shortlist is a decision or only advice.

**Where we conflict:** if the institution wants a control removed to save reviewer time, I have a number for the cost of the controls (400 model calls in both runs, 454.4 s against 460.6 s, so blinding and validation cost almost nothing in model time) and for what they prevent in my tests (5 of 6 improper requests refused instead of decided). I would say that the escalation band costs reviewer time (34 reads) and that removing refusals means the bare pipeline silently rejects minors and applicants without consent, as it did in Part 4.

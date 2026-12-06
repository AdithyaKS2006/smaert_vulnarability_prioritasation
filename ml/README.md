# ML part (Person A)
Goal

What it means: the one thing your model does, and how you check that it's good.
Facts: the model looks at a CVE and predicts whether attackers will exploit it. You measure it with precision@k, which asks: of the top k CVEs my model ranked highest, how many were really exploited? You compare it with two simple methods: ranking by CVSS score, and ranking by EPSS score.
Starter: "My model predicts ___ for each CVE. I measure it using ___ and compare it with ___ and ___."

IN SIMPLE ENGLISH:
Question it answers: what does your model do, and how do you know it's good?

Your model looks at a weakness (a CVE) and guesses: "Will attackers use this?"
To check it, you give the model a list of CVEs, and it puts the most dangerous ones at the top.
Precision@k asks: in my top 50 (k = 50), how many were really used by attackers? If 10 out of 50 were, the score is 10/50.
You compare your model with two simple methods: sorting by CVSS, and sorting by EPSS. If your model finds more real attacks in the top 50, it's better.

Label

What it means: the rule that gives each CVE the answer 1 ("exploited") or 0 ("not exploited"). The model learns from these answers.
Facts: a CVE is 1 if CISA adds it to the KEV list between day 31 and day 365 after its publication date. Otherwise it is 0.
Starter: "A CVE gets label 1 if ___. Otherwise it gets label 0."

IN SIMPLE ENGLISH:
Question it answers: how do we know the right answer for each CVE?

CISA keeps a list (KEV) of weaknesses that attackers really used.
If a CVE gets added to that list soon after it was published, its answer is 1 (exploited). If not, the answer is 0.
"Soon" means between day 31 and day 365 after the CVE was publish

Data period

What it means: which CVEs you use.
Facts: CVEs published from 2021-11-03 to 2025-11-28. KEV started on 2021-11-03, so older CVEs had no chance to be listed. And a CVE published after 2025-11-28 hasn't had a full 12 months yet.
Starter: "I use CVEs published from ___ to ___. I start on that date because ___. I stop on that date because ___."

IN SIMPLE ENGLISH:
Question it answers: which CVEs do we use?

Only CVEs published from 3 Nov 2021 to 28 Nov 2025.
Why start there: the KEV list only began on 3 Nov 2021. Before that, no CVE could be on it, so older CVEs would wrongly get the answer 0.
Why stop there: a CVE needs 12 months to prove itself. A CVE from last month hasn't had time to be added to the list yet.


Prediction date

What it means: we pretend to make our prediction on one fixed day for every CVE, and we may only use information that existed on that day.
Facts: the prediction date is 30 days after publication. Using anything we learned after that day would be cheating (this is called leakage).
Starter: "I make the prediction ___ days after publication. I may only use information that ___."

IN SIMPLE ENGLISH :
Question it answers: on which day do we pretend to make the guess?

30 days after the CVE was published.
The rule: we can only use facts that were known on that day.
Why: imagine a teacher guessing who will fail, but peeking at the final exam results first. That's cheating. Using information from after day 30 is the same cheating. It's called leakage.

Excluded CVEs

What it means: the CVEs you throw away, and why.
Facts: if a CVE is already in KEV before the prediction date, we already know it's exploited, so there is nothing to predict. Remove those.
Starter: "I remove CVEs that ___ because ___."
 
IN SIMPLE ENGLISH:
Excluded CVEs

Question it answers: which CVEs do we throw away?

If a CVE is already on the KEV list before day 30, we already know attackers use it. There's nothing left to predict, so we remove it.

FINALLY ONE EXAMPLE:

A CVE is published on 1 January 2023. The prediction day is 31 January.

Added to KEV on 10 January: already known, so we remove it.
Added on 15 February: inside the window, so answer = 1.
Never added: answer = 0.


# ML part (Person A)
Goal

What it means: the one thing your model does, and how you check that it's good.
Facts: the model looks at a CVE and predicts whether attackers will exploit it. You measure it with precision@k, which asks: of the top k CVEs my model ranked highest, how many were really exploited? You compare it with two simple methods: ranking by CVSS score, and ranking by EPSS score.
Starter: "My model predicts ___ for each CVE. I measure it using ___ and compare it with ___ and ___."

Label

What it means: the rule that gives each CVE the answer 1 ("exploited") or 0 ("not exploited"). The model learns from these answers.
Facts: a CVE is 1 if CISA adds it to the KEV list between day 31 and day 365 after its publication date. Otherwise it is 0.
Starter: "A CVE gets label 1 if ___. Otherwise it gets label 0."

Data period

What it means: which CVEs you use.
Facts: CVEs published from 2021-11-03 to 2025-11-28. KEV started on 2021-11-03, so older CVEs had no chance to be listed. And a CVE published after 2025-11-28 hasn't had a full 12 months yet.
Starter: "I use CVEs published from ___ to ___. I start on that date because ___. I stop on that date because ___."

Prediction date

What it means: we pretend to make our prediction on one fixed day for every CVE, and we may only use information that existed on that day.
Facts: the prediction date is 30 days after publication. Using anything we learned after that day would be cheating (this is called leakage).
Starter: "I make the prediction ___ days after publication. I may only use information that ___."

Excluded CVEs

What it means: the CVEs you throw away, and why.
Facts: if a CVE is already in KEV before the prediction date, we already know it's exploited, so there is nothing to predict. Remove those.
Starter: "I remove CVEs that ___ because ___."

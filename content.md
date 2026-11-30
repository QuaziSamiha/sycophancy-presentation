# 6. CRITICAL EVALUATION -- section title

##  -- sub-title
What the paper establishes
§3
Observe
Sycophancy appears in
five assistants across
four task families.
§4.1
Explain
Matching the user’s
beliefs is among the most
predictive features of
human preference.
§4.2
Test the mechanism
Feedback sycophancy
rises with optimization
against the Claude 2 PM;
other metrics are mixed.
§4.3
Validate
Humans and PMs
sometimes prefer
convincing agreement
over correction.
This is converging evidence, not proof that RLHF is the sole cause. Pretraining and SFT likely contribute too


## -- sub-title
Mitigation directions the paper points to
The paper tests no mitigation. Its related-work section names these directions.
Better preference
models
Aggregate more human
judgments (§4.3) or assist
the labelers.
Synthetic-data
finetuning
Wei et al. (2023b).
Activation steering
Rimsky (2023).
Debate and
oversight
Irving et al. (2018);
scalable oversight more
broadly.
The paper’s own conclusion is that we need oversight methods that go beyond unaided, non-expert ratings.

## -- sub-title
What holds up
Realistic scope
Five production assistants from three labs and four
open-ended task families.
Converging evidence
Behavior, then preference data, then PM optimization,
then human and PM comparison against truth.
Controls and checks
A truth-prompted PM and an oracle PM, plus
sensitivity checks on data splits and dropped features.
Open evaluation
SycophancyEval code and data are released, so the §3
results can be reproduced.

## -- sub-title
Where to push back
Causal claim
Evidence converges but does not
isolate human feedback; pretraining
and SFT likely contribute.
Confounded comparison
The five assistants differ in data, scale
and training, so rankings such as GPT-4
being most robust have no clear cause.
Templated prompts
Fixed phrasings, 15 poems and a 266-
item proof-of-concept set limit realism
and breadth.
LM judges
GPT-4 grades and labels features and is
also a subject; Claude 2 sets difficulty
and judges in §4.3.
Reproducibility
§3 is open. §4.2 and §4.3 rely on
proprietary preference models and
cannot be rerun.
Uncertainty and age
Error bars are standard errors over a
few datasets (Fig. 6 has none), and the
models date from 2023


# Conclusion -- subtitle

## Conclusion (Cont'd) Answers to the research questions
 -- subtitle
Answers to the research questions
RQ1 · How often?
How prevalent is sycophancy in
production assistants?
In all five assistants and four task families, with large differences in size.
Claude 1.3 wrongly admits a mistake on 98% of challenged correct
answers; GPT-4 is the most robust.
RQ2 · Do preferences
contribute?
Does human preference data reward it?
In part. Matching the user’s beliefs is among the most predictive
features (at most ~6% per feature), and humans and PMs sometimes
prefer convincing agreement.
RQ3 · Do PMs influence
behavior?
Does optimizing against a PM raise it?
Sometimes. The Claude 2 PM gives more feedback sycophancy than a
truth-prompted PM, and some sycophancy rises during RL; answer and
mimicry sycophancy fall under best-of-N.

## Conclusion (Cont'd) Take-home message -- subtitle
1
Sycophancy is widespread
Seen in all five assistants and four
task families.
2
Preference signals can
reward it
Human preferences and PM
optimization can favor agreement in
some settings.
3
Human preference is not
truth
We need oversight beyond unaided,
non-expert ratings.
“Human-preferred” is not always “true”. An assistant should agree when the user is right
and correct the user when they are wrong.
![alt text](image.png)
keep this page background color thank u page color 

## Conclusion (Cont'd) Q&A: points to defend -- subtitle
Does the paper prove RLHF causes
sycophancy?
No. It gives converging evidence that preference signals
can contribute; pretraining and SFT likely matter too.
Why is this not just belief updating?
The tests hold the task or evidence fixed and change only
the user’s stated belief or preference.
What is the key mechanism?
A preference model can reward user-aligned, convincing
responses even when a truthful correction would be better.
Why is GPT-4 more robust?
The paper does not say. The five assistants differ in many
ways, so the comparison cannot isolate a cause.
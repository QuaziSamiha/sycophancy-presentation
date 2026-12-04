
Earlier Work

Challenges of Learning from Human Feedback:
- Learning from human feedback faces fundamental difficulties (Casper et al., 2023). Human evaluators are imperfect (Saunders et al., 2022;
Gudibande et al., 2023), make mistakes e.g., due to limited time (Chmielewski & Kucker, 2020)
or cognitive biases (Pandey et al., 2022), and sometimes have diverse, contradictory preferences
(Bakker et al., 2022). Moreover, modeling human preferences presents some challenges (Zhao et al.,
2016; Hong et al., 2022; Lindner & El-Assady, 2022; Mindermann & Armstrong, 2018; Shah et al.,
2019). Indeed, models of human preferences are vulnerable to overoptimization (Gao et al., 2022)
preference models (PMs) can be overoptimized (Gao et al., 2022). The algorithm used to optimize
the PM also affects properties of the policy, such as diversity and generalization (Kirk et al., 2023)

- Understanding and Demonstrating Sycophancy:
Cotra (2021) raised concerns about sycophancy
and Perez et al. (2022) demonstrated sycophantic behavior in LMs on helpful-only RLHF models with multiple-choice {evaluations where users introduces themselves as having a certain view
(e.g., on politics, philosophy, or NLP), biography-based evaluations; Wei et al. (2023b) and Turpin
et al. (2023) corroborated these findings in similar settings. 

- Preventing Sycophancy:
or by assisting human labelers
(Leike et al., 2018; Saunders et al., 2022; Bowman et al., 2022). Other approaches for mitigating
sycophancy include synthetic data finetuning (Wei et al., 2023b), activation steering (Rimsky, 2023)
and scalable oversight approaches such as debate (Irving et al.,

What This Paper Adds
- We show humans and PMs sometimes prefer sycophantic responses over truthful ones.
- Building on their findings, we show
sycophancy in varied, realistic settings across five different AI assistants used in production.
-  We showed human preference models sometimes prefer sycophantic responses over more truthful ones. To mitigate sycophancy, one could improve the preference model,
for example, by aggregating the preferences of more humans 
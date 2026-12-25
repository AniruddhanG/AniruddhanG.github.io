---
permalink: /research/
title: "Research"
search: true
toc: true
toc_label: "On this page"
toc_sticky: true
description: "Research interests, papers, and course projects of Aniruddhan Ganesaraman, PhD candidate in Statistics & Operations Research at UNC Chapel Hill, focused on precision medicine, causal inference, and adaptive policy learning."
---

## Research Interests

My research is at the intersection of precision medicine, causal inference, and adaptive policy learning, with applications in healthcare. I am broadly interested in problems where rigorous statistical thinking can directly inform policy and intervention design.

Current projects include work on **adaptive treatment policies** using online learning in precision medicine (see our preprint [*Online V-Learning with Adaptive Longitudinal Data*](http://arxiv.org/abs/2611.32947)), and **causal inference with multiple instruments**, particularly over-identified instrumental variable settings — I'd be happy to discuss either in more depth. Feel free to [reach out](mailto:aniruddhan_ganesaraman@unc.edu), and see the [Recent News](/#recent-news) section on the homepage for the latest updates!

## Papers & Preprints

<ol class="submitted-papers" reversed start="5">

<li markdown="1">

*Online V-Learning with Adaptive Longitudinal Data*, joint work with [Michael R. Kosorok](https://mkosorok.web.unc.edu) — preprint.

<div class="paper-links">
<a class="paper-box" href="http://arxiv.org/abs/2611.32947" target="_blank" rel="noopener">arXiv ↗</a>
<button type="button" class="paper-box" aria-expanded="false" aria-controls="abstract-box-online-vlearning" onclick="toggleBox('abstract-box-online-vlearning', this)">Abstract</button>
<button type="button" class="paper-box" aria-expanded="false" aria-controls="bibtex-box-online-vlearning" onclick="toggleBox('bibtex-box-online-vlearning', this)">BibTeX</button>
</div>

<div id="abstract-box-online-vlearning" class="content-box" style="display:none;">
<p>Reinforcement learning methods for estimating optimal dynamic treatment regimes are increasingly applied in mobile health (mHealth), where treatment decisions are made continually. Luckett et al. (2020) proposed V-learning, which estimates an optimal policy from offline trajectories. In practice, mHealth policies are updated online. Batch updating, in which the policy is re-estimated after each block of new data, is a tractable middle ground between offline learning and updating after every observation. However, because each batch's treatment policy is estimated from data pooled across patients in earlier batches, the resulting data are adaptively collected and patient trajectories are dependent, a setting that offline theory does not address. We develop statistical theory for V-learning in this setting with varying, deterministic batch sizes. For each fixed batch, as the number of patients grows, we establish uniform consistency of the estimated value function, consistency of the estimated policy, a functional central limit theorem over the policy class, asymptotic normality of the estimated value of the learned policy, and a consistent variance estimator. To first order, the online procedure performs as well as an oracle that deploys the optimal policy after the first batch. With the number of patients fixed and the number of batches growing, the estimated value function and policy remain consistent under a persistent identifiability condition. In simulations, as the number of patients grows with the number of batches fixed, confidence intervals attain near-nominal coverage under adaptive assignment and the online procedure closely matches the oracle. With a small cohort followed over many batches, the learned policies improve steadily.</p>
</div>

<div id="bibtex-box-online-vlearning" class="content-box" style="display:none;">
<pre><code id="bibtex-code-online-vlearning">@unpublished{ganesaraman2026onlinevlearning,
  author        = {Ganesaraman, Aniruddhan and Kosorok, Michael R.},
  title         = {Online V-Learning with Adaptive Longitudinal Data},
  year          = {2026},
  eprint        = {2611.32947},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2611.32947}
}</code></pre>
<button type="button" class="bibtex-copy-btn" onclick="copyBibtex('bibtex-code-online-vlearning', this)">Copy BibTeX</button>
</div>

</li>

<li markdown="1">

*Heterogeneous Causal Effects of Social Determinants of Health on Cardiovascular Health Across Sociodemographic Characteristics*, joint work with [Andong Wang](https://www.linkedin.com/in/andong-wang), [Rachel M. Vaughn](https://scholar.google.com/citations?hl=en&user=w70V18IAAAAJ&view_op=list_works&sortby=pubdate), [Safoora Masoumi](https://scholar.google.com/citations?user=hkMxKQEAAAAJ&hl=en), and [Iheoma U. Iruka](https://www.iheomairuka.com) — submitted to [American Journal of Public Health](https://ajph.aphapublications.org).

<div class="paper-links">
<button type="button" class="paper-box" aria-expanded="false" aria-controls="abstract-box-sdoh-cardiovascular" onclick="toggleBox('abstract-box-sdoh-cardiovascular', this)">Abstract</button>
</div>

<div id="abstract-box-sdoh-cardiovascular" class="content-box" style="display:none;">
<p><strong>Objectives.</strong> To determine whether social determinants of health (SDOH) affect cardiovascular health directly or through healthcare utilization, and whether these pathways vary by sociodemographic characteristics.</p>
<p><strong>Methods.</strong> We analyzed National Health and Nutrition Examination Survey data from US adults (n = 5,840), 2017 – 2018. Latent class analysis characterized SDOH burden into 4 classes and healthcare utilization into 2 classes. We estimated causal effects using augmented inverse probability weighting with cross-fitted, machine learning-based propensity scores, decomposed effects into direct and utilization-mediated pathways, and examined effect modification by subgroup.</p>
<p><strong>Results.</strong> Moving from the worst to the best SDOH profile increased Life's Composite 9 (LC9) cardiovascular scores by 6.5 points (95% CI = (4.7, 8.2)). Only 6.0% (95% CI = (1.0%, 11.0%)) was mediated by healthcare utilization. Non-Hispanic White adults showed a larger benefit (+11.2) than Mexican American adults (+1.9).</p>
<p><strong>Conclusions.</strong> Social disadvantage affects cardiovascular health mainly through direct pathways, with effects that differ by race and ethnicity.</p>
<p><strong>Policy Implications.</strong> Expanding healthcare access alone is unlikely to meaningfully reduce the SDOH–health gap; investments in income and housing inequities, and attention to factors most salient for racially minoritized populations, are also needed.</p>
</div>

</li>

<li markdown="1">

*Discussion of "Hypothesis Testing for Treatment Effect Heterogeneity via an Adaptively Augmented Debiased Estimator"*, joint work with [Annika Clevens](https://www.linkedin.com/in/annika-cleven/), [Xinyi Li](https://sites.google.com/view/li-xinyi), [Margaret Hoch](https://www.linkedin.com/in/molly-hoch/), [Keshav Saxena](https://www.linkedin.com/in/keshav-saxena-9494b6206/), [Matthew Egberg](https://www.med.unc.edu/pediatrics/people/matthew-egberg-md-mph-mmsc/), [Bryce Rowland](https://sph.unc.edu/adv_profile/bryce-rowland/), and [Michael R. Kosorok](https://mkosorok.web.unc.edu) — published in [ASA Discoveries](https://www.tandfonline.com/journals/uasd20).

<div class="paper-links">
<a class="paper-box" href="https://www.tandfonline.com/doi/full/10.1080/30681618.2026.2722285" target="_blank" rel="noopener">Paper ↗</a>
<button type="button" class="paper-box" aria-expanded="false" aria-controls="abstract-box-asa-discoveries" onclick="toggleBox('abstract-box-asa-discoveries', this)">Abstract</button>
</div>

<div id="abstract-box-asa-discoveries" class="content-box" style="display:none;">
<p>In this discussion, we study the contributions of Takeishi and He (2026) and the potential applications and extensions of their nonparametric test for treatment effect heterogeneity. In particular, we outline how a clinical trial may be designed using this hypothesis to detect heterogeneous treatment effects, and compare it with other trial objectives. Additionally, we detail an extension of this hypothesis to identify the key covariates that drive heterogeneity.</p>
<p style="font-size:0.85em; margin-top:0.8em;"><strong>Reference:</strong> Takeishi, S. &amp; He, X. (2026), "Hypothesis testing for treatment effect heterogeneity via an adaptively augmented debiased estimator", <em>ASA Discoveries</em>.</p>
</div>

</li>

<li markdown="1">

*Proactive Inpatient Bed Requests for Emergency Department Admissions*, joint work with [Qian Cheng](https://www.linkedin.com/in/qian-cheng-552978147/), [Nilay Tanik Argon](https://nta.web.unc.edu), and [Serhan Ziya](https://ziya.web.unc.edu) — submitted to [Manufacturing & Service Operations Management](https://pubsonline.informs.org/journal/msom).

<div class="paper-links">
<a class="paper-box" href="https://arxiv.org/abs/2607.15432" target="_blank" rel="noopener">arXiv ↗</a>
<a class="paper-box" href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7115720" target="_blank" rel="noopener">SSRN ↗</a>
<button type="button" class="paper-box" aria-expanded="false" aria-controls="abstract-box-proactive-beds" onclick="toggleBox('abstract-box-proactive-beds', this)">Abstract</button>
<button type="button" class="paper-box" aria-expanded="false" aria-controls="bibtex-box-proactive-beds" onclick="toggleBox('bibtex-box-proactive-beds', this)">BibTeX</button>
</div>

<div id="abstract-box-proactive-beds" class="content-box" style="display:none;">
<p><strong>Problem definition:</strong> Emergency department (ED) boarding occurs when patients admitted to the hospital remain in the ED while waiting for inpatient beds. Boarding is viewed as a major driver of ED crowding and has been associated with poor patient outcomes. We propose a framework to help EDs reduce boarding time and total length of stay by using information about current ED patients and hospital bed availability to proactively request inpatient beds before admission decisions are finalized.</p>
<p><strong>Methodology/results:</strong> We formulate the problem as a Markov decision process in which predictions of each patient's probability of hospital admission and time to disposition are aggregated to guide early inpatient bed requests. This formulation leads to three data-driven policies based on approximate dynamic programming, reinforcement learning, and a newsvendor-type approach. Using a simulation model based on data from a large ED, we evaluate these policies across a wide range of settings. The simulation study shows that proactive aggregate bed requests can reduce average boarding times for admitted patients by 30–70% and average length of stay for all ED patients by 6–15%, while creating only modest idle time for prepared inpatient beds. The newsvendor heuristic provides the most attractive tradeoff between ED performance and inpatient bed idle time, whereas the reinforcement learning-based heuristic produces smoother bed-request patterns when stability in downstream hospital processes is especially important.</p>
<p><strong>Managerial implications:</strong> Our work shows how EDs can use prediction tools to make proactive, ED-level bed-request decisions that improve ED operations while helping managers balance reductions in ED delays against limited idle time for prepared inpatient beds. Our findings also illustrate the value of evaluating both simple myopic heuristics and more sophisticated reinforcement learning-based approaches in this operational problem, since each can offer distinct advantages depending on the performance measures and implementation constraints most important to managers.</p>
</div>

<div id="bibtex-box-proactive-beds" class="content-box" style="display:none;">
<pre><code id="bibtex-code-proactive-beds">@unpublished{cheng2026proactivebeds,
  author        = {Cheng, Qian and Argon, Nilay Tanik and Ganesaraman, Aniruddhan and Ziya, Serhan},
  title         = {Proactive Inpatient Bed Requests for Emergency Department Admissions},
  note          = {Submitted to Manufacturing \&amp; Service Operations Management},
  year          = {2026},
  eprint        = {2607.15432},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2607.15432}
}</code></pre>
<button type="button" class="bibtex-copy-btn" onclick="copyBibtex('bibtex-code-proactive-beds', this)">Copy BibTeX</button>
</div>

</li>

<li markdown="1">

*Data Driven Block Replacement Scheduling*, joint work with [Vidyadhar Kulkarni](https://vkulkarn.web.unc.edu) — submitted to [Operations Research](https://pubsonline.informs.org/journal/opre).

<div class="paper-links">
<a class="paper-box" href="https://arxiv.org/abs/2607.15229" target="_blank" rel="noopener">arXiv ↗</a>
<a class="paper-box" href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7010598" target="_blank" rel="noopener">SSRN ↗</a>
<button type="button" class="paper-box" aria-expanded="false" aria-controls="abstract-box-block-replacement" onclick="toggleBox('abstract-box-block-replacement', this)">Abstract</button>
<button type="button" class="paper-box" aria-expanded="false" aria-controls="bibtex-box-block-replacement" onclick="toggleBox('bibtex-box-block-replacement', this)">BibTeX</button>
</div>

<div id="abstract-box-block-replacement" class="content-box" style="display:none;">
<p>We develop data-driven algorithms for maintaining N independent identical machines under a block replacement policy, in which each machine is replaced upon failure and all machines are jointly replaced at regular intervals of length k. The goal is to learn the cost-minimizing interval k* from operational data when the lifetime distribution is unknown. At each decision epoch, the operator selects k ∈ {1, 2, …, K}, observes the resulting failure history (a mixture of complete and right-censored lifetimes) and incurs a per-unit-time cost governed by the renewal function. We formulate this as a stochastic multi-armed bandit and propose Hoeffding- and Bernstein-based lower-confidence-bound algorithms achieving O(K log T) regret, matching the Lai–Robbins lower bound. Exploiting a nested observation property unique to block replacement, correlated variants attain O((K - k*) log T) regret and require only O(1) direct pulls of suboptimal arms k &lt; k*. A complementary Kaplan–Meier renewal algorithm estimates the lifetime distribution nonparametrically from censored data, achieving almost-sure policy consistency and empirically near-zero incremental regret at long horizons. We additionally analyze two average-cost MDPs: a time-elapsed formulation establishing that block replacement is optimal within its policy class for any lifetime distribution, and an age-vector formulation proving a monotone threshold structure under increasing failure rate distributions and providing a gold-standard cost benchmark. Numerical experiments confirm the theoretical ordering and reveal structural cost gaps between optimal block and age-dependent replacement.</p>
<p>Code for replication is publicly available at <a href="https://github.com/AniruddhanG/Block-Replacement-Scheduling" target="_blank" rel="noopener">this GitHub repository</a>.</p>
</div>

<div id="bibtex-box-block-replacement" class="content-box" style="display:none;">
<pre><code id="bibtex-code-block-replacement">@unpublished{ganesaraman2026blockreplacement,
  author        = {Ganesaraman, Aniruddhan and Kulkarni, Vidyadhar},
  title         = {Data Driven Block Replacement Scheduling},
  note          = {Submitted to Operations Research},
  year          = {2026},
  eprint        = {2607.15229},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2607.15229}
}</code></pre>
<button type="button" class="bibtex-copy-btn" onclick="copyBibtex('bibtex-code-block-replacement', this)">Copy BibTeX</button>
</div>

</li>

</ol>

<script>
function toggleBox(id, btn) {
  var el = document.getElementById(id);
  if (!el) return;
  var expanded = el.style.display === 'block';
  el.style.display = expanded ? 'none' : 'block';
  if (btn) btn.setAttribute('aria-expanded', String(!expanded));
}
function copyBibtex(id, btn) {
  var text = document.getElementById(id).innerText;
  navigator.clipboard.writeText(text).then(function () {
    var original = btn.innerText;
    btn.innerText = 'Copied!';
    setTimeout(function () { btn.innerText = original; }, 1500);
  });
}
</script>

<style>
.submitted-papers { padding-left: 1.4em; }
.submitted-papers li { margin-bottom: 1.6em; }
.paper-links { display: flex; flex-wrap: wrap; gap: 0.6em; margin: 0.7em 0; }
.paper-box { display: inline-block; padding: 0.35em 0.9em; border: 1px solid currentColor; border-radius: 4px; font-size: 0.9em; font-weight: 600; text-decoration: none; background: none; cursor: pointer; color: inherit; }
.paper-box:hover { opacity: 0.7; }
.content-box { border: 1px solid rgba(128,128,128,0.35); border-radius: 4px; padding: 0.8em 1em; margin: 0 0 0.8em; font-size: 0.92em; }
.content-box pre { margin: 0 0 0.6em; white-space: pre-wrap; }
.content-box p:last-child { margin-bottom: 0; }
.bibtex-copy-btn { padding: 0.25em 0.7em; border: 1px solid currentColor; border-radius: 4px; background: none; cursor: pointer; font-size: 0.85em; color: inherit; }
</style>

## Course Projects in UNC

Course projects have been an important part of my research development at UNC. They have allowed me to collaborate, engage seriously with open problems, replicate and extend results from the literature, and explore areas adjacent to my dissertation work.

| Semester | Course | Project Title | Materials
|---|---|---|---|
| Spring 2026 | HPM 883 (Causal Machine Learning) | Benchmarking Estimators of Local Average Treatment Effect | [GitHub Repo](https://github.com/AniruddhanG/LATE-Estimators) |
| Fall 2025 | BIOS 777 (Precision Medicine) | Deep RL for Personalized Treatment Recommendation ([Main Paper](https://pubmed.ncbi.nlm.nih.gov/35716038/)) | [Report](https://www.dropbox.com/scl/fi/je9dhasw81ixf0meo6tt5/777_Final_Report.pdf?rlkey=inwtdo669vr9bop3rdcna5vpq&st=3c6j3yx9&dl=0) \| [Slides](https://www.dropbox.com/scl/fi/vnufm09mal1xnt1asr66h/777_Slides.pdf?rlkey=3hfw0icnn174ftghqkcc472p8&st=f675pe2f&dl=0) | 
| Fall 2025 | STOR 743 (Reinforcement Learning and MDP) | Deep RL for Personalized Treatment Recommendation ([Main Paper](https://pubmed.ncbi.nlm.nih.gov/35716038/)) | [Report](https://www.dropbox.com/scl/fi/1vssghwf6dpy627coo1z3/743_Final_Report.pdf?rlkey=qifcpiqk78poflt8gmnefat6f&st=7bul3c0u&dl=0) \| [Slides](https://www.dropbox.com/scl/fi/jtph8688sdn0oueu8bfip/743_Slides.pdf?rlkey=8j8fl38vlzwk2o6p55fkf2lza&st=tgmqxrrp&dl=0) | 
| Fall 2025 | STOR 664 (Applied Statistics I) | NFL Resource Allocations | [GitHub Repo](https://github.com/AniruddhanG/UNC-STOR-664-Fall-2025-Project-NFLAllocation/tree/main) |
| Spring 2026 | STOR 672 (Simulations) | Possible causes for increased boarding times | [Report](https://www.dropbox.com/scl/fi/lmv68uy5j1aab0fvzlwxo/672_Project_Report.pdf?rlkey=3p5ahum4cevxlhy49tk3t1zs1&st=dp5qnzhx&dl=0) \| [Slides](https://www.dropbox.com/scl/fi/9h5vhdoil55rkw79xcsii/672-Presentation.pdf?rlkey=yob1jvu580f1v0augc8s38hgt&st=vdr6o2mi&dl=0) | 
| Fall 2024 | STOR 634 (Probability I) | Bayesian NPI of Topic Hierarchies | [Report](https://www.dropbox.com/scl/fi/9fi42vt18eww5k3yxakq0/634_Project_Final_Report.pdf?rlkey=rqin9ty8qd3jn5mlqqn556tso&st=fhq279lj&dl=0) | 

## Conferences & Workshops Attended

Early in my PhD, I have made a deliberate effort to attend conferences and workshops across a variety of areas. I find that broad exposure to different communities and methodologies helps me find my footing and think more creatively about my own work.

| Conference / Workshop | Location | Date | Notes |
|---|---|---|---|
| [American Causal Inference Conference (ACIC) 2027](https://sci-info.org/) | Pittsburgh, PA | Feb 2027 | *Upcoming* — Presenting *Online V Learning with Deterministic Batch Sizes* with [Michael R. Kosorok](https://mkosorok.web.unc.edu) |
| [StatFin Joint Research Meeting 2026](https://statfin.cmi.ac.in/ISBIS2026/program.html) | Chennai, India | Dec 2026 | Presented talk on *Online V-Learning with Adaptive Longitudinal Data* with [Michael R. Kosorok](https://mkosorok.web.unc.edu) [[Slides](/assets/files/talks/Online_V_Learning_StatFin2026.pdf)]; held at [Chennai Mathematical Institute](https://www.cmi.ac.in) |
| [INFORMS Annual Meeting](https://meetings.informs.org/wordpress/annual/) | San Francisco, CA | Nov 2026 | Invited speaker in the session *In Honor of the Retirement of Prof. Vidyadhar G. Kulkarni: Stochastic Models and Their Impact on Service Operations*; presented *Data Driven Block Replacement Scheduling* with [Vidyadhar Kulkarni](https://vkulkarn.web.unc.edu) [[Slides](/assets/files/talks/Block_Replacement_INFORMS2026.pdf)] |
| [2nd Annual Graduate Research Symposium](https://gradschool.unc.edu/students/events/graduate-research-symposium/) | Chapel Hill, NC | Oct 2026 | Presented poster on *Proactive Inpatient Bed Requests for Emergency Department Admissions* with [Qian Cheng](https://www.linkedin.com/in/qian-cheng-552978147/), [Nilay Tanik Argon](https://nta.web.unc.edu), and [Serhan Ziya](https://ziya.web.unc.edu) [[Poster](/assets/files/posters/ED_Boarding.pdf)]; part of [UNC Research Week](https://researchweek.unc.edu) |
| [2026 NC Triangle Research Regional Exchange](https://ncanalytics.informs.org) | Raleigh, NC | Sep 2026 | Presented by [Serhan Ziya](https://ziya.web.unc.edu) on our joint work, *Proactive Inpatient Bed Requests for Emergency Department Admissions*, with [Qian Cheng](https://www.linkedin.com/in/qian-cheng-552978147/) and [Nilay Tanik Argon](https://nta.web.unc.edu) |
| [Data Science Day 2026](https://sdis.unc.edu/event/data-science-day-2026/) | Chapel Hill, NC | Sep 2026 | Presented poster on *Proactive Inpatient Bed Requests for Emergency Department Admissions* with [Qian Cheng](https://www.linkedin.com/in/qian-cheng-552978147/), [Nilay Tanik Argon](https://nta.web.unc.edu), and [Serhan Ziya](https://ziya.web.unc.edu) [[Poster](/assets/files/posters/ED_Boarding.pdf)]; awarded second place in the poster competition |
| [YinzOR 2026 Student Conference](https://yinzor.cmuinforms.org) | Pittsburgh, PA | Aug 2026 | Presented poster on *Proactive Inpatient Bed Request Policies for Emergency Departments* with [Qian Cheng](https://www.linkedin.com/in/qian-cheng-552978147/), [Nilay Tanik Argon](https://nta.web.unc.edu), and [Serhan Ziya](https://ziya.web.unc.edu) [[Poster](/assets/files/posters/ED_Boarding.pdf)]; awarded first place in the poster competition; organized by the [CMU INFORMS Student Chapter](https://cmuinforms.org) at [Carnegie Mellon University's](https://www.cmu.edu) [Tepper School of Business](https://www.cmu.edu/tepper) |
| [INFORMS Simulation Society Research Workshop](https://isim2026.ise.ncsu.edu) | Raleigh, NC | Jul 2026 | Presented poster on *Proactive Inpatient Bed Requests for Emergency Department Admissions* with [Qian Cheng](https://www.linkedin.com/in/qian-cheng-552978147/), [Nilay Tanik Argon](https://nta.web.unc.edu), and [Serhan Ziya](https://ziya.web.unc.edu) [[Poster](https://www.dropbox.com/scl/fi/cpaem7vt410y20eikqvk3/Poster-ED-Boarding.pdf?rlkey=vynqmysv0wh35k1o5d74pwllr&st=qef2sh1a&dl=0)]|
| [INFORMS Healthcare Conference](https://meetings.informs.org/wordpress/healthcare/) | Raleigh, NC | Jul 2026 | Presented talk on *Proactive Inpatient Bed Requests for Emergency Department Admissions* with [Qian Cheng](https://www.linkedin.com/in/qian-cheng-552978147/), [Nilay Tanik Argon](https://nta.web.unc.edu), and [Serhan Ziya](https://ziya.web.unc.edu) [[Slides](https://www.dropbox.com/scl/fi/xu8muif4xromjvtesoz25/INFORMS-Healthcare-ED-Boarding.pdf?rlkey=oxlydq7mk1bmjoj0v41goym5m&st=8oy5geln&dl=0)]|
| [American Causal Inference Conference (ACIC) 2026](https://sci-info.org/2026-meeting-2/) | Salt Lake City, UT | May 2026 | Presented latebreaker poster *Estimation of a Common Local Average Treatment Effect with Multiple Instruments* with [Patrick Lopatto](https://lopat.to) and [P. M. Aronow](https://pmaronow.github.io); awarded Honorable Mention in the [Tom Ten Have poster competition](https://sci-info.org/tom-ten-have-award/) |
| [Conference on Extreme Value Analysis (EVA 2025)](https://eva2025.unc.edu/) | Chapel Hill, NC | Jun 2025 | Volunteered; first exposure to the breadth of extreme value theory and its applications across climate science, public health, and finance |
| [DAIR³](https://dair-3.org/) | Jackson, MS | May 2025 | NIH-supported weeklong bootcamp on rigorous and reproducible biomedical data science; held at [Jackson State University](https://www.jsums.edu) |
| Mini-course by [Prof. Remco van der Hofstad](https://www.win.tue.nl/~rhofstad/) | Chapel Hill, NC | Oct 2024 | Short course on *Dynamic Processes on Networks*, hosted by the STOR department at UNC |
| [Advanced Instructional School in Stochastic Processes (AISSP)](https://www.atmschools.org/) | Bhubaneswar, India | Jun 2023 | Intensive three-week school on Brownian motion, martingales, and measure theory; held at [NISER Bhubaneswar](https://www.niser.ac.in/) [[Notes & Problem Sets](https://www.dropbox.com/scl/fo/fr94odgb62io82879a85k/h?rlkey=b5osk4fzozj0135oa01eayxb2&e=1&dl=0)] |
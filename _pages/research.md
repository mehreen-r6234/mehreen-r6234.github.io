---
title: "Research"
permalink: /research/
layout: personal
hide_title: true
---

<section class="research" aria-labelledby="research-interests" markdown="1">
<h2 id="research-interests"><span aria-hidden="true">01</span> Research interests</h2>

My interest in applied machine learning began with my undergraduate research in bioinformatics, where I explored the use of machine learning for RNA transcript classification. Since then, my professional experience has taken me from evaluating computer vision models to developing AI agents for enterprise workflows.

Working with these systems has made me increasingly interested in understanding how intelligent systems perform in real-world environments and how their reliability, interpretability, and practical usefulness can be improved.

Growing up in Bangladesh, I've been particularly conscious of challenges surrounding access to healthcare, environmental degradation, and social inclusion. These experiences have shaped my interest in interdisciplinary research that explores how technology can address societal and environmental challenges, while considering the broader implications of its adoption.

<div class="interest-group">
  <h3>Core interests</h3>
  <details name="core-interests">
    <summary>Artificial Intelligence &amp; Machine Learning</summary>
    <p>How well do machine learning models generalize across different datasets, populations, and real-world environments?</p>
  </details>
  <details name="core-interests">
    <summary>Reliable and Responsible AI</summary>
    <p>How can intelligent systems be made more transparent and accountable, particularly when their predictions influence consequential decisions?</p>
  </details>
  <details name="core-interests">
    <summary>Data Science &amp; Engineering</summary>
    <p>How do data quality, representation, and availability influence the reliability of data-driven systems?</p>
  </details>
</div>

<div class="interest-group">
  <h3>Interdisciplinary interests</h3>
  <details name="interdisciplinary-interests">
    <summary>AI for Healthcare</summary>
    <p>How can AI support early disease detection and improve access to affordable healthcare in resource-constrained settings?</p>
  </details>
  <details name="interdisciplinary-interests">
    <summary>Bioinformatics &amp; Computational Biology</summary>
    <p>How can machine learning uncover meaningful patterns in biological data and contribute to understanding disease mechanisms?</p>
  </details>
  <details name="interdisciplinary-interests">
    <summary>Human-Centered AI</summary>
    <p>How can intelligent systems promote accessibility and greater independence for older adults and people with disabilities?</p>
  </details>
  <details name="interdisciplinary-interests">
    <summary>Behavioral Data Science</summary>
    <p>How can computational methods help us understand the relationship between social media use, behavior, and mental well-being?</p>
  </details>
  <details name="interdisciplinary-interests">
    <summary>AI for Environmental Sustainability</summary>
    <p>How can machine learning support pollution monitoring, biodiversity conservation, and sustainable resource management?</p>
  </details>
</div>
</section>

<section class="research" aria-labelledby="research-experience">
<h2 id="research-experience"><span aria-hidden="true">02</span> Research experience</h2>
<article class="thesis" markdown="1">
### CNCX: Classification of Coding and Noncoding Transcripts Based on eXtreme Gradient Boosting Classifier

<p class="metadata">Undergraduate thesis · University of Dhaka · 2019</p>

My undergraduate research explored whether combining biologically relevant sequence features with gradient boosting could improve the classification of protein-coding and noncoding RNA transcripts.

I co-developed CNCX, an XGBoost-based classifier, and evaluated its performance against established computational methods using human, mouse, and zebrafish transcript datasets. Its best training configuration achieved an average accuracy of 92.89% across five test datasets.

<details class="implementation">
  <summary>Research overview</summary>
  <h4>Methodology</h4>
  <ul>
    <li>Investigated 14 biological features associated with RNA transcript classification.</li>
    <li>Used chi-square feature selection and recursive feature elimination to identify four features, then added a fifth based on biological domain knowledge.</li>
    <li>Trained an XGBoost classifier using the five selected features.</li>
    <li>Evaluated three training configurations on five test datasets spanning three species.</li>
    <li>Benchmarked CNCX against CPC, CPC2, and LncFinder.</li>
  </ul>
  <h4>Experimental workflow</h4>
  <ol class="cncx-workflow">
    <li>RNA transcript datasets</li>
    <li>Feature extraction<small>14 biological features</small></li>
    <li>Feature selection<small>Statistical methods and domain knowledge</small></li>
    <li>Model training<small>XGBoost · 5 features</small></li>
    <li>Model evaluation<small>5 test datasets · 3 species</small></li>
    <li>Comparative benchmarking<small>CPC · CPC2 · LncFinder</small></li>
  </ol>
  <h4>Evaluation results</h4>
  <dl class="project-categories project-metrics research-scope">
    <div><dt>Biological features</dt><dd>14 → 5</dd></div>
    <div><dt>Test datasets</dt><dd>5</dd></div>
    <div><dt>Benchmark methods</dt><dd>3</dd></div>
  </dl>
  <p>With Training Set 2, CNCX achieved higher accuracy than CPC2 on all five test datasets and higher accuracy than CPC on all four datasets with reported CPC results.</p>
  <h4>CNCX and LncFinder</h4>
  {% include cncx-comparison.html %}
  <p>With Training Set 3, CNCX scored higher on three of five datasets. Its largest advantage was on GENCODE v18 mouse transcripts (3.87 percentage points), while LncFinder led by 5.18 points on zebrafish.</p>
</details>

<dl>
  <div><dt>Supervisor</dt><dd class="resource-links"><a href="https://du.ac.bd/body/faculty_details/cse/2585">{% include external-link.svg %}Dr. Sarker Tanveer Ahmed Rumee</a></dd></div>
  <div><dt>Co-author</dt><dd>Mahfida Jerin</dd></div>
</dl>
<h4>Related resources</h4>
<div class="resource-links">
  <a href="{{ site.baseurl }}/files/Thesis_Report.pdf" download><svg aria-hidden="true" viewBox="0 0 24 24"><path d="M12 3v12m-5-5 5 5 5-5M4 16v5h16v-5"/></svg>Thesis report</a>
  <a href="https://github.com/mehreen-r6234/CNCX"><i aria-hidden="true">&#xf09b;</i>CNCX on GitHub</a>
</div>
</article>
</section>

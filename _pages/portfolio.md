---
title: "Projects"
permalink: /projects/
redirect_from: /portfolio/
layout: personal
hide_title: true
---

<section class="projects" aria-labelledby="professional-projects">
  <h2 id="professional-projects"><span aria-hidden="true">01</span> Professional projects</h2>
  <article id="ai-workflow-agents">
    <h3>AI Workflow Agents</h3>
    <p class="metadata">Optimizely · AI Engineering &amp; Workflow Automation</p>
    <p>I developed and deployed LLM-powered agents on Optimizely Opal to automate recurring enterprise workflows within the Optimizely Content Marketing Platform (CMP).</p>
    <ul class="tech-tags" aria-label="Technologies">
      <li>JavaScript</li>
      <li>Optimizely Opal</li>
      <li>Opal SDK</li>
    </ul>
    <details class="implementation">
      <summary>Technical overview</summary>
      <h4>Challenge</h4>
      <p>Teams had to create tasks and update metadata manually when work requests came in. The automation needed to accommodate each client’s business rules.</p>
      <h4>My contribution</h4>
      <ul>
        <li>Designed workflows that orchestrate multiple specialized agents, each responsible for a distinct task.</li>
        <li>Developed custom tools using JavaScript and the Optimizely Opal SDK and integrated them alongside built-in tools.</li>
        <li>Defined structured inputs and outputs so agents could pass information between steps.</li>
        <li>Implemented conditional branching, retries, and fallback handling to improve workflow reliability.</li>
        <li>Configured workflows to run on a schedule or in response to webhooks.</li>
        <li>Refined prompts so agents could make decisions based on the context of each request.</li>
      </ul>
      <h4>System workflow</h4>
      {% include opal-workflow.svg %}
      <h4>Outcome</h4>
      <p>Clients could automatically create tasks and update metadata from incoming work requests, reducing manual intervention and applying their business rules more consistently.</p>
    </details>
    <h4>Related resources</h4>
    <div class="resource-links">
      <a href="https://www.optimizely.com/opal/">{% include external-link.svg %}Optimizely Opal</a>
      <a href="https://www.optimizely.com/developers/Opal">{% include external-link.svg %}Opal for Developers</a>
    </div>
  </article>

  <article id="enterprise-data-migration">
    <h3>Enterprise Data Migration</h3>
    <p class="metadata">Optimizely · Data Engineering &amp; Migration</p>
    <p>I designed and developed reusable tools to migrate enterprise content from third-party platforms, including Microsoft SharePoint, into Optimizely CMP.</p>
    <ul class="tech-tags" aria-label="Technologies">
      <li>Python</li>
      <li>pandas</li>
      <li>Amazon S3</li>
    </ul>
    <details class="implementation">
      <summary>Technical overview</summary>
      <h4>Challenge</h4>
      <p>Each source platform organized files, metadata, and relationships differently. Clients needed to find their content in CMP with folder structures, attachments, and links between records intact.</p>
      <h4>My contribution</h4>
      <ul>
        <li>Built reusable Python modules and scripts to extract, transform, and migrate data.</li>
        <li>Used third-party APIs to retrieve structured records and files.</li>
        <li>Mapped custom fields, standardized metadata, and rebuilt nested folder structures.</li>
        <li>Preserved relationships between assets, campaigns, tasks, and attachments.</li>
        <li>Used multithreading to transfer large volumes of assets in parallel.</li>
        <li>Tracked migrated records and implemented error handling and recovery for failed transfers.</li>
      </ul>
      <h4>Source platforms</h4>
      <dl class="project-categories">
        <div>
          <dt>Digital asset management</dt>
          <dd>
            <ul>
              <li>Canto</li>
              <li>MediaValet</li>
              <li>Asset Bank</li>
              <li>Bynder</li>
            </ul>
          </dd>
        </div>
        <div>
          <dt>Project management</dt>
          <dd>
            <ul>
              <li>Asana</li>
              <li>Wrike</li>
            </ul>
          </dd>
        </div>
        <div>
          <dt>Content management</dt>
          <dd>
            <ul>
              <li>WordPress</li>
              <li>Kapost</li>
              <li>Divvy</li>
              <li>Optimizely CMS 12</li>
            </ul>
          </dd>
        </div>
        <div>
          <dt>Enterprise platforms</dt>
          <dd>
            <ul>
              <li>Salesforce</li>
              <li>Microsoft SharePoint</li>
            </ul>
          </dd>
        </div>
      </dl>
      <h4>System workflow</h4>
      {% include migration-workflow.svg %}
      <h4>Outcome</h4>
      <p>Reusing the same migration steps across client projects reduced manual work and helped preserve content structure and metadata consistently.</p>
    </details>
    <h4>Related resources</h4>
    <div class="resource-links">
      <a href="https://www.optimizely.com/products/content-marketing">{% include external-link.svg %}Optimizely CMP</a>
      <a href="https://docs.developers.optimizely.com/content-marketing-platform/docs/open-api-introduction">{% include external-link.svg %}CMP Open REST API</a>
    </div>
  </article>

  <article id="automated-reporting-platform">
    <h3>Automated Reporting Platform</h3>
    <p class="metadata">Optimizely · Data Engineering &amp; Reporting Automation</p>
    <p>I extended existing reporting infrastructure to generate and distribute client-specific reports on daily, weekly, monthly, and quarterly schedules.</p>
    <ul class="tech-tags" aria-label="Technologies">
      <li>Python</li>
      <li>SQL</li>
      <li>pandas</li>
      <li>Amazon Redshift</li>
      <li>Jenkins</li>
    </ul>
    <details class="implementation">
      <summary>Technical overview</summary>
      <h4>Challenge</h4>
      <p>Enterprise clients needed recurring reports with different data sources, business rules, reporting periods, and delivery requirements. The challenge was to support those differences while keeping the reporting infrastructure easy to maintain as demand grew.</p>
      <h4>My contribution</h4>
      <ul>
        <li>Extended the platform with reusable Python modules for data extraction, transformation, and report generation.</li>
        <li>Integrated internal APIs and Amazon Redshift to retrieve data from multiple sources.</li>
        <li>Wrote SQL queries and applied client-specific processing rules using pandas.</li>
        <li>Automated report generation in Excel and CSV formats.</li>
        <li>Configured Jenkins jobs to run on each client’s reporting schedule.</li>
        <li>Automated report delivery through email, SFTP, and Optimizely CMP.</li>
        <li>Added monitoring, failure notifications, and retries to improve reliability.</li>
      </ul>
      <h4>Reporting categories</h4>
      <dl class="project-categories">
        <div>
          <dt>Task &amp; workflow</dt>
          <dd>
            <ul>
              <li>Task status</li>
              <li>Completion</li>
              <li>Overdue activities</li>
            </ul>
          </dd>
        </div>
        <div>
          <dt>Resource management</dt>
          <dd>
            <ul>
              <li>Time tracking</li>
              <li>Assignments</li>
              <li>Logged hours</li>
            </ul>
          </dd>
        </div>
        <div>
          <dt>Platform usage</dt>
          <dd>
            <ul>
              <li>User activity</li>
              <li>Platform adoption</li>
            </ul>
          </dd>
        </div>
        <div>
          <dt>Digital assets</dt>
          <dd>
            <ul>
              <li>Asset usage</li>
              <li>Metadata</li>
              <li>Library exports</li>
            </ul>
          </dd>
        </div>
        <div>
          <dt>Content &amp; campaigns</dt>
          <dd>
            <ul>
              <li>Publications</li>
              <li>Campaign activity</li>
              <li>Content exports</li>
            </ul>
          </dd>
        </div>
        <div>
          <dt>Work requests</dt>
          <dd>
            <ul>
              <li>Submissions</li>
              <li>Request status</li>
              <li>Associated tasks</li>
            </ul>
          </dd>
        </div>
      </dl>
      <h4>System workflow</h4>
      {% include reporting-workflow.svg %}
      <h4>Outcome</h4>
      <p>Automation reduced the manual work required to prepare recurring reports and helped clients receive customized reports reliably on schedule.</p>
    </details>
    <h4>Related resources</h4>
    <div class="resource-links">
      <a href="https://www.optimizely.com/products/content-marketing">{% include external-link.svg %}Optimizely CMP</a>
      <a href="https://docs.developers.optimizely.com/content-marketing-platform/docs/open-api-introduction">{% include external-link.svg %}CMP Open REST API</a>
    </div>
  </article>

  <article id="ml-evaluation-frameworks">
    <h3>Machine Learning Evaluation Frameworks</h3>
    <p class="metadata">TigerIT Bangladesh Limited · Computer Vision &amp; Machine Learning</p>
    <p>I developed custom evaluation frameworks from scratch for face detection, facial recognition, and automated number plate recognition (ANPR) systems.</p>
    <ul class="tech-tags" aria-label="Technologies">
      <li>Python</li>
      <li>TensorFlow</li>
      <li>OpenCV</li>
      <li>pytest</li>
      <li>JMeter</li>
    </ul>
    <details class="implementation">
      <summary>Technical overview</summary>
      <h4>Challenge</h4>
      <p>Assessing computer vision models under real-world conditions required reproducible evaluation methods, reliable ground-truth datasets, and a systematic way to identify failure cases across model versions.</p>
      <h4>My contribution</h4>
      <ul>
        <li>Designed and developed Python-based evaluation frameworks from scratch.</li>
        <li>Prepared, annotated, preprocessed, and augmented image datasets for model evaluation.</li>
        <li>Evaluated face detection and recognition models alongside the complete number plate recognition pipeline.</li>
        <li>Compared model predictions against ground truth and generated performance reports using precision, recall, F1-score, and mean Average Precision (mAP).</li>
        <li>Conducted API testing, load testing, and inference-time benchmarking.</li>
        <li>Collaborated with machine learning engineers to investigate failure cases and evaluate subsequent model versions.</li>
      </ul>
      <h4>Evaluation scope</h4>
      <dl class="project-categories">
        <div>
          <dt>Computer vision</dt>
          <dd>
            <ul>
              <li>Face detection</li>
              <li>Facial recognition</li>
              <li>Number plate detection</li>
              <li>Character recognition</li>
            </ul>
          </dd>
        </div>
        <div>
          <dt>Performance &amp; reliability</dt>
          <dd>
            <ul>
              <li>Model benchmarking</li>
              <li>Inference latency</li>
              <li>API and load testing</li>
              <li>Regression testing</li>
            </ul>
          </dd>
        </div>
      </dl>
      <h4>System workflow</h4>
      {% include evaluation-workflow.svg %}
      <h4>Outcome</h4>
      <p>The repeatable evaluation process helped identify model limitations, assess generalization, and support iterative improvements in recognition performance.</p>
    </details>
    <h4>Related resources</h4>
    <div class="resource-links">
      <a href="https://tigerit.com/biometrics.html">{% include external-link.svg %}TigerIT Biometrics Solutions</a>
      <a href="https://tigerit.com/vehicle.html">{% include external-link.svg %}TigerIT Vehicle Solutions</a>
    </div>
  </article>
</section>

<section class="projects" aria-labelledby="personal-projects">
  <h2 id="personal-projects"><span aria-hidden="true">02</span> Personal projects</h2>
  <article id="career-application">
    <h3>Evidence-Based Career Recommendation &amp; Application System</h3>
    <p class="metadata">November 2026 – Present · AI-Assisted Automation · Private repository</p>
    <p>I built a system that finds job openings, compares their requirements with verified professional experience, and prepares tailored cover letters for human review.</p>
    <ul class="tech-tags" aria-label="Technologies">
      <li>Python</li>
      <li>Pydantic</li>
      <li>LaTeX</li>
      <li>OpenAI Codex</li>
    </ul>
    <details class="implementation">
      <summary>Technical overview</summary>
      <h4>Challenge</h4>
      <p>Experience in one role can transfer to another without meeting every requirement. I wanted to automate the repetitive parts of a job search while keeping recommendations and cover letters grounded in experience I could verify.</p>
      <h4>My contribution</h4>
      <ul>
        <li>Organized verified experience into version-controlled records with stable identifiers so each claim can be traced to its source.</li>
        <li>Automated discovery and validation of live vacancies on official employer sites.</li>
        <li>Combined AI-assisted assessment of transferable skills with explicit eligibility checks and ranking rules.</li>
        <li>Used persistent delivery history to exclude previously sent roles before ranking.</li>
        <li>Generated tailored cover letters and checked their supporting evidence, content, and one-page PDF layout.</li>
        <li>Integrated Gmail delivery and labeling, recording each delivery only after confirmation.</li>
        <li>Added separate notifications for failed runs and completed searches with no matches, along with temporary file cleanup.</li>
      </ul>
      <h4>System workflow</h4>
      {% include career-workflow.svg %}
      <h4>Validation and failure handling</h4>
      <ul>
        <li>Verify each vacancy on an official source. Exclude closed, stale, or unverifiable postings.</li>
        <li>Check mandatory qualifications before ranking. A high score cannot override a missing requirement.</li>
        <li>Use only confirmed evidence in a draft. Withhold delivery if the evidence or PDF checks fail.</li>
        <li>Send a no-match notice only after a completed search. Report an unresolved technical failure separately.</li>
        <li>Keep application submission and work authorization questions under human control.</li>
      </ul>
      <h4>Execution scenarios</h4>
      <p>These anonymized examples show how the system handled three separate runs.</p>
      <dl class="execution-scenarios">
        <div>
          <dt>Successful delivery</dt>
          <dd>371 live vacancies checked</dd>
          <dd>1 recommendation and 1 validated PDF</dd>
          <dd>Email delivery confirmed and recorded</dd>
        </div>
        <div>
          <dt>No qualifying matches</dt>
          <dd>336 live vacancies checked</dd>
          <dd>92 initial leads, 0 qualifying matches</dd>
          <dd>No-match notification sent</dd>
        </div>
        <div>
          <dt>Infrastructure failure</dt>
          <dd>Search stopped before discovery</dd>
          <dd>No documents generated or history entries added</dd>
          <dd>Issue notification sent</dd>
        </div>
      </dl>
      <h4>Outcome</h4>
      <p>The system delivers shortlisted roles and draft letters for review. I check the evidence, decide whether to apply, and submit applications myself.</p>
    </details>
  </article>

  <article id="maskedornot">
    <h3>MaskedOrNot</h3>
    <p class="metadata">January 2021 · Computer Vision</p>
    <p>Inspired by the COVID-19 pandemic, I developed MaskedOrNot, a lightweight computer vision application that combines face detection and mask classification to identify mask usage in images.</p>
    <ul class="tech-tags" aria-label="Technologies">
      <li>Python</li>
      <li>Flask</li>
      <li>OpenCV</li>
      <li>TensorFlow Lite</li>
      <li>ONNX Runtime</li>
      <li>scikit-learn</li>
      <li>Locust</li>
    </ul>
    <details class="implementation">
      <summary>Technical overview</summary>
      <h4>My contribution</h4>
      <ul>
        <li>Combined a pretrained ONNX face detector with a TensorFlow Lite mask classifier.</li>
        <li>Selected the face with the highest detection confidence for mask classification.</li>
        <li>Used OpenCV and NumPy to crop the selected face, convert it to RGB, resize it to 224 × 224 pixels, and normalize the input.</li>
        <li>Built separate Flask endpoints for face detection and mask classification.</li>
        <li>Compared predictions with image labels using scikit-learn.</li>
      </ul>
      <h4>System workflow</h4>
      {% include mask-workflow.svg %}
      <h4>Evaluation results</h4>
      <dl class="project-categories project-metrics">
        <div><dt>Accuracy</dt><dd>98.113%</dd></div>
        <div><dt>Precision</dt><dd>0.981</dd></div>
        <div><dt>Recall</dt><dd>0.981</dd></div>
        <div><dt>F1-score</dt><dd>0.981</dd></div>
      </dl>
      <p>The model correctly classified 208 of 212 test images, with two errors in each class.</p>
      <table class="confusion-matrix">
        <caption>Confusion matrix</caption>
        <thead>
          <tr><th scope="col">Actual class</th><th scope="col">Predicted masked</th><th scope="col">Predicted unmasked</th></tr>
        </thead>
        <tbody>
          <tr><th scope="row">Masked</th><td class="correct">104</td><td>2</td></tr>
          <tr><th scope="row">Unmasked</th><td>2</td><td class="correct">104</td></tr>
        </tbody>
      </table>
      <h4>Performance testing</h4>
      <p>I used Locust to simulate concurrent requests to both endpoints and monitored response times and throughput as the number of users changed.</p>
      <div class="resource-links">
        <a href="https://github.com/mehreen-r6234/MaskedOrNot#performance-testing-using-locust">{% include external-link.svg %}View Locust results</a>
      </div>
    </details>
    <h4>Related resources</h4>
    <div class="resource-links">
      <a href="https://github.com/mehreen-r6234/MaskedOrNot"><i aria-hidden="true">&#xf09b;</i>MaskedOrNot on GitHub</a>
      <a href="https://github.com/Linzaer/Ultra-Light-Fast-Generic-Face-Detector-1MB">{% include external-link.svg %}Face detection model</a>
      <a href="https://github.com/estebanuri/facemaskdetector">{% include external-link.svg %}Mask classification model</a>
    </div>
  </article>
</section>

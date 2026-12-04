---
layout: default
title: Kejia He | Data Science Portfolio
---

<section class="hero">
  <div>
    <p class="eyebrow">Data science portfolio</p>
    <h1>Turning data into <span>clear evidence.</span></h1>
    <p class="lede">I am Kejia He, a data science learner interested in exploratory analysis, reproducible workflows, and visual storytelling. This portfolio shows how I move from a research question to validated results that another person can rerun.</p>
    <div class="button-row">
      <a class="button" href="#semester-project">View the semester project</a>
      <a class="button secondary" href="#project">View the Iris project</a>
    </div>
  </div>
  <aside class="hero-card" aria-label="Featured project summary">
    <span class="status">Project completed</span>
    <strong>Attacking and Defensive Profiles in the Premier League</strong>
    <p>Our CISC7204 team analyzed all 20 clubs in the 2025–26 season.</p>
    <div class="metric">3</div>
    <div class="metric-label">pairs of clubs finished level on points</div>
  </aside>
</section>

<section class="about" id="about">
  <div class="about-grid">
    <div>
      <p class="eyebrow">About me</p>
      <h2>Curious about the story behind the numbers.</h2>
    </div>
    <div class="about-copy">
      <p>My approach is simple: ask a focused question, inspect the data before modelling it, communicate findings visually, and document every step so the result can be checked.</p>
      <p>These projects demonstrate data validation, descriptive analysis, classification, evaluation, visualization, and public documentation. I am continuing to strengthen my skills in statistical reasoning, machine learning, and accessible data communication.</p>
    </div>
  </div>
</section>

<section id="skills">
  <p class="eyebrow">Technical skills</p>
  <div class="skill-grid">
    <article class="skill-card">
      <h3>Python analysis</h3>
      <p>pandas, NumPy, reusable scripts, data validation, and deterministic workflows.</p>
    </article>
    <article class="skill-card">
      <h3>Visual communication</h3>
      <p>Exploratory charts, labeled comparisons, result interpretation, and accessible layouts.</p>
    </article>
    <article class="skill-card">
      <h3>Reproducible practice</h3>
      <p>Git, GitHub, requirements files, documented setup steps, and versioned results.</p>
    </article>
  </div>
</section>

<section class="semester-project" id="semester-project" aria-labelledby="semester-title">
  <header class="semester-intro">
    <p class="eyebrow">CISC7204 semester project · Class G, Team 02</p>
    <h2 id="semester-title">Attacking and Defensive Profiles in the Premier League</h2>
    <p>What does the final points table leave out? We compared all 20 clubs in the 2025–26 Premier League and looked closely at three pairs that finished on the same points.</p>
    <div class="button-row">
      <a class="button" href="https://github.com/FAFH1/cisc7204-class-g-team-02/blob/main/cisc7204-Class_G-Team_02-SemesterProject_analyse.ipynb">Read the full notebook</a>
      <a class="button secondary" href="https://github.com/FAFH1/cisc7204-class-g-team-02">Project repository</a>
    </div>
  </header>

  <dl class="semester-stats">
    <div><dt>League scope</dt><dd>20 clubs</dd></div>
    <div><dt>Season sample</dt><dd>380 fixtures</dd></div>
    <div><dt>Equal-point cases</dt><dd>3 pairs</dd></div>
    <div><dt>Project status</dt><dd>Completed</dd></div>
  </dl>

  <nav class="semester-nav" aria-label="Semester project contents">
    <a href="#semester-results">Results</a>
    <a href="#semester-methods">Data and methods</a>
    <a href="#league-analysis">League patterns</a>
    <a href="#pair-profiles">Pair profiles</a>
    <a href="#performance-rates">Performance rates</a>
    <a href="#season-patterns">Season patterns</a>
    <a href="#club-profiles">Club profiles</a>
    <a href="#semester-reproduce">Reproduce</a>
  </nav>

  <div class="semester-chapter" id="semester-results">
    <h3>Three pairs, three different stories</h3>
    <div class="semester-pairs">
      <article>
        <p class="pair-points">53 <span>points</span></p>
        <h4>Brentford and Brighton</h4>
        <p>Brentford scored 55 goals from 405 shots. Brighton scored 52 from 495.</p>
      </article>
      <article>
        <p class="pair-points">52 <span>points</span></p>
        <h4>Chelsea and Fulham</h4>
        <p>Chelsea finished at +6 goal difference and Fulham at −4. Chelsea earned 26 points at each venue. Fulham earned 35 at home and 17 away.</p>
      </article>
      <article>
        <p class="pair-points">49 <span>points</span></p>
        <h4>Everton and Newcastle</h4>
        <p>Everton earned 23 points at home and 26 away. Newcastle earned 32 at home and 17 away.</p>
      </article>
    </div>
  </div>

  <div class="semester-chapter" id="semester-methods">
    <h3>Data and methods</h3>
    <div class="semester-methods">
      <article>
        <h4>Data sources</h4>
        <p>Fixtures and match statistics came from DataHub and Football-Data. We filtered the Kaggle player dataset to 551 Premier League player-club records and used the team’s Assignment 01 totals to validate the reconstructed standings. Natural Earth supplied the map layers.</p>
      </article>
      <article>
        <h4>Validation and pair selection</h4>
        <p>We expanded 380 fixtures into 760 team-match records and checked 240 values against the Assignment 01 table with zero mismatches. We examined all 190 unordered club pairs and identified three with exactly equal points.</p>
      </article>
      <article>
        <h4>Measures and comparisons</h4>
        <p>We used match distributions, scoring concentration, home and away splits, and half-time states to describe performance. The later analyses include regression, points-band tests, bootstrap intervals, opponent adjustment, PCA, and clustering.</p>
      </article>
    </div>
  </div>

  {% for chapter in site.data.semester_chapters %}
  <div class="semester-chapter" id="{{ chapter.id }}">
    <h3>{{ chapter.title | escape }}</h3>
    <p class="chapter-description">{{ chapter.description | escape }}</p>
    <div class="semester-gallery">
      {% for chart in chapter.featured %}
      {% include semester-figure.html chart=chart %}
      {% endfor %}
    </div>
    <details class="semester-more">
      <summary>Show {{ chapter.more.size }} more figures</summary>
      <div class="semester-gallery">
        {% for chart in chapter.more %}
        {% include semester-figure.html chart=chart %}
        {% endfor %}
      </div>
    </details>
  </div>
  {% endfor %}

  <div class="semester-chapter" id="semester-reproduce">
    <h3>Limitations and reproducibility</h3>
    <div class="semester-methods">
      <article>
        <h4>Scope of the evidence</h4>
        <p>The study covers one league and one season. The results are descriptive, with three exact-point cases. Match results and player goal totals agree at league level once own goals are counted. Attribution at the individual club level remains uncertain.</p>
      </article>
      <article>
        <h4>Run the analysis</h4>
        <p>The repository includes the complete 27-step notebook, three CSV inputs, a codebook, dependency versions, and setup instructions. The notebook contains the underlying tables, statistical outputs, and all 33 figures.</p>
        <a href="https://github.com/FAFH1/cisc7204-class-g-team-02#install-and-run">Setup instructions</a>
        · <a href="https://github.com/FAFH1/cisc7204-class-g-team-02#data-sources-and-usage-permissions">Data sources and permissions</a>
      </article>
    </div>
    <p class="semester-credits"><strong>Team 02</strong> · Chen Iat Hong, Tang Chi In, He Ke Jia, Dong Yu Shuo, Chen Yi Ming, and Qi Zhen</p>
  </div>
</section>

<section class="iris-project" id="project" aria-labelledby="iris-title">
  <header class="iris-intro">
    <div>
      <span class="project-tag">Independent project</span>
      <h2 id="iris-title">Iris species: measurement patterns and classification</h2>
      <p><strong>Research question:</strong> How do flower measurements differ among Iris species, and how well can a simple distance-based model classify unseen flowers?</p>
    </div>
    <a class="button secondary" href="https://github.com/FAFH1/data-science-project">Project repository</a>
  </header>

  <ul class="facts iris-facts">
    <li><span>Dataset</span><strong>150 Iris flowers</strong></li>
    <li><span>Methods</span><strong>Exploratory analysis + nearest centroid</strong></li>
    <li><span>Result</span><strong>80% hold-out accuracy</strong></li>
    <li><span>Status</span><strong>Completed</strong></li>
  </ul>

  <div class="iris-evidence">
    <figure class="figure-card">
      <a href="{{ '/images/project-petal-scatter.png' | relative_url }}">
        <img src="{{ '/images/project-petal-scatter.png' | relative_url }}" alt="Scatter plot showing petal length and width for three Iris species" width="1400" height="900" loading="lazy">
      </a>
      <figcaption>Setosa forms a clear cluster, while versicolor and virginica overlap in petal measurements.</figcaption>
    </figure>

    <div class="iris-findings">
      <h3>Key findings</h3>
      <ul>
        <li>
          <strong>Petal length separates species</strong>
          <p>Mean petal length rises from 1.46 cm for setosa to 4.26 cm for versicolor and 5.55 cm for virginica.</p>
        </li>
        <li>
          <strong>Two measurements move together</strong>
          <p>Petal length and petal width have a strong positive correlation of 0.963.</p>
        </li>
        <li>
          <strong>Classification is useful but imperfect</strong>
          <p>The baseline classifies every test setosa correctly but confuses some versicolor and virginica flowers.</p>
        </li>
        <li>
          <strong>Visual evidence supports the model result</strong>
          <p>The confusion matrix agrees with the overlap visible in the scatter plot.</p>
        </li>
      </ul>
    </div>
  </div>

  <div class="iris-charts">
    <figure class="figure-card">
      <a href="{{ '/images/project-species-means.png' | relative_url }}">
        <img src="{{ '/images/project-species-means.png' | relative_url }}" alt="Bar chart of mean petal length by Iris species" width="1200" height="800" loading="lazy">
      </a>
      <figcaption>Mean petal length by species with one standard deviation shown by the whiskers.</figcaption>
    </figure>
    <figure class="figure-card">
      <a href="{{ '/images/project-confusion-matrix.png' | relative_url }}">
        <img src="{{ '/images/project-confusion-matrix.png' | relative_url }}" alt="Confusion matrix for the nearest-centroid classifier" width="1100" height="860" loading="lazy">
      </a>
      <figcaption>The hold-out confusion matrix makes the type and scale of classification errors explicit.</figcaption>
    </figure>
  </div>

  <div class="callout">
    <h3>What I would improve next</h3>
    <p>I would test repeated cross-validation and compare the baseline with logistic regression and tree-based models. I would also add a small uncertainty analysis so the accuracy estimate is not based on a single train/test split.</p>
  </div>
</section>

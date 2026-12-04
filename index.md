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

<section id="semester-project">
  <div class="project-layout">
    <aside class="project-meta">
      <span class="project-tag">CISC7204 semester project</span>
      <h2>Attacking and Defensive Profiles in the Premier League</h2>
      <p><strong>Research question</strong> What differences in how clubs play can a season points table hide, especially when two teams finish with the same number of points?</p>
      <ul class="facts">
        <li><span>Scope</span><strong>20 clubs and 380 fixtures in 2025–26</strong></li>
        <li><span>Methods</span><strong>League-wide comparisons and paired case studies</strong></li>
        <li><span>Result</span><strong>Three pairs finished level on points</strong></li>
        <li><span>Status</span><strong>Completed · Class G, Team 02</strong></li>
      </ul>
      <div class="button-row">
        <a class="button" href="https://github.com/FAFH1/cisc7204-class-g-team-02">Semester project repository</a>
      </div>
    </aside>

    <div class="project-content">
      <figure class="figure-card">
        <a href="{{ '/images/premier-league-home-away-points.png' | relative_url }}">
          <img src="{{ '/images/premier-league-home-away-points.png' | relative_url }}" alt="Paired bars compare home and away points by club. Chelsea earned 26 points at home and 26 away. Fulham earned 35 at home and 17 away." loading="lazy">
        </a>
        <figcaption>Chelsea and Fulham both earned 52 points. Chelsea split them evenly between home and away matches, while Fulham earned 35 at home and 17 away. Select the chart for the full-size version.</figcaption>
      </figure>
      <div class="callout">
        <h3>My contribution</h3>
        <p>I developed the comparisons of home and away points, half-time match states, and home-ground locations. I documented the separate stadium coordinates and regional groupings used for the map.</p>
      </div>
      <div class="callout">
        <h3>Limitation</h3>
        <p>The analysis covers one league and one season. The observed differences describe how the clubs collected points during that season.</p>
      </div>
    </div>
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

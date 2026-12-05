---
layout: portfolio
title: Falling births and Macao’s schools
author_name: XU ZHAOHENG
contribution: "I worked on RQ3 school-type resource analysis and the pre-primary cohort scenario. My work included evaluating the cohort model against two simple baselines and documenting the assumptions behind the scenario."
---

<header class="hero">
  <div class="wrap">
    <p class="eyebrow">CISC7204 / Class L / Team 05</p>
    <h1>Falling births and<br>Macao’s schools</h1>
    <p class="lede">When do smaller birth cohorts show up in school enrolment, and how did spending and staffing change as the mix of pupils shifted?</p>
    <div class="actions">
      <a class="button" href="https://github.com/xujingxing1323-wq/data-science-project">Personal project repository</a>
      <a class="button secondary" href="https://github.com/aungminnkhant94/cisc7204-team05-macao-education/releases/tag/team05-final-2026-11-26">Technical demo</a>
    </div>
    <dl class="metrics">
      <div><dt>Pre-primary enrolment decline since 2019/20</dt><dd>28.6%</dd></div>
      <div><dt>Pre-primary annual-change correlation, 12 pairs</dt><dd>+0.768</dd></div>
      <div><dt>Cohort model mean absolute error, in pupils</dt><dd>279</dd></div>
    </dl>
  </div>
</header>

<main id="main" class="wrap">
  <section aria-labelledby="about">
    <p class="eyebrow">Portfolio</p>
    <h2 id="about">About{% if page.author_name != '' %} {{ page.author_name | escape }}{% endif %}</h2>
    <p>I am a data science student interested in how statistical analysis can support education planning. This project was completed with Class L, Team 05, in CISC7204 Data Science and Data Visualization.</p>
    {% if page.contribution != '' %}<p>{{ page.contribution | escape }}</p>{% endif %}
    <p class="skills"><strong>Technical skills</strong> <span>Python and Jupyter</span><span>Exploratory analysis</span><span>HHI and resource indicators</span><span>Forecast backtesting</span><span>Data visualization</span></p>
  </section>

  <section aria-labelledby="findings">
    <p class="eyebrow">Completed team analysis</p>
    <h2 id="findings">Where the change appeared</h2>
    <p>Pre-primary enrolment fell from 19,265 in 2019/20 to 13,756 in 2025/26. Secondary enrolment continued growing through 2025/26. Breaking the system total into stages makes this divergence visible.</p>

    <figure>
      <a href="{{ '/assets/01_enrolment_by_stage.png' | relative_url }}"><img src="{{ '/assets/01_enrolment_by_stage.png' | relative_url }}" alt="Stage enrolment and recorded births. Pre-primary enrolment retreats from its 2019/20 peak while secondary enrolment rises through 2025/26."></a>
      <figcaption>Recorded births use calendar years. Enrolment uses school years, labelled by their starting year. Chart by Class L, Team 05.</figcaption>
    </figure>

    <div class="findings-grid">
      <article><h3>Cohort timing</h3><p>At a three-year reference lag, the pre-primary annual-change correlation was +0.768 across 12 pairs. The secondary comparison had four level pairs, so its timing is provisional.</p></article>
      <article><h3>Spending and enrolment</h3><p>Recorded expenditure and enrolment had a level correlation of +0.871 over 15 years. The annual-change correlation was −0.244 over 14 changes. The higher level coefficient can reflect common trends. The final archive records expenditure in millions and leaves currency and inflation basis unverified.</p></article>
      <article><h3>School-type resources</h3><p>Pre-primary pupil HHI fell from 7,476 to 7,026 between 2021/22 and 2025/26, indicating a more even distribution across the four published school types. Counts are available by type and stage. Individual-school concentration remains open.</p></article>
      <article><h3>Planning scenario</h3><p>Across eight one-year pre-primary tests, the cohort model’s mean absolute error was 279 pupils. Extending the last annual change gave 517, and carrying the last count forward gave 791. Forward scenarios depend on the historical calibration and on how future enrolment responds to recorded births.</p></article>
    </div>

    <figure class="second">
      <a href="https://raw.githubusercontent.com/xujingxing1323-wq/data-science-project/main/school-type-hhi.png"><img src="https://raw.githubusercontent.com/xujingxing1323-wq/data-science-project/main/school-type-hhi.png" alt="Pupil concentration by education stage. The pre-primary series falls from 7,476 to 7,026 points between 2021/22 and 2025/26."></a>
      <figcaption>Herfindahl–Hirschman index across four school types, from 2021/22 to 2025/26. Equal type shares yield 2,500 points. Source: DSEDJ formal-education counts, using Team 05’s aggregate data.</figcaption>
    </figure>
  </section>

  <section aria-labelledby="planning">
    <h2 id="planning">What this means for planning</h2>
    <p><strong>Plan school places and staffing by education stage.</strong> Pre-primary enrolment fell while secondary enrolment rose, so a system-wide total can hide where demand is changing. Use the birth-cohort estimates to test different capacity scenarios, then check them against updated enrolment and school-level staffing records before reallocating resources.</p>
  </section>

  <section aria-labelledby="reproduce">
    <p class="eyebrow">Methods and data</p>
    <h2 id="reproduce">Reproduce the results</h2>
    <p>The notebook uses aggregate statistics from Macao’s Statistics and Census Service, Education and Youth Development Bureau, and public statistical catalogues. It joins annual measures on the school-year start, matches recorded birth cohorts to entry ages of 3, 6 and 12, and checks year-to-year changes alongside levels.</p>
    <p>The records describe populations and school-type totals. Migration, participation and individual school choices can influence enrolment. The school-type comparison covers five academic years and uses teacher headcounts.</p>
    <div class="actions">
      <a class="text-link" href="https://github.com/xujingxing1323-wq/data-science-project#method-and-reproduction">Reproduce the school-type analysis</a>
      <a class="text-link" href="https://github.com/aungminnkhant94/cisc7204-team05-macao-education#run-the-notebook">Run the team notebook</a>
      <a class="text-link" href="https://github.com/aungminnkhant94/cisc7204-team05-macao-education/blob/main/DATA-DICTIONARY.md">Read the data dictionary</a>
      <a class="text-link" href="https://github.com/aungminnkhant94/cisc7204-team05-macao-education#data-and-sources">Check the data sources</a>
    </div>
  </section>
  <section aria-labelledby="coursework">
    <h2 id="coursework">Selected coursework</h2>
    <div class="findings-grid">
      <article>
        <h3><a href="https://github.com/xujingxing1323-wq/cisc7204-assignment-01">Assignment 01 · King County housing prices</a></h3>
        <p>Exploratory plots and a comparison of linear, polynomial and Ridge regression results.</p>
      </article>
      <article>
        <h3><a href="https://github.com/xujingxing1323-wq/cisc7204-assignment-02">Assignment 02 · Automobile sales during recessions</a></h3>
        <p>A vehicle-type comparison and a Plotly Dash dashboard with annual and recession views.</p>
      </article>
    </div>
  </section>
</main>

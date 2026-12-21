---
layout: page
title: Validating a Network Measure of Social Cohesion
description: A between-survey reading of cohesion, tested against the Scanlon Index
img: assets/img/projects/cohesion_reciprocity.png
importance: 2
category: policy
---

_Australia takes its main reading of social cohesion once a year, from the Scanlon Foundation Research Institute's Mapping Social Cohesion survey. In the months between rounds, and in the weeks after a shock, that leaves governments without a comparable sense of whether people who disagree are still in conversation. With [Matteo Vergani](https://experts.deakin.edu.au/27631-Matteo-Vergani) (Deakin University and the [Tackling Hate Lab](https://tacklinghate.org/)) and [Rouven Link](https://scanloninstitute.org.au/) (Scanlon Foundation Research Institute and the Tackling Hate Lab), and with support from the Cabinet Office and Premier's Department of New South Wales, we ask whether a simple feature of public talk on X can fill that gap. When one account reacts to another, how often does the reaction come back? Across three domains of the Scanlon Index, and four survey windows from 2018 to 2025, the answer tracks the survey closely enough to be useful between waves._

**[[Full report, 15 October 2026 (PDF)]]({{ '/assets/pdf/Social_Cohesion_Validation.pdf' | relative_url }})** &nbsp; **[[The measurement framework this study tests]]({{ '/projects/social_cohesion/' | relative_url }})**

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Validating a Network Measure of Social Cohesion</title>
</head>
<body>
    <div class="post">
        <article>
            <div class="row">
                <div class="col-md-6">
                    <section>
                        <h2>Context</h2>
                        <p>Social cohesion is a standing priority for Australian governments, and the Scanlon Index is the instrument they rely on. It has been repeated since 2007, it is carefully built, and it is slow by design. A deterioration can run for months before the next survey reports it. This study asks whether public online interaction can supply a complementary reading: more frequent, tied to a chosen argument, and still recognisable against the survey.</p>
                    </section>
                    <section>
                        <h2>Aims</h2>
                        <p>The report is a proof of concept for the NSW Government. It builds a protocol for turning continuous online interaction into a map of who responds to whom, identifies the feature of that map that best matches the dimensions of cohesion the survey already names, tests that feature against the Mapping Social Cohesion survey in the windows when the survey is in the field, and sets out what it would take for New South Wales to use the same reading as a monitoring tool.</p>
                    </section>
                    <section>
                        <h2>Methodology</h2>
                        <p>We follow three Scanlon domains that people argue about in public: acceptance and rejection, sense of belonging, and social inclusion and justice. For each domain we retrieve the Australian conversation on X during the survey fieldwork windows of 2018, 2021, 2024 and 2025, 167,152 messages in all. Replies and mentions become a directed network. The indicator is the reciprocity of that dialogue, corrected for the density of the network (Garlaschelli and Loffredo, 2004), so the score reflects how often reactions are returned once the size of the conversation is taken into account. The calculation takes no view of what was said. It records only whether an approach was met.</p>
                    </section>
                </div>

                <div class="col-md-6">
                    <div class="figure-container text-center mb-4">
                        {% include figure.html path="assets/img/projects/cohesion_reciprocity.png" title="Survey index and reciprocity of dialogue, by domain" class="img-fluid rounded z-depth-1" %}
                        <div class="caption" style="text-align: left;">
                            <strong>Figure 1.</strong> The Scanlon domain score (solid) and the reciprocity of dialogue (dashed), 2018 to 2025. Each right-hand axis is scaled to its own conversation, so the figure compares shape within a domain. Correlation over the four windows is +0.97, +0.94 and +0.93.
                        </div>
                    </div>
                    <div class="figure-container text-center">
                        {% include figure.html path="assets/img/projects/cohesion_reciprocity_scatter.png" title="Wave-on-wave movement, survey against reciprocity" class="img-fluid rounded z-depth-1" %}
                        <div class="caption" style="text-align: left;">
                            <strong>Figure 2.</strong> Nine wave-on-wave movements, survey against reciprocity. Both axes express the change as a share of the range that domain covered. The fitted line has a slope of 1.01 and the correlation is +0.93. Eight of the nine transitions agree in direction.
                        </div>
                    </div>
                </div>
            </div>

            <div class="row">
                <div class="col-md-12">
                    <section>
                        <h2>Key Findings</h2>
                        <ul>
                            <li><strong>The shape matches in every domain.</strong> Acceptance and rejection rises and then falls past its starting point. Sense of belonging holds and then steps down. Social inclusion and justice rises, collapses, and partly recovers. Reciprocity reproduces each of those paths. The correlations across the four windows are +0.97, +0.94 and +0.93.</li>
                            <li><strong>The movements agree as well as the levels.</strong> Pooled, the nine wave-on-wave changes lie close to a line of equal movement (slope 1.01, correlation +0.93). Eight of the nine point the same way. Dropping any one domain leaves the relationship intact.</li>
                            <li><strong>Reciprocity and posting volume move differently.</strong> Over the same years the belonging conversation grew, acceptance held steady, and social inclusion fell by more than two thirds. Reciprocity fell in all three.</li>
                            <li><strong>The same indicator can be read around a single event.</strong> In Australian discussion of Israel and Gaza on X, reciprocity in Victoria fell relative to New South Wales for about three months after the arson attack on the Adass Israel synagogue in Melbourne on 6 December 2024. The fall was equal to 78% of Victoria's level before the attack, and the gap with New South Wales had closed again in the weeks that followed.</li>
                        </ul>
                    </section>
                    <section>
                        <h2>Policy Implications</h2>
                        <ul>
                            <li><strong>Use it between survey waves.</strong> Reciprocity can be computed on a fortnight from conversation that already exists, and reported alongside the Scanlon domains as a reading of the direction of travel while there is still time to act.</li>
                            <li><strong>Read a fall as a question about who has stopped answering.</strong> The measure detects a conversation separating into sides that no longer address each other. In the acceptance domain the conversation grew across the years in which reciprocity collapsed, so attention belongs on the lost connection.</li>
                            <li><strong>Score programs on contact across disagreement.</strong> A returned reply records a relationship as it happens. Attitude items remain the right guide to how people may treat one another later. Where a program has an online footprint, the conversation around it can be scored before and after at negligible cost.</li>
                            <li><strong>Extend the validation before routine reporting.</strong> Three gaps should close first: the five survey rounds since 2018 that this study did not measure, a New South Wales series, and the thin dialogue on social inclusion and justice, where the 2024 and 2025 windows contain no returned reply at all.</li>
                        </ul>
                    </section>
                    <section>
                        <h2>Scope</h2>
                        <p>Four windows in each domain show that the series move together. They leave open how tightly the two series will continue to track, and whether one leads the other. Every validation reading in the report is national. Social inclusion and justice agrees in direction and rests on very few returned replies. Those are limits of the scope this project was funded to cover. On the evidence in hand, reciprocity of dialogue is a credible digital indicator of social cohesion, ready to be used as a supplementary reading between surveys.</p>
                    </section>
                </div>
            </div>
        </article>
    </div>

<div class="team-members">
  <h2>Investigators:</h2>
  <ul>
    <li><strong>Dr Andrea Giovannetti, Australian Catholic University and Tackling Hate Lab</strong> (<a href="mailto:andrea.giovannetti@acu.edu.au">andrea.giovannetti@acu.edu.au</a>)</li>
    <li><strong>A/Prof Matteo Vergani, Deakin University and Tackling Hate Lab</strong> (<a href="mailto:matteo.vergani@deakin.edu.au">matteo.vergani@deakin.edu.au</a>)</li>
    <li><strong>Dr Rouven Link, Scanlon Foundation Research Institute and Tackling Hate Lab</strong></li>
  </ul>
</div>

</body>
</html>

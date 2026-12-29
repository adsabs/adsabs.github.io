{% if include.ads %}{% assign about = 'about' %}{% else %}{% assign about = 'scixabout' %}{% endif %}
<p class="about-lead" style="max-width: none;">On November 16, 2026, users of the Astrophysics Data System (ADS) website, which astronomers have relied on for over 30 years, moved to Science Explorer (SciX). Three days later, at a ceremony in Washington, DC, the SciX team at the Smithsonian Astrophysical Observatory (SAO) was presented with the 2026 Digital Innovation Award, one of four Smithsonian Excellence in Digital Awards given this year.</p>

<figure style="margin: 1.5em 0 2em; text-align: center;">
  <img src="{{site.baseurl}}/blog/images/blog_2026-12-10-si-award-ceremony.jpg"
      alt="Fourteen people stand in a row on a stage in front of a screen that reads 'Welcome, Smithsonian Excellence in Digital Awards'."
      class="img-responsive"
      style="width: 100%;">
  <figcaption style="font-size: 0.85em; color: #8da09a; margin-top: 0.5em;">
    Secretary Bunch with awardees at the Smithsonian Excellence in Digital Awards. SciX team members in the picture include (left to right): Paul Di Re, Mugdha Polimera, Alberto Accomazzi, Jennifer Lynn Bartlett, Anna Kelbert, Kelly Lockhart, Atilla Kaan Alkan, and Jean-Claude Paquin.
  </figcaption>
</figure>

The award recognizes the work of the twenty team members who extended ADS to all of the Earth and space sciences.

Many of you already use SciX to find papers and the data and software behind them. What sets it apart from ADS is its breadth: because SciX covers many fields in one place, it can bring out connections between them, such as a climate model built for Earth that was reused to study the atmosphere of an exoplanet. It builds on a service with a wide reach: in 2025, ADS recorded 11.6 million engaged sessions from researchers in more than 100 countries.

<div class="awards-page">
  <div class="awards-grid" style="margin: 2.5rem 0 3rem; align-items: stretch;">
    <div class="awards-card awards-card--si awards-span-4">
      <p class="awards-year">36 million</p>
      <p class="awards-blurb">The collection grew about 2.5 times, to more than 36 million records, including 15 million in Earth science.</p>
    </div>
    <div class="awards-card awards-card--si awards-span-4">
      <p class="awards-year">70%</p>
      <p class="awards-blurb">More than 70% of the 2023 articles from The Astrophysical Journal have linked data products.</p>
    </div>
    <div class="awards-card awards-card--si awards-span-4">
      <p class="awards-year">11.6 million</p>
      <p class="awards-blurb">In 2025, ADS recorded 11.6 million engaged sessions from researchers in more than 100 countries.</p>
    </div>
  </div>
</div>

The entire ADS and SciX team was extremely gratified to learn that its parent institution had selected the project for this prize. Astronomers around the world have long valued ADS as an essential resource, but it has been little known outside that community. The transition to SciX adds two things: content that is relevant to many more Smithsonian researchers, and better connections between papers, data, and software.

In announcing the award, the Excellence in Digital Awards Team summarized the innovative aspects of the project this way:

<div class="highlight-box highlight-box-teal">
Rather than simply returning lists of publications, SciX connects papers to the datasets, software, observing proposals, grants, references, and citations associated with them, creating a continually growing knowledge network that helps researchers discover relationships across disciplines.
</div>

<h3 style="color: #5FBFAE;">What the award recognizes</h3>

The Smithsonian was founded in 1846 for "the increase and diffusion of knowledge," and our nomination argued that a free, open search engine for science is close to a literal reading of that charge. Here is what that looks like for SciX today:

<div class="awards-page">
  <ul class="awards-grid" style="margin: 2.5rem 0 3rem; padding: 0; list-style: none; align-items: stretch;">
    <li class="awards-card awards-card--sla awards-span-6">
      <h4 class="awards-card-title">Expanding from astronomy to the Earth and space sciences</h4>
      <p class="awards-blurb">SciX now covers geology, oceanography, meteorology, climate science, ecology, and other fields alongside astrophysics. Many of these are studied across the Smithsonian, from volcanoes and meteorites at the National Museum of Natural History to coastal ecosystems at the Smithsonian Environmental Research Center.</p>
    </li>
    <li class="awards-card awards-card--sla awards-span-6">
      <h4 class="awards-card-title">Growing without losing curation</h4>
      <p class="awards-blurb">The collection grew about 2.5 times, to more than 36 million records, including 15 million in Earth science. This meant re-engineering nearly every ingestion and curation process. We use machine learning to help assign records to disciplines, building on rules first written by our curators, so that AI supports their expertise rather than replacing it.</p>
    </li>
    <li class="awards-card awards-card--sla awards-span-4">
      <h4 class="awards-card-title">Connecting more than papers</h4>
      <p class="awards-blurb">SciX links articles to the datasets, software, observing proposals, and grants behind them. More than 70% of the 2023 articles from The Astrophysical Journal have linked data products. These links help researchers find and reuse data, and help funders see the impact of what they support.</p>
    </li>
    <li class="awards-card awards-card--sla awards-span-4">
      <h4 class="awards-card-title">Maintaining continuity for existing users</h4>
      <p class="awards-blurb">ADS accounts, settings, saved libraries, and alerts moved to SciX on November 16, 2026. Existing ADS links and queries now redirect to the matching SciX pages.</p>
    </li>
    <li class="awards-card awards-card--sla awards-span-4">
      <h4 class="awards-card-title">Staying open to everyone</h4>
      <p class="awards-blurb">SciX is free and does not require a login to search. Our code is open source, our API is free, and any AI models and datasets we develop for our curation tasks are made openly available for others to build on.</p>
    </li>
  </ul>
</div>

<h3 style="color: #5FBFAE;">What comes next</h3>

Moving ADS users to SciX is one step in a longer effort. The collection is still most complete in astrophysics, and our main goal for 2027 is to **bring the other disciplines closer to that level**. For Earth science, we intend to fill gaps in the literature and its citations. Across all disciplines, users can expect more books and conference series, along with NASA's technical reports. Beyond publications, we are expanding our indexing of datasets and software to make it easier for authors to credit them as they would a paper.

We also want SciX to work equally well for people in different fields. Users can already select a discipline, which influences how their results are ranked. However, query expansion and interpretation still use a common backbone today, and this can lead to surprising or low quality results. Discipline-aware search will close that gap by interpreting search terms the way researchers in each field use them. To make discovery even easier, we are investigating a natural-language query interface for SciX and building better integrations with AI assistants using standards such as the Model Context Protocol (MCP).

<div class="highlight-box highlight-box-yellow">
As more researchers turn to these tools, SciX aims to be a foundation they can trust, one that connects papers to the data and software needed to validate their results.
</div>

<h3 style="color: #5FBFAE;">About the awards</h3>

The Smithsonian Excellence in Digital Awards <a href="https://torch.si.edu/2024/08/2024-smithsonian-excellence-in-digital-awards">began in 2024</a> and are run by the Smithsonian's Office of Digital and Innovation. They recognize the digital work of staff in four categories: Digital Impact, Digital Innovation, Digital Changemaker, and Digital Rising Star.

Teams nominated for the Digital Innovation Award answer two questions: how they used creative thinking to introduce new digital solutions or rethink existing processes, and how their work contributed to the Smithsonian's digital landscape and its long-term success.

This year, eleven external reviewers scored forty nominations using a standard rubric, and one winner was selected in each category. The reviewers came from institutions including the Metropolitan Museum of Art, the National Gallery of Art, the J. Paul Getty Trust, the American Institute of Physics, and George Mason University.

<h3 style="color: #5FBFAE;">Thank you</h3>

The award belongs to the whole <a href="../../{{ about }}/team/">team</a>:

<div class="awards-page">
  <div class="awards-card awards-card--si awards-card--hero" style="margin-bottom: 2.5rem;">
    <ul class="awards-honoree-list">
      <li>Alberto Accomazzi</li>
      <li>Atilla Kaan Alkan</li>
      <li>Thomas Allen</li>
      <li>Jennifer Bartlett</li>
      <li>Shinyi Chen</li>
      <li>Daniel Chivvis</li>
      <li>Fernanda de Macedo Alves</li>
      <li>Paul Di Re</li>
      <li>Carolyn Grant</li>
      <li>Felix Grezes</li>
      <li>Edwin Henneken</li>
      <li>Tim Hostetler</li>
      <li>Taylor Jacovich</li>
      <li>Anna Kelbert</li>
      <li>Jennifer March</li>
      <li>Kelly Lockhart</li>
      <li>Jean-Claude Paquin</li>
      <li>Mugdha Polimera</li>
      <li>Jeffrey Pomerantz</li>
      <li>Matthew Templeton</li>
    </ul>
  </div>
</div>

We also acknowledge the contributions of our associates Suze Kundu, Michael J. Kurtz, Pavlos Protopapas, Sergi Blanco-Cuaresma, and Stephanie Jarmak.

We are also grateful to NASA, which funds this work, and to the <a href="../../{{ about }}/adsug/adsug">ADS users group</a>, <a href="../../scixabout/advisory_board/">SciX Advisory Board members</a>, <a href="../../{{ about }}/ambassador/">Lead Ambassadors</a>, and users who tell us what works and what does not. If you have not tried SciX yet, you can start at <a href="https://scixplorer.org">scixplorer.org</a>. We read every feedback message we receive.

See all of the project's recognition on our <a href="../../{{ about }}/awards.html">Awards page</a>.

{% include photobook.html book="si-award-2026" %}

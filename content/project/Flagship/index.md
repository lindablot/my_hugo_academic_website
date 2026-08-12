+++
title = "Euclid Flagship mock galaxy catalogue"
date = 2018-11-22T22:44:24+01:00
draft = false

# Tags: can be used for filtering projects.
# Example: `tags = ["machine-learning", "deep-learning"]`
tags = []

# Project summary to display on homepage.
summary = ""

# Slides (optional).
#   Associate this page with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references 
#   `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
slides = ""

# Optional external URL for project (replaces project detail page).
external_link = ""

# Links (optional).
url_pdf = ""
url_code = ""
url_dataset = ""
url_project = ""
url_slides = ""
url_video = ""
url_poster = ""

# Custom links (optional).
#   Uncomment line below to enable. For multiple links, use the form `[{...}, {...}, {...}]`.
# url_custom = [{icon_pack = "fab", icon="twitter", name="Follow", url = "https://twitter.com"}]

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
# The Flagship mock galaxy catalogue is the largest simulated galaxy catalogue ever produced, which consistently model galaxy clustering and weak lensing observables for the surveys that will be carried out with the Euclid satellite. The catalog contains 2.6 billion galaxies over 1/8th of the sky and extends up to redshift 2.3. We were able to speed-up the production of mock catalogues in a scalable way by using a Big Data platform in the calibration, generation and distribution phases. To make this possible I contributed to the development of a modular python library used in the pipeline to produce the Flagship mock. Our team won the Euclid Star Prize 2018 for this work.
[image]
  # Caption (optional)
  caption = "Credit: J. Carretero, P. Tallada, S. Serrano for ICE, PIC, U.Zurich and the Euclid Consortium Cosmological Simulations SWG"

  # Focal point (optional)
  # Options: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight
  focal_point = ""
+++

The cosmological analysis of galaxy survey data requires modelling the large scale distribution of galaxies in synthetic realisations of the sky that are usually referred to as *mock galaxy catalogues*. These provide a controlled environment in which to test the impact of different aspects of the survey and allow to study the interplay of observational and statistical errors. For this reason they need to cover the same volume of the survey and to be statistically compatible with observed galaxy catalogues.

During my position at the [Institute of Space Sciences](https://www.ice.csic.es/) in Spain I developed algorithms to generate such catalogues, building upon the expertise of the members of the [MICE collaboration](https://www.ice.csic.es/research/theory-observations?view=article&id=56&catid=2). We worked in close collaboration with [PIC](https://www.pic.es/), the Spanish Euclid Data Centre, where a dedicated Big Data platform was installed, and produced a pipeline that is able to consistently generate dozens of observed properties for extremely large volumes in a timescale of a few hours ([Carretero et al. 2017](https://ui.adsabs.harvard.edu/abs/2017ehep.confE.488C/abstract)). This represented a significant improvement compared to previous implementations that required several days to be completed and were not automated, making them more prone to human errors. Being able to produce several iterations of the mocks in the span of a few days will also be crucial for the analysis of Euclid data.

This pipeline was first deployed to generate the Euclid Flagship galaxy mock, the largest ever produced, with 2.6 billion objects, more than 100 galaxy properties and covering a redshift range up to z=2.3 ([Euclid Collaboration: Castander et al. 2024](https://ui.adsabs.harvard.edu/abs/2024arXiv240513495E/abstract)). Our team won the [2018 Euclid STAR Prize](https://www.euclid-ec.org/consortium/star-prize/stars2018/) for this work. My role in this team has been the re-factoring of the code to take advantage of the Big Data platform both in the calibration and production phases.


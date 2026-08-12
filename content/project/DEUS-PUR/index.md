+++
title = "Covariance matrices from large ensembles of simulations"
date = 2018-11-22T22:33:04+01:00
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
[image]
  # Caption (optional)
  caption = "Credit: Deus Consortium"

  # Focal point (optional)
  # Options: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight
  focal_point = ""
+++
In order to extract the maximum amount of cosmological information from large scale structure surveys we need to make sure that we are able to model cosmological observables and their statistical errors at this unprecedented level of accuracy on the smallest scales that will be accessible to these surveys. This is where cosmological simulations are indispensable, since these scales are in the non-linear regime of gravitational collapse of cosmic structures, which cannot be modelled with analytical techniques. My work focused on estimating covariance matrices for large scale structure observables, which encode their statistical errors, using large ensembles of simulations.

The main cosmological observables of large galaxy surveys aim at indirectly measuring the underlying matter power spectrum, a second-order statistic that contains most of the cosmological information. This is why part of my research work focused on this quantity. In particular I have worked on the estimation of covariances from DEUS PUR, an ensemble of more than 12000 N-body simulations, exploring the effect of numerical systematics due to the limited mass resolution of the simulations ([Blot et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.1756B/abstract)), the effect of non-linearities on the probability distribution function of the matter power spectrum and sample covariance estimators ([Blot et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.1756B/abstract) & [2016](https://ui.adsabs.harvard.edu/abs/2016MNRAS.458.4462B/abstract)) and the information content of the power spectrum when combined with the third-order statistic: the bispectrum ([Chan & Blot 2017](https://ui.adsabs.harvard.edu/abs/2017PhRvD..96b3528C/abstract)). 

The DEUS PUR project produced the largest ensemble of simulations at the time of realisation, providing an invaluable resource for statistical studies of the properties of the dark matter density field in the non-linear regime. It was made possible by a Grand Challenge project at the [IDRIS](http://www.idris.fr) supercomputing centre. I was involved in all the stages of the project, from the production of the simulations to the subsequent analysis and interpretation of the results. The covariance matrices computed from these simulations are publicly available and have been used as a benchmark in numerous works aimed at predicting the covariance matrix from analytical methods.

Having such a large number of simulations allowed us to detect subtle effects that were previously undiscovered, such as the non-gaussianity of the distribution of the power spectrum estimator on non-linear scales ([Blot et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.1756B/abstract)) and the impact of such non-gaussianity on the distribution of the sample covariance estimator ([Blot et al. 2016](https://ui.adsabs.harvard.edu/abs/2016MNRAS.458.4462B/abstract)).




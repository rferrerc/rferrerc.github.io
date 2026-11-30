---
title: "Imaging exoplanets below the telescope stability limit" 
weight: 1
# date: 2013-01-15
# tags: ["philology","oleic science","history of oil","Mediterranean world"]
# author: ["Detlev Amadeus Unterholzer","Moritz-Maria von Igelfeld"]
description: "In this work, published in Nature, I demonstrate FLIP: a framework to image faint planets using detailed instrument modeling and modern computational tools." 
summary: "In this work, published in Nature, I demonstrate FLIP: a framework to image faint planets using detailed instrument modeling and modern computational tools." 
cover:
    image: "image_comparison.png"
    alt: "FLIP."
    relative: true
# editPost:
#     URL: "https://github.com/pmichaillat/hugo-website"
    # Text: "Journal of Oleic Science"

# <!-- --- -->

---
<span style="color: #818589;">Rodrigo Ferrer-Chavez, Jason J. Wang, Katherine L. Bouman, William T. Freeman, Laurent Pueyo, Brandon Y. Feng, Marshall D. Perrin</span>



<!-- --- -->

<!-- ##### Download

+ [Paper](paper1.pdf)
+ [Online appendix](appendix1.pdf)
+ [Code and data](https://github.com/pmichaillat/feru) -->

<!-- Paper co-authors: -->

---

##### Adapted from Figure 2 from paper: Giant planet 51 Eridani b revealed with FLIP (credit: Rodrigo Ferrer-Chavez).

![](image_comparison.png)

---

##### Summary

A major challenge in exoplanet imaging is to effectively remove starlight from our observations while keeping the light from the planet. Due to planets being orders-of-magnitude fainter than their host star, even small residuals of starlight can hide a planet. 

I lead the development of FLIP: a framework using modern computational tools and explicit instrument models to reveal much fainter planets than we were able before. Our first work demonstrating this on real, on-sky data was published in *Nature*, where we apply it to the JWST/NIRCam coronagraphs.

I am Principal Investigator of a Cycle 4 JWST program ([AR 7942](https://www.stsci.edu/jwst-program-info/program/?program=7942)) and a Cycle 5 JWST Legacy program ([AR 11751](https://www.stsci.edu/jwst-program-info/program/?program=11751)) aiming to further develop and apply this framework. We have several exciting results coming up soon, so stay tuned for our future papers! 

+ Paper: [Nature PDF](https://www.nature.com/articles/s41586-026-11213-z)
+ Code: [pyFLIP Github](https://github.com/rferrerc/pyflip/tree/main)
+ Code documentation: [pyFLIP ReadTheDocs](https://pyflip.readthedocs.io/en/latest/)

---

##### Selected media coverage

- *Northwestern Now*: Hidden planet emerges from the glare ([article link](https://news.northwestern.edu/stories/2026/11/hidden-planet-emerges-from-the-glare))
- *Caltech News*: Erasing the Stars to Find Exoplanets ([article link](https://www.caltech.edu/about/news/erasing-the-stars-to-find-exoplanets))
- *Nature Research Briefing*: Faint exoplanets detected using computational approach to remove glare from stars ([article link](https://www.nature.com/articles/d41586-026-03295-6))
- *Science*: Astronomers sharpen JWST’s view of distant worlds ([article link](https://www.science.org/content/article/astronomers-sharpen-jwst-s-view-distant-worlds))
- *Scientific American*: NASA’s James Webb Space Telescope is wobbly—scientists have a fix that could reveal new alien worlds ([article link](https://www.scientificamerican.com/article/nasas-james-webb-space-telescope-is-wobbly-scientists-have-a-fix-that-could-reveal-new-alien-worlds/))
- *NPR All Things Considered*: This week in science: PTSD prediction, phishing while tired, an exoplanet ([episode link](https://www.npr.org/2026/11/12/nx-s1-6031982/this-week-in-science-ptsd-prediction-phishing-while-tired-an-exoplanet))

---

##### Visualization: Revealing giant planet 51 Eridani b with FLIP (credit: Rodrigo Ferrer-Chavez).

{{< youtube kz-Tr7ScQI4 >}}

---

##### Paper abstract

Exoplanet imaging is the main method for detailed characterization of planets orbiting beyond 1 au, but it requires suppressing the bright glare of the star to see the faint planet light. As well as sophisticated instrumentation, effective image processing is necessary for starlight suppression, which continues to be a substantial limitation. Standard algorithms use reference images for starlight modelling and thus they are limited by inevitable telescope instabilities that change from reference to science observation. Addressing this challenge will increase the number of planets amenable to direct imaging and will be a notable step towards imaging exo-Earths with future observatories. 

Here we present a new physics-based method for starlight subtraction. Our method combines a multistep optimization with a flexible physical model to produce a starlight model, allowing modelling and compensation of instrument instabilities. We use automatic differentiation (autodiff) to optimize millions of model parameters. We demonstrate our method on observations from the James Webb Space Telescope (JWST) Near-InfraRed Camera (NIRCam) coronagraph instrument. We achieve sensitivity 2–15 times superior to standard techniques, including the first detection of 51 Eridani b at 4.3 μm. 

This is the first time, to our knowledge, that such an approach has demonstrated substantially improved sensitivity on real, on-sky coronagraphic imaging. Our framework can be extended to other current and future ground-based and space-based observatories, including the Nancy Grace Roman Space Telescope and the Habitable Worlds Observatory (HWO), potentially relaxing the unprecedented stability requirements needed to make these a success.

---

##### Citation

Ferrer-Chavez, R., Wang, J.J., Bouman, K.L. et al. Imaging exoplanets below the telescope stability limit. Nature 659, 58–62 (2026). https://doi.org/10.1038/s41586-026-11213-z

```latex
@ARTICLE{ferrerchavez2026b,
       author = {{Ferrer-Chavez}, Rodrigo and {Wang}, Jason J. and {Bouman}, Katherine L. and {Freeman}, William T. and {Pueyo}, Laurent and {Feng}, Brandon Y. and {Perrin}, Marshall D.},
        title = "{Imaging exoplanets below the telescope stability limit}",
      journal = {\nat},
     keywords = {Physical Sciences, Astronomical and Space Sciences, Information and Computing Sciences, Artificial Intelligence and Image Processing},
         year = 2026,
        month = nov,
       volume = {659},
       number = {8139},
        pages = {58-62},
          doi = {10.1038/s41586-026-11213-z},
       adsurl = {https://scixplorer.org/abs/2026Natur.659...58F},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}


```

<!-- ---

##### Related material

+ [Presentation slides](presentation1.pdf)
+ [Summary of the paper](https://www.penguinrandomhouse.com/books/110403/unusual-uses-for-olive-oil-by-alexander-mccall-smith/) -->

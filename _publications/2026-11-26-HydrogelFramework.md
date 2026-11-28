---
title: "Characterizing Material Mechanics and Modeling Variability in Organic Hydrogels: A Framework for Soft and Biodegradable Robotics"
collection: publications
category: preprint
permalink: /publication/hydrogel-framework
excerpt: 'Experimental/computation framework for characterizing the material properties, cross-linking dynamics, and population variability of biologically-derived hydrogels.'
date: 2026-11-26
venue: 'bioRxiv'
slidesurl: ''
paperurl: 'http://michaelbennington.github.io/files/Williamson_HydrogelFramework.pdf'
citation: 'Williamson, A.S. <i>et al.</i>. &quot;Characterizing Material Mechanics and Modeling Variability in Organic Hydrogels: A Framework for Soft and Biodegradable Robotics.&quot; <i>bioRxiv</i>. <a target="_blank" rel="noopener noreferrer" href="https://www.biorxiv.org/content/10.64898/2026.11.25.769239v1.full">doi: 10.64898/2026.11.25.769239</a>.'
image: '/files/graphical abstracts/Williamson_HydrogelFramework.png'
---
 A. S. Williamson<SUP>1</SUP> <b>M. J. Bennington</b><SUP>1,6</SUP>, V. A. Webster-Wood<SUP>1,2,3,4,5</SUP>

<b>1</b> Department of Mechanical Engineering,
<b>2</b> Department of Biomedical Engineering,
<b>3</b> Department of Material Science and Engineering,
<b>4</b> Robotics Institute, 
<b>5</b> McGowan Institute for Regenerative Medicine, Carnegie Mellon University, Pittsburgh, PA, USA

<b>6</b> Department of Mechanical Engineering, Virginia Tech, Blacksburg, VA, USA


![A graphical abstract</i>]({{ page.image }})
<!-- <i>Reproduced or modified from: [The CMU BORG](https://engineering.cmu.edu/borg/index.html) -->

Organic hydrogels are increasingly used in biofabrication, soft robotics, and biomedical devices due to their tunable mechanical properties, biocompatibility, biodegradability, and flexible fabrication modalities, including embedded 3D printing. However, both polymer chemistry and fabrication conditions can introduce substantial variability in material behavior, particularly for biologically-derived polymers whose inconsistent molecular composition and cross-linking response affect viscoelastic performance. This variability complicates design, reduces reproducibility, and obscures the steady-state mechanical properties required for functional deployment. In this work, we present an experimental-computational framework for characterizing and predicting the mechanical behavior of 3D-printed hydrogels. The workflow characterizes material behavior across molecular, bulk, and population scales. First, we quantify intrinsic polymer variability via $^1$H-NMR spectroscopy to assess monomer distributions governing ionic cross-linking, establishing a molecular-level explanation for observed material variability. Next, we systematically measure how cross-linking time and temperature influence dynamic swelling and stiffness, highlighting representative conditions under which the material approaches steady-state mechanics while maintaining geometric fidelity. Finally, we develop a generative population model to describe geometry and stiffness evolution during cross-linking and calibrate its parameters using Sequential Monte Carlo (SMC) methods, enabling prediction of population-level distributions and variability from limited experimental data. We demonstrate this framework using FRESH-printed sodium alginate constructs as a case study; alginate hydrogels approach steady-state swelling and stiffness after extended cross-linking (>8 hr), and elevated temperatures increase contraction without improving modulus, indicating that low-temperature, long-duration cross-linking enhances geometric and mechanical stability. By integrating molecular composition, fabrication‑dependent variability, and dynamic cross-linking behavior into a probabilistic model, this framework provides a structured approach for researchers to quantify uncertainty and design around variability in organic hydrogels, supporting more predictable deployment of soft robotic actuators, tissue‑mimetic constructs, and biodegradable devices.
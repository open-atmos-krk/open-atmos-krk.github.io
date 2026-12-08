---
title: Cloud Physics Outreach

description: |
  We engage in public outreach activities aimed at popularising cloud physics and
    addressing gaps in the availability of academic materials in both Polish and English,
    including books, Wikipedia articles and coding tutorials.

people:
  - daria_klimaszewska
  - emma_ware
  - pawel_magnuszewski
  - alicja_jagielska
  - sylwester_arabas

layout: project
image: "/img/short_course.jpg"
---

### Polish edition of the Rogers & Yau "<em>Short course on cloud physics</em>"

Our flagship outreach project! 
<a href="https://wuj.pl/ksiazka/zarys-fizyki-chmur">Published in 2023 and available in bookshops and online (as both an e-book and a hard copy)</a>.
The first and, so far, the only book devoted exclusively to cloud physics published in the Polish language. 

Kudos to <a href="https://www.linkedin.com/in/rafal-korycinski-15116027/">Rafał Koryciński</a>
  for his excellent work translating the book into Polish,
  to <a href="https://matuszko.wordpress.com/">Dorota Matuszko</a> 
  for her editorial guidance and for connecting us with <a href="https://wuj.pl/">Jagiellonian University Press</a>,
  which handled all legal, practical and technical matters superbly, and to
  <a href="https://www.linkedin.com/in/marta-jaszczuk-8594b0178/">Marta Jaszczuk</a> for the sleek cover design, which we greatly appreciate.
The entire book was typeset in 
  <img src="https://upload.wikimedia.org/wikipedia/commons/9/92/LaTeX_logo.svg" alt="LaTeX logo" style="height: 1em; vertical-align: -0.2ex;">
  by our team — many thanks to the 
  <img src="https://upload.wikimedia.org/wikipedia/commons/9/92/LaTeX_logo.svg" alt="LaTeX logo" style="height: 1em; vertical-align: -0.2ex;">
  community for making scientific typesetting possible!

### Wikipedia articles

We've had major contributions to the following articles:
- <a href="https://en.wikipedia.org/wiki/Draft:MPDATA">MPDATA (in English)</a>
- <a href="https://pl.wikipedia.org/wiki/Isztar_Zawadzki">Isztar Zawadzki (in Polish)</a>
- <a href="https://en.wikipedia.org/wiki/Draft:Super_Droplet_Method_algorithm">Super Droplet Method algorithm (in English) - draft!</a>

### Cloud-physics examples for general-purpose open-source packages

Our first development in this area is a <a href="https://docs.sciml.ai/DiffEqDocs/dev/examples/cloud_microphysics_with_Unitful/">new parcel-model example</a> for  <a href="https://docs.sciml.ai/"><code>DifferentialEquations.jl</code></a>. As a part of this effort, we have investigated ways to couple <a href="https://docs.sciml.ai/"><code>DifferentialEquations.jl</code></a> with <a href="https://juliaphysics.github.io/Unitful.jl/"><code>Unitful.jl</code></a>, which was also a topic of a 2026 FOSDEM lightning talk by <strong>Daria Klimaszewska</strong>:

<figure>
  <video controls>
   <source src="https://video.fosdem.org/2026/h2215/J8HPZD-julia-unitful-differentialequations.av1.webm" type="video/webm"> 
   Your browser does not support the video tag.
  </video>
  <figcaption><a href="https://fosdem.org/2026/schedule/event/J8HPZD-julia-unitful-differentialequations/">FOSDEM 2026 talk at the /dev/random session</a></figcaption>
</figure>

### 🎓 Student project opportunities
- development of interactive teaching/demo/tutorial materials on the Burgers and shallow-water equations using PyMPDATA
- ditto for cloud microphysics topics using PySDM

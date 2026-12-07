---
theme: default
title: Nix and rix for R
highlighter: shiki
lineNumbers: false
transition: fade
mdc: true
---

<div class="absolute top-6 right-6 z-10 flex items-center gap-4"> <img src="./img/ComplifeSci.jpg" alt="CompLifeSci" class="h-10 w-40 object-cover object-center">
  <img src="./img/logo_white.png" alt="The Finnish Society for Bioinformatics" class="h-12 w-auto">
</div>

<div class="cover-grid">
  <div>
    <h1>Nix and rix<br>for R</h1>
    <p class="subtitle">Reproducible dev environments</p>
    <div class="meta">
      <span>Artur Sannikov</span>
      <span>University of Turku</span>
      <span>2026-12-07</span>
    </div>
  </div>
</div>

---
layout: default
---

# What is Nix?

<div class="cols-2">
  <div class="panel good" v-click>
    <div class="panel-label">What is nix </div>
    <ul>
      <li><strong>A package manager.</strong> It installs packages and libraries and solves dependency hell.</li>
      <li><strong>A language.</strong>You use Nix language to write software recipes.</li>
      <li><strong>A builder.</strong> You can build a development environment, a container, or an entire OS.</li>
    </ul>
  </div>
  <div class="panel good" v-click>
    <div class="panel-label">What it solves</div>
    <ul>
      <li>Declarative configuration of dev environments: packages, libraries, languages.</li>
      <li>Builds are isolated and stored at <code>/nix/store/&lt;hash&gt;-name</code>.</li>
      <li>The same recipe gives the same environment on Linux, macOS, and CI.</li>
      <li>The dev environment is in Git history.</li>
    </ul>
  </div>
</div>

---
layout: default
---

# Why use it for R?

<div class="cols-3">
  <div class="card" v-click="1">
    <div class="card-kicker">01 · Have you tried installing R packages on Linux?</div>
    <div class="card-title">Dependency hell</div>
    <p>Five packages require three different version of Java.</p>
    <p>You try to install them by adding ppa and you system does not boot.</p>
    <p>Nix builds every package in isolation.</p>
  </div>
  <div class="card" v-click="2">
    <div class="card-kicker">02 · Mix anything! </div>
    <div class="card-title">Even several languages</div>
    <p>R, Bioconductor, Python, Quarto, git and command-line tools can live in the same environment.</p>
    <p>All with precise versions!</p>
  </div>
  <div class="card" v-click="3">
    <div class="card-kicker">03 · Same dev environment everywhere</div>
    <div class="card-title">Laptop, HPC, CI</div>
    <p>The same environment runs locally, on a cluster, and in GitHub Actions.</p>
    <p>A binary cache usually means downloading instead of compiling (ah, I wish!).</p>
  </div>
</div>

---
layout: default
---

# Why not just use renv?

<div class="cols-2">
  <div class="panel bad" v-click>
    <div class="panel-label">renv</div>
    <ul>
      <li>Pins R package versions in <code>renv.lock</code>.</li>
      <li>Assumes R, the compiler, and system libraries already exist.</li>
      <li>Does not install Java, Python, Quarto, or the OS packages.</li>
      <li>Restores the R library, not the machine underneath it.</li>
    </ul>
  </div>
  <div class="panel good" v-click>
    <div class="panel-label">Nix + rix</div>
    <ul>
      <li>Pins R, every R package, and every system dependency.</li>
      <li>One environment can mix R, Python, Julia, and CLI tools.</li>
      <li>Rebuilds the same environment on another machine.</li>
      <li>Works for long-lived reports and CI.</li>
    </ul>
  </div>
</div>

<div class="callout warm" v-click>
<strong>Nix records the whole machine.</strong>
</div>

---
layout: two-cols-header
class: code-medium
---

# How to use Nix without knowing Nix

<p class="muted"><code>rix</code> is an R package that writes the Nix expression for you.</p>

<div class="rix-logo" style="position: absolute; top: 1.8rem; right: 2.6rem; z-index: 2; margin-top: 0;">
  <img src="./img/rix-logo.png" alt="rix logo" />
  <div>
    <div class="rix-logo-name">rix by Bruno Rodrigues</div>
    <a class="rix-logo-link" href="https://docs.ropensci.org/rix/" target="_blank" rel="noopener">docs.ropensci.org/rix</a>
  </div>
</div>

::left::

```r
install.packages("rix")
library(rix)

rix(
  r_ver = "4.6.2",
  r_pkgs = c("dplyr", "ggplot2", "mia"),
  system_pkgs = c("quarto", "git"),
  ide = "rstudio",
  project_path = "."
)
```

::right::

<div class="step-list">
  <div class="step" v-click="1">
    <div class="step-num">1</div>
    <div class="step-body"><strong><code>rix()</code> writes two files:</strong> <code>default.nix</code> and <code>.Rprofile</code>.</div>
  </div>
  <div class="step" v-click="2">
    <div class="step-num">2</div>
    <div class="step-body"><strong><code>default.nix</code> lists R, the R packages, system tools, and the IDE.</strong></div>
  </div>
  <div class="step" v-click="3">
    <div class="step-num">3</div>
    <div class="step-body"><strong>Commit both files</strong> with the analysis code.</div>
  </div>
  <div class="step" v-click="4">
    <div class="step-num">4</div>
    <div class="step-body"><strong>Enter the environment</strong> with <code>nix-shell</code>; R and Quarto are then on the path.</div>
  </div>
</div>

::bottom::

<div class="mia-credit" v-click="2">
  <div class="mia-credit-people">
    <img class="mia-credit-logo" src="./img/mia_logo.png" alt="mia logo" />
    <img class="mia-credit-avatar" src="./img/tuomas-borman.jpeg" alt="Tuomas Borman" />
  </div>
  <p class="mia-credit-question">Have you already installed mia?</p>
</div>

---
layout: two-cols-header
---

# The workflow

::left::

<div class="workflow">
  <div class="workflow-step">
    <div class="workflow-num">1</div>
    <div class="workflow-body"><strong>Generate</strong> <span><code>rix::rix(...)</code> → <code>default.nix</code> + <code>.Rprofile</code></span></div>
  </div>
  <div class="workflow-step">
    <div class="workflow-num">2</div>
    <div class="workflow-body"><strong>Commit</strong> <span>Environment files and analysis code together.</span></div>
  </div>
  <div class="workflow-step">
    <div class="workflow-num">3</div>
    <div class="workflow-body"><strong>Enter</strong> <span><code>nix-shell</code> drops you into the project shell.</span></div>
  </div>
  <div class="workflow-step">
    <div class="workflow-num">4</div>
    <div class="workflow-body"><strong>Work</strong> <span>R, RStudio, Positron, or <code>quarto render</code>.</span></div>
  </div>
  <div class="workflow-step">
    <div class="workflow-num">5</div>
    <div class="workflow-body"><strong>Reuse</strong> <span>CI runs <code>nix-shell --run "Rscript analysis.R"</code>.</span></div>
  </div>
</div>

::right::

```bash
# install Nix, then:

git clone https://github.com/user/report
cd report

nix-shell
[nix-shell:~/report]$ R
[nix-shell:~/report]$ quarto render report.qmd
```

---
layout: default
class: kingdom-slide
---

<div class="kingdom-bg">
  <img class="kingdom-rainbow" src="./img/rainbow.png" alt="" />
  <img class="kingdom-grass" src="./img/grass.png" alt="" />
  <img class="kingdom-unicorn" src="./img/unicorn.png" alt="Unicorn" />
  <div class="kingdom-copy">
    <p class="eyebrow">The Nix kingdom</p>
    <h1>Everything is rainbow<br>and unicorns</h1>
  </div>
</div>

---
layout: default
---

# Costs

<div class="cols-3">
  <div class="card" v-click="1">
    <div class="card-kicker">01 · Fragility</div>
    <div class="card-title">Nix breaks, sometimes</div>
  </div>
  <div class="card" v-click="2">
    <div class="card-kicker">02 · Collaborators</div>
    <div class="card-title">Everyone needs Nix</div>
    <p>Making it friendly with <code>renv</code> is tough.</p>
  </div>
  <div class="card" v-click="3">
    <div class="card-kicker">03 · Build time</div>
    <div class="card-title">The first shell is slow</div>
    <p>Downloads a lot and might compile some stuff manually.</p>
    <p>Binary caches help.</p>
  </div>
</div>

---
layout: default
---

# Worth it?

<div class="cols-3">
  <div class="card" v-click="1">
    <div class="card-kicker">Long-lived reports</div>
    <div class="card-title">Rerun it later</div>
    <p>A 2026 analysis can be rerun in 2030 (hopefully).</p>
  </div>
  <div class="card" v-click="2">
    <div class="card-kicker">CI and HPC</div>
    <div class="card-title">Same environment everywhere</div>
    <p>Laptop, GitHub Actions, and the cluster use the same <code>default.nix</code>.</p>
  </div>
  <div class="card" v-click="3">
    <div class="card-kicker">Mixed stacks</div>
    <div class="card-title">Mix tools!</div>
    <p>R, Bioconductor, Python, Quarto, CLI programs are pinned together.</p>
  </div>
</div>


---
layout: chapter
---

<div class="closing-slide">
  <div class="closing-inner">
    <div class="closing-kicker">open discussion</div>
    <h1>Questions?</h1>
    <div class="closing-prompts">
      <div><a href="https://docs.ropensci.org/rix/" target="_blank" rel="noopener">docs.ropensci.org/rix</a></div>
      <div><a href="https://nixos.org/" target="_blank" rel="noopener">nixos.org</a></div>
      <div><a href="https://github.com/artur-sannikov" target="_blank" rel="noopener">github.com/artur-sannikov</a></div>
      <div><a href="https://asannikov.com" target="_blank" rel="noopener">asannikov.com</a></div>
    </div>
  </div>
  <div class="closing-qr">
    <img src="./img/website_qr.png" alt="QR code for asannikov.com" />
    <a href="https://asannikov.com" target="_blank" rel="noopener"><span>asannikov.com</span></a>
  </div>
<div class="absolute top-6 right-6 z-10 flex items-center gap-4">
  <img src="./img/ComplifeSci.jpg" alt="CompLifeSci" class="h-10 w-40 object-cover object-center">
  <img src="./img/logo_white.png" alt="The Finnish Society for Bioinformatics" class="h-12 w-auto">
</div>

</div>


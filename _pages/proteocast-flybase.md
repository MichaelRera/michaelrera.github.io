---
layout: page
title: ProteoCast browser extension
permalink: /tools/proteocast-flybase/
description: Missense-variant predictions for fly proteins right on FlyBase, Alliance, NCBI Gene and UniProt pages. A browser extension for Chrome, Chromium-based browsers and Firefox.
nav: false
---

<p>
  Reading about a fly gene and wondering whether a mutation matters? The <b>ProteoCast</b> browser extension
  (called "ProteoCast for FlyBase" until version 0.4.1) adds the
  <a href="https://proteocast.ijm.fr/">ProteoCast</a> predictions of missense-variant effects to FlyBase report
  pages and to the <i>Drosophila melanogaster</i> pages of the Alliance of Genome Resources, NCBI Gene and UniProt,
  so you can judge an amino-acid change without leaving the page you are reading.
</p>

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    <video class="img-fluid rounded z-depth-1" autoplay muted loop playsinline controls preload="metadata"
           poster="{{ '/assets/img/tools/proteocast-flybase/demo-poster.jpg' | relative_url }}"
           aria-label="Demo of the ProteoCast extension on the Naprt gene and Naprt[E147V] allele pages">
      <source src="{{ '/assets/video/proteocast-flybase-demo.mp4' | relative_url }}" type="video/mp4">
    </video>
  </div>
</div>
<div class="caption">
  The ProteoCast extension in 20 seconds: the panel on the <i>Naprt</i> gene page, selecting a stretch of the
  protein, the substitutions at one residue, classifying G202R, and the <i>Naprt</i><sup>E147V</sup> allele page.
</div>

## What it shows

On FlyBase **protein** (FBpp), **gene** (FBgn) and **allele** (FBal) pages, and on the fly gene, allele and protein
pages of the [Alliance of Genome Resources](https://www.alliancegenome.org/), [NCBI Gene](https://www.ncbi.nlm.nih.gov/gene/)
and [UniProt](https://www.uniprot.org/), a panel on the page gives:

- **Mutational sensitivity along the protein.** Each residue is coloured by how many of its 19 possible
  substitutions ProteoCast predicts to be impactful, with the protein domains underneath and the positions
  where the evolutionary alignment is too thin to be confident shown in grey.
- **A one-line variant classifier.** Type `G202R` or `Gly202Arg` and get *impactful*, *mild* or *neutral*,
  with a check that the reference residue matches the isoform you are looking at.
- **Every substitution at a glance.** In the colour-coded sequence, hovering a residue shows its 19
  substitutions coloured by predicted class.
- **All isoforms** of a gene, from a menu.
- **The effect of an allele.** On a FlyBase or Alliance allele page, the allele's amino-acid replacement is
  classified and marked on the protein, numbered on the FlyBase protein sequence (when the original paper used
  another numbering, it is shown as a note); alleles that are not missense changes get a short note.

Pages about other species are left untouched.

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/tools/proteocast-flybase/variant-box.jpg' | relative_url }}"
         alt="Variant box classifying Gly202Arg in Naprt-PA as impactful" loading="lazy">
  </div>
</div>
<div class="caption">
  Classifying a variant: G202R in Naprt-PA is predicted impactful (all 19 substitutions at this glycine are).
</div>

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    <img class="img-fluid rounded z-depth-1" src="{{ '/assets/img/tools/proteocast-flybase/allele-hover.jpg' | relative_url }}"
         alt="Allele page for Naprt[E147V], with the colour-coded sequence and the substitutions at residue 147" loading="lazy">
  </div>
</div>
<div class="caption">
  An allele page, <i>Naprt</i><sup>E147V</sup> (CRISPR allele from Abakarova et al., 2026): the change is classified
  and marked on the track; hovering residue 147 in the sequence shows all its substitutions.
</div>

## Where the predictions come from

ProteoCast classifies every possible missense variant of a protein from its evolutionary history, built on
the GEMME model, and identifies sensitive residues, including in disordered regions. The extension shows the
proteome-wide predictions for *D. melanogaster* (FlyBase release 6.44 proteome), which cover about 99% of fly
proteins; the panel says so when a protein has none. Predictions are served from the ProteoCast server at the
Institut Jacques Monod; sequences, isoforms and domains come from FlyBase's public API.

For a protein that is not in FlyBase, or for any other organism, use the
[ProteoCast web server](https://proteocast.ijm.fr/) directly.

## Install

The ProteoCast extension works in Chrome, Edge, Brave and other Chromium-based browsers, and in Firefox 140 or later.

<p><a class="btn btn-primary" href="https://chromewebstore.google.com/detail/proteocast-for-flybase/pdkdmicjkpiamojmcfgbcajcnifccokl" target="_blank" rel="noopener">Add to Chrome — Chrome Web Store</a>
   <a class="btn btn-primary" href="https://addons.mozilla.org/en-US/firefox/addon/proteocast-for-flybase/" target="_blank" rel="noopener">Add to Firefox — Firefox Add-ons</a></p>

- **Chrome Web Store:** [ProteoCast](https://chromewebstore.google.com/detail/proteocast-for-flybase/pdkdmicjkpiamojmcfgbcajcnifccokl): one click, updates automatically.
  Edge and Brave users can install it from the same page (Edge first asks to allow extensions from other stores).
- **Firefox Add-ons:** [ProteoCast](https://addons.mozilla.org/en-US/firefox/addon/proteocast-for-flybase/): for Firefox 140 or later, updates automatically.
- **Source code:** [github.com/MichaelRera/proteocast-flybase](https://github.com/MichaelRera/proteocast-flybase)
  (open source, GPL-3.0, coded with Claude Code; bug reports and suggestions welcome as GitHub issues).

## Privacy

The extension reads only the gene, allele or protein identifier of the page you are on (and, on FlyBase allele
pages, the amino-acid replacement). It asks FlyBase's public API and the ProteoCast server for public data
identified by a FlyBase ID; on UniProt pages it also asks UniProt which species and FlyBase gene the entry
belongs to, and on Alliance allele pages the Alliance which change the allele carries. Nothing else: no analytics,
no tracking, nothing collected. Full policy: [privacy policy](https://proteocast.ijm.fr/data/api/privacy.html).

## How it was made

The extension was written with Claude, Anthropic's AI model, working in Claude Code: the code, the tests, the
store listings and this page were drafted by Claude under my direction and checked by me. The predictions it shows
are those of the published ProteoCast work, unchanged.

## How to cite

If ProteoCast predictions help your work, please cite:

> Abakarova M, Freiberger MI, Liehrmann A, Rera M, Laine E. Proteome-wide prediction of the functional impact of
> missense variants with ProteoCast. *Nature Communications* **17**, 3813 (2026).
> [doi:10.1038/s41467-026-72140-1](https://doi.org/10.1038/s41467-026-72140-1)

and, for the web server:

> Abakarova M, *et al.* ProteoCast: a web server to predict, validate, and interpret missense variant effects.
> *Journal of Molecular Biology* (2026). [doi:10.1016/j.jmb.2026.169657](https://doi.org/10.1016/j.jmb.2026.169657)

The ProteoCast extension is an independent tool and is not affiliated with FlyBase, the Alliance of Genome Resources,
NCBI or UniProt.

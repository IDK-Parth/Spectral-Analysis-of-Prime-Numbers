# Spectral Analysis of Prime Numbers: A Computational Note


[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24605280.svg)](https://doi.org/10.5281/zenodo.24605280) 
**A computational reproduction of Riemann's explicit formula, Gram's series, zeta-zero waves, and GUE statistics.**
 
 **Paper (PDF):** [Read on Zenodo (DOI: 10.5281/zenodo.24605280)](https://doi.org/10.5281/zenodo.24605280)
> This is an exploratory numerical note. It is **not** a new theorem and **not** a claim about the Riemann Hypothesis. Everything in it is classical; the contribution is one reproducible set of experiments, side by side, including an approach that fails.
 
<table>
<tr>
<td width="50%" align="center">
<img src="paper/figures/fig05b_out_of_sample.png" alt="Out-of-sample residual test">
<br><sub><b>The test that matters.</b> On unseen integers, a naive linear Fourier fit is uncorrelated with the truth (r = −0.01), while 100 zeta-zero waves track it (r = +0.93).</sub>
</td>
<td width="50%" align="center">
<img src="paper/figures/fig06a_spikes_2_60.png" alt="Prime spikes from 500 pure cosines">
<br><sub><b>Primes from pure cosines.</b> 500 cosines at the zeta-zero frequencies crystallize into spikes at every prime and prime power.</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<img src="paper/figures/fig07b_pair_correlation.png" alt="Montgomery pair correlation">
<br><sub><b>The zeros repel each other.</b> The pair correlation of 2,000 zeros follows the random-matrix (GUE) curve, R² = 0.931.</sub>
</td>
<td width="50%" align="center">
<img src="paper/figures/fig08b_helix_3d.png" alt="Complex phase-interference helix">
<br><sub><b>Complex helix.</b> The path hugs the composite axis and loops outward only at primes and prime powers.</sub>
</td>
</tr>
</table>
## Why I made this
 
It started as a random hunch about the first 1,000 primes: could a smooth Taylor series plus a few Fourier waves track the prime-counting function? The first attempt, a linear FFT, collapsed to noise as soon as I tested it on unseen data. Fixing it meant moving to logarithmic space and using the zeros of the Riemann zeta function as the frequencies, which is exactly Riemann's 1859 explicit formula. I did not discover it; I walked into it by accident and then tested it carefully with real numbers. This repository is the record of that.
 
## What is in the paper
 
- A smooth backbone: Gram's series removes the prime-power bias of the logarithmic integral (RMSE at N = 10⁴ drops from 14.03 to 1.73).
- Parameter-free zeta-zero waves reach r = +0.974 out of sample on [10,001, 100,000] with 500 zeros.
- Differentiating the formula detects individual primes (ROC-AUC = 1.0000 on [2, 100]) and obeys the predicted resolution limit x\* = γ_K/π.
- 2,000 zeros computed with the Riemann–Siegel formula match GUE statistics.
- Worked hand calculations, a symbol glossary, and all tables behind the figures.
## Repository layout
 
```
notebook/   Jupyter notebook that produces every number and figure
paper/      LaTeX source, bibliography, compiled PDF, and figures/
docs/       self-contained interactive 3D model (GitHub Pages)
```
 
## Run the notebook
 
The notebook metadata specifies Python 3.11.
 
```bash
python -m pip install -r requirements.txt
python -m pip install jupyterlab
cd notebook
jupyter lab prime_taylor_fourier_riemann.ipynb
```
 
Running all cells takes roughly 5–15 minutes on a recent computer. The notebook creates a local `data/` folder as needed.
 
## Compile the paper
 
With XeLaTeX and BibTeX installed, run from `paper/`:
 
```bash
xelatex prime_spectral_note.tex
bibtex prime_spectral_note
xelatex prime_spectral_note.tex
xelatex prime_spectral_note.tex
```
 
The checked-in PDF is `paper/prime_spectral_note.pdf`.
 
## Cite
 
Please cite this work using [`CITATION.cff`](CITATION.cff) (GitHub shows a "Cite this repository" button). A DOI will be added here after the Zenodo release.
 
## License
 
Code is released under the [Apache License 2.0](LICENSE).
 
## AI assistance
 
AI language models assisted with the code, the text, and the repository setup. I checked the results and I am responsible for any errors. Corrections are welcome as issues or pull requests.
 

 --PG
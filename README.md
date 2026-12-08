
# Gaussian Lab
### Interactive Simulation of Gaussian Random Variables and Circular Symmetry

<p align="center">
  <b>Complex Gaussian | Circular Symmetry | Rayleigh Fading | Q-Function</b>
</p>

---

## Overview

Gaussian Lab is an interactive, browser-based visualisation project developed to demonstrate real and complex Gaussian random variables, circular symmetry, Rayleigh fading and the Q-function.

The project provides interactive plots, mathematical expressions and real-time parameter adjustments to help understand important probability concepts used in wireless communication systems.

## Features

### 1. Interactive Gaussian Distribution

- Interactive 3D Gaussian probability density surface.
- 2D contour map linked with the 3D surface.
- Real and imaginary cross-section visualisations.
- Adjustable means, variances and correlation.
- Interactive amplitude control.
- Live point selection and probability density readout.
- Automatic 3D rotation and reset controls.

**Covariance Matrix:**

<table>
  <tr>
    <td align="center">σ<sub>x</sub><sup>2</sup></td>
    <td align="center">ρσ<sub>x</sub>σ<sub>y</sub></td>
  </tr>
  <tr>
    <td align="center">ρσ<sub>x</sub>σ<sub>y</sub></td>
    <td align="center">σ<sub>y</sub><sup>2</sup></td>
  </tr>
</table>

### 2. Circular Symmetry

Demonstrates the rotational invariance of a circularly symmetric complex Gaussian random variable.

**Mathematical Expression:**

<p align="center">
  <b>e<sup>jθ</sup>Z has the same probability distribution as Z.</b>
</p>

**Features:**

- Complex Gaussian sample visualisation.
- Interactive rotation through different phase angles.
- Phase distribution using polar histograms.
- Magnitude distribution with theoretical Rayleigh comparison.
- Circular, Unequal and Correlated presets.
- Numerical variance, covariance and pseudo-covariance readouts.

### 3. Rayleigh Fading

- Visualisation of the magnitude distribution of complex Gaussian random variables.
- Comparison between simulated samples and theoretical Rayleigh distribution.
- Demonstration of the relationship between circular symmetry and Rayleigh fading.

### 4. Q-Function Demonstration

Interactive visualisation of Gaussian tail probabilities.

**Mathematical Expression:**

<p align="center">
  <b>P(X &gt; a) = Q((a − μ) / σ)</b>
</p>

**Features:**

- Gaussian probability density curve.
- Shaded upper-tail probability region.
- Adjustable mean, standard deviation and threshold.
- Real-time Q-function probability calculation.
- Complementary probability visualisation.

---

## Technologies Used

| Technology | Purpose |
| :--- | :--- |
| HTML5 | Project structure |
| CSS3 | User interface and styling |
| JavaScript | Simulation and interactivity |
| Plotly.js | Interactive plotting and visualisation |
| MathJax | Mathematical equation rendering |

---

## Getting Started

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Abhiroop-25/Gaussian.git
   ```

2. Open the HTML demonstration file in a web browser.

### Requirements

- A modern web browser (Chrome, Edge, Firefox or Safari).
- Internet connection to load Plotly.js and MathJax from public CDNs.

**No Python, MATLAB or additional software installation is required.**

---

## Suggested Demonstration

1. Explore the 3D Gaussian probability density surface.
2. Modify the means, variances and correlation.
3. Compare the 3D surface, contour map and cross-sections.
4. Navigate to the Circular Symmetry section.
5. Select the Circular preset and rotate the samples through 360°.
6. Observe the phase and magnitude distributions.
7. Break circular symmetry using unequal variances or correlation.
8. Explore the Q-function by adjusting the threshold and observing the upper-tail probability.

---

## Project Objective

The objective of Gaussian Lab is to provide an interactive learning environment for understanding Gaussian random variables and their applications in wireless communication systems.

The project connects theoretical probability concepts with interactive simulations, helping users understand complex Gaussian distributions, circular symmetry, Rayleigh fading and Gaussian tail probabilities.

---

<p align="center">
  <b>Gaussian Lab</b><br>
  Interactive Wireless Communication Simulation Project
</p>

# QardioQ (HackNexus, healthcare + AI)

An explainable heart risk explorer that compares two models side by side.

- **Classical AI:** logistic regression trained in the browser, with per-feature contributions.
- **Quantum:** 4-qubit variational circuit (RY and CNOT gates), simulated on a normal computer. No quantum hardware or quantum advantage is claimed.
- **3D:** Three.js heart whose colour and animated pulse follow the estimated risk.

## Run
Open `index.html` in a browser (internet needed for Three.js and fonts).

## Live demo
Push to a public GitHub repo, then Settings > Pages > Deploy from branch > main.

## Limitations
Data is synthetic, generated from a formula we chose, so accuracy figures say nothing about real patients. This is not a medical device. Next step: train and validate on a real public dataset such as UCI Heart Disease.

## Tools
Built with help from AI tools (allowed by the hackathon rules).

Optimized MHD Flow of Magnetic Particles in a Stenosed Artery for Targeted Drug Delivery


A Machine-Learning Surrogate Modeling & Constrained Optimization Approach

Project Status: Active Undergraduate Research Opportunities Program (UROP) — Phase 1 (Formulation & Mathematical Modeling) | Target Publication: 3rd Year B.Tech

📌 Overview & Problem Statement

Atherosclerotic plaque narrows arteries (stenosis), elevating the risk of myocardial infarction and stroke. Conventional systemic drug delivery exposes healthy tissues to toxic side effects. Magnetic Drug Targeting (MDT) uses external magnetic fields to guide drug-loaded magnetic nanoparticles directly to the stenosed site.
However, because blood is electrically conductive, applying a magnetic field induces a Lorentz force that alters blood velocity profiles and Wall Shear Stress (WSS)—a process governed by Magnetohydrodynamics (MHD). Solving full-scale coupled MHD and particle-tracking differential equations across every physiological and magnetic parameter combination is computationally expensive.
Objective: Build a fast, accurate Machine-Learning (ML) surrogate model from numerical MHD solver simulations to optimize external magnetic field parameters, maximizing nanoparticle capture efficiency (η) while keeping Wall Shear Stress (WSS) within safe clinical limits.

📐 Mathematical Formulation


1. Stenosis Artery Geometry

The constricted artery is modeled as a straight tube of radius R₀ with a smooth cosine-shaped plaque constriction of length L₀ and height δ (where \(\delta / R_0 \in [0.25, 0.75]\) represents stenosis severity):
\(R(z)=R_{0}-\frac{\delta }{2}\left[1+\cos \left(\frac{2\pi z}{L_{0}}\right)\right],\quad |{}z|{}\le \frac{L_{0}}{2}\)

2. Governing MHD & Blood Rheology Equations

• Continuity Equation: \(\nabla \cdot \mathbf{u} = 0\)
• Momentum Equation (Navier–Stokes with Lorentz Force):
\(\rho \left(\frac{\partial \mathbf{u}}{\partial t}+\mathbf{u}\cdot \nabla \mathbf{u}\right)=-\nabla p+\nabla \cdot \mathbfit{\tau }+\mathbf{J}\times \mathbf{B}\)
• Ohm's Law & Hartmann Number (M):
\(\mathbf{J}=\sigma (\mathbf{E}+\mathbf{u}\times \mathbf{B}),\qquad M=B_{0}a\sqrt{\frac{\sigma }{\mu }}\)
• Non-Newtonian Casson Blood Model: Captures yield stress (\(\tau _{y}\)) behavior of blood at low shear rates:
\(\sqrt{\tau }=\sqrt{\tau _{y}}+\sqrt{\mu \.{\gamma }}\)

3. Lagrangian Magnetic Nanoparticle Transport

Individual drug-carrying particles are tracked under competing magnetic (Kelvin) force and hydrodynamic Stokes drag:
\(m_{p}\frac{d\mathbf{v}_{p}}{dt}=\mathbf{F}_{m}+\mathbf{F}_{d}+\mathbf{F}_{g}\)
\(\mathbf{F}_{m}=\frac{V_{p}\Delta \chi }{\mu _{0}}(\mathbf{B}\cdot \nabla )\mathbf{B},\qquad \mathbf{F}_{d}=6\pi \mu r_{p}(\mathbf{u}-\mathbf{v}_{p})\)

🧠 Machine-Learning Optimization Framework


Stage	Components & Metrics
Design Inputs (\(\mathbf{x}\))
	Hartmann number (M), Stenosis severity (δ / R₀), Particle radius (\(r_{p}\)), Magnetic field strength & magnet position (B)
Surrogate Models
	Support Vector Regression (SVR), Gaussian Process Regression (GPR), or Artificial Neural Networks (ANN) trained on numerical solver outputs (\(\hat{y} = f(\mathbf{x})\))
Predicted Outputs (\(\mathbf{y}\))
	Particle capture efficiency (η), Wall Shear Stress (WSS), Peak throat velocity, Pressure drop
Validation Metrics
	Coefficient of Determination (R²) and Root Mean Square Error (RMSE) on unseen test cases
Constrained Optimization
	\(\max \eta(\mathbf{x}) \quad \text{subject to} \quad \tau_1 \le \text{WSS}(\mathbf{x}) \le \tau_2\) (via Genetic Algorithm / Bayesian Optimization)


🗺️ Research Roadmap (UROP Milestones)

• [x] Phase 1 — Literature Survey & Problem Formulation: Identified research gap extending MHD stenosis optimization (Kumar et al., 2025) from heat transfer to targeted drug particle capture.
• [ ] Phase 2 — Numerical Solver & Particle Tracking: Reduce PDEs to ODEs via similarity transformations; solve via Spectral Method / scipy.integrate.solve_bvp and run Lagrangian particle capture simulations.
• [ ] Phase 3 — ML Surrogate & Constrained Optimization: Generate parametric dataset, train & validate surrogate models (R², RMSE), and identify optimal magnet parameters verified against full solver runs.

📚 Key References

1. M. D. Kumar et al., "Spectral quasi-linearization and response optimization on magnetohydrodynamic flow via stenosed artery with hybrid and ternary solid nanoparticles: Support vector machine learning," Nanotechnology Reviews, 14, 20250188, 2025.
2. E. E. Tzirtzilakis, "A mathematical model for blood flow in magnetic field," Physics of Fluids, 17, 077103, 2005.
3. Q. A. Pankhurst et al., "Applications of magnetic nanoparticles in biomedicine," Journal of Physics D, 36, R167, 2003.
4. M. D. Raisinghania, Fluid Dynamics with Complete Hydrodynamics and Boundary Layer Theory, S. Chand & Company.

👥 Research Team

• Student Researchers: Om Samantaray, Atharvi Priyadarshani Badoni (B.Tech Biomedical Engineering, SRMIST Kattankulathur)
• Project Mentor: Dr. J. Sasikumar (Assistant Professor, SRMIST)

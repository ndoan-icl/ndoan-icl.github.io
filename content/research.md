---
title: "Research"
---

Turbulent flows govern the performance of aircraft, gas turbines, wind farms and the atmosphere. They are chaotic, multiscale and, in reacting flows, coupled to chemistry and acoustics. High-fidelity simulations resolve this physics but are too expensive for design, forecasting and control in real time. On the other hand, purely data-driven models are fast but may violate physical constraints and generalize poorly. Our research bridges the gap with methods that are physics-based and data-driven at the same time. We work on three themes.

## Extreme events: precursors, prediction and control

Extreme events are rare, large deviations of a flow from its typical behaviour, such as intermittent bursts of dissipation in turbulence, flashback in hydrogen combustors and thermoacoustic instabilities. We identify their precursors from data with clustering and reduced-order representations of the flow, forecast their occurrence, and design control strategies that suppress them, including reinforcement learning applied in experiments. This theme is funded by the ERC Starting Grant CONTEXT (*Control of extreme events in turbulent flows with scientific machine learning*, 2025–2030).

{{< figure-media class="research-diagram" src="media/impaero-research.png" alt="Diagram linking flashback, extinction and thermoacoustic instabilities to simulation, precursor detection, forecasting and control" caption="Extreme events in combustors that run on renewable and sustainable fuels (left). The research combines simulation (top right) with a control strategy (bottom right) that identifies precursors, forecasts extreme events with reduced-order models and applies control to avert them." >}}

{{< figure-media src="media/mfe-esn-forecast.webp" alt="Animation comparing a turbulent shear flow with its echo state network forecast" caption="True evolution (left) and echo state network forecast (right) of the self-sustaining process in a turbulent shear flow. Surfaces show regions of high vorticity; arrows show the velocity field." >}}

{{< theme-pubs "extreme-events" 3 >}}

## Scientific machine learning for turbulence

We develop physics-informed and physics-constrained neural networks, echo state networks and convolutional autoencoders to learn the dynamics of chaotic and turbulent flows in reduced coordinates. We employ the same tools to reconstruct flow fields from sparse measurements, to derive data-driven turbulence closures (for example, for wind-turbine wakes and magnetohydrodynamic flows) and to control boundary-layer transition.

{{< theme-pubs "sciml" 3 >}}

## Sustainable reacting flows

Combustion will remain part of the energy mix for decades, so emissions and instabilities must be reduced. We investigate moderate or intense low-oxygen dilution (MILD) combustion and lean hydrogen flames with direct numerical simulation and large-eddy simulation. We characterize the mechanisms that sustain these flames, such as autoignition and flame propagation, and develop models for industrial combustors, including machine-learning-based closures and the prevention of flashback.

{{< figure-media src="media/mild-heat-release.webp" alt="Animation of heat release in MILD combustion" caption="Morphology of the heat release rate in MILD combustion from direct numerical simulation." >}}

{{< theme-pubs "combustion" 3 >}}

## Industry and consultancy

We offer scientific consultancy to companies that work with turbulent and reacting flows. Our expertise covers

- high-fidelity and reduced-order simulation of turbulent and reacting flows;
- machine-learning methods for flow reconstruction, forecasting and control;
- combustion modelling, including hydrogen flames and the prevention of flashback.

Past work includes consultancy and co-supervised theses with companies in the rail and aerospace sectors. To discuss a project, please [get in touch]({{< relref "contact" >}}).

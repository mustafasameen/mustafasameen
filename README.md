I build and train LLM agents that negotiate and decide for people, and I work on guarantees for when one can act alone. I also infer people's preferences and behavior from data, and test whether AI models are right about individual people, because average scores can hide where they fail.

I'm in the AI Systems master's program at the University of Florida, and I do research with Professor Xilei Zhao at the [SERMoS Lab](https://faculty.eng.ufl.edu/sermos-lab/). My fields are computational social science, multi-agent systems and natural language processing, and my bachelor's degree is in computer science and mathematics.

[Website](https://mustafasameen.github.io) · [CV](https://mustafasameen.github.io/CV.pdf) · [Google Scholar](https://scholar.google.com/citations?user=a8DWRtUAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/mustafasameen/)

### Agents that negotiate and decide for people

- **[PEMAND](https://arxiv.org/abs/2604.10475)** (TRB 2027, under review at IEEE TKDE). Each LLM agent plays one member of a real household, with a persona learned from survey data, and the agents negotiate a joint decision. I co-led the project, trained the agents with reinforcement learning (ReST), calibrated the LLM judge on human annotations, and wrote [HDSim](https://github.com/HDSim-AI), the open-source package ([demo](https://yushundong.github.io/pemand_simulation/pemand_official_site.html)).
- **PROXY** chooses for a person or hands back a shortlist, with a statistical guarantee on how often its choices are wrong for the average user. At a 10% limit, it chooses alone on 33 to 53% of five-option venue choices. A separate [course version](https://github.com/mustafasameen/proxy-ai-systems) ([demo](https://mustafasameen.github.io/proxy-demo/)) picks one option and can ask a question first.
- **[BEACON](https://github.com/mustafasameen/beacon)** writes and runs its own analysis of disaster risk, repeats it under other choices it could have made, and asks a person to make the value judgments.
- **Agents for transit dispatchers.** At the MIT JTL-Transit Lab, I built LLM agents for the Chicago Transit Authority that help with delays and rerouting, using spatial retrieval over procedures, GTFS and GIS data. They were deployed in a test setting.

### Evaluating AI models on individuals

- **[GAUGE](https://github.com/mustafasameen/GAUGE)** (UMFM @ SIGSPATIAL 2026) is my benchmark of 34,200 exact-answer questions about individual location records. Its distributional scores stay perfect even when the true answers are shuffled across people. LLMs recovered counts and sequences but not spatial measures, though the largest wrote correct programs for them.
- **One agent per resident** (in progress). I'm fine-tuning an LLM agent on each resident's GPS record from Hurricane Ian, and testing it against what that resident did.
- **[flux-conformal](https://github.com/mustafasameen/flux-conformal)** checks 90% prediction intervals one site at a time. In the main tests, they covered less than 80% at 7.5% to 20% of held-out sites.

### Inferring preferences and behavior from data

- **[SAPA](https://arxiv.org/abs/2509.18181)**, which I proposed, uses behavioral theory to guide an LLM in estimating attitudes a travel survey didn't record. It raised precision-recall AUC for predicting ride-hailing from 0.141, for the best baseline, to 0.248.
- **[GeoAI-Act](https://doi.org/10.1145/3849726.3856090)** (GeoAI @ SIGSPATIAL 2026) fine-tunes an LLM to label the purpose of each stop in a GPS trace, and gets 81% right against 62% for the best classical model. I co-designed the method.
- **[Look Both Ways](https://github.com/mustafasameen/humob2026-noto)** (HuMob @ SIGSPATIAL 2026) reconstructs two hidden months of travel after an earthquake. It combines interpolation across the gap, a state-space smoother and a forecasting foundation model. I led the team, which placed 4th of 80.
- **GPS tools and studies.** I wrote [GHOST](https://github.com/SERMOS-LAB/Grid-Based-Home-Detection) (TRB 2026), which finds homes in GPS records, and EMBER, for wildfire evacuation inference. I also studied how nearly 290,000 residents moved during the Los Angeles fires and Hurricane Ian. Movement before the fires predicted evacuee labels better than demographics, distance or evacuation zones (TRB 2027).

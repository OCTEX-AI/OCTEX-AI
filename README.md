[![Octex · Affordable AI. Everyday GPUs. Private devnet.](./assets/octex.jpg)](https://octex.ai/)

Can a consumer GPU serve an AI model and produce a mining proof from **one INT8 multiplication**? Octex is a research project by Vitesse Technologies EST testing that question on a private development network.

[Research and data](https://github.com/OCTEX-AI/octex-docs) · [Whitepaper v0.14](https://octex.ai/whitepaper) · [Roadmap](https://octex.ai/roadmap) · [Open questions](https://octex.ai/open-questions)

## What the CPU tests show

In two local replays, the model result was ready while the proof was still running. A second node on the same machine accepted both blocks. Repeating the multiplication separately produced identical signed evidence. Matching values alone cannot establish that a GPU ran the calculation only once.

[Read the CPU study](https://octex.ai/research/coexecution/Octex-Coexecution-Study.pdf) · [Inspect the replay data](https://github.com/OCTEX-AI/octex-docs/tree/main/data/coexecution) · [Explore the 64 numbered pilots](https://octex.ai/pilots)

## What comes next

[**Pilot 0.67**](https://octex.ai/roadmap#pilot-67) will compare signed GPU arithmetic on an RTX 3080 with a wider CPU reference. GPU performance and wall energy savings remain unmeasured.

[**Pilot 0.71**](https://github.com/OCTEX-AI/octex-docs/blob/main/PILOT-0.71.md) will compare shared execution with the best eligible separate setup at matched output quality and work. The proposed minimums include at least 10% lower wall energy, at least 90% of the inference-only token rate and a 95th-percentile time to first token below one second in every shared test block. The test also requires independent verification, evidence of physical reuse and sustained mining throughput.

[Contact the research team](https://octex.ai/contact) to discuss replication or [report a security issue](./SECURITY.md).

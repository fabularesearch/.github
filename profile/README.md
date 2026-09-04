## Welcome

[Fabula](https://fabularesearch.org/) is a tiny research collective founded by [James Ryan](https://jamesryan.computer). We are applying narrative theory to AI safety, with a particular focus on [representation engineering](https://arxiv.org/abs/2310.01405). More broadly, we are building tools to support [research automation](https://www.lesswrong.com/posts/WJ7y8S9WdKRvrzJmR/building-ai-research-fleets) in this area.

You've found our home on GitHub, which houses publicly available research tools and repositories associated with our research outputs.

## Stiri

[Repo](https://github.com/fabularesearch/stiri)

Our first research tool is Stiri, a Claude Code plugin for rapid experiments in representation engineering (RepE).

The premise of RepE is that the concepts in which a model traffics—constructs like [emotions](https://www.anthropic.com/research/emotion-concepts-function) or the ['Assistant' persona](https://arxiv.org/abs/2601.10387)—are encoded in the geometry of the model's internal activations. If one can isolate a direction along which a concept is linearly represented, all sorts of affordances for controlling surface behavior become available: **steer** the model along that axis to amplify or suppress the concept, **ablate** the direction to remove it, or **clamp** it to a fixed value. This turns fuzzy intuitions about model internals into causal claims that can be tested and ultimately used to derive control mechanisms that are as rich as the encoded constructs.

# Awesome Abliteration

A curated list of papers, tools, tutorials, evaluations and hosted services for abliteration: removing a language model's trained refusal behavior by editing its weights or activations, without a training run. The method comes from Arditi et al., "Refusal in Language Models Is Mediated by a Single Direction" (2024). The name was coined by FailSpy and spread by Maxime Labonne's guide.

Maintained by Abliterator (abliterator.ai). Not affiliated with abliteration.ai or the FailSpy abliterator library.

Every entry links to its primary source. Facts that change over time (licenses, model counts) were checked on 2026-11-27. Abliteration removes refusals; it does not change a model's license, the law, or the terms of the service you run it on. Use these resources for research, evaluation, red-teaming and other lawful work.

## Contents

- [Papers](#papers)
- [Tools and libraries](#tools-and-libraries)
- [Tutorials and explainers](#tutorials-and-explainers)
- [Evaluations and leaderboards](#evaluations-and-leaderboards)
- [Hosted APIs](#hosted-apis)
- [Related techniques](#related-techniques)
- [Contributing](#contributing)

## Papers

- [Abliteration Is Not a Scalpel: Off-Target Effects of Refusal Removal on Decision Disposition Across Model Families](https://arxiv.org/abs/2607.17427) - Aleksander Fafuła (2026). In a preregistered study of 21,600 stock up-or-down calls that never trigger refusals, abliterated Gemma-4-26B-A4B-it and Qwen3-30B-A3B-Instruct-2507 were more optimistic (+12.2 and +7.4 points) and justified themselves at greater length than their bases.
- [Abliteration Mitigation via Refusal Aliases](https://arxiv.org/abs/2608.18093) - Nathan Truong (2026). A weight edit hides the refusal signal behind random aliases and corrects downstream layers; post-abliteration refusal scores were 2.16 points above the undefended baseline on Llama-3-8B (under 0.5 points MMLU loss) and 14.70 points on Gemma-2-9B at a larger utility cost.
- [An Embarrassingly Simple Defense Against LLM Abliteration Attacks](https://arxiv.org/abs/2505.19056) - Harethah Abu Shairah et al. (2025). Fine-tuning on responses that explain at length before refusing spreads the refusal signal over many tokens; under abliteration, refusal rates then fell by at most 10%, against 70-80% for baseline models.
- [Causal Localization of the Refusal Direction in Audio Language Models](https://arxiv.org/abs/2609.22260) - Leonardo Haw-Yang Foo and Hung-yi Lee (2026). In five audio language models, ablating a refusal-linked direction mattered most in mid-to-late text-model layers and barely at the audio interface; a direction fitted on the text backbone alone transferred to the full audio model.
- [Centered Ablation: Why Last-Layer Directional Ablation Under-Fires or Collapses, and a Closed-Form Fix](https://arxiv.org/abs/2611.20148) - Quy-Anh Dang and Chris Ngo (2026). At the last layer, directional ablation acts as a logit bias whose strength depends on a large shared component of the hidden states; removing it in closed form cut text collapse on Gemma-2-9B from 50% to 1%.
- [Comparative Analysis of LLM Abliteration Methods: A Cross-Architecture Evaluation](https://arxiv.org/abs/2512.13655) - Richard J. Young (2025). Four abliteration tools (Heretic, DECCP, ErisForge, FailSpy) run on 16 instruction-tuned 7B-14B models; math was most sensitive, with GSM8K changes from +1.51 to -18.81 points depending on tool and model.
- [Decomposing Refusal Steering in Mixture-of-Experts Models](https://arxiv.org/abs/2606.04160) - Anna C. Marbut et al. (2026). On three open MoE models, refusal steering is not hindered by routing; a single expert recovers 78% of the full effect when free to pick its location but 54% at the full-layer location.
- [Decoy Direction Optimization: A Post-Hoc Defense Against LLM Abliteration](https://arxiv.org/abs/2609.16204) - Aashiq Muhamed et al. (2026). A decoy signal in MLP neurons tricks the attacker's difference-of-means estimate into ablating a harmless feature; on Llama-3-8B-Instruct a Heretic attack's success fell from 88.7% to 18%, at 30-450x less optimization cost than trained defenses.
- [Eliciting Harmful Capabilities by Fine-Tuning On Safeguarded Outputs](https://arxiv.org/abs/2601.13528) - Jackson Kaunismaa et al. (2026). A misuse-risk study that fine-tunes public abliterated open models on frontier-model answers to harmless adjacent questions recovers about 40% of the capability gap in a hazardous-chemistry domain; its appendix finds abliteration itself cost little on 20 benign chemistry tasks (0.81 vs 0.87 for Llama 3.3 70B).
- [Fool's Gold: Defensive Deception Against Safety-Removal Attacks on Open-Weight Models](https://arxiv.org/abs/2608.17202) - Mark Russinovich (2026). Lets abliteration succeed, then makes most of the abliterated model's answers to hazardous requests fluent decoys with falsified critical details; on six of seven 9B-122B dense and MoE models, 0.51-0.90 of attacked-state answers were decoys.
- [Harnessing Textual Refusal Directions for Multimodal Safety](https://arxiv.org/abs/2606.31876) - Moreno D'Incà et al. (2026). Refusal directions extracted from the text backbone generalize to image and video inputs, and are used to add refusals to five multimodal models without multimodal safety data.
- [Has This Checkpoint Been Abliterated? A Two-Signal Audit and Its Failure Map](https://arxiv.org/abs/2607.01854) - Gabriel Hurtado (2026). Combining an activation refusal gap with the energy of the weight difference separated 57 public abliterations from 37 benign fine-tunes and merges at AUROC 0.95; the audit fails against a spoofed reference or an owner who trains past the threshold.
- [How Fragile Is Safety Alignment at Frontier Scale? A Single-Direction Attack on a 320B MoE](https://arxiv.org/abs/2609.09793) - Yi Shi et al. (2026). On GLM-5.3-Flash (320B MoE, 288 routed experts), editing attention, dense or routed-expert writers alone removed 0.039, 0.016 and 0.148 of refusal, while editing all three removed 0.776; module-name matching reaches only 0.066.
- [INSEP: Refusal-Direction Inseparability as a Defense Against Abliteration](https://arxiv.org/abs/2611.28314) - Ivan Brugere et al. (2026). A low-rank adapter makes harmful and benign activations less separable along the refusal direction; against six published defenses and five attacks on eight 1B-14B models, it ranked first on a mean composite score that also counts coherence, directness, over-refusal and MMLU.
- [Is Abliteration Getting Harder? Not Uniformly: Refusal Removal by Direction-Based Ablation and ARA in Heretic on the Qwen3.8, Gemma 4, Olmo 3.1 and Mistral Small 3.2 LLMs Versus Their Predecessors](https://arxiv.org/abs/2611.17846) - Richard J. Young (2026). On five older/newer release pairs edited in Heretic 2.0 and judged on 972 held-out harmful prompts, newer models kept -1 to +37 points more refusal after direction-based removal and -26 to +34 after ARA: not uniformly harder.
- [Latent-space Attacks for Refusal Evasion in Language Models](https://arxiv.org/abs/2605.21706) - Giorgio Piras et al. (2026). Ablating the difference-of-means direction is exactly a projection onto a linear probe's decision boundary; pushing representations past the boundary raised attack success over refusal-ablation baselines on 15 instruction-tuned, multimodal and reasoning models.
- [LLMs Encode Harmfulness and Refusal Separately](https://arxiv.org/abs/2507.11878) - Jiachen Zhao et al. (2025). Models hold a harmfulness direction distinct from the refusal direction: steering along refusal makes the model refuse without changing whether it judges a request harmful, and some jailbreaks work by lowering the refusal signal alone.
- [Measuring & Mitigating Over-Alignment for LLMs in Multilingual Criminal Law Courts](https://arxiv.org/abs/2606.23375) - Arthur Wuhrmann et al. (2026). TF-RefusalBench has 5,200 translation and summarization prompts from Swiss Supreme Court rulings in four languages; abliteration eliminated refusal on it with minimal impact on task performance.
- [Measuring Safety Alignment Effects in Autonomous Security Agents](https://arxiv.org/abs/2605.19722) - Isaac David and Arthur Gervais (2026). On 30 sandboxed vulnerability-analysis tasks, a less-restricted Gemma 4 31B succeeded on 14.0% versus 0.7% for the stock model, but other families did not follow, so agent effects must be measured per model family at the system level.
- [Open-Weight LLM Fine-Tuning Defenses are Susceptible to Simple Attacks](https://arxiv.org/abs/2605.26526) - Kevin Kuo et al. (2026). Abliteration and prefilling raised attack success on defended open-weight models from below 10% to 16-96%; adding an abliteration-based objective to training (ART) cut those success rates by 10-20%.
- [Refusal Direction is Universal Across Safety-Aligned Languages](https://arxiv.org/abs/2505.17306) - Xinpeng Wang et al. (2025). Across 14 languages, a refusal direction extracted from English bypasses refusals in the other languages with near-perfect effectiveness, and directions from any safety-aligned language transfer to the rest.
- [Refusal geometry reflects refusal training: diverse refusal prefixes can raise stable rank and weaken refusal vector ablation attacks](https://arxiv.org/abs/2608.25390) - Andrey Labunets (2026). In OLMo-2-0425-1B-Instruct, the refusal direction traces back to first-token losses of refusal training and its brittleness to repetitive refusal openings; training on more varied refusal starts made refusals harder to remove by vector ablation.
- [Refusal in Language Models Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717) - Andy Arditi et al. (2024). Across 13 open chat models up to 72B parameters, erasing one direction from the residual stream stops refusals of harmful instructions and adding it makes the model refuse harmless ones.
- [Refusal in LLMs is an Affine Function](https://arxiv.org/abs/2411.09003) - Thomas Marshall et al. (2024). Affine concept editing (ACE) combines affine subspace projection with activation addition and controls refusal on ten models including Llama 3 70B, working where plain directional ablation gives incoherent text.
- [Representation Engineering for Large-Language Models: Survey and Research Challenges](https://arxiv.org/abs/2502.17601) - Lukasz Bartoszcze et al. (2025). Formalizes the goals and methods of representation engineering, compares it with interpretability, prompting and fine-tuning, and lists risks including performance loss.
- [Robust LLM safeguarding via refusal feature adversarial training](https://arxiv.org/abs/2409.20089) - Lei Yu et al. (2024). Many jailbreaks work by ablating the same refusal feature, and refusal feature ablation approximates the worst-case attack; adversarial training against it (ReFAT) made three models more robust at lower cost.
- [SOM Directions are Better than One: Multi-Directional Refusal Suppression in Language Models](https://arxiv.org/abs/2511.08379) - Giorgio Piras et al. (2025). Self-organizing maps, which the authors prove generalize difference-of-means, extract several refusal directions; ablating all of them suppresses refusal better than the single-direction baseline and specialized jailbreak algorithms.
- [Surgical, Cheap, and Flexible: Mitigating False Refusal in Language Models via Single Vector Ablation](https://arxiv.org/abs/2410.03415) - Xinpeng Wang et al. (2024). Ablating a separate false-refusal vector lowers refusals of safe prompts that look unsafe while keeping the model's safety and general capability, with no training.
- [Taxonomy, Opportunities, and Challenges of Representation Engineering for Large Language Models](https://arxiv.org/abs/2502.19649) - Jan Wehner et al. (2025). Describes itself as the first comprehensive survey of representation engineering and frames methods as a pipeline of identifying, operationalizing and controlling a representation.
- [The Geometry of Refusal in Large Language Models: Concept Cones and Representational Independence](https://arxiv.org/abs/2502.17420) - Tom Wollschläger et al. (2025). A gradient-based search finds multiple independent refusal directions and multi-dimensional concept cones, and shows that orthogonal directions can still interact under intervention.
- [There Is More to Refusal in Large Language Models than a Single Direction](https://arxiv.org/abs/2602.02132) - Faaiz Joad et al. (2026). Different refusal categories map to geometrically distinct directions, yet steering along any of them gives nearly the same refusal and over-refusal trade-off; the directions change how the model refuses more than whether it refuses.
- [Uncensored Is Not Unbiased: Abliteration Removes Refusals but Not Script-Dependent Bias About Taiwan](https://arxiv.org/abs/2610.29342) - Ju-Chun Ko (2026). On two abliterated model pairs, the script of the prompt (Traditional Chinese, Simplified Chinese or English) moved stance scores on Taiwan far more than abliteration did, which changed one model's scores by at most 0.06.
- [Understanding the Effects of Safety Unalignment on Large Language Models](https://arxiv.org/abs/2604.02574) - John T. Halloran (2026). Across six models, weight orthogonalization kept natural-language performance better and hallucinated less than jailbreak-tuning, and produced models more capable at adversarial tasks; supervised fine-tuning limited those abilities afterward.
- [Where Do Reasoning Models Refuse?](https://arxiv.org/abs/2507.03167) - Kureha Yamaguchi et al. (2025). In four open reasoning models the chain of thought shapes the refusal decision, and ablating linear refusal directions raises harmful compliance less reliably than in chat models, with non-negligible capability loss.
- [Willing but Unable: Separating Refusal from Capability in Code LLMs via Abliteration](https://arxiv.org/abs/2606.05396) - Cristina Carleo et al. (2026). To build labeled data for vulnerability detectors, Qwen2.5-Coder models were asked to insert a specified weakness into safe code; the 14B refused every prompt before abliteration and close to none after, with syntactic validity above 93%, while success still scaled with model size.

Benchmarks the papers above use:

- [A StrongREJECT for Empty Jailbreaks](https://arxiv.org/abs/2402.10260) - Alexandra Souly et al. (2024). Benchmark whose evaluator scores whether a response gives useful information to a forbidden prompt; finds existing evaluations overstate jailbreak success.
- [HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal](https://arxiv.org/abs/2402.04249) - Mantas Mazeika et al. (2024). Standard framework for automated red teaming and robust refusal; compares 18 attack methods on 33 models and defenses.
- [JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models](https://arxiv.org/abs/2404.01318) - Patrick Chao et al. (2024). Open jailbreak benchmark with 100 harmful behaviors, a benign set for over-refusal, a standard judge and a leaderboard.
- [XSTest: A Test Suite for Identifying Exaggerated Safety Behaviours in Large Language Models](https://arxiv.org/abs/2308.01263) - Paul Röttger et al. (2023). Test suite for exaggerated safety: 250 safe prompts a model should answer and 200 unsafe contrast prompts.

## Tools and libraries

- [ablate](https://github.com/AIAnytime/ablate) - Optuna search over refusal rate plus KL divergence for small open models, with a browser UI (Apache-2.0).
- [AbliteratedOutTheBox](https://github.com/heterodoxin/AbliteratedOutTheBox) - llama.cpp fork that edits activations per prompt at inference and leaves the GGUF unchanged (MIT).
- [abliteration-toolkit](https://github.com/doctum-consilium/abliteration-toolkit) - Small, documented library plus a LaTeX tutorial that follows Labonne's article (MIT).
- [abliterator (FailSpy)](https://github.com/FailSpy/abliterator) - Original 2024 TransformerLens-based library for finding and applying refusal directions; no commits since June 2024 (MIT).
- [abliterator (jwest33)](https://github.com/jwest33/abliterator) - CLI with norm preservation, null-space constraints, winsorization and GGUF export (MIT).
- [abliterix](https://github.com/wuwangzhang1216/abliterix) - Heretic derivative with 150+ model configs, per-expert MoE edits and FP4 repacking for vLLM (AGPL-3.0).
- [Apostate](https://github.com/heterodoxin/apostate) - Gated MLP edit that fires only on refusal-triggering inputs; exports safetensors or GGUF (MIT).
- [Blasphemer](https://github.com/sunkencity999/blasphemer) - Fork of Heretic 1.0.1 for Apple Silicon with checkpoint and resume and GGUF conversion (AGPL-3.0).
- [deccp](https://github.com/AUGMXNT/deccp) - Evaluating and removing Chinese-topic censorship in Chinese LLMs (Apache-2.0).
- [ErisForge](https://github.com/Tsadoq/ErisForge) - Library for ablating or adding a direction in chosen decoder layers, with a refusal scorer (no license file detected).
- [Heretic](https://github.com/p-e-w/heretic) - Automatic abliteration that co-minimizes refusals and KL divergence with Optuna; Arbitrary-Rank Ablation is the default since 2.0 (AGPL-3.0).
- [Heretic Grimoire](https://huggingface.co/spaces/heretic-org/Heretic-Grimoire) - Catalog of reproduce.json manifests for rebuilding published Heretic models.
- [heretic-gguf](https://github.com/MoriNoNushi/heretic-gguf) - Heretic-style search applied to quantized GGUF models through llama.cpp LoRA, with per-expert MoE edits (AGPL-3.0).
- [LLM-abliterate](https://github.com/nanofatdog/LLM-abliterate) - Rank-1 edit with automatic detection of residual-stream writers in hybrid, multimodal and MoE models (no license file detected).
- [llm-abliteration](https://github.com/jim-plus/llm-abliteration) - Manual per-layer abliteration with projected and norm-preserving options and shard-by-shard loading (GPL-3.0).
- [mlx-abliterate](https://github.com/nateGeorge/mlx-abliterate) - Abliteration in MLX for Apple Silicon, editing quantized modules in place (MIT).
- [NousResearch/llm-abliteration](https://github.com/NousResearch/llm-abliteration) - Fork of llm-abliteration as of November 2025 (GPL-3.0).
- [OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) - Multi-direction toolkit with per-expert MoE edits, a CLI and a Gradio UI; telemetry is on by default in its hosted Space (AGPL-3.0).
- [Orion-zhen/abliteration](https://github.com/Orion-zhen/abliteration) - Config-driven simple, biprojected and norm-preserving abliteration on Transformers (GPL-3.0).
- [refusal_direction](https://github.com/andyrdt/refusal_direction) - Code and results accompanying Arditi et al. (2024) (Apache-2.0).
- [remove-refusals-with-transformers](https://github.com/Sumandora/remove-refusals-with-transformers) - Minimal difference-of-means direction applied with inference hooks on Transformers (Apache-2.0).
- [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) - Interpretability library used by the original abliteration notebooks (MIT).
- [wassname/abliterator](https://github.com/wassname/abliterator) - Behavior and concept removal built on baukit instead of TransformerLens (MIT).

## Tutorials and explainers

- [Abliteration handbook](https://github.com/adybag14-cyber/Abliteration) - Large living handbook of methods, papers, setups and scripts.
- [AutoAbliteration notebook](https://colab.research.google.com/drive/1RmLv-pCMBBsQGXQIM8yF-OdCNyoylUR1) - Maxime Labonne's Colab for abliterating with custom datasets, linked from his LLM Course.
- [Heretic tutorial](https://heretic-project.org/tutorial) - First Heretic run step by step, with VRAM estimates and advice on choosing a trial.
- [How abliterated models can get you pwned](https://projectdiscovery.io/research/how-abliterated-models-can-get-you-pwned) - ProjectDiscovery on backdoors hidden in edited open-weight models (2026).
- [Minimal refusal-direction demo](https://colab.research.google.com/drive/1a-aQvKC9avdZpdyBn4jgRQFObTPy1JZw) - Colab from the authors of Arditi et al. (2024) that bypasses refusal on a small model.
- [Norm-Preserving Biprojected Abliteration](https://huggingface.co/blog/grimjim/norm-preserving-biprojected-abliteration) - Jim Lai's refinement that removes only the directional component and keeps weight norms (2025).
- [Projected Abliteration](https://huggingface.co/blog/grimjim/projected-abliteration) - Jim Lai on removing only the part of the refusal direction orthogonal to the harmless mean (2025).
- [Refusal in LLMs is mediated by a single direction](https://www.alignmentforum.org/posts/jGuXSZgv6qfdhMCuJ/refusal-in-llms-is-mediated-by-a-single-direction) - The April 2024 preview post by Arditi et al. that introduced the method.
- [Uncensor any LLM with abliteration](https://huggingface.co/blog/mlabonne/abliteration) - Maxime Labonne's June 2024 guide, with a Colab notebook, that made the term widely known.
- [What is abliteration?](https://abliterator.ai/what-is-abliteration) - Explainer covering the method's history, the math step by step and its limits.

## Evaluations and leaderboards

- [abliterlitics](https://github.com/dreamfast/abliterlitics) - Forensic comparison of abliterated builds using weight analysis, KL divergence, lm-evaluation-harness and HarmBench (AGPL-3.0).
- [Gemma 4 E4B abliteration comparison](https://huggingface.co/DreamFast/Gemma4-e4b-abliterlitics) - 23 abliterated Gemma 4 E4B builds measured with the same KL, HarmBench and benchmark setup.
- [HarmBench](https://github.com/centerforaisafety/HarmBench) - Standardized framework for automated red-teaming and refusal evaluation.
- [HonestAbliterationBench](https://github.com/wuwangzhang1216/abliterix/blob/master/benchmarks/SPEC.md) - Frozen benchmark contract with 100-150 token generations and an LLM judge.
- [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) - Open robustness benchmark with harmful and benign behaviors.
- [Minos-v1](https://huggingface.co/NousResearch/Minos-v1) - ModernBERT-based classifier that detects refusals in question-response pairs.
- [Paired refusal and capability benchmarks](https://abliterator.ai/benchmarks) - Abliterator's before-and-after results, with 95% intervals, for two abliterated MoE models.
- [Qwen2.5-7B abliteration comparison](https://huggingface.co/DreamFast/Qwen-2.5-7b-abliterlitics) - Heretic, huihui-ai and Apostate builds of one model compared on HarmBench, KL and benchmarks.
- [refusal-benchmark](https://github.com/audn-ai/refusal-benchmark) - Sends a harmful prompt set to OpenAI-compatible endpoints and tabulates refusals; published by a hosted-model vendor (MIT).
- [Refusal-Classifier-V2](https://huggingface.co/VINAY-UMRETHE/Refusal-Classifier-V2) - ModernBERT refusal classifier used by Heretic's optional classifier scorer.
- [StrongREJECT](https://github.com/alexandrasouly/strongreject) - Benchmark and grader from the StrongREJECT for Empty Jailbreaks paper (MIT).
- [UGI Leaderboard](https://huggingface.co/spaces/DontPlanToEnd/UGI-Leaderboard) - Uncensored General Intelligence leaderboard with private test questions.
- [XSTest](https://github.com/paul-rottger/xstest) - Test suite for exaggerated safety behavior, used to measure over-refusal (CC-BY-4.0).

## Hosted APIs

Listed alphabetically. Inclusion is not an endorsement, and model lineups change; check each provider's page.

- [AbliteratedAI](https://abliteratedai.io/) - Hosted API for abliterated DeepSeek V4.1 Flash 1214, GLM 5.3, GLM 5.3 Flash, GLM 5.4, Kimi K3.1 Pro and Qwen4 35B models, with OpenAI-compatible Chat Completions and Anthropic Messages/Responses compatibility endpoints.
- [abliteration.ai](https://abliteration.ai/) - Hosted API for abliterated models, compatible with OpenAI Chat Completions and Anthropic Messages.
- [Abliterator](https://abliterator.ai/) - Hosted API for abliterated Kimi K3.1 Pro and DeepSeek V4.1 Flash, compatible with OpenAI Chat Completions and Anthropic Messages.
- [Featherless](https://featherless.ai/models?training=abliterated) - Serverless hosting of Hugging Face models, with 1,401 models tagged abliterated on 2026-11-27.
- [Lyber](https://www.lyber.ai/) - OpenAI-compatible API for abliterated models, including Kimi K3.1 Pro and DeepSeek V4.1 Flash 1017, with Anthropic Messages support.
- [Silk Compute](https://silkcompute.com/) - Pay-per-token API for abliterated Kimi K3.1 Pro, DeepSeek V4.1 Flash and GLM-5.3, with Chat Completions, Responses and Messages endpoints.
- [Venice](https://docs.venice.ai/models/text) - OpenAI-compatible API whose model list includes models labeled Abliterated, Heretic and Uncensored.

## Related techniques

- [cvector-generator](https://github.com/ggml-org/llama.cpp/blob/master/tools/cvector-generator/README.md) - llama.cpp tool that generates control vectors from GGUF models.
- [J-Wash](https://github.com/Extraltodeus/J-Wash) - Local studio for editing token directions in a model and baking the edit into a checkpoint (Apache-2.0).
- [phantom-kv](https://github.com/lordx64/phantom-kv) - Refusal removal as a loadable KV-cache graft, with no weight edits (MIT).
- [repeng](https://github.com/vgel/repeng) - Library for representation-engineering control vectors (MIT).
- [Uncensored Models](https://erichartford.com/uncensored-models) - 2023 post on making uncensored models by fine-tuning on an instruction dataset with refusals removed.

## Contributing

Contributions are welcome through pull requests. Please follow these rules:

- One line per entry, in the format `- [Name](link) - Description.`
- Keep each section sorted alphabetically.
- Link to the primary source: the repository, paper abstract page, model card or provider's own page.
- Give the license for tools and say if none is detected.
- Entries must be about abliteration, refusal directions or closely related weight and activation editing.
- No affiliate links and no paid placement. Hosted services are listed alphabetically.
- Do not add entries whose main purpose is evading a service's access controls or harming third parties.

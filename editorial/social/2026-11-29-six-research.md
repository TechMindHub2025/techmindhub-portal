# Manual social drafts — November 29, 2026

## Libtt

An AI accelerator needs more than fast silicon. Libtt connects PyTorch and JAX to Tenstorrent processors through PJRT and a compiler/runtime stack. The preprint reports broad test and application support, while custom kernels and production economics remain separate engineering questions.

Read: https://techmindhub.cc/posts/libtt-pytorch-jax-tenstorrent-runtime/
More from TechMind Hub: https://arover.substack.com/
#AIInfrastructure #Compilers #OpenSource #TechMindHub

## CoordRoute

When many AI requests share one GPU budget, choosing the best model for each request independently can be the wrong system decision. CoordRoute prices the compute that later requests may need, then corrects routing during generation. Its reported gain concerns a defined satisfaction metric on evaluated traces, not a universal cost saving.

Read: https://techmindhub.cc/posts/coordroute-shared-ai-compute-budget/
More from TechMind Hub: https://arover.substack.com/
#AIInfrastructure #Inference #FinOps #TechMindHub

## AlphaFold 3 reproducibility

Same inputs and seed can still yield a different top-ranked AlphaFold 3 sample across hardware. In one 300-prediction TPU comparison, the selected sample changed 18% of the time, although the structures were typically close. Scientific reproducibility needs device and near-tie records, not just a random seed.

Read: https://techmindhub.cc/posts/alphafold3-cross-platform-reproducibility/
More from TechMind Hub: https://arover.substack.com/
#ScientificComputing #HPC #Reproducibility #TechMindHub

## Next-Manip

A robot need not call a large agent for every motion. Next-Manip uses a lightweight controller to invoke reasoning when task demands change and otherwise relies on an efficient manipulation policy. Tabletop trials support the approach; open-world safety remains unproven.

Read: https://techmindhub.cc/posts/next-manip-on-demand-agent-policy-robotics/
More from TechMind Hub: https://arover.substack.com/
#Robotics #PhysicalAI #AdaptiveInference #TechMindHub

## Adaptive agent defense

An AI defense that learns new security rules can learn the wrong lesson. In a controlled AgentDojo study, an attack-influenced episode produced an overbroad policy that later refused legitimate work. Policy updates need both attack-resistance and false-positive tests.

Read: https://techmindhub.cc/posts/poisoning-self-evolving-agent-security-policies/
More from TechMind Hub: https://arover.substack.com/
#AISecurity #PromptInjection #DigitalTrust #TechMindHub

## Task complexity and hiring

A job title is not a unit of automation. In a pre-registered experiment involving managers at 1,435 German firms, complex tasks reduced stated willingness to use AI instead of hiring an entry-level worker. The study measures survey choices, not actual layoffs or hiring decisions.

Read: https://techmindhub.cc/posts/ai-task-complexity-entry-level-hiring-survey/
More from TechMind Hub: https://arover.substack.com/
#Workforce #EnterpriseAI #HumanOversight #TechMindHub

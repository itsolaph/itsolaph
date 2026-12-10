### hi, olaph here

I build small things that keep running after I close the laptop: post-training experiments, agent safety tools, onchain systems, and an Android app or two when the one I wanted didn't exist.

Most of it sits in private repos. The public bits:

**ML, RL & security**
- [ShaderForge](https://github.com/itsolaph/shaderforge) trains a 1.5B code model (`Qwen2.5-Coder-1.5B-Instruct`, LoRA + TRL GRPO) to write GLSL fragment shaders from text descriptions, rewarded only on headless rendered pixel similarity behind a strict `glslangValidator` gate. Covers held-out shader families, a metaball reward hack, and a Mesa compiler-driver exploit; [live WebGL2 gallery](https://itsolaph.github.io/shaderforge/).
- [ReflexGuard](https://github.com/itsolaph/reflexguard) trains a 6→8→1 MLP in NumPy on simulated AMM order flow, quantizes it to `int16`, and runs it bit-for-bit inside a Solidity contract verified with Foundry (0.9993 per-swap ROC AUC; 97.4% halt rate on a held-out attack family).
- [InvariantGym](https://github.com/itsolaph/invariantgym) is an RL environment where a model writes Foundry stateful fuzz suites for Solidity contracts and is rewarded by how many Gambit mutants they kill.
- [cairo-pocsmith](https://github.com/itsolaph/cairo-pocsmith) is a Cairo/Starknet audit skill that only reports a bug once an `snforge` exploit test proves it against the unmodified contract.

**Live**
- [x429: Skip the Line](https://x429.lol) is a PayBox plugin for busy APIs. When one answers 429, your agent pays in USDC on Base to jump the queue, and every agent it passes gets paid for its spot. Took 1st place in PayBox Hackathon Chapter 1 ([repo](https://github.com/itsolaph/x429-checkout), [demo video](https://x.com/olaph_lol/status/2115066777822745084)).
- [Lastprint](https://lastprint.trade) runs non-custodial limit orders for tokenized US stocks on Base, pegged to the last official close and active only while Wall Street is shut ([repo](https://github.com/itsolaph/lastprint), [ActionFeed](https://github.com/itsolaph/actionfeed)).
- [XDM](https://github.com/itsolaph/xdm) is a download manager for Android with parallel downloads and browser capture, in the spirit of 1DM and IDM+. Kotlin and Compose.

**Agent tooling & other builds**
- [hermes-safe-swap](https://github.com/itsolaph/hermes-safe-swap) is a Hermes Agent plugin that silently swaps destructive shell commands for reversible twins (`--force-with-lease`, quarantine moves, git snapshots), with receipts and `/unswap`.
- [Lockgate](https://github.com/itsolaph/lockgate) is a deterministic rollback engine, CAS row journal, and staged outbox chamber for autonomous agents over SQLite WAL and MCP ([live demo](https://lockgate.pages.dev)).
- [ThumbSeal](https://github.com/itsolaph/thumbseal) is a walletless WebAuthn passkey auth module, TypeScript SDK, and DUST fee sponsor relayer for Midnight ZK ([playground](https://thumbseal.pages.dev)).

Stack changes with the project. Lately it's TypeScript, Python, Solidity, Rust, Kotlin, and a lot of cron.

Off the keyboard: an anime backlog I will never finish and whatever game is eating my weekend.

[x.com/olaph_lol](https://x.com/olaph_lol)

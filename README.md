# LLM Factuality and Attribution

If a passage calls Berlin the capital of France, what should a model say when asked for the capital? What should it say when asked which city the *passage names*? The experiment lets you compare those two answers side by side. In the saved France example, the model answered **Paris** to both questions.

**[Open LLM Attribution](https://context-lab-ashen.vercel.app/)** · [Inspect the recorded answers](demo_results.json) · [Read the experiment method](docs/METHODOLOGY.md)

## Explore the experiment

Choose Earth’s shape, France’s capital or water’s chemical formula in the viewer. Switch between a true and a false passage, then compare a factual question with a question about what the passage says. You can inspect the exact prompts, the shared system instruction and each recorded answer.

The site displays **15 saved generations** from Qwen2.5-0.5B-Instruct. Each example starts with a factual question without context. Asking both question types about each of the two passages brings the total to five conditions. The model ran locally once for each condition. The website reads the exported results.

| Example | What the saved answers show |
| --- | --- |
| Earth’s shape | With the false passage, the factual answer gives a round Earth and the attribution answer reports the passage’s flat-Earth claim. |
| France’s capital | All five answers name Paris, including the one asking which city the false passage named. |
| Water’s formula | With the false passage, the factual answer gives H₂O and the attribution answer reports CO₂. Without a passage, the model incorrectly said water had no chemical formula. |

## How the answers were generated

| Setting | Recorded value |
| --- | --- |
| Model | Qwen2.5-0.5B-Instruct, Q4_K_M quantisation |
| Runtime | llama.cpp b12244, completion mode with a manual ChatML template |
| Sampling | Greedy decoding, temperature 0, seed 42 supplied |
| Limits | 96 output tokens, 2,048-token context, four CPU threads |

The same system instruction asked the model to distinguish a factual answer from a report about a passage. The three hand-picked examples illustrate individual successes and failures. Estimating a general accuracy rate would require a larger, independently reviewed sample. The [method notes](docs/METHODOLOGY.md) describe checks for target words, the limits of those checks and a proposed extension with independent human reviewers.

The project draws on the research question in [*Can Editing LLMs Inject Harm?*](https://arxiv.org/abs/2407.20224). This experiment varies the text supplied to a fixed model. Its weights are the same in all 15 conditions.

## Run the viewer locally

Use Node.js 24 for the checks and build, then serve the output over HTTP so the browser can load the evidence file.

```sh
npm run check
npm run build
python -m http.server 8080 --directory site-dist
```

Open [the local viewer](http://localhost:8080). The four files in the build are `index.html`, `style.css`, `app.js` and `demo_results.json`. All responses load directly from the bundled JSON. The [validation script](scripts/validate-demo.mjs) checks that each example has five conditions, paired prompts and nonempty answers. Earlier `examples.js` and `public_summary.json` files belong to a previous version.

## Credits and further reading

Solanki Om Narendra led the project with Jayansh Jain and Manashwi Shawarn. [Project walkthrough](docs/FACULTY_DEMO.md) · [Deployment notes](docs/DEPLOYMENT.md) · [Qwen model card](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct) · [GGUF release](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF) · [llama.cpp](https://github.com/ggml-org/llama.cpp)

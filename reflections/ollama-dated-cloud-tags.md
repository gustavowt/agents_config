# Ollama dated cloud tags vs the moving `:cloud` tag

When swapping an Ollama model to "the latest dated release", never assume the moving `:cloud` tag already carries it — for weeks at a time `:cloud` can still resolve to the previous dated snapshot.

Evidence (2026-12-16, deepseek 1017→1214 swap): `deepseek-v4.1-flash:cloud` and `deepseek-v4.1-flash:1017-cloud` shared blob `567966df89fe` (two months old) while the actual 1214 release only existed as `deepseek-v4.1-flash:1214-cloud` (blob `9262fa88970e`).

So a swap to a dated build must use the dated tag itself; swapping to `:cloud` is a silent no-op (the old model keeps serving) and can look like a valid ground-truth id on the tags page.

Ground truth: the Ollama library tags page (`ollama.com/library/<model>/tags`) shows blob ids per tag — compare blobs to confirm which snapshot `:cloud` points at. Local `ollama list` does NOT show cloud models (or unrelated pulled ones), so it cannot validate ollama-provider cloud ids in this repo.

This repo's ids keep the dash-form trailing `-cloud` marker (`[:-]cloud\z` in `bin/agents_config` `opencode_model_id`), so a dated tag like `deepseek-v4.1-flash:1214-cloud` needs no installer-logic change — only `opencode.json` agent values + catalog key and the test pins.

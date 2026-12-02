# Baobab (باوباب)

**A speaking coach for Sudanese Arabic, built for heritage speakers**: people who understand the language but freeze when they try to talk to their family. The goal is to sound like family, not to pass a test.

I'm a heritage speaker myself, so I'm also Baobab's first user. I'm building it on my own, and the code is private for now.

**[▶ Watch the demo video](https://drive.google.com/file/d/1_w9KFT6Na9Jiut23eB84nUCBxcyCTxvm/view)** · **[Website](https://baobab.leeabd123.workers.dev/)** · **[Product demo](https://fictional-palm-tree.leeabd123.workers.dev/)** (login available on request)

<!-- TODO: add a demo GIF and screenshots to media/, then uncomment:
![Baobab demo](media/demo.gif)
-->

---

## What it does

- Practice real conversations by speaking, and get feedback on how a native speaker would say it.
- An AI coach that helps your Arabic sound more natural and more Sudanese.
- Content checked by native speakers.
- A custom Sudanese Arabic voice (in progress).

The learning design draws on language-learning research, including retrieval practice, recasts and spaced review.

---

## Engineering highlights

### A voice model that didn't know how to stop
I fine-tuned an open-source text-to-speech model with LoRA on **2,078** Sudanese Arabic clips. The first version often kept talking after the phrase ended. I traced the cause to the training data: every clip was padded to a fixed length and never had a stop token, so the model never learned where speech ends. I fixed the training targets and added an audit that refuses to train on bad examples.

| How often the model stops on its own | short | medium | long |
|---|---|---|---|
| Before | 60% | 30% | 0% |
| After | **100%** | **100%** | **100%** |

<sub>Benchmark of 25 runs per model: 10 short, 10 medium and 5 long phrases. Stopping on time is not the same as sounding right, which is why listening tests came next.</sub>

Automatic speech scores turned out to be unreliable for Sudanese Arabic (Whisper treats the dialect as errors), so I judged the models with **blind listening tests**. The voice is still in testing.

### Measuring data before trusting it
Before training on a public speech dataset (3,807 clips, 12 speakers), I measured audio quality and transcript alignment myself instead of trusting the dataset's labels, and dropped the audio that would have hurt the voice.

### Retrieval over Sudanese Arabic text
I built a Python RAG prototype over **20,740** Sudanese Arabic records using embeddings and Qdrant.

### A recommender you can explain
Learners get a next step with a clear reason attached, chosen by rules rather than a black box. It also detects broken lesson dependencies instead of failing quietly.

---

## Stack

JavaScript · Cloudflare Workers · D1 (SQL) · Claude API · Python · PyTorch · Hugging Face · Qdrant

## How I build

I'm the only engineer. I use Claude Code and Codex to move faster, and I review every change, add tests, and write down how I'll judge each experiment before I run it.

---

**Leena Abdelrahman** · [LinkedIn](https://www.linkedin.com/in/Leena-Abdelrahman11) · [GitHub](https://github.com/leeabd123)

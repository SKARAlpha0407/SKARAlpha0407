<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Shreyas Kumar Rai, AI engineer. I build LLM systems and measure where they break. Shown as a drum machine playing a techno pattern on four tracks: retrieval, evals, agents and shipping.">
</picture>
</p>

I'm in the final year of a B.Tech in Communication and Computer Engineering at LNMIIT, Jaipur. In summer 2025 I was a machine learning intern at Saisatwik Technologies, where I built and deployed five applications for business users.

**Available full-time January to June 2027, graduating 2027.** I'm looking for AI engineering and forward-deployed work. See **[my portfolio](https://skaralpha0407.github.io)**, or reach me on [LinkedIn](https://www.linkedin.com/in/shreyas-rai-lnmiit/).

## Side A: language models

### A1. [Kavosh](https://github.com/SKARAlpha0407/kavosh)

Type a research topic and Kavosh searches arXiv by meaning, summarises each paper with an LLM, checks every summary against its abstract, and draws a 3D map of how the papers relate. [Try it live](https://kavosh-app.vercel.app).

I then broke it on purpose. Swapping half the query words for unfamiliar ones cost dense search 0.43 of its nDCG@10. Adding BM25 cut that loss to 0.24.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/noise-dark.svg">
  <img src="assets/noise-light.svg" width="100%" alt="Line chart of search quality as query words become unfamiliar. At 50% unfamiliar words, BM25 scores 0.84, the BM25 and MiniLM hybrid 0.74, and MiniLM alone 0.52.">
</picture>
</p>

<sub>The queries are paper titles, which share words with their abstracts, so this test favours BM25. [Method and full results](https://github.com/SKARAlpha0407/kavosh/blob/main/REPORT.md#8-evaluation-and-results)</sub>

`Python` `FastAPI` `PostgreSQL + pgvector` `Groq` `Next.js`

### A2. [Sentiment under noise](https://github.com/SKARAlpha0407/BTP)

BERT, GloVe and FastText classifiers, compared on 25,000 IMDb reviews with two classmates. BERT won on clean text with 91.1% accuracy, then fell behind FastText once 30% of the words were unfamiliar.

`PyTorch` `LIME` `t-SNE`

## Side B: teaching, radio and networks

### B1. [Hands on DL](https://skaralpha0407.github.io/hands-on-dl/)

A free deep learning course in 22 lessons, with PyTorch and TensorFlow side by side. The exercises, quizzes and games run in your browser, with no account. [Open the course](https://skaralpha0407.github.io/hands-on-dl/) or [read the code](https://github.com/SKARAlpha0407/hands-on-dl).

`PyTorch` `TensorFlow` `Astro` `TypeScript`

### B2. [Reflecting-surface beamforming](https://github.com/SKARAlpha0407/wcom-irs-beamforming)

A re-implementation of Wu and Zhang's 2019 paper on steering radio signals with a passive reflecting surface. In my simulation, a 40-element surface cut the transmit power needed at 50 m by 18.4 dB.

`Python` `NumPy` `CVXPY` `LaTeX`

### B3. [SanchaarGrid](https://github.com/SKARAlpha0407/scwms-sim)

A campus WiFi simulator with live traffic charts, bandwidth policies and separate admin, faculty and student access.

`Next.js` `TypeScript` `Pusher`

## Gear

- **Models:** PyTorch, scikit-learn, Gemini, Llama 3 on Groq, Whisper, Agno, LangChain
- **Retrieval:** sentence embeddings, BM25, hybrid search, pgvector
- **Systems:** Python, SQL, TypeScript, FastAPI, Flask, PostgreSQL, Docker, pytest

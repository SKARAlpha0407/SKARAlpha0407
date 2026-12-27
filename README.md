<img src="assets/banner.svg" width="100%" alt="Shreyas Kumar Rai, AI engineer. I build LLM systems and measure where they break. Shown as a drum machine playing a techno pattern on four tracks: retrieval, evals, agents and shipping.">

I'm in the final year of a B.Tech in Communication and Computer Engineering at LNMIIT, Jaipur. In summer 2025 I was a machine learning intern at Saisatwik Technologies, where I built and deployed five AI applications for business users.

**Available full-time January to June 2027, graduating 2027.** I'm looking for AI engineering and forward-deployed work. The best way to reach me is [LinkedIn](https://linkedin.com/in/shreyas-rai-97b31b281).

## Side A: language models

**A1. [Kavosh](https://github.com/SKARAlpha0407/BTP_SEM_07)**<br>
Searches arXiv by meaning, summarises each paper with an LLM, and checks every summary against the abstract. I tested it on 816 papers with deliberately corrupted queries: adding BM25 to MiniLM's dense search cut its nDCG@10 loss at 50% unfamiliar words from 0.43 to 0.24.<br>
<sub>Python, FastAPI, PostgreSQL + pgvector, Groq, Next.js</sub>

**A2. [Sentiment under noise](https://github.com/SKARAlpha0407/BTP)**<br>
Compares BERT, GloVe and FastText classifiers on 25,000 IMDb reviews. BERT won on clean text with 91.1% accuracy, then fell behind FastText once 30% of the words were unfamiliar.<br>
<sub>PyTorch, LIME, t-SNE</sub>

## Side B: teaching, radio and networks

**B1. [Hands on DL](https://github.com/SKARAlpha0407/hands-on-dl)** ([open the course](https://skaralpha0407.github.io/hands-on-dl/))<br>
A free deep learning course in 22 lessons, with PyTorch and TensorFlow side by side. The exercises, quizzes and games run in your browser, with no account.<br>
<sub>PyTorch, TensorFlow, Astro, TypeScript</sub>

**B2. [Reflecting-surface beamforming](https://github.com/SKARAlpha0407/wcom-irs-beamforming)**<br>
Re-implements Wu and Zhang's 2019 paper on steering radio signals with a passive reflecting surface. In my simulation, a 40-element surface cut the transmit power needed at 50 m by 18.4 dB.<br>
<sub>Python, NumPy, CVXPY, LaTeX</sub>

**B3. [SanchaarGrid](https://github.com/SKARAlpha0407/scwms-sim)**<br>
Simulates a campus WiFi network, with live traffic charts, bandwidth policies and separate admin, faculty and student access.<br>
<sub>Next.js, TypeScript, Pusher</sub>

## Gear

**Models:** PyTorch, scikit-learn, Gemini, Llama 3 on Groq, Whisper, Agno, LangChain<br>
**Retrieval:** sentence embeddings, BM25, hybrid search, pgvector<br>
**Systems:** Python, SQL, TypeScript, FastAPI, Flask, PostgreSQL, Docker, pytest

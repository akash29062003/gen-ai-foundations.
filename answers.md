# LAB Assignment 1 — Theory & Reflection
## Text Vectorization & The Polysemy Barrier

**Name:** Akash  
**Course:** MCA – Generative AI  
**Institution:** Alliance University, Bengaluru

---

## Question 1: The Vector Conflict

When the dot product similarity scores are reviewed, the code reveals a critical flaw in static vectorization: Sentence 1 ("light" as low-calorie) and Sentence 2 ("light" as illumination) may score **equally to or higher than** Sentence 1 and Sentence 3, even though Sentences 1 and 3 share the same intended meaning of "light." This happens because a `CountVectorizer` treats every word as an isolated token and assigns it a fixed column in the vocabulary matrix — the word "light" gets the exact same feature index regardless of whether it describes caloric content or physical luminosity. Since the dot product simply multiplies corresponding word-count values element-by-element and sums them up, two sentences that share the surface-form word "light" will always produce a non-zero similarity score, regardless of their actual meaning. The vectorizer is mathematically blind to context, so it fabricates a relationship between sentences that are semantically unrelated, producing what is called a **false mathematical similarity** — the core of the Polysemy Barrier.

---

## Question 2: The Context Blindspot

From a Data Science perspective, the Bag-of-Words approach creates a severe bottleneck for applications like search engines and chatbots because it completely discards **word order and semantic context** — two properties that are fundamental to human language understanding. When text is converted into static frequency counts, all positional information is lost: the sentence "the dog bit the man" and "the man bit the dog" would produce identical vectors, even though they describe opposite events. For a chatbot, this means it cannot distinguish whether a user asking about "light meals" wants dietary advice or restaurant ambiance recommendations — both queries would generate nearly identical vectors. The linguistic property that is entirely lost is **polysemy awareness** — the ability to recognize that the same word carries different meanings depending on surrounding context — making BoW fundamentally unsuitable for any NLP task that requires deep language understanding.

---

## Question 3: The GenAI Architectural Fix

Modern Large Language Models like GPT and LLaMA solve the polysemy problem through **Context-Aware Embeddings** combined with **Masked Self-Attention**, which together ensure that the word "light" receives a completely different mathematical vector in each of the three sentences. Instead of assigning a fixed vector to each word like BoW does, transformer models first map each token to a high-dimensional embedding and then pass the entire sequence through Self-Attention layers, where every word is allowed to "attend to" every other word in the sentence — computing weighted relevance scores to dynamically reshape its own representation. In the sentence "let too much light inside the box," the word "light" attends strongly to tokens like "packaging," "broken," and "box," which shifts its embedding toward the illumination region of the vector space; meanwhile, in "light on the stomach," it attends to "oil," "wonderful," and "stomach," pulling its embedding toward the dietary/texture region. Masked Self-Attention specifically ensures that during training, the model learns to predict words based only on the contextual neighbors seen so far, forcing it to encode true semantic meaning rather than surface-level word frequency — thereby producing embeddings that are fundamentally context-sensitive and polysemy-aware.

---

*End of Reflection — Lab Assignment 1*

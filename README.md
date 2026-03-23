# Why does CoT work?

Broadly speaking, there are three hypotheses for how chain of thought (CoT) works:
1. Just as we humans need to jot down our thoughts when we are trying to solve complex problems, so do LLMs. That would explain why this trick works better with problems that involve symbolic reasoning ([Wei et. al, 2023](https://arxiv.org/pdf/2201.11903)).
2. CoT serves more as a "compute allocator", in the sense that performance gains can be attributed to "simply the greater computation that additional tokens allow" ([Pfau et. al, 2024](https://ar5iv.labs.arxiv.org/html/2404.15758)). If this is true, the use of filler tokens should be as useful as the use of interpretable ones.
3. CoT is meaningful but not in a human way, even if it seems so. This is the case for the unfaithfulness hypothesis ([Turpin et. al](https://arxiv.org/abs/2305.04388)). LLMs have learned to use these "interpretable" traces to perform useful calculations, but they might have used uninterpretable ones as well.
---
In this humble experiment, I am trying to test these hypotheses. For that, I will take 100 questions from the MMLU abstract algebra testset and prompt a reasoning model with them, in three different ways:
1. **Normal reasoning.** The model is free to reason as it learned during training.
2. **Just fillers.** I generate a sequence of random characters and I prompt the model with them.
3. **Reasoning traces from a bigger and better reasoning model.** I take these, delete the final answer part, and use them to prompt the smaller model, which needs to get the final answer by itself.

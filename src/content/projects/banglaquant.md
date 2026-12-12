---
title: "BanglaQuant"
blurb: "Measuring what post-training quantization costs Bangla on an Apple M1: my thesis classifier gets 75% smaller for 0.9 points of accuracy, and slower, not faster."
year: "2026"
role: "Current research · ongoing"
tag: "Research"
stack: ["Python", "PyTorch", "XLM-RoBERTa", "Quantization", "llama.cpp"]
repo: "https://github.com/AlviNabil/BanglaQuant"
cover: "/img/banglaquant/cover.png"
featured: true
order: 0
---

Quantization stores a model's weights in fewer bits so it fits on the phones and
laptops people already own. Most quantization results are reported on English. I
wanted to know what it costs for Bangla, so I took the classifier from my thesis
and measured it on an Apple M1 laptop.

The model is XLM-RoBERTa: 278.6 million weights, 69% of them in its embedding
tables, because a vocabulary of 250,002 tokens across 100 languages is most of
the model. Quantizing only the linear layers to 8-bit shrinks the file by 23%.
Quantizing the embeddings as well shrinks it by 75%, from 1,063 MB to 268 MB,
and cuts the memory the model holds by two thirds.

The cost is 0.9 points of accuracy on the 1,750 test posts, from 95.71% to
94.80%. Compared post by post, 28 posts went from right to wrong and 12 from
wrong to right. Accident and fire lose the most.

![Size, memory, time per post and accuracy for FP32, INT8 and INT8 with quantized embeddings](/img/banglaquant/tradeoff.png)

What I did not expect: on the M1 CPU, the 8-bit model is slower, 71 ms per post
against 46 ms. Profiling showed why. The 8-bit matrix multiplications take 59 ms
where the float32 ones take 34 ms, because PyTorch's float32 path runs on
Apple's Accelerate library and its 8-bit kernels do not. Converting each input
to 8-bit adds only 5 ms. On this hardware, quantization buys memory, not speed.

![Time per post by kind of operation](/img/banglaquant/time-breakdown.png)

The second half, still running, asks the comparative question. Given the same
900 reading-comprehension questions in Bangla and in English, do small LLMs
(Gemma 3 4B and Qwen3 1.7B) lose more in Bangla as they are quantized from
16-bit down to 2-bit, and what does Bangla's longer tokenization cost on the
device?

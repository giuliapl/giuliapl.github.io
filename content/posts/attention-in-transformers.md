+++
title = "How to Read a Transformer's Attention Matrix"
date = "2026-05-15"
draft = false
tags = ["ai", "transformers", "llms"]
categories = ["machine-learning"]
description = "A three-token example of what an attention matrix shows and how a transformer uses it."
[cover]
  hidden = true
+++

Take the phrase *the dog barked*. In a causal transformer, the position for *dog* can use information from *the* and *dog*. By the time the model processes *barked*, all three positions are available. An attention matrix shows how a single head distributes weight across those positions.

## One row per query

Suppose an attention head assigns the following weights. The numbers are illustrative.

| Position reading | *the* | *dog* | *barked* |
| --- | ---: | ---: | ---: |
| *the* | 1 | 0 | 0 |
| *dog* | 0.4 | 0.6 | 0 |
| *barked* | 0.2 | 0.5 | 0.3 |

Read across the bottom row. At *barked*, this head gives half its weight to *dog*, three tenths to *barked* itself, and the rest to *the*. Read down the *dog* column and you can see how much weight each position gives it.

The zeros above the diagonal come from the causal mask. The row for *dog* gives *barked* zero weight because *barked* comes later in the sequence. Each row sums to one because softmax normalizes the scores across the positions that row can read.

## Where the scores come from

Each position has a query, a key, and a value, produced by three learned projections of its current representation. The query from *barked* is compared with each available key using a dot product. The head scales those scores by the square root of the key width before applying softmax. Scaling helps keep dot products from growing large as the vectors get wider, which would push softmax toward giving nearly all the weight to one position. [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

Once the weights are set, the head takes a weighted sum of the **value vectors**. In the bottom row, that means taking 0.2 times the value at *the*, 0.5 times the value at *dog*, and 0.3 times the value at *barked*, then adding the three vectors. The row tells you how the head mixes those vectors. To see what information reaches the output, you also need to know what the vectors contain.

This is why a decoder saves keys and values during generation. When it processes the next token, that position brings a fresh query and can reuse the keys and values from the three earlier positions. [Where Does Token 19 Live? PagedAttention and the KV Cache](/posts/paged-attention-kv-cache/)

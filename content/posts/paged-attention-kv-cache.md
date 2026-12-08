+++
title = "Where Does Token 19 Live? PagedAttention and the KV Cache"
date = "2026-11-27"
draft = false
tags = ["c", "llms", "inference", "systems-programming"]
categories = ["engineering"]
description = "Follow one token through a KV cache block table and see how a memory layout decision changes how many requests an inference server can batch."
[cover]
  hidden = true
+++

Say two requests are generating text on the same GPU. One stops after a sentence. The other keeps going for several paragraphs. The server needs memory for both while they run, and it has to make that allocation decision before it knows when either will stop.

The original vLLM paper explains PagedAttention in terms of virtual memory. The question that made it click for me was simpler. Where are the keys and values for the twentieth token? If you think in C arrays, you might picture a base pointer and an offset. With PagedAttention, there's a table lookup in between. [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/html/2309.06180)

## What grows during decoding

In the [attention walkthrough](/posts/attention-in-transformers/), each token gets a query, a key, and a value. At each layer of a decoder, a new token's query attends to the keys and values of earlier tokens as well as its own. The earlier keys and values are already available from previous steps, so the runtime keeps them around. That's the KV cache.

During prefill, the model computes and caches keys and values for the prompt. During decoding, each new token the model processes adds another position to the cache. The model weights can be reused across requests, while different sequences generally have different cached state. That makes the KV cache a serving concern. The scheduler has to fit the state for all active sequences into the memory it has available.

## Follow token 19

Imagine the cache as a pool of blocks with room for 16 token positions each. Give every sequence a table that lists its block IDs in token order.

| Token positions (zero-based) | Logical block | Block ID in the pool |
| --- | ---: | ---: |
| 0–15 | 0 | 7 |
| 16–31 | 1 | 2 |
| 32–47 | 2 | 11 |

Since positions are zero-based, position 19 is the twentieth token. For position 19, integer division gives `19 / 16 = 1`. Entry 1 in the table gives block 2. The remainder, `19 % 16 = 3`, gives the offset inside that block. So the keys and values for position 19 are in slot 3 of block 2.

Position 32 makes the layout easier to see. It's the next position after 31, but it lives in block 11. In a flat C array, advancing the pointer would take you to the next element in memory. Here, advancing across a block boundary means looking up the next block ID. When the sequence reaches position 48, the runtime can take any free block and add its ID to the table. The earlier blocks can stay where they are.

## How much space does that buy?

Take two requests with room to reach 128 token positions each, including the prompt. At one point they have 19 and 65 cached positions. Suppose we reserve each request's full allowance on arrival. That's 256 slots committed to the two requests.

| Cached positions | Full reservation | Blocks of 16 allocated as needed |
| ---: | ---: | ---: |
| 19 | 128 | 32 |
| 65 | 128 | 80 |
| **84** | **256** | **112** |

The two layouts hold the same 84 positions' worth of keys and values. The block layout leaves 28 unused slots in the two partially filled blocks, and 144 slots that the full-reservation layout would have committed are still available to the pool. This is a count of token slots in a toy example. Actual memory use depends on the size of the cached tensors and includes bookkeeping.

The runtime can allocate those free blocks to other sequences. When KV-cache capacity is what limits batch size, the server can keep more requests active and advance more sequences in a single decode step. That can increase aggregate throughput, measured in tokens per second across all requests.

## Where the virtual memory analogy holds

The [dynamic linker post](/posts/c-dynamic-linker-plt-got/) uses `mmap()` to explain how a range of virtual addresses can correspond to a region of a file. From C, you work with the virtual range via a pointer. The operating system sets up the mapping. When you dereference the pointer, the CPU's memory management unit (MMU) translates the virtual address to a physical address using page tables maintained by the operating system.

The common idea is that something can have a consecutive logical order even when its backing storage is scattered. For PagedAttention, the logical order is the sequence's token positions. The inference runtime manages the block table, and the GPU attention kernel consults it as it reads the cache. In the table above, block 2 is an ID in a GPU memory pool. This lookup is explicit software indirection inside the attention kernel.

Once two sequences have tables of their own, both tables can also refer to the same block. Imagine generating two answers from one prompt. They can share the prompt's full blocks. If they branch in the middle of a shared block, the runtime can copy that block when one branch needs to write to it. The earlier full blocks stay shared. That's copy-on-write at the level of KV-cache blocks. In the original vLLM design, the runtime counts how many sequences reference each shared block. As sequences release their references, the runtime can return the block to the pool once its count reaches zero.

The lookup for token 19 is small. What it buys is the ability to grow one sequence, finish another, and reuse the blocks it leaves behind without having to keep a contiguous span free for every request.
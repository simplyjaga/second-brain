# LoRA

## What is it?

LoRA (Low-Rank Adaptation) is a parameter-efficient way to fine-tune a large pre-trained model. Instead of updating a full weight matrix $W_0$, LoRA freezes $W_0$ and learns a much smaller low-rank update:

$$
W_0 + \Delta W = W_0 + BA
$$

**One-line click:** do not relearn the huge matrix; freeze it and learn two skinny matrices whose product is the small change needed for the task. The big model stays shared, while each task stores only that small task-specific update.

## Why is it needed?

Full fine-tuning updates and stores every model parameter for every task. That becomes impractical for very large models: each customized model is expensive to train, store, load, and switch between.

The original motivation was practical: prompting alone was often not enough for production tasks, but keeping a separate fully fine-tuned copy of a huge model for every task/user was too expensive.

## How does it work?

A normal dense layer computes:

~~~text
h = W₀x
~~~

LoRA adds a small trainable side path:

~~~text
h = W₀x + BAx
     └──┘   └──┘
    frozen  trained
~~~

For $W_0 \in \mathbb{R}^{d \times k}$:

| Matrix | Shape | Trained? | Role |
|---|---:|---|---|
| $W_0$ | $d \times k$ | No | Original pre-trained weights |
| $A$ | $r \times k$ | Yes | Compresses the input into a small $r$-dimensional space |
| $B$ | $d \times r$ | Yes | Expands that small representation back into the output space |
| $BA$ | $d \times k$ | Indirectly | The low-rank weight update $\Delta W$ |

Here $r \ll \min(d,k)$. A full update would need $dk$ trainable parameters; LoRA needs only $r(d+k)$ for that matrix.

Training starts with $A$ randomly initialized and $B=0$, so $BA=0$ initially — the adapted model starts exactly like the base model.

## The rank intuition

Rank is the width of the bottleneck — how many independent directions the update can use.

In the extreme case $r=1$, the input is compressed down to just one number and then expanded back. That single number can only scale one learned output direction, so the update is very limited. Increasing $r$ gives the update more independent directions in which it can move.

The paper's hypothesis — supported by its experiments — is that the weight change during adaptation often has a low intrinsic rank. The base model already knows most of what is needed; adaptation often only needs a small adjustment, not a complete rewrite of the model.

## LoRA as a generalization of full fine-tuning

The inventor frames LoRA with two questions:

1. Which weight matrices do we need to adapt?
2. How expressive should each update be — in other words, what rank $r$ do we need?

That creates a continuum:

~~~text
no adaptation  →  small-rank LoRA on a few matrices  →  more matrices / higher rank  →  full fine-tuning
~~~

This is a useful mental model because it gives a clear next step when a small LoRA underperforms: adapt more matrices, increase the rank, or eventually fall back to full fine-tuning.

## Why it is efficient

- **Less training memory:** frozen base weights do not need gradients or optimizer states.
- **Smaller task checkpoints:** store the small LoRA matrices instead of a full model copy.
- **Fast task switching:** keep one shared base model and swap small task-specific updates.
- **No extra inference latency:** because the update is linear and additive, it can be merged before inference:

$$
W = W_0 + BA
$$

After merging, inference uses one normal weight matrix, just like full fine-tuning.

## Tiny parameter-count example

If $d=k=12{,}288$ and $r=4$:

| Update type | Trainable parameters for one matrix |
|---|---:|
| Full $d \times k$ update | $12{,}288^2 = 150{,}994{,}944$ |
| LoRA $A+B$ | $4 \times (12{,}288+12{,}288) = 98{,}304$ |

That is about **1536× fewer parameters** for this matrix.

## Important details / limits

- LoRA does not remove the need for the base model; the small update is meaningful only on top of it.
- It reduces training/storage/switching cost, not the base model's normal inference compute after merging.
- Low rank is not magic. If the target task requires learning something very different from pre-training — the video's extreme example is adapting an English-only model to “Martian” — a small-rank update may not be enough.
- The paper mainly applied LoRA to Transformer attention matrices in its experiments, but the core trick applies wherever matrix multiplication appears.

## Related concepts

## Projects / Journeys

## Sources

- [LoRA: Low-Rank Adaptation of Large Language Models — Hu et al., arXiv:2106.09685](https://arxiv.org/abs/2106.09685)
- [What is Low-Rank Adaptation (LoRA) | explained by the inventor — Edward Hu](https://www.youtube.com/watch?v=DhRoTONcyZE)

## Questions / Things to revisit

- How should rank $r$ and the scaling factor $\alpha$ be chosen in practice?
- How do LoRA, adapters, prefix tuning, and QLoRA compare precisely?

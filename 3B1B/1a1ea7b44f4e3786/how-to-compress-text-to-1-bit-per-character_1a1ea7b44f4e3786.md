---
id: "1a1ea7b44f4e3786"
subject: "How to compress text to 1 bit per character"
from: "3Blue1Brown <3blue1brown@substack.com>"
to: ""
date: 2026-11-17 17:08:13
labels: ["3B1B", "CATEGORY_PERSONAL", "IMPORTANT", "INBOX"]
label_ids: ["Label_4235920960005303993", "CATEGORY_PERSONAL", "IMPORTANT", "INBOX"]
---
Here we discuss arithmetic codes as a concrete way to turn an arbitrary predictor (say an LLM) into a compressor. Aside from being beautiful on its own, this algorithm offers added clarity on a few neighboring ideas. For one, it offers a satisfying alternative perspective on what the goal of pretraining is, and why we use cross-entropy loss. It also tees things up to have a more concrete discussion about that thought-provoking phrase “compression is intelligence”. Namely, it clarifies how three seemingly disparate aspects of intelligence are reflected in what’s required for good compression: Predictive capacity, a tendency to use few assumptions instead of many memorized facts, and a faster learning rate. |
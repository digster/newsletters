---
id: "1a255c4ab9fe7be7"
subject: "I'm Turning The Palindrome Into an AI Research Lab"
from: "The Palindrome <thepalindrome@substack.com>"
to: ""
date: 2026-12-08 13:06:03
labels: ["CATEGORY_PERSONAL", "INBOX", "Tivadar Danka", "UNREAD"]
label_ids: ["CATEGORY_PERSONAL", "INBOX", "Label_3571324877567057163", "UNREAD"]
---
|
If you like my posts and are thinking about upgrading to paid, now’s the best time. I’m running a 50% discount on the annual memberships until the end of the year:
Paid subscribers also get:
exclusive posts,
the full archive of The Palindrome (also in the form of a beautifully rendered 1096-pages book),
and special mentions in all of my videos.
I’m turning The Palindrome into an independent AI research lab.
Let’s slow down a bit and start from the beginning. This time, I’m writing my annual summary ahead of time (unlike the 2025 summary, which got delayed by two months), so let’s recap.
What did we achieve? Where are we headed?
2026 was a massive turning point for technology and a massive turning point for me as well. Exactly one year ago, at the end of 2025, I uploaded my first video to YouTube and went all-in on video. Moving my explanations from text to video was a game-changer, adding a couple of extra dimensions to my deep-dive articles.
After 16 videos, my content has reached its final form. I’m not going to link them all ([you can find them on my YouTube channel](https://substack.com/redirect/51bbce0f-e078-46e5-a241-a699917f083d?j=eyJ1IjoiOG81NG4ifQ.6oeetudtJEh-zO1onUJvtadWEdbodFIw0h4xbugrh1o)), only the three that I’m the most proud of:
the one where
[I Built the Knowledge Graph of Machine Learning](https://substack.com/redirect/45570b54-7b0d-44cf-b1e2-e0d8ad56e0fe?j=eyJ1IjoiOG81NG4ifQ.6oeetudtJEh-zO1onUJvtadWEdbodFIw0h4xbugrh1o),the one where
[I Started an Epidemic in Liberty City, Then Tried to Stop It](https://substack.com/redirect/d5c46799-28ff-46de-91c4-e089e60686c1?j=eyJ1IjoiOG81NG4ifQ.6oeetudtJEh-zO1onUJvtadWEdbodFIw0h4xbugrh1o),and my 47-minute-long course
[Graph Theory for Visual Learners](https://substack.com/redirect/2ec7883f-f462-4238-8930-baa0c7a32e27?j=eyJ1IjoiOG81NG4ifQ.6oeetudtJEh-zO1onUJvtadWEdbodFIw0h4xbugrh1o).
Over the year, I vibe-coded and slowly refined my custom animation framework (which I humbly call The Palindraw), tailored to my visual style and workflow. I love working with it, and I’ll keep on creating high-quality deep-dive explainers for you.
So, what changes?
In the future, I’m going to focus on frontier machine learning and AI research, explaining the state of the art in clear terms and with beautiful visuals. I already have a couple of mind-blowing projects on the way, but let’s not get ahead of ourselves.
Let’s start at the beginning.
2026 was a wake-up call for me. My last serious coding project was [ mlfz](https://substack.com/redirect/b9b4823b-1a2a-4abd-a09b-afde4d316bcc?j=eyJ1IjoiOG81NG4ifQ.6oeetudtJEh-zO1onUJvtadWEdbodFIw0h4xbugrh1o), the educational machine learning library I wrote for my neural-networks-from-scratch courses. I did that in the summer of 2024, before coding agents were available at all, and Cursor was the most advanced LLM-assisted coding tool with smart autocomplete and a built-in chat interface. Back then, I wrote 95% of the code and only used LLMs to implement clever one-liners for convoluted functions or to help me debug some nasty tensor shape mismatches and similar frequent neural network bugs.
Fast-forward to January this year, when OpenClaw was all the rage. After reading an interview with Peter Steinberger (the creator of OpenClaw), who was praising the then-frontier gpt-5.2-codex
for its speed and intelligence, I decided to give it a shot.
And holy f****g s**t, it blew me away. I practically one-shotted a Python library that solved one of my biggest pains with Substack: LaTeX support and beautiful code snippets. That quickly became [ nb2wb](https://substack.com/redirect/cd51140c-2a31-4b87-a1a4-5a2c3cb3db41?j=eyJ1IjoiOG81NG4ifQ.6oeetudtJEh-zO1onUJvtadWEdbodFIw0h4xbugrh1o), a simple tool to convert Jupyter Notebooks to Substack posts. And that quickly became
I soon realized that instead of just building applications, I could do anything with coding agents that has to do with manipulating files on my computer, and let’s face it, my entire life is about manipulating files on my computer.
So, I started to build all the cool ideas I had but lacked the coding skills to carry them to completion. Mind you, I’m a decent coder with a good understanding of computers, software, and architecture. I just don’t have the time to start projects that require a massive investment.
The first thing I did was to build the knowledge graph of machine learning: starting from a handful of advanced concepts, such as “generative pretrained transformer” or “latent diffusion model”, I had Claude recursively check their definitions and extract the concepts used, all the way down to the fundamental mathematical concepts like “set” and “element”.
[You can explore it interactively via this link](https://substack.com/redirect/7985b883-cb9a-45cc-afbd-df41ec0fd28f?j=eyJ1IjoiOG81NG4ifQ.6oeetudtJEh-zO1onUJvtadWEdbodFIw0h4xbugrh1o), but here’s a snapshot where you can see gradient descent and all the concepts that build on it:
This project was so refreshing that I felt like I was a researcher again. I wanted to do more of it, and in addition to the usual math explainers, I began side projects like rebuilding the Liberty City map of the original GTA (from back in 1996) and using it to run epidemic simulations. Check out the full video:
Interestingly enough, even though I think that this video is my best one by far, you didn’t like it as much. It’s probably because of the thumbnail, title, and the first 30 seconds. I still haven’t quite nailed that down, and this is the key to well-performing YouTube videos.
(The interactive simulation is available on my GitHub as well: [https://the-palindrome.github.io/epi-city/](https://substack.com/redirect/a8a0144c-9ba9-4d72-967a-db96d9a7caff?j=eyJ1IjoiOG81NG4ifQ.6oeetudtJEh-zO1onUJvtadWEdbodFIw0h4xbugrh1o). It’s not user-friendly yet. Press q for the simulation settings and r for the graphical settings.)
Anyway, at that point, I recorded all of my videos by making Codex script and record the animations in the browser. The biggest issue was that it was an ad hoc makeshift solution each time, so achieving a consistent animation language and quality was painful.
That’s when I decided to create my own animation framework, tailored to my own needs. I’ll probably make a full post about this, but this time, I just want to show you what I can do with it. Here’s my 47-minute introduction to the beautiful world of graph theory, which was the first video I made with it.
So, I’ll keep making videos. However, I’ll slowly shift the focus from mathematics towards machine learning and AI, towards the frontier of research.
To illustrate, here’s an exclusive preview from my next video, which is about AI agents, going from the generative model inside to the harness that controls everything the model does.
This is the introduction to AI agents I wanted to have when immersing myself in the field, but never found. So, I’m making it for you.
Anyway, let’s talk about the change of direction.
I’ve been a full-time content creator for five years now, and since then, our world has been turned upside down several times. COVID, a couple of wars, AI. Take your pick.
As I was putting all my effort into creating high-value educational content, I lagged behind the state of the art. Keeping up with the latest developments is a full job in itself, and I was spreading myself too thin between all the projects.
However, this year, I found the sweet spot. Doing awesome projects, learning interesting subjects, and making content about them! I’m at my best when I’m building things. Long ago, I was a PhD student and a postdoctoral researcher, and I really miss that time.
2026 was about building skills for video creation. 2027 will be about finding my way as an independent researcher.
“So, what kind of posts will I see on The Palindrome?” — you might ask.
Research is definitely not a linear process, so I plan to work in a cycle of updates and deep dives. For the first time in my life, I’ll overcome my utterly chaotic nature and work around planned projects instead of just YOLO-ing it like I always do. (Or did. Atomic Habits taught me that the first pillar of building lasting habits is a change of identity. So, I’m no longer a chaotic person.) You’ll see short posts containing stand-alone snippets from the current project and occasional long ones, serving as deep dives into technical topics.
My inspirations are Sebastian Raschka ([Ahead of AI](https://open.substack.com/pub/sebastianraschka)) and Cameron R. Wolfe ([Deep (Learning) Focus](https://open.substack.com/pub/cameronrwolfe)); I’m striving for the amazingly high quality they provide for their readers.
By the way, [my last post is already about the research project I’m currently doing](https://substack.com/redirect/f2bdfe71-3ea8-4cda-afb5-884307314461?j=eyJ1IjoiOG81NG4ifQ.6oeetudtJEh-zO1onUJvtadWEdbodFIw0h4xbugrh1o). We’ve just talked about how research is far from a linear process, and what I’m doing now confirms it perfectly. I started by making Codex read math journals from the 1950s and ended up obsessively studying context compaction theory. Expect the follow-up soon.
Above all things, I’m grateful for all of your support; without it, I would be unable to do any of this. I’m working extra hard to give it back to you with high-value posts and videos.
If you enjoy my work, please consider supporting me via a paid subscription. I’m running a 50% discount on the annual memberships until the end of the year, so now’s the best time to upgrade.
Paid subscribers also get:
exclusive posts,
the full archive of The Palindrome (also in the form of a beautifully rendered 1096-page book),
and special mentions in all of my videos.
See you soon!
Cheers,
Tivadar
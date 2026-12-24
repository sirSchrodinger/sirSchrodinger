<a href="https://cv.sirschrodinger.com"><img src="assets/banner.png" alt="Computer vision that runs unattended. Physics at Bilkent, Gothenburg 2027." width="100%"></a>

I'm a physics undergrad at Bilkent and a part-time R&D intern at Whitehand AI. I build computer vision systems
that keep running when nobody is watching them, and I check whether their numbers hold up.

Portfolio and CV: **[cv.sirschrodinger.com](https://cv.sirschrodinger.com)** · [LinkedIn](https://www.linkedin.com/in/alperenugurerden)

I'm in Gothenburg from January to June 2027. Open to part-time work there, and to computer vision or ML internships
from summer 2027.

### [greenhouse-person-detection](https://github.com/sirSchrodinger/greenhouse-person-detection)

Six cameras in a greenhouse, a small PC on site, and an alert on the phone when someone walks in. The detector is a
D-FINE-M student trained on frames a larger model labelled. On 2,918 frames I labelled by hand it finds 94% of
people. Stock YOLO11s finds 50% at the same false-alarm rate. The repo has the training pipeline, the evaluation
tools and the parts of the live service that don't depend on my cameras.

### [football-detection-from-scratch](https://github.com/sirSchrodinger/football-detection-from-scratch)

Player detection and tracking for amateur football in NumPy and CuPy. No ML library: every gradient is derived by
hand and checked against finite differences, and the GPU path runs on CUDA kernels written for it. The best detector
reaches AP50 0.92 on 32 held-out frames. Keeping one ID per player through a whole match is still the open problem.

### [map1202-dead-die-patch](https://github.com/sirSchrodinger/map1202-dead-die-patch)

My 1 TB SSD went read-only when one of its 16 flash dies failed. A firmware patch lets it run on the other 15, and
it has been working in my home server since 11 December. Coding agents did most of the reverse engineering; I
directed them, made the calls and did the hardware side.

### Also here

- [old-kernel-modern-android](https://github.com/sirSchrodinger/old-kernel-modern-android): what breaks when you put
  Android 10 on a Linux 3.4 kernel, and how each of the ten root causes was found.
- [papers-net-core](https://github.com/sirSchrodinger/papers-net-core): sends a research question to five LLM
  families and then tries to prove the surviving answer wrong.
- [llm-agent-runtime](https://github.com/sirSchrodinger/llm-agent-runtime): an agent daemon whose shell commands run
  in a sandbox.

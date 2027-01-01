<img src="banner.svg" width="100%" alt="Harsh Poonia. I build Python tools that find hidden failures and show the evidence. Timeline: API key added December 2023, deleted June 2026, still in git history.">

I'm an MCA student at Thapar Institute, Patiala. The timeline above is real: my tool LeakLens found that key in one of my own repos. It has since been revoked.

## Selected work

### [LeakLens](https://github.com/Harshpoonia/leaklens)

Finds API keys buried in git history, shows when each was added and deleted, and explains how to fix the leak. In my benchmarks it is 75 to 300 times faster than checking every commit, and about even with diff-based scanning.

<a href="https://github.com/Harshpoonia/leaklens"><img src="images/leaklens.svg" width="640" alt="Shortened LeakLens output: a Google key deleted from code but still in git history"></a>

### [KubePath](https://github.com/Harshpoonia/kubepath)

Reads Kubernetes YAML and traces how an exposed service could reach a secret, citing the config behind every step. It covers one attack pattern so far.

<a href="https://github.com/Harshpoonia/kubepath"><img src="images/kubepath.svg" width="640" alt="Attack path from Service to Pod to ServiceAccount to ClusterRole to Secret, with the evidence for each step"></a>

### [AetherOps](https://github.com/Harshpoonia/Aethers-Ops)

Warns that a service is about to fail, up to five minutes ahead. It caught 98 of 104 incidents in simulated tests, and about one alert in three is false. Capstone project by a team of four. I led the machine learning: the simulator, data pipeline, GCN+LSTM model and alert logic.

<a href="https://github.com/Harshpoonia/Aethers-Ops"><img src="images/aetherops.png" width="640" alt="AetherOps dependency graph showing the database at 96% failure risk before it fails"></a>

### [LectureLens](https://github.com/Harshpoonia/lecturelens)

Turns a YouTube lecture into notes, quizzes and flashcards, with a tutor that links its answers to the moment in the video. [Open the app](https://lecturelen.streamlit.app)

<a href="https://github.com/Harshpoonia/lecturelens"><img src="images/lecturelens.png" width="640" alt="LectureLens tutor answering in Hinglish with links to 01:39 and 02:10 in the video"></a>

## Contact

[harshitpoonia31@gmail.com](mailto:harshitpoonia31@gmail.com)

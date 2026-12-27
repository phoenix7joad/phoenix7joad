<h1 align="center">Hi, I'm Kritanshu Jaiswal</h1>

<p align="center">
  <b>BITS Pilani undergraduate working on network security, cloud networking and machine learning</b><br/>
  Gurgaon, Haryana, India · Looking for a research internship in summer 2027
</p>

<p align="center">
  <a href="mailto:krnshujaiswal2024@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/kritanshu-jaiswal-22324a32a"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"/></a>
</p>

## About me

I'm a dual degree student at BITS Pilani, Pilani Campus (M.Sc. Economics and B.E. Electrical and Instrumentation Engineering). In summer 2026 I was a machine learning intern at Kuppismart Solutions (Livestockify), where I worked on detecting respiratory disease in poultry from audio.

I like taking the main idea of a research paper, running it on a small test network and measuring what works and what doesn't. I would like my next project to be on detecting network attacks or finding where delays come from inside cloud servers.

## Research paper projects

Claude, an AI coding assistant, wrote the code for these projects. Each repository gives the method, the measurements and the limits of the experiment. The network results quoted here come from traffic generated on test networks.

### flowsentry

Network attack detector based on iGuard (ACM CoNEXT 2024) and AdaFlow (IFIP Networking 2024). A random forest runs inside the Linux kernel and a larger model checks the connections it is unsure about. On a virtual network with 20 simulated users, it cut an HTTP flood from 413 successful requests per second to 0.2.

`C` `eBPF/XDP` `Python` `Scikit-learn`

### networking-paper-projects

Simplified implementations of seven networking papers, each measured on one Linux machine.

| Project | Paper | What it does | Result |
|---|---|---|---|
| stackscope | PerfMon (ACM SoCC 2025) | Finds which part of the path between two pods made a request slow | Named the correct part for 97% to 98% of slow requests at 2% packet loss |
| crossdomain | Cross-Domain Observability (IEEE CLOUD 2022) | Finds which pod is slowing down another | Flagged a slowdown 0.65 s after it began and traced it to the pod that caused it |
| switchforest | iGuard (ACM CoNEXT 2024) | Detects attacks with rules small enough for a network switch | Wrongly flagged 1.5% of normal flows, against 10.5% for a plain isolation forest, but missed almost all HTTP flood flows |
| flowphase | AdaFlow (IFIP Networking 2024) | Classifies a flow from its first few packets | Average F1 score of 0.984 across the classes after 2.4 packets per flow |
| probeauth | P4Auth (IEEE/IFIP DSN 2025) | Rejects forged routing messages | Forged messages cut a transfer from 19.9 to 8.8 Mbit/s, and it stayed at 20 Mbit/s with authentication |
| latencylb | DL3 (IEEE CNSM 2024) | Balances load away from a congested path | 99th percentile response time of 38 ms, against 76 ms with least-connections balancing |
| nicprep | GLENFINNAN (ACM SIGCOMM NAIC 2026) | Prepares camera frames while their packets arrive | Memory per frame fell from 230,400 bytes to under 2,000 |

`Python` `C` `eBPF` `tc` `tcpdump` `iperf3` `Scikit-learn`

### mini-transformer

A small Transformer based on *Attention Is All You Need* (NeurIPS 2017), with 799,360 parameters. Trained on Shakespeare one character at a time, it reaches a validation loss of 1.61, against 2.48 for a table of character pairs. The repository also measures the effect of removing the scaling, the positional encoding or the multiple heads.

`Python` `PyTorch` `Matplotlib` `Pytest`

## Applications

### RiskTwin

Team project in progress. It reads the prospectus of a new specialty chemicals IPO, sorts its risks into three types with the Claude API, checks every quoted sentence against its page and lists earlier companies that disclosed the same risk. The Claude step has only been tested against a stand-in server so far. Claude also helped write the code.

`Python` `Claude API` `Pydantic` `SQLite` `Pytest`

## Earlier machine learning projects

| Project | What it does |
|---|---|
| [Spam and ham classifier](https://github.com/phoenix7joad/spam-ham-classifier) | Compares Naive Bayes, logistic regression and a linear SVM on TF-IDF features, using a small built-in set of 60 messages |
| [Titanic survival](https://github.com/phoenix7joad/titanic-survival) | Predicts survival with logistic regression, random forest and gradient boosting, using added features such as family size |
| [Iris classification](https://github.com/phoenix7joad/iris-classification) | Compares nearest neighbours, an SVM and a decision tree with 5-fold cross-validation |
| [Wine classification](https://github.com/phoenix7joad/wine-quality) | Predicts the wine class from 13 chemical measurements and ranks which ones matter most |

## Skills

| Area | Tools |
|---|---|
| Languages | Python · C · C++ · JavaScript · SQL · Bash |
| Machine learning | NumPy · Pandas · Scikit-learn · TensorFlow · Matplotlib · Seaborn |
| Networking and security | Linux network namespaces · tc · tcpdump · iperf3 · VXLAN · eBPF/XDP · HMAC |
| Cloud and web | AWS SageMaker · Amazon S3 · React · Firebase · SQLite |
| Tools | Git · Linux · Pytest · Jupyter · Google Colab · VS Code |

## Currently learning

- PyTorch
- eBPF and Linux networking
- Fine-tuning pre-trained language models
- Experiment design and research writing

## Contact

- Email: [krnshujaiswal2024@gmail.com](mailto:krnshujaiswal2024@gmail.com)
- LinkedIn: [kritanshu-jaiswal](https://www.linkedin.com/in/kritanshu-jaiswal-22324a32a)

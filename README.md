<h1 align="center">Hi, I'm Kritanshu Jaiswal</h1>

<p align="center">
  <b>BITS Pilani undergraduate | Network Security | Cloud Networking | Machine Learning</b><br/>
  Gurgaon, Haryana, India · Seeking Research Internship Opportunities — Summer 2027
</p>

<p align="center">
  <a href="mailto:krnshujaiswal2024@gmail.com">
    <img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/kritanshu-jaiswal-22324a32a">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
</p>

## About Me

I'm a dual-degree undergraduate student at **BITS Pilani, Pilani Campus**, pursuing an M.Sc. in Economics and a B.E. in Electrical and Instrumentation Engineering.

During Summer 2026, I worked as a Machine Learning Intern at **Kuppismart Solutions (Livestockify)**, developing machine learning solutions for detecting respiratory diseases in poultry using audio data.

My technical interests lie at the intersection of:
- Network Security and Intrusion Detection
- Cloud Networking and Distributed Systems
- eBPF-based Network Monitoring and Observability
- Machine Learning and Deep Learning
- Reproducing and experimentally evaluating research papers

I enjoy translating research ideas into working implementations, building experimental environments, benchmarking performance, and understanding the practical limitations of proposed approaches.

I'm particularly interested in research involving network attack detection, cloud infrastructure observability, distributed systems, and ML-driven network optimization.

## Research Paper Implementations

I independently implemented the following projects, drawing on published research papers. Each project includes its implementation, experimental setup, evaluation methodology, and observed limitations.

### 1. [FlowSentry](https://github.com/phoenix7joad/flowsentry)

**Research foundations:** iGuard (ACM CoNEXT 2024) and AdaFlow (IFIP Networking 2024)

A hybrid network intrusion detection system combining lightweight machine learning inference inside the Linux kernel with a secondary model for uncertain traffic classification.

The system uses a Random Forest classifier in the kernel and escalates uncertain connections for additional classification.

**Experimental Result:**
- Tested on a virtual network with 20 simulated users.
- Reduced successful HTTP flood requests from 413 requests/second to 0.2 requests/second.

**Technologies:** `C` `eBPF/XDP` `Python` `Scikit-learn` `Linux Networking`

**Skills Developed:**
- Linux kernel-level networking
- eBPF and XDP packet processing
- Network traffic classification
- Intrusion detection system design
- Hybrid ML inference architectures
- Traffic generation and attack simulation
- Model deployment and performance evaluation

### 2. [Networking Paper Projects](https://github.com/phoenix7joad/networking-paper-projects)

A collection of seven independent implementations inspired by recent research in network security, cloud observability, traffic classification, load balancing, and network optimization.

Each implementation explores the core methodology of a research paper and evaluates its performance through controlled experiments on Linux.

| Project | Research Paper | Implementation | Experimental Result |
|---|---|---|---|
| **[StackScope](https://github.com/phoenix7joad/networking-paper-projects/tree/main/stackscope)** | PerfMon (ACM SoCC 2025) | Identifies which segment of the network path between two pods contributes to request latency. | Correctly identified the responsible segment for 97–98% of slow requests at 2% packet loss. |
| **[CrossDomain](https://github.com/phoenix7joad/networking-paper-projects/tree/main/crossdomain)** | Cross-Domain Observability (IEEE CLOUD 2022) | Detects performance interference between pods and identifies the source of degradation. | Detected slowdowns 0.65 seconds after onset and traced them to the responsible pod. |
| **[SwitchForest](https://github.com/phoenix7joad/networking-paper-projects/tree/main/switchforest)** | iGuard (ACM CoNEXT 2024) | Implements lightweight attack detection using switch-compatible rules. | Reduced false positives to 1.5%, compared with 10.5% for a standard Isolation Forest, with limitations in HTTP flood detection. |
| **[FlowPhase](https://github.com/phoenix7joad/networking-paper-projects/tree/main/flowphase)** | AdaFlow (IFIP Networking 2024) | Classifies network flows using their initial packets. | Achieved an average F1-score of 0.984 after observing 2.4 packets per flow. |
| **[ProbeAuth](https://github.com/phoenix7joad/networking-paper-projects/tree/main/probeauth)** | P4Auth (IEEE/IFIP DSN 2025) | Implements authentication mechanisms to detect forged routing messages. | Forged messages reduced throughput from 19.9 to 8.8 Mbit/s, while authentication maintained approximately 20 Mbit/s. |
| **[LatencyLB](https://github.com/phoenix7joad/networking-paper-projects/tree/main/latencylb)** | DL3 (IEEE CNSM 2024) | Implements congestion-aware load balancing across network paths. | Achieved 38 ms p99 response latency compared with 76 ms using least-connections balancing. |
| **[NICPrep](https://github.com/phoenix7joad/networking-paper-projects/tree/main/nicprep)** | GLENFINNAN (ACM SIGCOMM NAIC 2026) | Explores packet-arrival-driven preprocessing of camera frames. | Reduced memory usage per frame from 230,400 bytes to under 2,000 bytes. |

**Technologies:** `Python` `C` `eBPF` `Linux Network Namespaces` `tc` `tcpdump` `iperf3` `Scikit-learn`

**Skills Developed:**
- Research paper analysis and implementation
- Linux network namespace configuration
- Container networking and pod-level observability
- Network latency measurement and bottleneck identification
- Packet capture and traffic analysis
- Network performance benchmarking
- Load balancing and congestion management
- Routing authentication and HMAC
- Statistical evaluation and experimental reproducibility
- Understanding network performance under packet loss and interference

### 3. [Mini Transformer](https://github.com/phoenix7joad/mini-transformer)

**Research Paper:** Attention Is All You Need (NeurIPS 2017)

An implementation of a small Transformer language model built from scratch, following the architecture introduced in the original Transformer paper.

The model contains 799,360 parameters and is trained on Shakespeare's text using character-level next-token prediction.

**Experimental Results:**
- Transformer validation loss: 1.61
- Character-pair baseline validation loss: 2.48
- Conducted ablation experiments by removing scaling, positional encoding, and multi-head attention.

**Technologies:** `Python` `PyTorch` `Matplotlib` `Pytest`

**Skills Developed:**
- Transformer architecture implementation
- Self-attention and scaled dot-product attention
- Multi-head attention mechanisms
- Positional encoding
- Encoder/decoder architectural concepts
- Tokenization and character-level language modelling
- Neural network training and optimization
- Loss functions and validation
- Ablation studies and model evaluation
- PyTorch tensor operations and automatic differentiation

## Applications & Research-Oriented Projects

### [RiskTwin](https://github.com/phoenix7joad/risktwin)

**Status:** Team Project — In Progress

An application designed to help investors and researchers understand the risk disclosures in IPO prospectuses.

Traditional IPO prospectuses contain extensive risk disclosures, making it difficult to distinguish generic legal statements from meaningful company-specific risks.

RiskTwin addresses this by:
- Extracting risk disclosures from IPO Red Herring Prospectuses.
- Classifying risks into three categories using an LLM-based pipeline.
- Verifying extracted statements against their original document pages.
- Identifying previously listed companies that disclosed similar risks.
- Connecting historical disclosures with subsequent company outcomes.

**Technologies:** `Python` `Claude API` `Pydantic` `SQLite` `Pytest`

**Skills Developed:**
- LLM application development
- Structured outputs and schema validation
- Prompt engineering
- Retrieval and document processing
- Information extraction from financial documents
- Source attribution and citation verification
- Database design and management
- API integration and testing

*Note: The LLM integration has been tested against a stand-in server; live API integration remains to be validated.*

## Earlier Machine Learning Projects

| Project | Description |
|---|---|
| [Spam and Ham Classifier](https://github.com/phoenix7joad/spam-ham-classifier) | Compares Naive Bayes, Logistic Regression and Linear SVM using TF-IDF features. |
| [Titanic Survival Prediction](https://github.com/phoenix7joad/titanic-survival) | Predicts passenger survival using Logistic Regression, Random Forest and Gradient Boosting, with feature engineering. |
| [Iris Classification](https://github.com/phoenix7joad/iris-classification) | Compares K-Nearest Neighbours, SVM and Decision Trees using 5-fold cross-validation. |
| [Wine Classification](https://github.com/phoenix7joad/wine-quality) | Classifies wine using 13 chemical features and evaluates feature importance. |

**Skills Developed:**
- Data preprocessing and exploratory data analysis
- Feature engineering and feature selection
- TF-IDF vectorization
- Supervised learning
- Classification algorithms
- Model evaluation and cross-validation
- Hyperparameter tuning
- Comparative model analysis

## Technical Skills

### Programming Languages
`Python` `C` `C++` `JavaScript` `SQL` `Bash`

### Machine Learning & Deep Learning
`PyTorch` `TensorFlow` `Scikit-learn` `NumPy` `Pandas` `Matplotlib` `Seaborn`

- Supervised learning and classification
- Random Forests and ensemble methods
- Logistic Regression, Naive Bayes and SVM
- Neural networks and deep learning
- Transformer architectures and attention mechanisms
- Feature engineering and model evaluation
- LLM application development

### Networking & Cybersecurity
`Linux` `eBPF` `XDP` `tc` `tcpdump` `iperf3` `HMAC` `VXLAN`

- Linux network namespaces
- TCP/IP networking and packet processing
- Network traffic analysis
- Intrusion detection systems
- Network attack simulation
- Latency and throughput benchmarking
- Network observability and troubleshooting
- Load balancing and congestion management

### Cloud, Distributed Systems & Development
`AWS SageMaker` `Amazon S3` `FastAPI` `React` `Firebase` `SQLite`

- Cloud infrastructure fundamentals
- Container and pod networking
- Distributed systems observability
- API development and integration
- Database management
- Structured data validation

### Development & Research Tools
`Git` `Linux Terminal` `Pytest` `Jupyter Notebook` `Google Colab` `VS Code`

- Research paper implementation
- Experimental design and benchmarking
- Performance profiling
- Unit testing and debugging
- Technical documentation

## Currently Exploring

- Advanced eBPF programming and Linux kernel networking
- Cloud-native networking and distributed systems
- Fine-tuning pre-trained language models
- Advanced PyTorch and deep learning architectures
- Network security research and ML-driven intrusion detection
- Reproducible research and scientific experimentation

## Contact

- **Email:** [krnshujaiswal2024@gmail.com](mailto:krnshujaiswal2024@gmail.com)
- **LinkedIn:** [Kritanshu Jaiswal](https://www.linkedin.com/in/kritanshu-jaiswal-22324a32a)

I'm open to research collaborations, technical projects, and research internship opportunities in Network Security, Cloud Networking, Distributed Systems, and Machine Learning.

# Aman Tripathi

Machine learning engineer working on physiological signals: EEG, PPG, accelerometry and continuous glucose data. I build the models, the signal-processing pipelines around them, and the tools that let other people use them.

M.Sc. Data Science, Manipal Academy of Higher Education (2024–2026) · Previously Deep Learning Engineer Intern at Temple (Eternal) · IEEE-published

[Portfolio](https://aman-tripathi27.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/aman-tripathi27/) · [Email](mailto:amantripathi3273@gmail.com)

---

## Recent work

**[The Faint Signal](https://faintsignal.in)**: an interactive lesson on EEG and brain-computer interfaces, built on a real recording. It includes a Cleaning Lab that benchmarks 19 artifact-removal methods (ICA, Picard, SOBI, wavelet ICA, VMD, ASR, a deep denoiser and more) on real EEG with known blinks, with each method checked against its reference Python library. It also has a PPG lab, a bring-your-own-EEG mode that runs entirely in the browser, and a daily quiz. [Project overview and benchmark results](https://github.com/Aman-Tripathi27/faint-signal)

**[Chat-to-Pay](https://github.com/Aman-Tripathi27/chat-to-pay)**: turns WhatsApp and Instagram order chats into payment links for small sellers. A rule-based order reader written from scratch in TypeScript handles English, Hinglish and Hindi, matches items to the shop's catalog and drafts the reply. It runs entirely in the browser, with no server and no API key. [Live app](https://chat-to-pay.netlify.app)

**[Cairn](https://cairnforcode.site)** *(coming soon)*: a macOS app and MCP server that gives coding agents such as Claude Code and Codex a long-term memory of a project's design decisions and the reasons behind them.

## Experience

**Deep Learning Engineer Intern, Temple (Eternal)** · Gurugram · Mar 2026 – Jul 2026

- Made the production heuristic for sleep onset and offset more robust, working with wearable PPG and accelerometer signals.
- Built a brief-movement detection algorithm on accelerometer data and shipped it to the production app with the product team.
- Trained CNN-LSTM models for sleep onset and offset, and benchmarked them against threshold baselines, XGBoost, LSTM and Transformer models on epoch-level accuracy, F1 and temporal boundary error.
- Built preprocessing pipelines for raw PPG and accelerometer recordings: artifact rejection, band-pass filtering and epoch-level feature extraction.

## Selected projects

| Project | What it is |
| --- | --- |
| [GlucoTrace](https://github.com/Aman-Tripathi27/GlucoTrace) | A pip-installable tool that turns a day of CGM data into a 128-number fingerprint. It uses a compact self-supervised Transformer encoder (511k parameters), evaluated on participant-disjoint splits with a pre-registered protocol. |
| [Mobile EEG Signal Quality](https://github.com/Aman-Tripathi27/mobile-eeg-signal-quality) | A rule-based, per-sensor quality score for EEG recorded while walking and jogging, with footstep artifacts removed by gait-template subtraction. |
| [Wrist PPG Motion-Artifact Cleaning](https://github.com/Aman-Tripathi27/ppg-motion-artifact-cleaning) | IMU-referenced adaptive noise cancellation with zero-phase filtering, tested on the PhysioNet WRIST dataset. |
| [GNN-DDI Predictor](https://gnndrugdiscovery.streamlit.app) | A graph autoencoder that predicts drug–drug interactions as link prediction on molecular graphs. |
| [VMD-CNN-Transformer](https://github.com/Aman-Tripathi27/VMD_CNN) | Variational mode decomposition with a hybrid CNN-Transformer for non-stationary time-series forecasting. |

**Open source:** contributions to [NeuroKit2](https://github.com/neuropsychology/NeuroKit)'s HRV module (a tuple-input fix, RQA regression tests and RQA documentation).

## Research and recognition

- **IEEE CIEES 2025**: [Benchmarking ML and NLP techniques for public health discourse analysis](https://ieeexplore.ieee.org/document/11300080)
- **Novo Nordisk GBS Hackathon 2025**: team lead; delivered a working ML prototype

## Tools

- **ML:** Python, PyTorch, PyTorch Geometric, scikit-learn, XGBoost, SHAP, Hugging Face
- **Signals:** MNE-Python, NeuroKit2, SciPy, ICA and blind source separation, wavelets, VMD and EMD, adaptive filtering
- **Engineering:** TypeScript, JavaScript, SQL, Swift, Cloudflare Workers, Streamlit, Git

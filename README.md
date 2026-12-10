## Hi, I'm Ahmed Solia 👋

Data scientist and Computer Science senior at **Egypt-Japan University of Science and Technology (E-JUST)**, graduating July 2027.

I like ML results that hold up when someone checks them: multiple seeds, proper significance tests, held-out data the model has never seen, and limitations written down instead of hidden. I've applied this to medical signals, industrial maintenance, Arabic speech and messy business data.

### 📄 Research

**Epileptic Seizure Detection in Imbalanced Scalp EEG: A Comparative Analysis of Advanced Deep Learning Architectures.** First author, accepted at **JAC-ECC 2026**.
- Benchmarked 6 deep architectures (CNN, BiLSTM, Conformer and hybrids) on CHB-MIT EEG over 36 trials, where only ~0.2% of windows are seizures.
- LSTM+Conformer ranked first (validation AUC 0.989); Friedman tests confirmed real differences between architectures and between optimizers.
- Found and fixed **4 silent preprocessing errors** in the CHB-MIT pipeline that corrupt features without raising any error.
- [Code](https://github.com/ziadmohamdd/EEG-Seizure-Detection-CHB-MIT-Multi-Model-Pipeline)

### 🛠️ Selected projects

**🏭 Privacy-preserving federated learning for predictive maintenance** · PyTorch, Opacus, NASA C-MAPSS
- Trained an LSTM remaining-useful-life model across simulated factories with FedAvg and FedProx, tested on a factory it never saw in training.
- Federated training cut RMSE by about 36% compared with local-only models (10 seeds, Holm-corrected tests).
- Added differential privacy and attacked my own model: membership-inference AUC fell from ~0.86 to chance level (~0.52).
- Next: a per-factory knowledge graph and grounded LLM explanations of predictions.

**💊 Pharmaceutical sales analytics pipeline** · Python, SQL, LightGBM, Streamlit · *company technical assessment*
- Turned 10,000 inconsistent multi-warehouse records into a clean star schema, using entity resolution and Arabic text normalization to merge 1,104 pharmacy name variants.
- Found that 8 pharmacies drive 50% of revenue, built LightGBM forecasts, flagged 698 anomalies, and shipped a Streamlit dashboard plus an automated weekly Telegram report.

**🎙️ Arabic speech recognition** · PyTorch, Hugging Face, Streamlit
- Fine-tuned Whisper-small on Arabic speech (10.1% WER, 3.2% CER) and deployed it as a real-time transcription app.

**🧠 Brain tumor MRI classification** · TensorFlow, scikit-learn
- 4-class classifier fusing ResNet50 deep features with GLCM texture features (87.1% accuracy, Cohen's κ 0.83).

### 🧰 Toolbox

**Data:** Python · SQL · PostgreSQL · Pandas · NumPy · SciPy · Airflow · Power BI · Streamlit
**ML / DL:** scikit-learn · LightGBM · PyTorch · TensorFlow/Keras · Hugging Face · Opacus
**Methods:** statistical testing · time series · anomaly detection · federated learning · differential privacy

### 🌱 Beyond code

- Taught Python and AI to 200+ students at iSchool; ran problem-solving sessions at E-JUST
- AI & Data Science trainee at DEPI (Digital Egypt Pioneers Initiative)
- Arabic (native) · English (professional) · Japanese (conversational)

💼 **Open to data science and ML internships and roles** · [LinkedIn](https://linkedin.com/in/ahmedsolia)

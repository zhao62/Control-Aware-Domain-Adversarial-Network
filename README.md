# Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective

*Zenan Lin, Minghang Zhao\*, Congcong Luo, Song Fu, Dan Liu, Kai Zhang, Yan Zhang*  
*Harbin Institute of Technology, Southwest Jiaotong University, and Chongqing University of Posts and Telecommunications*

[![DOI](https://img.shields.io/badge/DOI-10.1177%2F01423312261487500-blue)](https://doi.org/10.1177/01423312261487500)
[![Free PDF](https://img.shields.io/badge/PDF-Accepted_Manuscript-brightgreen)](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/Control-Aware-Domain-Adversarial-Network-Lin-2026.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)
[![Journal](https://img.shields.io/badge/Trans._Inst._Meas._Control-2026-orange)](https://doi.org/10.1177/01423312261487500)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4)](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

### 📄 Free Full-Text Access (Open-Access Accepted Manuscript)

* **Download Free PDF:** **[Control-Aware-Domain-Adversarial-Network-Lin-2026.pdf](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/Control-Aware-Domain-Adversarial-Network-Lin-2026.pdf)**
* **Publisher Version (Version of Record):** [SAGE Journals Online](https://doi.org/10.1177/01423312261487500)

> *Copyright Notice: This is the Author's Accepted Manuscript (AAM) of an article published in Transactions of the Institute of Measurement and Control (2026), available online: https://doi.org/10.1177/01423312261487500.*

---

## 🔍 Research Problem: Control–State Coupling & Sensor Degradation

In **Prognostics and Health Management (PHM)** for marine propulsion and dynamically controlled machinery, operating conditions vary continuously across acceleration, deceleration, and mixed maneuvering regimes. Changes in rotational speed induced by maneuvering operations and flow-channel blockages caused by injector clogging produce remarkably similar trends in injection mass flow rates (reduced peak injection quantity and extended tailing), making conventional state-only diagnostic models prone to severe misdiagnosis.

<p align="center">
  <img src="fig1.png" alt="Fig. 1. Temporal variations under maneuvering operations and injector clogging" width="65%">
</p>
<p align="center">
  <em>Fig. 1. Temporal variations of control signals and state signals under different maneuvering operations and injector clogging degrees. (Adapted from the baseline simulation data and Figure 1 described in <a href="https://zhao62.github.io/Control-Aware-Affine-Network/">Luo et al., 2026</a>.)</em>
</p>

Unlike conventional approaches that discard control variables or naively concatenate them with state signals—which causes severe performance collapse if a control sensor drops out or degrades—**CA-DANN** introduces a **control–diagnosis collaboration** framework tailored for real-world robustness.

---

## ⚙️ Methodology Overview

<p align="center">
  <img src="fig3.png" alt="Fig. 3. Framework of control-aware domain adversarial network (CA-DANN)" width="90%">
</p>
<p align="center">
  <em>Fig. 3. Framework of control-aware domain adversarial network (CA-DANN).</em>
</p>

CA-DANN consists of two core architectural innovations:

1. **Asymmetric Control–State Weighted Fusion:**
   * A **Control-Signal Branch** processes control inputs (`shaft angular velocity`, `cam velocity`, and `cam position`) using **Multi-Head Attention (MHA)** and a **Channel Attention (SE-Net)** block with residual connections, passing through a **Sigmoid** layer to produce bounded modulation weights in `(0, 1)`.
   * A **State-Signal Branch** extracts temporal degradation dynamics from monitoring signals via an **LSTM**.
   * Rather than raw feature concatenation, the control-generated weights adaptively amplify or suppress individual dimensions of the state features via element-wise multiplication (`z = z_control ⊙ z_state`).
2. **Fine-Grained Multi-Class Domain Adversarial Training:**
   * Replacing the conventional binary domain discriminator (source vs. target) in standard DANN, CA-DANN formulates a **K-class maneuvering-regime discriminator** coupled with a **Gradient Reversal Layer (GRL)** to align complex multi-regime target distributions (acceleration, deceleration, and multi-stage speed transitions) onto a steady-state source domain.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

Evaluated across multi-regime variable-speed scenarios and test-time signal degradation experiments:

**Qualitative Takeaways (see full paper for detailed experiments & t-SNE analyses):**
* **Resilience to Control-Sensor Dropout & Noise:** Because the control branch outputs bounded gating weights in `(0, 1)`, CA-DANN retains strong diagnostic capability even when partial or all control-signal sensors fail during testing, whereas concatenation-based models suffer sharp degradation.
* **Synergy of Control-Awareness & Fine-Grained Adversarial Alignment:** Incorporating richer multi-dimensional control signals progressively sharpens inter-class cluster boundaries and empowers the multi-class domain discriminator to extract genuinely regime-invariant fault features.
* **Smooth Degradation Under Actuator Drift:** Under constant control-bias perturbations simulating actuator drift or sticking, performance degrades smoothly rather than abruptly, offering practical safety margins for deployment.

**Cross-Disciplinary Applicability:**  
This control-gated domain adaptation paradigm is applicable beyond marine diesel engines to **automotive powertrains, wind turbines, aerospace propulsion, robotics, and industrial cyber-physical systems** facing non-stationary operating regimes and unreliable auxiliary sensors.

---

## 🔗 Related Work in Our Group

* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **SDTL (Journal of Power Sources, 2025):** *Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols* — [Project Page & Free PDF](https://zhao62.github.io/SDTL-Battery-SOH/)
* **BMSFormer (Energy, 2024):** *BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator* — [Project Page & Free PDF](https://zhao62.github.io/BMSFormer/)

---

## 📝 Citation

If you find this work helpful for your research, please consider citing:

```bibtex
@article{lin2026cadann,
  title={Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective},
  author={Lin, Zenan and Zhao, Minghang and Luo, Congcong and Fu, Song and Liu, Dan and Zhang, Kai and Zhang, Yan},
  journal={Transactions of the Institute of Measurement and Control},
  year={2026},
  publisher={SAGE Publications},
  doi={10.1177/01423312261487500}
}
```

---

## 📬 Contact

For academic inquiries or full-text PDF requests for personal, non-commercial academic use, please feel free to contact the corresponding author: Minghang Zhao (`zhaomh@hit.edu.cn`). I am always happy to share a personal copy.

* **Google Scholar:** [Minghang Zhao's Google Scholar](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

**Topics:** `Fault Diagnosis` · `Domain Adaptation` · `Control-Diagnosis Collaboration` · `Domain Adversarial Training` · `Sensor Dropout Robustness` · `PHM` · `Marine Diesel Engine` · `Maneuvering Regimes`

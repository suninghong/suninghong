<img src="banner.svg" alt="Suning Hong — Computer Science + Mathematics, Hamilton College" width="100%"/>

### Hi, I'm Suning!
 
I build AI systems that know when they might be wrong: agent pipelines where a model does the reading, deterministic code makes the final call, and every result comes with the reason behind it.
 
I graduated from Hamilton College in December 2026 with a double major in Computer Science and Mathematics, finished in three and a half years. I'm now based in the San Francisco Bay Area, looking for roles where engineering and product meet, building products people can actually use and trust.
 
### What I've built
 
- **GiSuN** (CS senior seminar, team of two): a Chrome extension and multi-agent pipeline that reads ChatGPT answers and flags claims a reader should question
  - Checks six kinds of problems: unsourced statistics, wrong numbers, loaded wording, overgeneralizations, vague attributions and unsupported cause-and-effect claims
  - I built the number-checking part: it looks up the official figure from BLS, Census, FRED, CDC, World Bank and Data Commons, and **code, not the model, decides** whether the claim matches
  - Built a **citation check** that opens the web pages and PDFs an answer cites and looks for each number there, so "has a source" and "the source actually says this" are checked separately
  - Runs a self-hosted Qwen2.5-32B model with vLLM on Hamilton's GPU cluster; a Plan → Task → Check agent loop (with an optional Judge) rejects and retries decisions that aren't backed by evidence, with up to 16 checks running in parallel
  - Designed the evaluation: a 180-claim test set with known answers (**F1 0.98**, zero false alarms), plus error analysis that raised unsourced-statistic detection from **F1 0.65 to 0.81**
- **AI for Scientific Research** (summer research, grant-funded, with a collaborator under faculty supervision): an LLM agent pipeline that classifies genetic variants under the ACMG/AMP clinical guidelines for hereditary hemorrhagic telangiectasia (HHT)
  - Evaluated on both HHT genes, **ACVRL1 and ENG**, following the disease-specific rules of the ClinGen HHT expert panel (VCEP) rather than generic thresholds
  - Designed a sequential **Plan → Task → Validation → Check** agent architecture with a 3-retry cap that halts and reports errors instead of building on bad results
  - Mapped each evidence criterion to the right data source (gnomAD for population frequency, Ensembl VEP for loss-of-function, HPO for phenotype match) and **caught several wrong mappings**, such as cancer cell-line knockout data being used as functional evidence for a vascular disease
  - Automated the step existing tools leave to humans: finding functional studies in PubMed, reading full-text PDFs and judging whether the experiments meet the expert panel's bar (PS3/BS3), with **every decision traceable to its source paper**
  - Runs locally with Ollama on Hamilton's DGX Spark; wrote the paper's Related Work, reviewing rule-based classifiers, expert curation platforms and recent LLM systems
- **Data Intern, Hamilton College Health Center** (2024–2026): working with real campus health data
 
Outside of code, I work comfortably in both English and Mandarin.
 
---
 
### 🔍 Featured work
 
<table>
<tr>
<td width="50%" valign="top">
 
#### [GiSuN](https://github.com/gka-90/GiSuN)
**Fact-checking for chatbot answers**
 
A Chrome extension and multi-agent pipeline that flags unsourced, wrong or slanted statements in ChatGPT answers.
 
- Checks numbers against **6 official data sources** (BLS, Census, FRED, CDC, World Bank, Data Commons)
- Opens cited pages and PDFs to confirm the number is really there
- The model reads the claim; **code decides the verdict**
- Built my own 180-claim test set: **F1 0.98**, zero false alarms
- Raised unsourced-statistic detection from **F1 0.65 → 0.81** on a public benchmark
 
`Python` `FastAPI` `vLLM` `Qwen2.5-32B` `JavaScript` `Slurm`
 
</td>
<td width="50%" valign="top">
 
#### [AI Agents for Scientific Research](https://github.com/ashkankhilwatgar/AI-Agents-for-Scientific-Research)
**LLM agents for genetic variant classification**
 
An agent pipeline that applies the ClinGen HHT expert panel's rules to classify variants in ACVRL1 and ENG.
 
- **4-agent sequential pipeline** with validation and a retry cap
- Automates **literature-based evidence** (PS3/BS3) that rule-based tools hand back to humans
- Follows **gene-specific expert-panel thresholds**, not generic ACMG/AMP defaults
- Every criterion decision is **auditable** back to its database or paper
 
`Python` `LLM agents` `Ollama` `RAG` `gnomAD` `PubMed` `Ensembl VEP`
 
</td>
</tr>
</table>
 
---
 
### 🧰 Toolbox
 
**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Assembly](https://img.shields.io/badge/Assembly-6E4C13?style=flat-square)
 
**AI / LLMs**
![LLM agents](https://img.shields.io/badge/LLM_agents-0F1B3D?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-0F1B3D?style=flat-square) ![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Qwen2.5](https://img.shields.io/badge/Qwen2.5-615CED?style=flat-square)
 
**Backend & infrastructure**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST_APIs-0F1B3D?style=flat-square) ![Chrome extensions](https://img.shields.io/badge/Chrome_extensions-4285F4?style=flat-square&logo=googlechrome&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![Slurm HPC](https://img.shields.io/badge/Slurm_HPC-0F1B3D?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
 
**Data & analysis**
![R Markdown](https://img.shields.io/badge/R_Markdown-2C3E50?style=flat-square&logo=rstudioide&logoColor=white) ![Statistical modeling](https://img.shields.io/badge/Statistical_modeling-0F1B3D?style=flat-square) ![Genomic databases](https://img.shields.io/badge/Genomic_databases-0F1B3D?style=flat-square) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
 
---
 
### 📫 Get in touch
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suning-hong-a97356282/)
[![Email](https://img.shields.io/badge/Email-0F1B3D?style=flat-square&logo=gmail&logoColor=white)](mailto:hongsuning293@gmail.com)
 

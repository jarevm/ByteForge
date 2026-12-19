# Topic Bank: Team ByteForge

> **Sample for class demonstration.** This file composes of the compilation of Team ByteForge's ideas.

We add one entry after every lab (Labs 01 to 10) using the template from the Laboratory Module. Scores are team averages from 1 to 5. **Interest** is how much we want to spend a thesis term on the idea. **Feasibility** covers data access, compute, skills, and time (5 = easy).

## Proposed Topics

| Idea | Paradigm | Lab | Interest | Feasibility | Status |
| --- | --- | --- | --- | --- | --- |
| Philippine Political Fake News Detector | Natural language processing, machine learning | Lab 08 | 3 | 4 | Proposed |
| ML-Based Automated Building Structure Classification (Industrial/Commercial/Residential) | Deep learning and computer vision | Lab 01 | 3 | 1 | Proposed |
| Geospatial Small Business Profit Predictor | Classical machine learning (Random Forest Regressor, MAE, RMSE, R²) | Lab 01 | 4 | 3 | Proposed |
| --- | --- | --- | --- | --- | --- |
| --- | --- | --- | --- | --- | --- |

---
## Review of Related Literature List
| Topic | RRL1 | RRL2 | RRL3 | RRL4 | RRL5 |
| --- | --- | --- | --- | --- | --- |
| Philippine Political Fake News Detector | Cruz, Tan, and Cheng (2020), "Localization of fake news detection via multitask transfer learning," LREC, pp. 2596–2604, [link](https://aclanthology.org/2020.lrec-1.316/) | Jamen and Reyes (2023), "Fake news detection in Philippine news corpus using LDA and sentiment analysis with machine learning," SPP, [link](https://proceedings.spp-online.org/article/view/SPP-2023-PB-40) | --- | --- | --- |
| ML-Based Automated Building Structure Classification (Industrial/Commercial/Residential) | Hoffmann et al. (2019), "Model fusion for building type classification from aerial and street view images," *Remote Sens.*, 11(11), 1259, [doi](https://doi.org/10.3390/rs11111259) | Kang et al. (2018), "Building instance classification using street view images," *ISPRS J. Photogramm. Remote Sens.*, 145, pp. 44–59, [doi](https://doi.org/10.1016/j.isprsjprs.2018.02.006) | --- | --- | --- |
| Geospatial Small Business Profit Predictor | Tudor (2025), "A geospatial framework for retail suitability modelling and opportunity identification in Germany," *ISPRS Int. J. Geo-Inf.*, 14(9), 342, [link](https://www.mdpi.com/2220-9964/14/9/342) | Ting and Jie (2022), "Location profiling for retail-site recommendation using machine learning approach," CITIC 2022, pp. 48–67, [link](https://www.atlantis-press.com/proceedings/citic-22/125980663) | "Optimizing retail recommendation via similarity measures and machine learning approach," *JOIV*, 8(3), pp. 1192–1202, 2024, [link](https://joiv.org/index.php/joiv/article/view/2360) | Department of Trade and Industry (2023), "2023 Philippine MSME statistics in brief," [link](https://dtiwebfiles.s3.ap-southeast-1.amazonaws.com/MSME+Resources/2023+Philippine+MSME+Statistics+in+Brief_as+of+22+November+2024.pdf) | --- |
| --- | --- | --- | --- | --- | --- |
---

## Lab 01: Paradigm scan (Week 1)

### 1. Philippine Political Fake News Detector

- **Idea:** A Taglish classifier that flags false political news headlines on social media for Philippine fact-checkers and everyday users, measured by precision, recall, and macro F1-score.
- **Problem it addresses:** Who has the problem: Filipino social media users, fact-checkers such as VERA Files, Rappler Fact Check, and Tsek.ph, and journalists. What happens now: disinformation spreads faster than manual fact-checking, mostly as short headlines and memes in Taglish, a mix of Filipino and English with slang and nicknames for politicians. The gap: most detectors are trained on English and miss code-switching, and local studies use formal Tagalog articles or sentiment and topic modeling, not informal Taglish claims.
- **Closest existing work:** Cruz, Tan, and Cheng [1] released the Fake News Filipino benchmark and showed that transfer learning with ULMFiT and BERT beats traditional baselines on Tagalog fake news. Jamen and Reyes [2] used LDA topic modeling and sentiment cues with classical machine learning on a Philippine news corpus. Ours differs: we target Taglish political headlines and compare TF-IDF with logistic regression or a linear SVM against a fine-tuned multilingual transformer, both small enough for Colab.
  - [1] J. C. B. Cruz, J. A. Tan, and C. Cheng, "Localization of fake news detection via multitask transfer learning," in *Proc. 12th Lang. Resour. Eval. Conf. (LREC)*, Marseille, France, May 2020, pp. 2596–2604. [Online]. Available: https://aclanthology.org/2020.lrec-1.316/
  - [2] R. J. B. Jamen and R. C. Reyes, "Fake news detection in Philippine news corpus using LDA and sentiment analysis with machine learning," in *Proc. 41st Samahang Pisika ng Pilipinas Phys. Conf.*, Philippines, 2023, Art. no. SPP-2023-PB-40. [Online]. Available: https://proceedings.spp-online.org/article/view/SPP-2023-PB-40
- **Data needed:** Source: Fake News Filipino data (https://github.com/jcblaisecruz02/Tagalog-fake-news) plus fact-checked claims we collect. Size: 3,000 to 6,000 samples, split evenly between fake and credible. License: checked per source, and claims are collected only where a site's terms allow it. Access: download from Hugging Face or GitHub and add our claims as a CSV.
- **Compute needed:** Google Colab. A Colab T4 GPU with checkpoints on Google Drive. TF-IDF baselines run in under 5 minutes on CPU. Fine-tuning a multilingual model such as xlm-roberta-base for 3 to 5 epochs takes about 15 to 45 minutes.
- **Biggest risk:** Concept drift: the model may not generalize to unseen political stories because disinformation keeps changing through memes, sarcasm, nicknames, and code-switching. Training on earlier cycles such as 2016 or 2022 may teach it specific names and slogans, so scores look high and new claims fail.
- **Team interest:** 3/5 · **Feasibility:** 4/5

### 2. ML-Based Automated Building Structure Classification (Industrial/Commercial/Residential)

- **Idea:** A deep learning classifier that labels buildings as industrial, commercial, or residential from aerial or satellite images, street-level photos, or both, for municipal zoning and exposure mapping, measured by precision, recall, and macro F1-score.
- **Problem it addresses:** Who has the problem: municipal planning offices, zoning officers, GIS analysts, and disaster-risk teams that keep building inventories. What happens now: zoning checks and land-use updates are done by hand, so they are slow, costly, and quickly out of date. The gap: current workflows use infrequent parcel records or coarse remote sensing that misses façade cues, and single-view models confuse similar roofs or lose buildings behind trees and vehicles.
- **Closest existing work:** Hoffmann et al. [1] fuse overhead patches with street-level images in one deep model to classify building function, with gains over single-view baselines. Kang et al. [2] classify buildings from geo-tagged street-view façades linked to footprints, showing that façade cues separate classes that look alike from above. Ours differs: we assume neither full street-view coverage nor a multi-stream fusion setup. We use three classes on a Colab-sized backbone and audit failures from mixed-use buildings and occlusion.
  - [1] E. J. Hoffmann, Y. Wang, M. Werner, J. Kang, and X. X. Zhu, "Model fusion for building type classification from aerial and street view images," *Remote Sens.*, vol. 11, no. 11, Art. no. 1259, 2019, doi: 10.3390/rs11111259.
  - [2] J. Kang, M. Körner, Y. Wang, H. Taubenböck, and X. X. Zhu, "Building instance classification using street view images," *ISPRS J. Photogramm. Remote Sens.*, vol. 145, pp. 44–59, 2018, doi: 10.1016/j.isprsjprs.2018.02.006.
- **Data needed:** Source: georeferenced overhead or satellite tiles and street-level photos, paired with municipal zoning maps, OpenStreetMap (OSM) tags, QGIS layers, or field checks. Size: about 1,500 to 3,000 labeled buildings, balanced across the three classes. License: checked per provider; OSM is ODbL and needs attribution, and some map APIs restrict scraping. Access: export polygon centroids in QGIS, crop aligned tiles, and spot-check labels by hand.
- **Compute needed:** Google Colab and laptop. A Colab T4 GPU for fine-tuning a vision backbone (about 1 to 3 hours), and a laptop for QGIS tiling, CRS alignment, and inference.
- **Biggest risk:** Mixed-use buildings, such as shophouses with retail below and homes above, and roofs or façades hidden in dense areas. A hard label forces one class onto an ambiguous building, so label noise can pull macro F1 down. We would add a mixed-use class or narrow the study area.
- **Team interest:** 3/5 · **Feasibility:** 1/5

### 3. Geospatial Small Business Profit Predictor (Preferred)

- **Idea:** A two-stage tool that predicts a site's revenue from nearby anchors, competitor density, and demographics (Stage 1), then subtracts owner-entered costs to estimate profit (Stage 2), for Philippine small business owners, measured by MAE, RMSE, and R² on unseen areas.
- **Problem it addresses:** Who has the problem: Philippine micro, small, and medium enterprise (MSME) owners choosing a shop site. What happens now: many pick a site by intuition, and MSMEs provide 66.97% of national employment [3]. The gap: paid platforms use proprietary data, and open studies stop at suitability, not revenue or profit, with no check against "empty" areas that have no demand [1], [2].
- **Closest existing work:** Tudor [1] built an open suitability workflow on a 1 km census grid and OpenStreetMap points of interest in Germany. Ting and Jie [2] classified retail sites with XGBoost at about 94% accuracy. A JOIV study [4] matches candidate areas to successful benchmark sites when sales data is limited. Ours differs: we predict revenue by business type, add a profit step from owner costs, and pair low competition with demand anchors.
  - [1] C. Tudor, "A geospatial framework for retail suitability modelling and opportunity identification in Germany," *ISPRS Int. J. Geo-Inf.*, vol. 14, no. 9, Art. no. 342, 2025, doi: 10.3390/ijgi14090342. [Online]. Available: https://www.mdpi.com/2220-9964/14/9/342
  - [2] C.-Y. Ting and M. Y. Jie, "Location profiling for retail-site recommendation using machine learning approach," in *Proc. Int. Conf. Comput., Inf. Technol. Intell. Comput. (CITIC 2022)*, Cyberjaya, Malaysia, Jul. 2022, pp. 48–67, doi: 10.2991/978-94-6463-094-7_5. [Online]. Available: https://www.atlantis-press.com/proceedings/citic-22/125980663
  - [3] Department of Trade and Industry, "2023 Philippine MSME statistics in brief." [Online]. Available: https://dtiwebfiles.s3.ap-southeast-1.amazonaws.com/MSME+Resources/2023+Philippine+MSME+Statistics+in+Brief_as+of+22+November+2024.pdf
  - [4] "Optimizing retail recommendation via similarity measures and machine learning approach," *JOIV: Int. J. Inform. Vis.*, vol. 8, no. 3, pp. 1192–1202, 2024, doi: 10.62527/joiv.8.3.2360. [Online]. Available: https://joiv.org/index.php/joiv/article/view/2360
- **Data needed:** Source: OpenStreetMap points of interest, competitors, and roads; PSA barangay population and age data; revenue labels from partner shop sales, else shop density or review counts as proxies. Size: one municipality. License: OpenStreetMap is ODbL; PSA terms to be confirmed. Access: osmnx, PSA tables, owner input.
- **Compute needed:** Google Colab and laptop. scikit-learn, GeoPandas, osmnx, and SHAP on a laptop CPU; no GPU.
- **Biggest risk:** Real sales and profit records are scarce or biased, so Stage 1 may learn where shops are, not where they succeed. We reduce this with spatial cross-validation, SHAP, and stated cost assumptions.
- **Team interest:** 4/5 · **Feasibility:** 3/5
---

## Lab 02: Classical machine learning (Week 2)

- **Idea:** 
- **Problem it addresses:** 
- **Closest existing work:**
- **Data needed:** 
- **Compute needed:** 
- **Biggest risk:** 
- **Team interest:** -/5 · **Feasibility:** -/5
- **What the lab showed:** 


## Lab 03: Transfer learning (Week 3)

- **Idea:** 
- **Problem it addresses:** 
- **Data needed:** 
- **Compute needed:** 
- **Biggest risk:** 
- **Team interest:** -/5 · **Feasibility:** -/5
- **What the lab showed:** 
- **Decision:** 

## Lab 04: Retrieval-augmented generation (Week 4)

- **Idea:** 
- **Problem it addresses:** 
- **Closest existing work:** 
- **Data needed:** 
- **Compute needed:** 
- **Biggest risk:** 
- **Team interest:** -/5 · **Feasibility:** -/5
- **What the lab showed:** 
- **Decision:** 
## Lab 05: Agents and a responsible AI audit (Week 5)

- **Idea:** 
- **Problem it addresses:**
- **Closest existing work:** 
- **Data needed:** 
- **Compute needed:**
- **Biggest risk:** 
- **Team interest:** -/5 · **Feasibility:** -/5
- **Decision:** 

## Lab 06: Qubits and quantum circuits (Week 6)

- **Idea:** 
- **Problem it addresses:** 
- **Closest existing work:** 
- **Data needed:** 
- **Compute needed:** 
- **Biggest risk:** 
- **Team interest:** -/5 · **Feasibility:** -/5
- **Decision:** 

## Lab 07: Quantum algorithms and post-quantum cryptography (Week 7)

- **Idea:** 
- **Problem it addresses:** 
- **Closest existing work:** 
- **Data needed:** 
- **Compute needed:** 
- **Biggest risk:** 
- **Team interest:** -/5 · **Feasibility:** -/5
- **Decision:** 

## Lab 08: Edge AI (Week 8)

- **Idea:** 
- **Problem it addresses:** 
- **Closest existing work:** 
- **Data needed:** 
- **Compute needed:** 
- **Biggest risk:** 
- **Team interest:** -/5 · **Feasibility:** -/5
- **What the lab showed:** 
- **Decision:** 

## Lab 09: Attack, defend, or federate (Week 9)

- **Idea:** 
- **Problem it addresses:** 
- **Closest existing work:** 
- **Data needed:** 
- **Compute needed:** 
- **Biggest risk:** 
- **Team interest:** -/5 · **Feasibility:** -/5
- **What the lab showed:** 
- **Decision:** 

## Lab 10: XR, digital twins, and blockchain (Week 10)

- **Idea:** 
- **Problem it addresses:** 
- **Closest existing work:** 
- **Data needed:** 
- **Compute needed:** 
- **Biggest risk:** 
- **Team interest:** -/5 · **Feasibility:** -/5
- **Decision:** 
---

## Outcome: Proof-of-concept showcase (Week 11)

- **Riskiest assumption tested:** ---
- **Result:** ---
- **What changed in the proposal:** ---
- **Demo tag:** ---
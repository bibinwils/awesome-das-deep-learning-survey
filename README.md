# Deep Learning for Distributed Acoustic Sensing and phi-OTDR: A Survey of Methods, Datasets and Leakage-Aware Evaluation

Companion repository for the survey *Deep Learning for Distributed Acoustic Sensing and phi-OTDR: A Survey of Methods, Datasets and Leakage-Aware Evaluation* by Dr Bibin Wilson (2027). It holds the paper list, every table of the survey in machine-readable form, the figures, a fill-in checklist, and queries for running a comparable search.

## Contents

- [Paper list](#paper-list): all 165 works cited in the survey, newest first, with arXiv and DOI links.
- `references.csv`: the same references with year, type (journal or proceedings, arXiv-only, other), arXiv ID and DOI.
- `references.bib`: the same references as BibTeX (`@misc` entries; check fields before reuse).
- `tables/`: every table in the paper as CSV, with its caption in the first row. Numbers in the tables are as reported by the original authors, not re-run.
- `figures/`: the figures of the paper (PDF).
- `search/`: keyword queries and `search_counts.py`, which counts matching records on arXiv and OpenAlex. They were written after the literature was collected, so that readers can run a comparable search; they were not used to build the corpus.
- `splice-checklist-template.csv`: the 12 SPLICE items with empty fields to fill in for your own study.

## SPLICE evaluation checklist

The survey proposes SPLICE (Spatio-temporally Partitioned, Leakage-controlled, Inter-site, Calibrated and cost-aware Evaluation), a protocol for reporting deep-learning results on DAS and φ-OTDR data (Section 12.4). It has four split tiers, from the random window split used by most published results (SPLICE-0) through event-blocked (SPLICE-1) and space-time blocked splits with guard bands (SPLICE-2) to leave-one-site-out (SPLICE-3), plus an open-set add-on (SPLICE-OS) that combines with any tier; the tiers are in [`tables/table-13.csv`](tables/table-13.csv). The 12-item checklist asks for data provenance (S1), released split code with augmentation after splitting (S2), guard bands (S3), test-free model selection (S4), repetition over at least five seeds or folds (S5), class-balanced metrics (S6), nuisance alarm rates on continuous data (S7), label-budget curves (S8), open-set metrics (S9), calibration (S10), localisation and seismology metrics against independent picks (S11) and cost, with fiber length processed in real time as the headline number (S12). A paper states the highest tier it meets, for example "SPLICE-2 on Brno, SPLICE-0 on BJTU". The results it applies to are in [`tables/table-11.csv`](tables/table-11.csv) (BJTU) and [`tables/table-12.csv`](tables/table-12.csv) (Brno), the datasets and their split protocols in [`tables/table-2.csv`](tables/table-2.csv), and the robustness evidence in [`tables/table-8.csv`](tables/table-8.csv). SPLICE is a proposal that has not been validated experimentally; the cheapest first test is to score one model on the Brno set under SPLICE-0, SPLICE-1 and SPLICE-2. Issues and pull requests that apply the checklist to new papers or datasets are welcome.

## Tables

| File | Caption | Rows |
| --- | --- | --- |
| [table-1](tables/table-1.csv) | Table 1. Positioning against existing reviews (scope as stated by each review). | 17 |
| [table-2](tables/table-2.csv) | Table 2. DAS and φ-OTDR datasets. Private sets and restrictions on access are noted where the source states them. Counts as stated by the source; differences between papers are noted; n/r = not reported. | 21 |
| [table-3](tables/table-3.csv) | Table 3. Representation families and their trade-offs. | 5 |
| [table-4](tables/table-4.csv) | Table 4. Representative methods placed in the taxonomy (46 entries). Paradigm codes: S supervised (S episodic: metric or meta-learning, trained or tested on few-shot episodes), SS semi-supervised, SSL self-supervised, FM foundation-model adaptation; + marks a combination. Years are those of the first arXiv posting or, without one, of publication. The last column gives the hardest robustness setting evaluated and the hardware on which the paper runs or times the trained model (n/r = none given, including papers that name hardware only for training or for experiments in general; – = full text not available to us). Numbers are in Sections 6 to 12. | 46 |
| [table-5](tables/table-5.csv) | Table 5. Self-supervised and foundation-model works for DAS (as reported, not re-run). | 8 |
| [table-6](tables/table-6.csv) | Table 6. Deep denoisers for DAS (as reported, not re-run; CWT = continuous wavelet transform, VSP = vertical seismic profile). | 8 |
| [table-7](tables/table-7.csv) | Table 7. Seismology results (as reported, not re-run; metrics differ by row). | 9 |
| [table-8](tables/table-8.csv) | Table 8. Robustness evidence (as reported, not re-run; n/r = not reported). | 9 |
| [table-9](tables/table-9.csv) | Table 9. Efficiency results (as reported, not re-run; hardware differs by row; n/r = not reported). | 9 |
| [table-10](tables/table-10.csv) | Table 10. Language-supervised models applied to fiber sensing (as reported, not re-run). | 2 |
| [table-11](tables/table-11.csv) | Table 11. Reported results on the BJTU φ-OTDR dataset [8] (6 classes). As reported, not re-run; n/r = not reported. | 16 |
| [table-12](tables/table-12.csv) | Table 12. Reported results on the Brno DAS dataset [9] (9 classes). As reported, not re-run. | 4 |
| [table-13](tables/table-13.csv) | Table 13. SPLICE tiers. | 5 |

## Running a comparable search

```
python3 search/search_counts.py search/queries.json --since 2017-01-01 --until 2026-12-18
```

The script needs only the Python standard library and network access to export.arxiv.org and api.openalex.org. It counts records published between the two dates.

## Contributing

Corrections, missing papers and new results are welcome as issues or pull requests. Please cite the original paper for every number you add.

## Citation

```
@misc{wilson2027das,
  title  = {{Deep Learning for Distributed Acoustic Sensing and phi-OTDR: A Survey of Methods, Datasets and Leakage-Aware Evaluation}},
  author = {Bibin Wilson},
  year   = {2027},
  url    = {https://github.com/bibinwils/awesome-das-deep-learning-survey}
}
```

## Paper list

### 2026

- [3] A. R. Saidin and I. M. Nawi, "Machine learning for distributed acoustic and fibre-optic sensing in infrastructure monitoring: a systematic review (2015-2025)," Int. J. Advanced Computer Science and Applications, vol. 17, no. 8, pp. 419-428, 2026.
- [7] X. Dong, Z. Yuan, C. Wei, W. Yu, S. Dong, J. Lin, "A review of deep-learning-based seismic data denoising and its promising paradigm shift to foundation models," preprint, arXiv:2609.34530, 2026. [arXiv](https://arxiv.org/abs/2609.34530)
- [12] E. E. Ramirez-Torres, J. Macias-Guarasa, D. Pizarro, J. Tejedor, et al., "A distributed acoustic sensing dataset for vessel detection and localization in submarine cable protection," preprint, arXiv:2607.28306, 2026. [arXiv](https://arxiv.org/abs/2607.28306)
- [13] E. E. Ramirez-Torres, J. Macias-Guarasa, D. Pizarro, J. Tejedor, et al., "Vessel detection and localization using distributed acoustic sensing in submarine optical fiber cables," IEEE J. Sel. Topics Appl. Earth Obs. Remote Sens., vol. 19, pp. 27946-27965, 2026. DOI: 10.1109/JSTARS.2026.3716768. arXiv:2509.11614. [arXiv](https://arxiv.org/abs/2509.11614) · [DOI](https://doi.org/10.1109/JSTARS.2026.3716768)
- [15] G. M. Bocchini, E. Bozzi, M. P. Roth, S. Gaviano, G. Pascucci, F. Grigoli, E. Biondi, E. Sokos, R. M. Harrington, "Earthquake catalog and continuous waveforms from a two-week distributed acoustic sensing experiment on Kefalonia Island, Greece," Earth System Science Data, vol. 18, pp. 4677-4695, 2026. DOI: 10.5194/essd-18-4677-2026. [DOI](https://doi.org/10.5194/essd-18-4677-2026)
- [17] Y. Gao, Y. Tao, X. Zhang, J. Duan, et al., Y. Wan, Z. He, "Edge intelligence for distributed acoustic sensing with ultracompact neural networks" (DAS-NanoNet, OmniDAS), preprint, arXiv:2610.39892, 2026. [arXiv](https://arxiv.org/abs/2610.39892)
- [18] J. Münchmeyer, H. Xiao, F. Tilmann, "SeisBench DAS: a machine learning framework for distributed acoustic sensing," preprint, arXiv:2609.07558, 2026. [arXiv](https://arxiv.org/abs/2609.07558)
- [22] M. C. Yeke, S. Sirin, K. Yuksel, A. Gumus, "Φ-OTDR event detection using image-based data transformation and deep learning," Pattern Analysis and Applications, vol. 29, no. 3, 114, 2026. DOI: 10.1007/s10044-026-01694-z. arXiv:2512.05830. [arXiv](https://arxiv.org/abs/2512.05830) · [DOI](https://doi.org/10.1007/s10044-026-01694-z)
- [28] M. Dione, J. Lonlac, H. Louis, A. Fleury, S. Lecoeuche, "DAStatFormer: a hybrid multibranch transformer with statistical feature integration for DAS-based pattern recognitions," in Pattern Recognition, Lecture Notes in Computer Science, Springer, pp. 185-200, 2026. DOI: 10.1007/978-3-032-31927-2_13. arXiv:2606.00081. [arXiv](https://arxiv.org/abs/2606.00081) · [DOI](https://doi.org/10.1007/978-3-032-31927-2_13)
- [29] Z. Lin, F. Cheng, Z. Deng, L. Xie, "Frequency-time integrated transformer for event recognition in complex distributed acoustic sensing environments" (FTIformer), IEEE Internet of Things Journal, vol. 13, no. 7, pp. 14229-14237, 2026. DOI: 10.1109/JIOT.2025.3648757. [DOI](https://doi.org/10.1109/JIOT.2025.3648757)
- [31] I. Fakhruzi, M. Titos, C. Benítez, L. García, "Distributed acoustic sensing for urban traffic monitoring: spatio-temporal attention in recurrent neural networks," preprint, arXiv:2603.13903, 2026. [arXiv](https://arxiv.org/abs/2603.13903)
- [35] J. Duan, J. Chen, Z. He, "DAS-MAE: a self-supervised framework for universal and high-performance representation learning of distributed acoustic sensing," J. Lightwave Technol., vol. 44, no. 7, pp. 2544-2556, 2026. DOI: 10.1109/JLT.2025.3630138. arXiv:2506.04552. [arXiv](https://arxiv.org/abs/2506.04552) · [DOI](https://doi.org/10.1109/JLT.2025.3630138)
- [36] J. Duan, J. Chen, Z. He, "A cross-modal pre-training framework with video data for improving performance and generalization of distributed acoustic sensing" (DAS-MAEv2), Science China Information Sciences, vol. 69, no. 10, 202303, 2026. DOI: 10.1007/s11432-025-4792-6. arXiv:2511.09342. [arXiv](https://arxiv.org/abs/2511.09342) · [DOI](https://doi.org/10.1007/s11432-025-4792-6)
- [37] K. Gui, H. Ren, S. Shi, J. Lu, C. Yu, Q. Cao, G. Gu, Q. Xuan, "A foundation model for DAS signal recognition and visual prompt tuning of the pre-trained model for downstream tasks" (MAEPD), preprint, arXiv:2508.04316, 2025 (figures in this survey are from this version); revised version with adapter-based prompt tuning: "MAEPD: a foundation model for distributed acoustic sensing signal recognition via masked autoencoder pre-training and adapter-based prompt tuning," Sensors, vol. 26, no. 7, 2057, 2026. DOI: 10.3390/s26072057. [arXiv](https://arxiv.org/abs/2508.04316) · [DOI](https://doi.org/10.3390/s26072057)
- [40] A. B. Kose, M. S. Catal, M. C. Yeke, K. Yuksel, A. Gumus, "Vision-language model-based phase-OTDR event classification," preprint, arXiv:2611.20841, 2026. [arXiv](https://arxiv.org/abs/2611.20841)
- [48] C. Zhang, W. Zhu, B. A. Romanowicz, R. M. Allen, K. Soga, Y. Wu, "Long-term marine acoustic and seismic monitoring using distributed acoustic sensing and deep learning" (DASNet), Communications Earth & Environment, 2026. DOI: 10.1038/s43247-026-04300-6. arXiv:2603.14844 (figures in this survey are quoted from arXiv v2, July 2026). [arXiv](https://arxiv.org/abs/2603.14844) · [DOI](https://doi.org/10.1038/s43247-026-04300-6)
- [49] H. Xiao, F. Tilmann, M. van den Ende, D. Rivet, A. Loureiro, T. Tsuji, et al., "DeepSubDAS: an earthquake phase picker from submarine distributed acoustic sensing data," Geophysical Journal International, vol. 245, no. 2, ggag061, 2026. DOI: 10.1093/gji/ggag061. Earlier EarthArXiv preprint, DOI: 10.31223/X5R75J. [DOI](https://doi.org/10.1093/gji/ggag061)
- [54] A. N. Ribeiro, F. R. L. Lobato, J. C. W. A. Costa, P. Monti, C. Natalino, "Towards generalizable ML-based event recognition using Φ-OTDR and Siamese networks," in Proc. 30th Int. Conf. Optical Network Design and Modelling (ONDM), 2026. DOI: 10.23919/ONDM68511.2026.11618795. [DOI](https://doi.org/10.23919/ONDM68511.2026.11618795)
- [60] Z. Luo, H. Wu, Z. Ge, M. Tang, "Real-time distributed optical fiber vibration recognition via extreme lightweight model and cross-domain distillation," preprint, arXiv:2507.20587, 2025 (carries an Optica Publishing Group copyright line; no journal version found as of December 2026). [arXiv](https://arxiv.org/abs/2507.20587)
- [93] Y. Wang, X. Chen, Y. Liu, G. Jin, P. Liu, C. Qu, "Label-efficient event recognition for Φ-OTDR distributed acoustic sensing using self-supervised spatiotemporal pre-training and bidirectional Mamba2," Optics Express, vol. 34, no. 12, pp. 21207-21226, 2026. DOI: 10.1364/OE.599213. [DOI](https://doi.org/10.1364/OE.599213)
- [100] W. Zeng, Z. Fan, Y. Sun, W. Chen, Q. Hong, Z. Shen, G. Zeng, Y. Chen, "Learning Φ-OTDR signal representations via self-supervised distillation for few-shot event recognition," Optics & Laser Technology, vol. 203, 115911, 2026. DOI: 10.1016/j.optlastec.2026.115911. [DOI](https://doi.org/10.1016/j.optlastec.2026.115911)
- [104] A. Zhang, Y. Xiao, "Hybrid data augmentation and VGGish-BiLSTM-Attention model fusion for small-sample φ-OTDR event recognition," Applied Optics, vol. 65, no. 24, pp. 8095-8112, 2026. DOI: 10.1364/AO.599832. [DOI](https://doi.org/10.1364/AO.599832)
- [138] J. Shen, T. Zhu, "Unsupervised characterization of rain-induced seismic noise in urban fiber-optic networks using deep embedded clustering," Water Resources Research, vol. 62, no. 1, e2025WR041137, 2026.
- [147] L. Xie, J. Qiu, H. Wang, H. Huang, S. Han, H. Peng, H. Wu, Y. Wu, "Review of DAS for monitoring industrial infrastructures," Photonic Sensors, vol. 16, no. 1, 9560010, 2026. DOI: 10.26599/PhoS.2026.9560010. [DOI](https://doi.org/10.26599/PhoS.2026.9560010)
- [151] J. Zhao, U. bin Waheed, J. Sun, Y. Cui, N. Savva, E. Verschuur, "Parameter-efficient adaptation of pre-trained vision foundation models for active and passive seismic data denoising," preprint, arXiv:2605.10953, 2026. [arXiv](https://arxiv.org/abs/2605.10953)
- [152] N. Iqbal, I. B. A. Aziz, H. S. B. Hakimi, M. F. Raza, A. Rashid, "Machine learning and deep learning for earthquake monitoring: a systematic review of distributed acoustic sensing applications," Sensors, vol. 26, no. 17, 5542, 2026. DOI: 10.3390/s26175542. [DOI](https://doi.org/10.3390/s26175542)
- [153] A. Leal-Junior, M. Silveira, S. Kepak, J. Nedoma, R. Martinek, C. Marques, "Comprehensive review of distributed acoustic sensing technology: principles, configurations, applications and emerging trends," Opto-Electronic Advances, vol. 9, no. 10, 250290, 2026. DOI: 10.29026/oea.2026.250290. [DOI](https://doi.org/10.29026/oea.2026.250290)
- [154] H. A. Zain and K. K. Qureshi, "Review of conventional and deep learning assisted methods for distributed acoustic sensing denoising," Discover Sensors, vol. 2, no. 1, 41, 2026. DOI: 10.1007/s44397-026-00073-x. [DOI](https://doi.org/10.1007/s44397-026-00073-x)
- [155] É. Awwad, M. Freire Hermelo, D. Prato, P. Pruvost, P. K. Choudhury, Y. Jaouën, R. Gabet, H. Huang, "Distributed acoustic sensing over deployed telecommunication fiber networks: challenges, opportunities and recent advances," preprint, arXiv:2609.26136, 2026. [arXiv](https://arxiv.org/abs/2609.26136)
- [156] H. Dalgleish, R. Mestre, H. Wheatley, A. Y. T. Chan, M. Yanishevskaya, D. Grimes, S. Hart, S. Astakhov, M. Ryan, D. Smith, A. Anikina, C. Davies-Tyrie, G. Audone, M. Belal, L. Cook, "Informing research priorities for distributed acoustic sensing: insights from a citizens' panel," preprint (SOUNDSCALE project report), arXiv:2611.06584, 2026. DOI: 10.5281/zenodo.23664714. [arXiv](https://arxiv.org/abs/2611.06584) · [DOI](https://doi.org/10.5281/zenodo.23664714)
- [158] Y. Wan, H. Wang, X. Yu, J. Chen, X. Fan, Z. He, "Towards a physics-informed network paradigm with data generation and background noise removal for different distributed acoustic sensing applications," Light: Science & Applications, vol. 15, no. 1, 281, 2026. DOI: 10.1038/s41377-026-02295-5. arXiv:2506.21952. [arXiv](https://arxiv.org/abs/2506.21952) · [DOI](https://doi.org/10.1038/s41377-026-02295-5)
- [159] Z. Zhang, M. Yu, H. Tao, Z. Pan, N. Sun, M. Sun, "Support-gated spatial evidence rejection for open-set event recognition in distributed acoustic sensing," Sensors, vol. 26, no. 22, 7313, 2026. DOI: 10.3390/s26227313. [DOI](https://doi.org/10.3390/s26227313)
- [160] O. M. Saad and T. Alkhalifah, "Distributed acoustic sensing denoising using a self-supervised conditional diffusion model," Geophysical Prospecting, vol. 74, no. 3, e70154, 2026. DOI: 10.1111/1365-2478.70154. [DOI](https://doi.org/10.1111/1365-2478.70154)
- [161] H. Tang, S. Cheng, X. Zeng, W. Mao, "Mean-teacher-guided iterative data refinement for self-supervised distributed acoustic sensing data denoising," preprint, arXiv:2612.26420, 2026. [arXiv](https://arxiv.org/abs/2612.26420)
- [162] E. Biondi, G. Tepp, E. Yu, J. K. Saunders, V. Yartsev, M. Black, M. Watkins, A. Bhaskaran, R. Bhadha, Z. Zhan, A. L. Husker, "Real-time processing of distributed acoustic sensing data for earthquake monitoring operations," Seismological Research Letters, vol. 97, no. 5, pp. 3304-3316, 2026. DOI: 10.1785/0220250208. arXiv:2505.24077. [arXiv](https://arxiv.org/abs/2505.24077) · [DOI](https://doi.org/10.1785/0220250208)
- [163] Q. Hou, H. Zhang, G. Xiao, P. Zhang, Z. Jia, "Physically consistent risk calibration for open-world alarm filtering in distributed optical fiber sensing," Sensors, vol. 26, no. 16, 5174, 2026. DOI: 10.3390/s26165174. [DOI](https://doi.org/10.3390/s26165174)
- [164] I. A. Aziz, I. V. Paputungan, S. M. Shuhidan, M. S. B. Shahabudin, R. A. Khan, "Event classification in distributed acoustic sensing data: multi-representation feature engineering with leakage-controlled benchmarking," International Journal of Intelligent Engineering and Systems, vol. 19, no. 12, 2026. DOI: 10.22266/ijies2026.1231.08. [DOI](https://doi.org/10.22266/ijies2026.1231.08)

### 2025

- [1] L. Shao, J. Zhang, X. Chen, D. Xu, H. Gu, Q. Mu, F. Yu, et al., "Artificial intelligence-driven distributed acoustic sensing technology and engineering application," PhotoniX, vol. 6, 4, 2025. DOI: 10.1186/s43074-025-00160-z. [DOI](https://doi.org/10.1186/s43074-025-00160-z)
- [2] D. Wu, Q.-Q. Liang, B.-X. Hu, et al., "Research progress of event intelligent perception based on DAS," Sensors, vol. 25, no. 16, 5052, 2025. DOI: 10.3390/s25165052. [DOI](https://doi.org/10.3390/s25165052)
- [6] A. Rashid, B. N. Tackie-Otoo, A. H. Abdul Latiff, et al., "Research advances on distributed acoustic sensing technology for seismology," Photonics, vol. 12, no. 3, 196, 2025. DOI: 10.3390/photonics12030196. [DOI](https://doi.org/10.3390/photonics12030196)
- [9] A. Tomašov, P. Záviška, P. Dejdar, O. Klíčník, T. Horváth, P. Münster, "Comprehensive dataset for event classification using distributed acoustic sensing (DAS) systems," Scientific Data, vol. 12, 793, 2025. DOI: 10.1038/s41597-025-05088-4; data on figshare, DOI: 10.6084/m9.figshare.27004732. [DOI](https://doi.org/10.1038/s41597-025-05088-4)
- [11] W. Huang, S. Chen, Y. Wu, R. Li, T. Li, Y. Huang, X. Cao, Z. Li, "DAShip: a large-scale annotated dataset for ship detection using distributed acoustic sensing technique," IEEE J. Sel. Topics Appl. Earth Obs. Remote Sens., vol. 18, pp. 4093-4107, 2025. DOI: 10.1109/JSTARS.2024.3525082. [DOI](https://doi.org/10.1109/JSTARS.2024.3525082)
- [26] J. Kang, P. Han, Y. Chun, X. Wang, L. Gong, "TransformDAS: mapping Φ-OTDR signals to Riemannian manifold for robust classification," preprint, arXiv:2502.02428, 2025 (version 1); version 2 is retitled "RIE-SenseNet: Riemannian manifold embedding of multi-source industrial sensor signals for robust pattern recognition" and lists X. Wang, P. Han, J. Kang, W. Pan, L. Gong as authors. [arXiv](https://arxiv.org/abs/2502.02428)
- [27] X. Lan, X. Li, Y. Teng, "An attention-enhanced Φ-OTDR event recognition framework for edge-based distributed acoustic sensing," preprint, arXiv:2509.19281, 2025. [arXiv](https://arxiv.org/abs/2509.19281)
- [30] S. Shi and Q. Zong, "Benchmarking machine learning methods for distributed acoustic sensing," preprint, arXiv:2503.20681, 2025. [arXiv](https://arxiv.org/abs/2503.20681)
- [32] J. Fernández-Carabantes, M. Titos, L. D'Auria, J. García, L. García, C. Benítez, "RNN-DAS: a new deep learning approach for detection and real-time monitoring of volcano-tectonic events using distributed acoustic sensing," J. Geophys. Res. Solid Earth, vol. 130, no. 9, e2025JB031756, 2025. DOI: 10.1029/2025JB031756. arXiv:2503.11622. [arXiv](https://arxiv.org/abs/2503.11622) · [DOI](https://doi.org/10.1029/2025JB031756)
- [33] A. Kozmin, O. Kalashev, A. Chernenko, A. Redyuk, "Semi-supervised learned autoencoder for classification of events in distributed fibre acoustic sensors," Sensors, vol. 25, no. 12, 3730, 2025. DOI: 10.3390/s25123730. [DOI](https://doi.org/10.3390/s25123730)
- [34] T. Zhang, X. Peng, Y. Liu, K. Yin, P. Li, "A contrastive representation learning method for event classification in Φ-OTDR systems," Sensors, vol. 25, no. 15, 4744, 2025. DOI: 10.3390/s25154744. [DOI](https://doi.org/10.3390/s25154744)
- [38] Q. Ding, Z. Shen, W. Zhu, B. Liu, "DASFormer: self-supervised pretraining for earthquake monitoring," Visual Intelligence, vol. 3, no. 1, 14, 2025. DOI: 10.1007/s44267-025-00085-y. [DOI](https://doi.org/10.1007/s44267-025-00085-y)
- [39] J. Sun, S. Han, W. Kohno, C. Chen, "CLAP-S: support set based adaptation for downstream fiber-optic acoustic recognition," in Proc. IEEE ICASSP, 2025. DOI: 10.1109/ICASSP49660.2025.10887829. arXiv:2501.09877. [arXiv](https://arxiv.org/abs/2501.09877) · [DOI](https://doi.org/10.1109/ICASSP49660.2025.10887829)
- [43] Q. Shi, M. A. Denolle, Y. Ni, E. F. Williams, N. You, "Denoising offshore distributed acoustic sensing using masked auto-encoders to enhance earthquake detection," J. Geophys. Res. Solid Earth, vol. 130, no. 2, e2024JB029728, 2025. DOI: 10.1029/2024JB029728. [DOI](https://doi.org/10.1029/2024JB029728)
- [55] Y. He, H. Zhang, Q. Song, L. Lei, Z. Zeng, H. He, H. Wu, "DUPLE: an intelligent cross-deployment recognition framework for fiber-optic perimeter security under scarce target labels," preprint, arXiv:2511.17902, 2025. [arXiv](https://arxiv.org/abs/2511.17902)
- [57] X. Chen, H. Gu, J. Zhang, W. Lin, F. Yu, D. Xu, L. Shao, "Improve the negative effects of unknown disturbance on the event recognition for Phi-OTDR," Proc. SPIE, vol. 13542, 1354255, 2025. DOI: 10.1117/12.3057175. [DOI](https://doi.org/10.1117/12.3057175)
- [59] Z. Luo, H. Wu, Z. Ge, M. Tang, "Real-time event recognition of long-distance distributed vibration sensing with knowledge distillation and hardware acceleration," IEEE Internet of Things Journal, vol. 12, no. 11, pp. 17896-17905, 2025. DOI: 10.1109/JIOT.2025.3539339. arXiv:2408.03647. [arXiv](https://arxiv.org/abs/2408.03647) · [DOI](https://doi.org/10.1109/JIOT.2025.3539339)
- [61] F. Yu, K. Di, W. Chen, S. Yan, Y. Yao, S. Chen, X. Zhang, Y. Zhang, N. Zou, W. Jiang, "Time-wavelength multiplexed photonic neural network accelerator for distributed acoustic sensing systems," Advanced Photonics, vol. 7, no. 2, 026008, 2025. DOI: 10.1117/1.AP.7.2.026008. [DOI](https://doi.org/10.1117/1.AP.7.2.026008)
- [62] K. Alexoudis, L. Silvestre, T. Huiskamp, J. Müller, V. Sleiffer, F. Azendorf, S. Jansen, C. Okonkwo, T. Bradley, "Precise localization of high-voltage breakdown events using φ-optical time-domain reflectometry on an optical ground wire," in Proc. European Conf. Optical Communications (ECOC), pp. 1-4, 2025. DOI: 10.1109/ECOC66593.2025.11263421. arXiv:2511.18130. [arXiv](https://arxiv.org/abs/2511.18130) · [DOI](https://doi.org/10.1109/ECOC66593.2025.11263421)
- [96] L. Wang, R. Cheng, F. Feng, L. Xu, "Open-set event recognition based on contrastive prototype learning for distributed optical fiber acoustic sensing system," IEEE Sensors Journal, vol. 25, no. 19, pp. 36139-36146, 2025. DOI: 10.1109/JSEN.2025.3596580. [DOI](https://doi.org/10.1109/JSEN.2025.3596580)
- [99] L. Hu, Y. Li, Y. Qin, K. Yu, "Few-shot Φ-OTDR event identification based on attention prototypical network," Proc. SPIE, vol. 13542, 2025. DOI: 10.1117/12.3056981. [DOI](https://doi.org/10.1117/12.3056981)
- [101] W. Cheng, Q. Zhang, S. Wen, B. Zhu, Q. Hu, Z. Zhang, "Φ-GLMAE: global-local masked autoencoder for Φ-OTDR event classification," Measurement Science and Technology, vol. 36, no. 6, 066108, 2025. DOI: 10.1088/1361-6501/adcf3e. [DOI](https://doi.org/10.1088/1361-6501/adcf3e)
- [102] J. Duan, J. Chen, Z. He, "Inter-sequence-attention transformer network for distributed fiber-optic sensing signal recognition," Optical Fiber Technology, vol. 91, 104171, 2025. DOI: 10.1016/j.yofte.2025.104171. [DOI](https://doi.org/10.1016/j.yofte.2025.104171)
- [103] Y. Li, Y. Qin, L. Hu, H. Wu, K. Yu, "DASFormer: a long sensing sequence classification and recognition model for phase-sensitive optical time domain reflectometers," IEEE Sensors Journal, vol. 25, no. 7, pp. 11041-11051, 2025. DOI: 10.1109/JSEN.2025.3537177. [DOI](https://doi.org/10.1109/JSEN.2025.3537177)
- [109] W. Lin, D. Wu, B. Boulet, "φ-OTDR event detection via contrastive language-image pre-training," in Optica Advanced Photonics Congress (SPPCom), paper SpTh1F.4, 2025. DOI: 10.1364/SPPCom.2025.SpTh1F.4. [DOI](https://doi.org/10.1364/SPPCom.2025.SpTh1F.4)
- [135] B. Paap, V. Vandeweijer, J.-D. van Wees, D. Kraaijpoel, "Leveraging distributed acoustic sensing for monitoring vessels using submarine fiber-optic cables," Applied Ocean Research, vol. 154, 104422, 2025.
- [137] Q. Goestchel, W. S. D. Wilcock, S. Abadi, "Enhancing fin whale vocalizations in distributed acoustic sensing data," J. Acoust. Soc. Am., vol. 157, no. 5, pp. 3655-3666, 2025.
- [139] Y. Gou, R. M. Allen, W. Zhu, T. Taira, L.-W. Chen, "Leveraging submarine DAS arrays for offshore earthquake early warning: a case study in Monterey Bay, California," Bull. Seismol. Soc. Am., vol. 115, no. 2, pp. 516-532, 2025.
- [142] P. Dejdar, O. Mokry, P. Munster, T. Horvath, J. Schimmel, "Distributed acoustic sensing of sounds in audible spectrum in realistic optical cable infrastructure," Scientific Data, vol. 12, 783, 2025. DOI: 10.1038/s41597-025-05119-0. [DOI](https://doi.org/10.1038/s41597-025-05119-0)
- [148] J. Deng, L. Jin, H. Wang, Z. Zhang, Y. Liu, F. Meng, J. Wang, Z. Li, J. Wu, "Distributed acoustic sensing for road traffic monitoring: principles, signal processing, and emerging applications," Infrastructures, vol. 10, no. 9, 228, 2025. DOI: 10.3390/infrastructures10090228. [DOI](https://doi.org/10.3390/infrastructures10090228)
- [149] F. Fuchs, M. R. Fernandez, N. Ettrich, J. Keuper, "Foundation models for seismic data processing: an extensive review," preprint, arXiv:2503.24166, 2025. [arXiv](https://arxiv.org/abs/2503.24166)
- [157] L. Shao, J. Sun, J. Zhang, Q. Mu, X. Shi, Y. Zhuo, G. Shao, P. Zhang, N. Zhu, C. Qiu, S. Lu, X. Lai, "Distributed acoustic sensing system integrable with AI agents," Opto-Electronics Plus, vol. 1, no. 3, 250012, 2025. DOI: 10.67704/oep.2025.250012. [DOI](https://doi.org/10.67704/oep.2025.250012)
- [165] R. Zhong, C.-Y. Chiang, M. Jaber, R. De Wilde, P. Hayward, "Intelligent travel activity monitoring: generalized distributed acoustic sensing approaches," preprint, arXiv:2506.10237, 2025. [arXiv](https://arxiv.org/abs/2506.10237)

### 2024

- [16] J. Kang, F. Walter, P. Paitz, J. Aichele, P. Edme, L. Meier, A. Fichtner, "Automatic monitoring of rock-slope failures using distributed acoustic sensing and semi-supervised learning," Geophysical Research Letters, vol. 51, no. 19, e2024GL110672, 2024. DOI: 10.1029/2024GL110672. [DOI](https://doi.org/10.1029/2024GL110672)
- [24] Y. Zeng, J. Zhang, Y. Zhong, L. Deng, M. Wang, "STNet: a time-frequency analysis-based intrusion detection network for distributed optical fiber acoustic sensing systems," Sensors, vol. 24, no. 5, 1570, 2024. DOI: 10.3390/s24051570. [DOI](https://doi.org/10.3390/s24051570)
- [25] Y. Li, X. Cao, W. Ni, K. Yu, "A deep learning model enabled multi-event recognition for distributed optical fiber sensing," Science China Information Sciences, vol. 67, no. 3, 132404, 2024. DOI: 10.1007/s11432-023-3896-4. [DOI](https://doi.org/10.1007/s11432-023-3896-4)
- [42] S. Lapins, A. Butcher, J.-M. Kendall, T. S. Hudson, A. L. Stork, M. J. Werner, J. Gunning, A. M. Brisbourne, "DAS-N2N: machine learning distributed acoustic sensing (DAS) signal denoising without clean data," Geophysical Journal International, vol. 236, no. 2, pp. 1026-1041, 2024. DOI: 10.1093/gji/ggad460. arXiv:2304.08120. [arXiv](https://arxiv.org/abs/2304.08120) · [DOI](https://doi.org/10.1093/gji/ggad460)
- [44] S. Konietzny, V. H. Lai, M. S. Miller, J. Townend, S. Harmeling, "Unsupervised coherent noise removal from seismological distributed acoustic sensing data," J. Geophys. Res. Machine Learning and Computation, vol. 1, no. 4, e2024JH000356, 2024. DOI: 10.1029/2024JH000356. [DOI](https://doi.org/10.1029/2024JH000356)
- [45] O. M. Saad, M. Ravasi, T. Alkhalifah, "Noise attenuation in distributed acoustic sensing data using a guided unsupervised deep learning network," Geophysics, vol. 89, no. 6, pp. V573-V587, 2024. DOI: 10.1190/geo2024-0109.1. arXiv:2405.07660. [arXiv](https://arxiv.org/abs/2405.07660) · [DOI](https://doi.org/10.1190/geo2024-0109.1)
- [52] P. Yu, T. Zhu, C. Marone, D. Elsworth, M. Yu, "DASEventNet: AI-based microseismic detection on distributed acoustic sensing data from the Utah FORGE well 16A(78)-32 hydraulic stimulation," J. Geophys. Res. Solid Earth, vol. 129, no. 9, e2024JB029102, 2024. DOI: 10.1029/2024JB029102. [DOI](https://doi.org/10.1029/2024JB029102)
- [53] E. Al-Hemyari, O. Collet, K. Tertyshnikov, R. Pevzner, "Supervised deep learning for detecting and locating passive seismic events recorded with DAS: a case study," Sensors, vol. 24, no. 21, 6978, 2024. DOI: 10.3390/s24216978. [DOI](https://doi.org/10.3390/s24216978)
- [56] H. V. Luong, N. Deligiannis, R. Wilhelm, B. Drapp, "Few-shot classification with meta-learning for urban infrastructure monitoring using distributed acoustic sensing," Sensors, vol. 24, no. 1, 49, 2024. DOI: 10.3390/s24010049. [DOI](https://doi.org/10.3390/s24010049)
- [74] A. Gu and T. Dao, "Mamba: linear-time sequence modeling with selective state spaces," in Proc. Conf. on Language Modeling (COLM), 2024. arXiv:2312.00752. [arXiv](https://arxiv.org/abs/2312.00752)
- [94] I. Kamanga, G. Zhu, Z. Wang, F. Liu, X. Zhou, "Enhancing Φ-OTDR vibration event classification by stacking MFCCs and differential phase features using CNNs," Optical Fiber Technology, vol. 88, 104032, 2024. DOI: 10.1016/j.yofte.2024.104032. [DOI](https://doi.org/10.1016/j.yofte.2024.104032)
- [97] X. Hu, H. Dong, Y. Kong, H. Yang, D. Zhang, "Effective zero-shot learning method for event classification in Φ-OTDR sensing systems," Optics Express, vol. 32, no. 20, pp. 35495-35512, 2024. DOI: 10.1364/OE.537940. [DOI](https://doi.org/10.1364/OE.537940)
- [105] L. Hu, W. Ni, Y. Li, K. Yu, Y. Qin, "Enhancing Φ-OTDR classification performance through event augmentation," Optics Communications, vol. 569, 130818, 2024. DOI: 10.1016/j.optcom.2024.130818. [DOI](https://doi.org/10.1016/j.optcom.2024.130818)
- [115] M. A. Rahman, S. Jamal, H. Taheri, "A deep LSTM-sliding window model for real-time monitoring of railroad conditions using distributed acoustic sensing (DAS)," in Proc. 2024 Joint Rail Conference (JRC 2024), 2024. DOI: 10.1115/JRC2024-124137. [DOI](https://doi.org/10.1115/JRC2024-124137)
- [116] M. A. Rahman, H. Taheri, F. Dababneh, S. S. Karganroudi, S. Arhamnamazi, "A review of distributed acoustic sensing applications for railroad condition monitoring," Mechanical Systems and Signal Processing, vol. 208, 110983, 2024. DOI: 10.1016/j.ymssp.2023.110983. [DOI](https://doi.org/10.1016/j.ymssp.2023.110983)
- [141] A. Wuestefeld, Z. J. Spica, K. Aderhold, H.-H. Huang, K.-F. Ma, V. H. Lai, et al., "The global DAS month of February 2023," Seismological Research Letters, vol. 95, no. 3, pp. 1569-1577, 2024.
- [143] Z. Shen, W. Wu, "Ocean bottom distributed acoustic sensing for oceanic seismicity detection and seismic ocean thermometry," J. Geophys. Res. Solid Earth, vol. 129, no. 3, e2023JB027799, 2024.
- [150] Q. Liu and J. Ma, "Foundation models for geophysics: review and perspective," preprint, arXiv:2406.03163, 2024. [arXiv](https://arxiv.org/abs/2406.03163)

### 2023

- [8] X. Cao, Y. Su, Z. Jin, K. Yu, "An open dataset of φ-OTDR events with two classification models as baselines," Results in Optics, vol. 10, 100372, 2023. DOI: 10.1016/j.rio.2023.100372. [DOI](https://doi.org/10.1016/j.rio.2023.100372)
- [10] Z. J. Spica, J. Ajo-Franklin, G. C. Beroza, B. Biondi, F. Cheng, et al., "PubDAS: a PUBlic Distributed Acoustic Sensing datasets repository for geosciences," Seismological Research Letters, vol. 94, no. 2A, pp. 983-998, 2023. DOI: 10.1785/0220220279. [DOI](https://doi.org/10.1785/0220220279)
- [21] C. E. Kayan, K. Yuksel Aldogan, A. Gumus, "Intensity and phase stacked analysis of a Φ-OTDR system using deep transfer learning and recurrent neural networks," Applied Optics, vol. 62, no. 7, pp. 1753-1764, 2023. DOI: 10.1364/AO.481757. arXiv:2206.12484. [arXiv](https://arxiv.org/abs/2206.12484) · [DOI](https://doi.org/10.1364/AO.481757)
- [41] M. van den Ende, I. Lior, J.-P. Ampuero, A. Sladen, A. Ferrari, C. Richard, "A self-supervised deep learning approach for blind denoising and waveform coherence enhancement in distributed acoustic sensing data," IEEE Trans. Neural Netw. Learn. Syst., vol. 34, no. 7, pp. 3371-3384, 2023. DOI: 10.1109/TNNLS.2021.3132832. [DOI](https://doi.org/10.1109/TNNLS.2021.3132832)
- [46] W. Zhu, E. Biondi, J. Li, J. Yin, Z. E. Ross, Z. Zhan, "Seismic arrival-time picking on distributed acoustic sensing data using semi-supervised learning" (PhaseNet-DAS), Nature Communications, vol. 14, 8192, 2023. DOI: 10.1038/s41467-023-43355-3. arXiv:2302.08747. [arXiv](https://arxiv.org/abs/2302.08747) · [DOI](https://doi.org/10.1038/s41467-023-43355-3)
- [89] H. Liu, C. Li, Q. Wu, Y. J. Lee, "Visual instruction tuning," in Proc. NeurIPS, 2023.
- [108] J. Li, R. Yao, J. Zhang, X. Zhang, M. Ren, T. Ma, "Pipeline threat event identification based on GAF of distributed fiber optic signals," IEEE Sensors Journal, vol. 23, no. 21, pp. 26796-26803, 2023. DOI: 10.1109/JSEN.2023.3315933. [DOI](https://doi.org/10.1109/JSEN.2023.3315933)
- [126] M. van den Ende, A. Ferrari, A. Sladen, C. Richard, "Deep deconvolution for traffic analysis with distributed acoustic sensing data," IEEE Trans. Intelligent Transportation Systems, vol. 24, no. 3, pp. 2947-2962, 2023. DOI: 10.1109/TITS.2022.3223084. [DOI](https://doi.org/10.1109/TITS.2022.3223084)
- [128] Y. Xie, M. Wang, Y. Zhong, L. Deng, J. Zhang, "Label-free anomaly detection using distributed optical fiber acoustic sensing," Sensors, vol. 23, no. 8, 4094, 2023.
- [130] Y. Ma, D. Eaton, N. Igonin, C. Wang, "Machine learning-assisted processing workflow for multi-fiber DAS microseismic data," Frontiers in Earth Science, vol. 11, 1096212, 2023.
- [134] B. Romanowicz, R. Allen, K. Brekke, L.-W. Chen, Y. Gou, I. Henson, et al., "SeaFOAM: a year-long DAS deployment in Monterey Bay, California," Seismological Research Letters, vol. 94, no. 5, pp. 2348-2359, 2023.
- [146] S. Kapoor, A. Narayanan, "Leakage and the reproducibility crisis in machine-learning-based science," Patterns, vol. 4, no. 9, 100804, 2023.

### 2022

- [4] D. F. Kandamali, X. Cao, M. Tian, Z. Jin, H. Dong, K. Yu, "Machine learning methods for identification and classification of events in φ-OTDR systems: a review," Applied Optics, vol. 61, no. 11, pp. 2975-2997, 2022. DOI: 10.1364/AO.444811. [DOI](https://doi.org/10.1364/AO.444811)
- [14] L. Bouffaut and K. Taweesintananon, "DAS4Whale: Svalbard distributed acoustic sensing dataset for baleen whale monitoring," Zenodo, 2022. DOI: 10.5281/zenodo.5823343. [DOI](https://doi.org/10.5281/zenodo.5823343)
- [23] J. Yang, C. Wang, J. Yi, Y. Du, et al., Y. Shang, "Railway intrusion events classification and location based on deep learning in distributed vibration sensing," Symmetry, vol. 14, no. 12, 2552, 2022. DOI: 10.3390/sym14122552. [DOI](https://doi.org/10.3390/sym14122552)
- [47] P. D. Hernández, J. A. Ramírez, M. A. Soto, "Deep-learning-based earthquake detection for fiber-optic distributed acoustic sensing," J. Lightwave Technol., vol. 40, no. 8, pp. 2639-2650, 2022. DOI: 10.1109/JLT.2021.3138724. [DOI](https://doi.org/10.1109/JLT.2021.3138724)
- [58] A. M. Rizzo, L. Magri, D. Rutigliano, et al., "Known and unknown event detection in OTDR traces by deep learning networks," Neural Computing and Applications, vol. 34, pp. 19655-19673, 2022. DOI: 10.1007/s00521-022-07634-2. [DOI](https://doi.org/10.1007/s00521-022-07634-2)
- [63] K. He, X. Chen, S. Xie, Y. Li, P. Dollár, R. Girshick, "Masked autoencoders are scalable vision learners," in Proc. CVPR, 2022. arXiv:2111.06377. [arXiv](https://arxiv.org/abs/2111.06377)
- [66] R. Zhang, W. Zhang, R. Fang, P. Gao, K. Li, J. Dai, Y. Qiao, H. Li, "Tip-Adapter: training-free adaption of CLIP for few-shot classification," in Proc. ECCV, 2022.
- [68] M. Jia, L. Tang, B.-C. Chen, C. Cardie, S. Belongie, B. Hariharan, S.-N. Lim, "Visual prompt tuning," in Proc. ECCV, 2022. arXiv:2203.12119. [arXiv](https://arxiv.org/abs/2203.12119)
- [73] Z. Tong, Y. Song, J. Wang, L. Wang, "VideoMAE: masked autoencoders are data-efficient learners for self-supervised video pre-training," in Proc. NeurIPS, 2022.
- [75] W. Zhu, I. W. McBrearty, S. M. Mousavi, W. L. Ellsworth, G. C. Beroza, "Earthquake phase association using a Bayesian Gaussian mixture model" (GaMMA), J. Geophys. Res. Solid Earth, vol. 127, no. 5, e2021JB023249, 2022.
- [84] M. Landrø, L. Bouffaut, H. J. Kriesell, J. R. Potter, R. A. Rørstadbotnen, K. Taweesintananon, et al., "Sensing whales, storms, ships and earthquakes using an Arctic fibre optic cable," Scientific Reports, vol. 12, 19226, 2022.
- [98] Y. Shi, S. Dai, X. Liu, Y. Zhang, X. Wu, T. Jiang, "Event recognition method based on dual-augmentation for a Φ-OTDR system with a few training samples," Optics Express, vol. 30, no. 17, pp. 31232-31243, 2022. DOI: 10.1364/OE.468779. [DOI](https://doi.org/10.1364/OE.468779)
- [106] X. Zhao, H. Sun, B. Lin, H. Zhao, Y. Niu, X. Zhong, Y. Wang, Y. Zhao, F. Meng, J. Ding, et al., "Markov transition fields and deep learning-based event-classification and vibration-frequency measurement for φ-OTDR," IEEE Sensors Journal, vol. 22, no. 4, pp. 3348-3357, 2022. DOI: 10.1109/JSEN.2021.3137006. [DOI](https://doi.org/10.1109/JSEN.2021.3137006)
- [114] G. Zhang, Z. Song, A. G. Osotuyi, R. Lin, B. Chi, "Railway traffic monitoring with trackside fiber-optic cable by distributed acoustic sensing technology," Frontiers in Earth Science, vol. 10, 990837, 2022. DOI: 10.3389/feart.2022.990837. [DOI](https://doi.org/10.3389/feart.2022.990837)
- [117] H.-H. Zhu, W. Liu, T. Wang, J.-W. Su, B. Shi, "Distributed acoustic sensing for monitoring linear infrastructures: current status and trends," Sensors, vol. 22, no. 19, 7550, 2022. DOI: 10.3390/s22197550. [DOI](https://doi.org/10.3390/s22197550)
- [129] F. Huot, A. Lellouch, P. Given, B. Luo, R. G. Clapp, T. Nemeth, et al., "Detection and characterization of microseismic events from fiber-optic DAS data using deep learning," Seismological Research Letters, vol. 93, no. 5, pp. 2543-2553, 2022.
- [131] M. R. Fernández-Ruiz, H. F. Martins, E. F. Williams, C. Becerril, R. Magalhães, L. Costa, et al., "Seismic monitoring with distributed acoustic sensing from the near-surface to the deep oceans," J. Lightwave Technol., vol. 40, no. 5, pp. 1453-1463, 2022.
- [136] L. Bouffaut, K. Taweesintananon, H. J. Kriesell, R. A. Rørstadbotnen, J. R. Potter, M. Landrø, et al., "Eavesdropping at the speed of light: distributed acoustic sensing of baleen whales in the Arctic," Frontiers in Marine Science, vol. 9, 901348, 2022.
- [144] S. M. Mousavi, G. C. Beroza, "Deep-learning seismology," Science, vol. 377, no. 6607, eabm4470, 2022.
- [145] J. Woollam, J. Münchmeyer, F. Tilmann, A. Rietbrock, D. Lange, T. Bornstein, et al., "SeisBench: a toolbox for machine learning in seismology," Seismological Research Letters, vol. 93, no. 3, pp. 1695-1709, 2022.

### 2021

- [5] N. J. Lindsey and E. R. Martin, "Fiber-optic seismology," Annual Review of Earth and Planetary Sciences, vol. 49, pp. 309-336, 2021. DOI: 10.1146/annurev-earth-072420-065213. [DOI](https://doi.org/10.1146/annurev-earth-072420-065213)
- [20] M. Bublin, "Event detection for distributed acoustic sensing: combining knowledge-based, classical machine learning, and deep learning approaches," Sensors, vol. 21, no. 22, 7527, 2021. DOI: 10.3390/s21227527. [DOI](https://doi.org/10.3390/s21227527)
- [51] D. Wamriew, R. Pevzner, E. Maltsev, D. Pissarenko, "Deep neural networks for detection and location of microseismic events and velocity model inversion from microseismic data acquired by distributed acoustic sensing array," Sensors, vol. 21, no. 19, 6627, 2021. DOI: 10.3390/s21196627. [DOI](https://doi.org/10.3390/s21196627)
- [67] A. Radford, J. W. Kim, C. Hallacy, et al., "Learning transferable visual models from natural language supervision," in Proc. ICML, 2021. arXiv:2103.00020. [arXiv](https://arxiv.org/abs/2103.00020)
- [85] A. Dosovitskiy, L. Beyer, A. Kolesnikov, et al., "An image is worth 16x16 words: transformers for image recognition at scale," in Proc. ICLR, 2021.
- [90] R. Bommasani, D. A. Hudson, E. Adeli, et al., "On the opportunities and risks of foundation models," arXiv:2108.07258, 2021. [arXiv](https://arxiv.org/abs/2108.07258)
- [111] H. Wu, S. Yang, X. Liu, C. Xu, H. Lu, C. Wang, K. Qin, Z. Wang, Y. Rao, A. O. Olaribigbe, "Simultaneous extraction of multi-scale structural features and the sequential information with an end-to-end mCNN-HMM combined model for fiber distributed acoustic sensor," J. Lightwave Technol., vol. 39, no. 20, pp. 6606-6616, 2021. DOI: 10.1109/JLT.2021.3102265. [DOI](https://doi.org/10.1109/JLT.2021.3102265)
- [112] B. M. T. Fouda, B. Yang, D. Han, B. An, "Pattern recognition of optical fiber vibration signal of the submarine cable for its safety," IEEE Sensors Journal, vol. 21, no. 5, pp. 6510-6519, 2021. DOI: 10.1109/JSEN.2020.3041318. [DOI](https://doi.org/10.1109/JSEN.2020.3041318)
- [122] Y. Yang, H. Zhang, Y. Li, "Long-distance pipeline safety early warning: a distributed optical fiber sensing semi-supervised learning method," IEEE Sensors Journal, vol. 21, no. 17, pp. 19453-19461, 2021. DOI: 10.1109/JSEN.2021.3087537. [DOI](https://doi.org/10.1109/JSEN.2021.3087537)
- [127] H. Meng, S. Wang, C. Gao, F. Liu, "Research on recognition method of railway perimeter intrusions based on Φ-OTDR optical fiber sensing technology," IEEE Sensors Journal, vol. 21, no. 8, pp. 9852-9859, 2021. DOI: 10.1109/JSEN.2020.3043193. [DOI](https://doi.org/10.1109/JSEN.2020.3043193)
- [133] I. Lior, A. Sladen, D. Rivet, J.-P. Ampuero, Y. Hello, C. Becerril, et al., "On the detection capabilities of underwater distributed acoustic sensing," J. Geophys. Res. Solid Earth, vol. 126, no. 3, e2020JB020925, 2021.

### 2020

- [50] A. L. Stork, A. F. Baird, S. A. Horne, G. Naldrett, S. Lapins, J.-M. Kendall, J. Wookey, J. P. Verdon, A. Clarke, A. Williams, "Application of machine learning to microseismic event detection in distributed acoustic sensing data," Geophysics, vol. 85, no. 5, pp. KS149-KS160, 2020. DOI: 10.1190/geo2019-0774.1. [DOI](https://doi.org/10.1190/geo2019-0774.1)
- [65] S. M. Mousavi, W. L. Ellsworth, W. Zhu, L. Y. Chuang, G. C. Beroza, "Earthquake transformer: an attentive deep-learning model for simultaneous earthquake detection and phase picking," Nature Communications, vol. 11, 3952, 2020. DOI: 10.1038/s41467-020-17591-w. [DOI](https://doi.org/10.1038/s41467-020-17591-w)
- [80] Z. Zhan, "Distributed acoustic sensing turns fiber-optic cables into sensitive seismic antennas," Seismological Research Letters, vol. 91, no. 1, pp. 1-15, 2020.
- [95] X. Chen, C. Xu, "Disturbance pattern recognition based on an ALSTM in a long-distance φ-OTDR sensing system," Microwave and Optical Technology Letters, vol. 62, no. 1, pp. 168-175, 2020. DOI: 10.1002/mop.32025. [DOI](https://doi.org/10.1002/mop.32025)
- [107] C. Lyu, Z. Huo, X. Cheng, J. Jiang, A. Alimasi, H. Liu, "Distributed optical fiber sensing intrusion pattern recognition based on GAF and CNN," J. Lightwave Technol., vol. 38, no. 15, pp. 4174-4182, 2020. DOI: 10.1109/JLT.2020.2985746. [DOI](https://doi.org/10.1109/JLT.2020.2985746)
- [120] Z. Li, J. Zhang, M. Wang, Y. Zhong, F. Peng, "Fiber distributed acoustic sensing using convolutional long short-term memory network: a field test on high-speed railway intrusion detection," Optics Express, vol. 28, no. 3, pp. 2925-2938, 2020. DOI: 10.1364/OE.28.002925. [DOI](https://doi.org/10.1364/OE.28.002925)
- [124] C. Wiesmeyr, M. Litzenberger, M. Waser, A. Papp, H. Garn, G. Neunteufel, H. Döller, "Real-time train tracking from distributed acoustic sensing data," Applied Sciences, vol. 10, no. 2, 448, 2020.
- [125] H. Liu, J. Ma, T. Xu, W. Yan, L. Ma, X. Zhang, "Vehicle detection and classification using distributed fiber optic acoustic sensing," IEEE Trans. Vehicular Technology, vol. 69, no. 2, pp. 1363-1374, 2020. DOI: 10.1109/TVT.2019.2962334. [DOI](https://doi.org/10.1109/TVT.2019.2962334)

### 2019

- [19] Y. Shi, Y. Wang, L. Zhao, Z. Fan, "An event recognition method for Φ-OTDR sensing system based on deep learning," Sensors, vol. 19, no. 15, 3421, 2019. DOI: 10.3390/s19153421. [DOI](https://doi.org/10.3390/s19153421)
- [64] W. Zhu and G. C. Beroza, "PhaseNet: a deep-neural-network-based seismic arrival-time picking method," Geophysical Journal International, vol. 216, no. 1, pp. 261-273, 2019. DOI: 10.1093/gji/ggy423. arXiv:1803.03211. [arXiv](https://arxiv.org/abs/1803.03211) · [DOI](https://doi.org/10.1093/gji/ggy423)
- [71] J. Batson and L. Royer, "Noise2Self: blind denoising by self-supervision," in Proc. ICML, 2019.
- [82] E. F. Williams, M. R. Fernández-Ruiz, R. Magalhaes, R. Vanthillo, Z. Zhan, M. González-Herráez, H. F. Martins, "Distributed sensing of microseisms and teleseisms with submarine dark fibers," Nature Communications, vol. 10, 5778, 2019.
- [83] A. Sladen, D. Rivet, J.-P. Ampuero, L. De Barros, Y. Hello, G. Calbris, P. Lamare, "Distributed sensing of earthquakes and ocean-solid Earth interactions on seafloor telecom cables," Nature Communications, vol. 10, 5777, 2019.
- [110] H. Wu, J. Chen, X. Liu, Y. Xiao, M. Wang, Y. Zheng, Y. Rao, "One-dimensional CNN-based intelligent recognition of vibrations in pipeline monitoring with DAS," J. Lightwave Technol., vol. 37, no. 17, pp. 4359-4366, 2019. DOI: 10.1109/JLT.2019.2923839. [DOI](https://doi.org/10.1109/JLT.2019.2923839)
- [118] L. Shiloh, A. Eyal, R. Giryes, "Efficient processing of distributed acoustic sensing data using a deep learning approach," J. Lightwave Technol., vol. 37, no. 18, pp. 4755-4762, 2019. DOI: 10.1109/JLT.2019.2919713. [DOI](https://doi.org/10.1109/JLT.2019.2919713)
- [121] Y. Bai, J. Xing, F. Xie, S. Liu, J. Li, "Detection and identification of external intrusion signals from 33 km optical fiber sensing system based on deep learning," Optical Fiber Technology, vol. 53, 102060, 2019. DOI: 10.1016/j.yofte.2019.102060. [DOI](https://doi.org/10.1016/j.yofte.2019.102060)
- [123] Q. Che, H. Wen, X. Li, Z. Peng, K. P. Chen, "Partial discharge recognition based on optical fiber distributed acoustic sensing and a convolutional neural network," IEEE Access, vol. 7, pp. 101758-101764, 2019. DOI: 10.1109/ACCESS.2019.2931040. [DOI](https://doi.org/10.1109/ACCESS.2019.2931040)
- [132] N. J. Lindsey, T. C. Dawe, J. B. Ajo-Franklin, "Illuminating seafloor faults and ocean dynamics with dark fiber distributed acoustic sensing," Science, vol. 366, no. 6469, pp. 1103-1107, 2019.
- [140] W. Zhu, S. M. Mousavi, G. C. Beroza, "Seismic signal denoising and decomposition using deep neural networks," IEEE Trans. Geosci. Remote Sens., vol. 57, no. 11, pp. 9476-9488, 2019.

### 2018

- [72] J. Lehtinen, J. Munkberg, J. Hasselgren, S. Laine, T. Karras, M. Aittala, T. Aila, "Noise2Noise: learning image restoration without clean data," in Proc. ICML, 2018.
- [119] C. Xu, J. Guan, M. Bao, J. Lu, W. Ye, "Pattern recognition based on time-frequency analysis and convolutional neural networks for vibrational events in φ-OTDR," Optical Engineering, vol. 57, no. 1, 016103, 2018. DOI: 10.1117/1.OE.57.1.016103. [DOI](https://doi.org/10.1117/1.OE.57.1.016103)

### 2017

- [76] J. Tejedor, J. Macias-Guarasa, H. F. Martins, J. Pastor-Graells, P. Corredera, S. Martin-Lopez, "Machine learning methods for pipeline surveillance systems based on distributed acoustic sensing: a review," Applied Sciences, vol. 7, no. 8, 841, 2017.
- [77] A. H. Hartog, An Introduction to Distributed Optical Fibre Sensors, CRC Press, 2017.
- [81] N. J. Lindsey, E. R. Martin, D. S. Dreger, B. Freifeld, S. Cole, S. R. James, B. L. Biondi, J. B. Ajo-Franklin, "Fiber-optic network observations of earthquake wavefields," Geophysical Research Letters, vol. 44, no. 23, 2017.
- [88] J. Snell, K. Swersky, R. Zemel, "Prototypical networks for few-shot learning," in Proc. NeurIPS, 2017.
- [92] D. R. Roberts, V. Bahn, S. Ciuti, et al., "Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure," Ecography, vol. 40, no. 8, pp. 913-929, 2017.

### 2016

- [69] A. Bendale and T. E. Boult, "Towards open set deep networks," in Proc. CVPR, 2016.
- [79] A. Masoudi and T. P. Newson, "Contributed review: distributed optical fibre dynamic strain sensing," Review of Scientific Instruments, vol. 87, 011501, 2016.
- [87] Y. Ganin, E. Ustinova, H. Ajakan, P. Germain, H. Larochelle, F. Laviolette, M. Marchand, V. Lempitsky, "Domain-adversarial training of neural networks," J. Machine Learning Research, vol. 17, no. 59, pp. 1-35, 2016.

### 2015

- [70] G. Hinton, O. Vinyals, J. Dean, "Distilling the knowledge in a neural network," arXiv:1503.02531, 2015. [arXiv](https://arxiv.org/abs/1503.02531)
- [86] O. Ronneberger, P. Fischer, T. Brox, "U-Net: convolutional networks for biomedical image segmentation," in Proc. MICCAI, pp. 234-241, 2015.

### 2014

- [113] F. Peng, N. Duan, Y.-J. Rao, J. Li, "Real-time position and speed monitoring of trains using phase-sensitive OTDR," IEEE Photonics Technol. Lett., vol. 26, no. 20, pp. 2055-2057, 2014. DOI: 10.1109/LPT.2014.2346760. [DOI](https://doi.org/10.1109/LPT.2014.2346760)

### 2012

- [91] S. Kaufman, S. Rosset, C. Perlich, O. Stitelman, "Leakage in data mining: formulation, detection, and avoidance," ACM Trans. Knowledge Discovery from Data, vol. 6, no. 4, pp. 1-21, 2012.

### 2010

- [78] Y. Lu, T. Zhu, L. Chen, X. Bao, "Distributed vibration sensor based on coherent detection of phase-OTDR," J. Lightwave Technol., vol. 28, no. 22, pp. 3243-3249, 2010.

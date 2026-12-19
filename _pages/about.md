---
permalink: /
title: "Nianxiang Fu (付年祥)"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

## About me {#about}

### Biography

I am a Ph.D. student at the School of Remote Sensing and Information Engineering, Wuhan University, Wuhan, China, supervised by Professor [Zhenzhong Chen](https://zhenzhong-chen.github.io/).

My research focuses on learned image compression, learned video compression, video transcoding, and neural network-based video coding.

### Education

* Ph.D. student, School of Remote Sensing and Information Engineering, Wuhan University, Sep. 2025–present.
* M.Eng. student, School of Remote Sensing and Information Engineering, Wuhan University, Sep. 2024–Sep. 2025.
* M.Eng. student, Hubei Luojia Laboratory, Wuhan University, Sep. 2023–Sep. 2024.
* B.Eng., School of Computer Science, Wuhan University, Sep. 2019–Jun. 2023.

## Publications {#publications}

{% include base_path %}

### Journal Articles

{% assign journal_articles = site.publications | where: "category", "manuscripts" | sort: "display_order" %}
{% for post in journal_articles %}
  {% include archive-single.html %}
{% endfor %}

### Conference Papers

{% assign conference_papers = site.publications | where: "category", "conferences" | sort: "date" | reverse %}
{% for post in conference_papers %}
  {% include archive-single.html %}
{% endfor %}

## Standardization Proposals {#standardization}

1. Tian Shu, Xinxin Chen, Wenzhuo Zhang, **Nianxiang Fu**, Zhenzhong Chen, "EE1-2.1: Very Small Deep Reference Frame Generation Network for Inter Prediction Enhancement", JVET-AQ0047, Jul. 2026. **[Adopted]**
2. Tian Shu, Xinxin Chen, Wenzhuo Zhang, **Nianxiang Fu**, Zhenzhong Chen, "EE1-3.1: Very Small Deep Reference Frame Generation Network for Inter Prediction Enhancement", JVET-AP0051, Apr. 2026.
3. Luyi Qin, **Nianxiang Fu**, Zhenzhong Chen, "AhG14: SIMD Improvements of Operators in SADL Library", JVET-AO0100, Jan. 2026. **[Adopted]**
4. Xinxin Chen, Wenzhuo Zhang, **Nianxiang Fu**, Junxi Zhang, Zhenzhong Chen, "EE1-4.1: Deep Reference Frame Generation for Inter Prediction Enhancement with Structural Re-parameterization", JVET-AO0108, Jan. 2026. **[Adopted]**
5. Tian Shu, Xinxin Chen, Wenzhuo Zhang, **Nianxiang Fu**, Zhenzhong Chen, "AHG11: Very Small Deep Reference Frame Generation Network for Inter Prediction Enhancement", JVET-AO0267, Jan. 2026.
6. **Nianxiang Fu**, Xinxin Chen, Luyi Qin, Wenzhuo Zhang, Zhenzhong Chen, "EE1-related: FlowWarp Operator for DRF Integer Inference Optimization", JVET-AN0319, Oct. 2025.
7. Wenzhuo Zhang, **Nianxiang Fu**, Luyi Qin, Xinxin Chen, Zhenzhong Chen, "AHG14: Operator Improvements in the SADL library", JVET-AN0196, Oct. 2025. **[Adopted]**
8. Xinxin Chen, **Nianxiang Fu**, Wenzhuo Zhang, Wenzhuo Ma, Junxi Zhang, Zhenzhong Chen, "EE1-3.5: Retrained DRF in NNVC-14.0", JVET-AN0195, Oct. 2025. **[Adopted]**
9. Wenzhuo Zhang, Luyi Qin, Xinxin Chen, **Nianxiang Fu**, Haodong Qu, Wenzhuo Ma, Junxi Zhang, Zhenzhong Chen, "[AHG17] Wuhan University’s Response in Joint Call for Evidence on Video Compression with Capability beyond VVC", JVET-AN0198, Oct. 2025.
10. Luyi Qin, Wenzhuo Zhang, **Nianxiang Fu**, Zhenzhong Chen, "AHG14: The extension of SADL library", JVET-AN0197, Oct. 2025.
11. Wenzhuo Zhang, **Nianxiang Fu**, Xinxin Chen, Wenzhuo Ma, Junxi Zhang, Zhenzhong Chen, "EE1-3.1: Deep Reference Frame Generation for Inter Prediction Enhancement with Structural Re-parameterization", JVET-AN0193, Oct. 2025.
12. **Nianxiang Fu**, Wenzhuo Ma, Zhenzhong Chen, "AHG14: The extension of SADL library", JVET-AM0178, Jun. 2025. **[Adopted]**
13. Xinxin Chen, **Nianxiang Fu**, Wenzhuo Zhang, Junxi Zhang, Ding Ding, Wenzhuo Ma, Zhenzhong Chen, "EE1-3.2: Deep Reference Frame Generation for Inter Prediction Enhancement", JVET-AM0175, Jun. 2025. **[Adopted]**
14. Wenzhuo Zhang, Chengzhuo Gui, **Nianxiang Fu**, Xinxin Chen, Wenzhuo Ma, Zhenzhong Chen, "AHG11: Deep Reference Frame Generation for Inter Prediction Enhancement with Structural Re-parameterization", JVET-AM0177, Jun. 2025.
15. Wenzhuo Ma, **Nianxiang Fu**, Weijie Bao, Zhenzhong Chen, "AHG14: The extension of SADL library", JVET-AL0100, Mar. 2025. **[Adopted]**
16. **Nianxiang Fu**, Weijie Bao, Zhenzhong Chen, "AHG14: The extension of SADL library", JVET-AK0257, Jan. 2025. **[Adopted]**
17. **Nianxiang Fu**, Weijie Bao, Zhenzhong Chen, "AHG14: The extension of SADL library", JVET-AJ0106, Nov. 2024. **[Adopted]**
18. **Nianxiang Fu**, Weijie Bao, Junxi Zhang, Zhenzhong Chen, "AHG14: The extension of SADL library", JVET-AI0053, Jul. 2024. **[Adopted]**
19. **Nianxiang Fu**, Weijie Bao, Zhenzhong Chen, "AHG14: The extension of SADL library", JVET-AH0106, Apr. 2024. **[Adopted]**
20. Weijie Bao, **Nianxiang Fu**, Xin Chen, Jianghao Jia, Zhenzhong Chen, Zizheng Liu, Xiaozhong Xu, Shan Liu, "EE1-3.1: Deep Reference Frame Generation for Inter Prediction Enhancement", JVET-AH0107, Apr. 2024.
21. Ding Ding, **Nianxiang Fu**, Yixuan Ye, Yucong Cai, Huairui Wang, Zhenzhong Chen, "[FCVCM] Response to FCVCM Call for Proposals from Wuhan University", ISO/IEC JTC 1/SC 29/WG 4 m65718, Oct. 2023.

## Competitions {#competitions}

1. **1st Place**, Practical End-to-End Video Compression (PEVC) Challenge, IEEE MMSP 2026, 2026.
2. **1st Place**, CPU Track, 7th Challenge on Learned Image Compression (CLIC 2025), 2025.
3. **1st Place**, "AI + Image Coding" Track, 5th National Artificial Intelligence Competition (NAIC 2025), 2025.
4. **National Second Prize**, "Huawei Cup" China Postgraduate Mathematical Contest in Modeling, 2025.
5. **3rd Place**, 6th Challenge on Learned Image Compression (CLIC 2024), 2024.
6. **2nd Place**, 3rd Practical End-to-End Image Compression Challenge, 2024.
7. **National Second Prize**, "Huawei Cup" China Postgraduate Mathematical Contest in Modeling, 2024.
8. **National Second Prize**, China Undergraduate Mathematical Contest in Modeling (CUMCM), 2022.

## Honors {#honors}

1. Outstanding Graduate Student Academic Scholarship (First Class), Wuhan University, 2024.
2. Outstanding Graduate Student, Wuhan University, 2024.
3. Outstanding Undergraduate Academic Scholarship (Third Class), Wuhan University, 2022.
4. Outstanding Undergraduate Academic Scholarship (Third Class), Wuhan University, 2021.

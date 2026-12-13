# RIIV

Public research subset of **RIIV**: a benchmark for **human personality analysis in multimodal dialogues**.

## Overview

RIIV is a multimodal dialogue personality analysis dataset built from real IELTS-style mock interview videos. The full benchmark contains **218** interview videos and **2,322** turn-level dialogue units with aligned **textual, acoustic, visual, and emotion-related** information, together with continuous **Big Five** personality annotations. 
## Repository structure 

```text
RIIV/
├── README.md
├── LICENSE
├── appendix.md
└── subset/
    ├── annotations/
    │   └── ielts_part1_emotion.json
    ├── features/
    │   └── ielts_emotion.pkl
    └── videos/
```

## Annotation format

Each subject is indexed by a person ID. For each subject, the released turn-level JSON contains:

label: subject-level Big Five scores

turns: turn-level dialogue units

Q: interviewer question

A: candidate response

time_q: question timestamp

time_a: answer timestamp

emotion_response: emotion reasoning text aligned with the response


## Data Access

### Full feature set

The complete pre-extracted Part 1 feature set is available directly in this repository in [features/part1](features/part1/README.md). It covers all 218 participants and 2,322 turns, with the original participant-disjoint train, validation, and test splits. It includes text, acoustic, visual/face feature vectors, and Big Five reference labels. These feature files can be downloaded without an application.

### Request access to the original data

The original RIIV recordings and associated source data are available by application for non-commercial academic research.

1. Download and complete the [RIIV Original Data Use Application Form](RIIV%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E4%BD%BF%E7%94%A8%E7%94%B3%E8%AF%B7%E8%A1%A8.md).
2. Include your institutional email, research project and intended use. Sign and date the form.
3. Email the completed application to [20255227052@stu.suda.edu.cn](mailto:20255227052@stu.suda.edu.cn).

After the application is reviewed, the original-data download link and extraction code will be sent to the applicant. The original-data download link is not published in this repository.

Applicants must use the data only for the non-commercial academic research described in the application, cite the RIIV paper, protect participant privacy, and not transfer, sell, or publicly upload the original data. The application form contains the complete terms.

### Sample videos

A face-blurred sample subset is available from [Baidu Netdisk](https://pan.baidu.com/s/1EFU_pA1j8CBNcxuGeeFQjQ). Extraction code: `bi2s`.

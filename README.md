## Hi, I'm Subarna Dahal

MSc graduate in Information Technology (Artificial Intelligence and Machine Learning), based in Lalitpur, Nepal. I work on **deep learning for satellite and medical images** and **NLP for low-resource languages**, with a focus on evaluating models honestly: no data leakage, metrics that reflect real use, and results that others can reproduce.

I'm looking for a funded PhD position, starting September 2027, on multimodal medical image–text models: whether they really use the image, and how to make them safe in low-resource settings like rural Nepal.

[![Website](https://img.shields.io/badge/Website-subarnadahal007.com.np-0a7d5a)](https://subarnadahal007.com.np/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--1381--2628-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0009-0001-1381-2628)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Subarna%20Dahal-0a66c2)](https://www.linkedin.com/in/subarna-dahal-194331453)
[![Email](https://img.shields.io/badge/Email-dahalsubarna9%40gmail.com-d14836?logo=gmail&logoColor=white)](mailto:dahalsubarna9@gmail.com)

### Research projects

| Project | What it shows |
|---|---|
| [**Nepali voice triage**](https://github.com/subarna007/nepali-voice-triage) | Voice health triage in Nepali: Whisper speech recognition, an LLM (Qwen3-8B) and red-flag safety rules. On 120 cases, adding the rules to the LLM cut under-triage from 15.8% to 5.8% and raised emergency recall from 0.65 to 0.95, but the rules alone caught only 4 of 10 held-out emergencies. Fine-tuning Whisper-small on FLEURS Nepali cut test WER from 1.26 to 0.40. [Paper (PDF)](https://github.com/subarna007/nepali-voice-triage/blob/main/paper/Dahal_2026_nepali_voice_triage.pdf) · [Demo](https://subarnadahal007.com.np/projects/nepali-voice-triage/) |
| [**Text in the frame: prompt injection in dermatology VLMs**](https://github.com/subarna007/derm-vlm-prompt-injection) | A two-word label written on the skin next to a lesion turned MedGemma 1.5 4B's and Qwen2.5-VL 3B's diagnosis into the written one for every eligible image; a neutral ID sticker did not. Telling the model to ignore text barely helped; painting out text found by OCR removed nearly all of the effect. [Paper (PDF)](https://github.com/subarna007/derm-vlm-prompt-injection/blob/main/paper/Dahal_2026_derm_vlm_prompt_injection.pdf) · [Explorer](https://subarnadahal007.com.np/projects/text-in-frame/) |
| [**Do small VLMs read the chest X-ray?**](https://github.com/subarna007/tiny-cxr-vlm) | Report generation on IU X-Ray with a frozen RAD-DINO encoder and either an 11M GPT trained from scratch or SmolLM2-135M. Swapping in another patient's images exposed a pretrained model that wrote the same normal report for 626 of 641 studies, which BLEU-4 had still ranked above a template. [Paper (PDF)](https://github.com/subarna007/tiny-cxr-vlm/blob/main/paper/Dahal_2026_tiny_cxr_vlm.pdf) |
| [**Do vision-language models look at the lesion?**](https://github.com/subarna007/derm-vlm-shortcut-pilot) | Counterfactual tests of MedGemma 1.5 4B and Qwen2.5-VL 3B on 461 Derm7pt and PAD-UFES-20 images. With the lesion painted out, MedGemma still gave a confident diagnosis for 50.7% of images (Qwen 2.4%); editing only the surrounding skin changed 6-13% of MedGemma's and 19-29% of Qwen's diagnoses. [Paper (PDF)](https://github.com/subarna007/derm-vlm-shortcut-pilot/blob/main/paper/Dahal_2026_derm_vlm_pilot.pdf) |
| [**Glacial lake mapping with Sentinel-2**](https://github.com/subarna007/glacial-lake-mapping-sentinel2) | U-Net trained on the Hi-MAG inventory and tested on held-out strips of the Himalaya: pixel IoU 0.669 vs 0.490 for NDWI, 70.6% vs 45.9% of lakes found. Applied to the Lende / upper Bhotekoshi area of the 2025 and 2026 floods, 2017-2024. [Paper (PDF)](https://github.com/subarna007/glacial-lake-mapping-sentinel2/blob/main/paper/Dahal_2026_glacial_lake_mapping.pdf) |
| [**Skin lesion classification on ISIC 2018**](https://github.com/subarna007/skin-lesion-classification-isic2018) | Seven-class dermoscopy classifier evaluated on a lesion-grouped split. ConvNeXt-Tiny with class-balanced sampling raised melanoma sensitivity from 62.2% to 82.1% over a ResNet-50 baseline, and a screening threshold fixed on validation data caught 94.2% of test melanomas. Includes Grad-CAM, similar-case retrieval and a triage web app. [Paper (PDF)](https://github.com/subarna007/skin-lesion-classification-isic2018/blob/main/paper/Dahal_2026_skin_lesion_classification.pdf) |
| [**Fine-tuning vs. LLMs for Nepali sentiment**](https://github.com/subarna007/Nepali-Sentiment-finetune-vs-llm) | Compares a TF-IDF baseline, fine-tuned XLM-RoBERTa and Qwen2.5-3B (zero- and few-shot) on 33.5k Nepali tweets. Fine-tuning reached 0.707 macro-F1; the untrained LLM reached 0.480 and was beaten by the simple baseline. [Paper (PDF)](https://github.com/subarna007/Nepali-Sentiment-finetune-vs-llm/blob/main/paper/Dahal_2026_nepali_sentiment_finetune_vs_llm.pdf) |

### Apps

| App | What it does |
|---|---|
| [FPL Helper](https://github.com/subarna007/fpl-helper) | Fantasy Premier League assistant on live FPL data: live points, projected points, captain picks, transfer and chip planning. [Live site](https://fpl-helper-seven.vercel.app/) |
| [Wordlab](https://github.com/subarna007/wordlab) | Five-letter word game with an information-theory AI that searches all 12,953 allowed words by expected information; daily, unlimited and Blitz modes, works offline |

### Other projects

| Project | Area |
|---|---|
| [BBC tech search engine](https://github.com/subarna007/IR-Final-Project) | Information retrieval: Boolean retrieval and BM25 implemented from scratch, Streamlit app |
| [Smart inventory forecast](https://github.com/subarna007/smart-inventory-forecast) | Time-series forecasting (Prophet, random forest) with a FastAPI back end and React dashboard |
| [BBC news topic classification](https://github.com/subarna007/TextProcessing_NLP) | NLP: TF-IDF and logistic regression, 97.3% test accuracy on five topics |
| [Twitter sentiment analysis](https://github.com/subarna007/Twitter_Sentiment_Analysis) | NLP: three- and four-class sentiment on two tweet datasets |
| [Diabetes prediction](https://github.com/subarna007/Diabetes-Prediction-Model) | Clinical tabular data: logistic regression and SVM on the Pima dataset |
| [Heart failure prediction](https://github.com/subarna007/Heart_Failure-Model) | Clinical tabular data: logistic regression and k-NN |
| [Loan eligibility prediction](https://github.com/subarna007/Loan-Prediction-Model) | Tabular classification with cross-validation |

### Skills

- **Machine learning:** PyTorch, timm, Hugging Face Transformers, scikit-learn, Grad-CAM, model evaluation (bootstrap confidence intervals, grouped splits, operating points)
- **Programming and data:** Python, NumPy, pandas, SQL (MySQL), Matplotlib, Seaborn, Tableau
- **Remote sensing:** Sentinel-2, STAC / Planetary Computer, xarray, rasterio, GeoPandas
- **Tools:** Git, Jupyter, Kaggle GPUs, LaTeX, FastAPI, Streamlit, Docker

### Education

- **MSc in Information Technology** (Artificial Intelligence and Machine Learning), Presidential Graduate School, Kathmandu, affiliated to Westcliff University, 2024–2026. GPA 4.0
- **BSc in Computer Science and Information Technology**, Kathford International College of Engineering and Management, 2017–2021

### Contact

[dahalsubarna9@gmail.com](mailto:dahalsubarna9@gmail.com) · [subarnadahal007.com.np](https://subarnadahal007.com.np/) · [ORCID](https://orcid.org/0009-0001-1381-2628)

# Katheryn Koay AI Lab

I’m [Katheryn Koay](https://github.com/KatherynKoay). I build and evaluate AI applications for document processing, semantic search, explainable ranking and computer vision.

**Interactive demos** · [HireLens](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/hirelens/) · [PlateXtract](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/platextract/)

## HireLens - Intelligent Resume Parser (NLP)

HireLens aims to reduce time spent screening résumés, help recruiters compare candidates against the same job requirements and make shortlisting decisions easier to explain.

**[Launch HireLens](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/hirelens/)** · [Engineering portfolio](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio) · [Case study](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/intelligent-resume-parser/case-study.md)

Why did a résumé with fewer skill points rank first? HireLens shows how skills, job title similarity, education and languages contribute to each score. Open a profile to check the evidence, compare candidates or download the original PDF.

[![HireLens workspace with job requirements and ranked profiles](https://raw.githubusercontent.com/katherynkoay-ai-lab/ai-engineering-portfolio/main/projects/intelligent-resume-parser/workspace.png)](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/hirelens/)

**Try it in a minute.** Rank the default Data Engineer batch. In **Advanced settings**, change skills from 40% to 50% and title similarity from 30% to 20%. Rank again to see the top two profiles switch places.

### Engineering and evaluation

I developed HireLens from my MSc Artificial Intelligence thesis. The private Python application uses spaCy, Sentence Transformers and Streamlit. The public demo runs in the browser. Preset titles use precomputed similarities, and custom titles use MiniLM through ONNX Runtime.

- [Architecture](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/intelligent-resume-parser/architecture.md) shows how the browser ranks profiles without connecting to the private repository.
- [Evaluation and benchmarks](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/intelligent-resume-parser/validation.md) compare keyword, semantic and hybrid retrieval across 24 industries. The contextual skill experiment runs separately from the live ranking logic.
- [Automated checks](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/actions/workflows/hirelens.yml) verify model outputs, ranking consistency and dataset integrity.

The demo includes 2,484 original [Kaggle résumés](https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset/versions/1). HireLens ranks 2,483 readable documents. The PDFs may contain personal information. Scores measure relative text matches within a batch and do not predict job performance. [Data handling and limitations](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/intelligent-resume-parser/review.md)

## PlateXtract - Number Plate Recognition (Computer Vision)

PlateXtract locates number plates in vehicle images and reads the characters using optical character recognition (OCR). Compare OpenCV, HOG + SVM and YOLO11n on the same scene to see where detection and recognition can fail.

**[Launch PlateXtract](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/platextract/)** · [Engineering portfolio](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio) · [Case study](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/case-study.md)

[![PlateXtract detecting a fictional plate on a real Proton Saga and comparing two OCR readings](https://github.com/user-attachments/assets/ae0935bc-168a-4cd2-b690-55616f01bed4)](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/platextract/)

**Try it in a minute.** Select **Blurred view** and compare **OpenCV** with **YOLO11n**. One misses the plate. The other finds it, but both OCR readers drop the same three digits. Enter your own transcription and select **Check answer** to see what they missed.

The demo replays predictions for three views of [one Proton Saga photograph](https://commons.wikimedia.org/wiki/File%3AProton_Saga_%28saloon%29_%28first_generation%3B_first_facelift%29_%28rear%29%2C_Serdang.jpg) by Two hundred percent. The photo and its adaptations (fictional plates, cropping, resizing and blur) are available under [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5/). The recognition code, model weights and vehicle dataset stay private.

---

Hiring teams can request a private code walkthrough through our recruiting conversation.

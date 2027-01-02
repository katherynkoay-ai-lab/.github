# Katheryn Koay AI Lab

I’m [Katheryn Koay](https://github.com/KatherynKoay). I build and evaluate AI applications for document analysis and computer vision. Explore the [engineering portfolio](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio) or try either demo below.

| Project | Domain | Explore |
| --- | --- | --- |
| [HireLens](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/tree/main/projects/intelligent-resume-parser) | Natural language processing | [Demo](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/hirelens/) · [Case study](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/intelligent-resume-parser/case-study.md) · [Evaluation](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/intelligent-resume-parser/evaluation.md) |
| [PlateXtract](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/tree/main/projects/platextract) | Computer vision and OCR | [Demo](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/platextract/) · [Case study](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/case-study.md) · [Evaluation](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/evaluation.md) |

## HireLens — Intelligent Resume Parser

HireLens extracts skills from English résumés and compares job titles with MiniLM. Inspect each scoring factor to see why a profile ranks first.

**[Try HireLens](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/hirelens/)** · [Architecture](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/intelligent-resume-parser/architecture.md) · [Validation](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/intelligent-resume-parser/validation.md) · [Data and privacy](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/intelligent-resume-parser/review.md)

**Try it** — Rank the Data Engineer batch. In **Advanced settings**, increase the skills weight from 40% to 50% and reduce title similarity from 30% to 20%. Rank again and compare the top two profiles.

[![HireLens workspace with job requirements and ranked profiles](https://raw.githubusercontent.com/katherynkoay-ai-lab/ai-engineering-portfolio/main/projects/intelligent-resume-parser/workspace.png)](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/hirelens/)

The demo ranks 2,483 readable résumés from 2,484 original Kaggle PDFs across 24 industries. The PDFs may contain personal information. Scores measure text matches within a batch and cannot predict job performance. [Dataset notice](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio#dataset-notice)

## PlateXtract — Number Plate Recognition

PlateXtract uses YOLO11n to locate number plates and compares text from Tesseract, a PyTorch character classifier and PaddleOCR. Reviewers can inspect the crop, correct uncertain characters and export their work as CSV or JSON.

**[Try PlateXtract](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/platextract/)** · [Architecture](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/architecture.md) · [Validation](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/validation.md) · [Data and privacy](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/review.md)

**Try it** — Select **Blurred view**, then **Zoom crop**. Open **Compare OCR readings** to inspect the disagreement. Edit **Your transcription** and select **Check answer**.

[![PlateXtract dashboard showing the Malaysian taxi, YOLO11n detection box, enlarged plate and editable transcription](https://github.com/user-attachments/assets/576c269a-0cca-401c-a35f-e7af26cb1026)](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/platextract/)

The demo replays saved predictions on licensed vehicle photos from Malaysia, the UK and Australia. The Australian image has simulated blur. The private app runs live inference on uploads.

[Photo credits and licences](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/review.md) · Cropped and resized images by EurovisionNim and Unisouth (CC BY-SA 3.0) and Jeremy (CC BY 2.0, simulated blur).

---

Both application repositories are private. Hiring teams can request a code walkthrough through our recruiting conversation.

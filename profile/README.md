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

PlateXtract locates number plates in vehicle photos and compares OCR readings. Inspect the crop to see how a correct detection can still lead to a transcription error.

**[Try PlateXtract](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/platextract/)** · [Architecture](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/architecture.md) · [Validation](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/validation.md) · [Data and privacy](https://github.com/katherynkoay-ai-lab/ai-engineering-portfolio/blob/main/projects/platextract/review.md)

**Try it** — Select **Blurred view** and compare the predicted text with the plate crop. Enter your reading and select **Check answer**.

[![PlateXtract wide view with the original Proton Persona plate](https://raw.githubusercontent.com/katherynkoay-ai-lab/ai-engineering-portfolio/main/docs/platextract/vehicle-wide.jpg)](https://katherynkoay-ai-lab.github.io/ai-engineering-portfolio/platextract/)

The demo replays saved predictions on licensed vehicle photos from Malaysia, the UK and Australia. The Australian image has simulated blur. The private app runs live inference on uploads.

Preview cropped and resized from [EurovisionNim’s Proton Persona](https://commons.wikimedia.org/wiki/File%3A2010-2013_Proton_Persona_%28CM%29_1.6_sedan%2C_Teksi_%282014-01-03%29.jpg) under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

---

Both application repositories are private. Hiring teams can request a code walkthrough through our recruiting conversation.

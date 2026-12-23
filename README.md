# Udacity AWS AI ML Scholarship Program <br> Future AWS Business Intelligence Engineer Nanodegree
# Project: An AI-Powered Career Coach Assistance Application

A project submission for the **Udacity — AWS Business Intelligence Engineer Nanodegree**, focused on supporting career coaching workflows with course catalogs, access control configurations, sample resumes and job descriptions, training plans, and implementation screenshots.

## Project Structure

Based on the contents of `Project_Ai powered Coach Assistance App/` in the repository:

```text
Project_Ai powered Coach Assistance App/
├── CODEOWNERS
├── LICENSE.txt
├── README.md
├── course_access_acl.json
├── public_course_catalog.json
├── Access Denied.png
├── Access Success.png
├── acl-coachtwo.png
├── acl-coachtwo-2.png
├── acl-contents.png
├── acl-s3.png
├── blocked-words.png
├── coach-one.png
├── custom-tags-verified.png
├── daily-sync-s3-update-1.png
├── daily-sync-s3-update-2.png
├── initial-application-schedule-in-training.png
├── s3-contents-1.png
├── s3-contents-2.png
├── s3-contents-3.png
├── s3-data-source-synced.png
├── s3-manual-upload-1.png
├── s3-manual-upload-2.png
├── s3-synced.png
├── schedule-added-1.png
├── schedule-added-2.png
├── Screenshot 2025-09-08 at 19.35.57.png
├── Project/
│   ├── course_catalog.json
│   ├── personalized_training_plan.md
│   ├── readme.md
│   ├── Sample - CV - 01.docx
│   ├── Sample - CV - 02.docx
│   ├── Sample - CV - 03.docx
│   ├── Sample - Job Description 01.docx
│   ├── Sample - Job Description 02.docx
│   └── Data/
│       ├── Additional-Course-Catalog-A.pdf
│       ├── Additional-Course-Catalog-B.pdf
│       ├── Other Training Catalog URLs.txt
│       ├── Medicine/
│       │   ├── Medicine-Course-Catalog-A.pdf
│       │   ├── Medicine-Course-Catalog-B.pdf
│       │   └── Medicine-Course-Catalog-C.pdf
│       └── Security/
│           └── course_access_acl.json
└── starter/
    └── README.md
```

## Included Files

- **`Project/personalized_training_plan.md` & `Project/readme.md`**: Training plan and project documentation inside the `Project/` folder
- **Course Catalogs & Data (`course_catalog.json`, `public_course_catalog.json`, `Project/Data/`)**: JSON course catalogs, training catalog URLs, and PDF catalogs (including `Additional-Course-Catalog-*.pdf` and `Medicine-Course-Catalog-*.pdf`)
- **Sample Documents (`Project/`)**: Sample CVs (`Sample - CV - 01.docx` through `03.docx`) and job descriptions (`Sample - Job Description 01.docx`, `02.docx`)
- **Access Control & Configurations (`course_access_acl.json`, `Project/Data/Security/course_access_acl.json`, `CODEOWNERS`, `LICENSE.txt`)**: Access control lists and repository metadata
- **Workflow & Setup Screenshots**: Visual captures covering S3 syncing, schedules, access rules, blocked words, custom tags, and coach views
- **`starter/README.md`**: Starter reference notes

## Getting Started

1. **Access the project folder in the repository**
   Browse or clone the repository and open `Project_Ai powered Coach Assistance App`:
   ```bash
   git clone [https://github.com/hasiniliyanawadu/AWS-Business-Intelligence-Engineer-Nanodegree--Project--AI-powered-Career-Assistance-Application.git](https://github.com/hasiniliyanawadu/AWS-Business-Intelligence-Engineer-Nanodegree--Project--AI-powered-Career-Assistance-Application.git)
   cd "AWS-Business-Intelligence-Engineer-Nanodegree--Project--AI-powered-Career-Assistance-Application/Project_Ai powered Coach Assistance App"
   ```

2. **Explore the project files and documentation**
   Review `Project/personalized_training_plan.md`, the sample `.docx` files, JSON catalogs, PDFs under `Project/Data/`, and the workflow screenshots.

## Upload to GitHub

Inside your project folder, initialize Git and push to your repository:

```bash
git init
git add .
git commit -m "Add AI-powered Career Coach Assistance Application project"
git branch -M main
git remote add origin [https://github.com/hasiniliyanawadu/AWS-Business-Intelligence-Engineer-Nanodegree--Project--AI-powered-Career-Assistance-Application.git](https://github.com/hasiniliyanawadu/AWS-Business-Intelligence-Engineer-Nanodegree--Project--AI-powered-Career-Assistance-Application.git)
git push -u origin main
```

*(Note: Individual files—including the largest PDF at ~13.2 MB—are well under GitHub's 100 MB per-file limit. Pushing via Git from your terminal is recommended over browser upload for smooth folder handling.)*

## Acknowledgments

- **AWS AI & ML Scholarship Program** and **Udacity** (*AWS Business Intelligence Engineer Nanodegree*) for the project starter materials and guidelines.

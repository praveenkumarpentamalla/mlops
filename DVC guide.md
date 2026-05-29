# DVC (Data Version Control) — Complete Beginner to Production Guide

> **Audience:** DevOps / MLOps / Data Engineers on Ubuntu/Linux  
> **Focus:** Git repo setup → AWS S3 → Full ML pipeline (practical, company-grade)

---

## Table of Contents

1. [What is DVC and Why You Need It](#1-what-is-dvc-and-why-you-need-it)
2. [Installation](#2-installation)
3. [Git Repository Setup — From Zero](#3-git-repository-setup--from-zero)
4. [DVC Initialization](#4-dvc-initialization)
5. [Dataset Versioning — Hands-On](#5-dataset-versioning--hands-on)
6. [AWS S3 Bucket Setup — From Zero](#6-aws-s3-bucket-setup--from-zero)
7. [Connect DVC to S3](#7-connect-dvc-to-s3)
8. [Push & Pull Data via S3](#8-push--pull-data-via-s3)
9. [Real Team Collaboration Workflow](#9-real-team-collaboration-workflow)
10. [ML Pipeline with dvc.yaml](#10-ml-pipeline-with-dvcyaml)
11. [Experiment Tracking](#11-experiment-tracking)
12. [Metrics and Parameters](#12-metrics-and-parameters)
13. [Production Best Practices](#13-production-best-practices)
14. [Troubleshooting](#14-troubleshooting)
15. [CI/CD Integration](#15-cicd-integration)
16. [Complete End-to-End Practice Project](#16-complete-end-to-end-practice-project)
17. [Command Cheat Sheet](#17-command-cheat-sheet)
18. [Learning Exercises](#18-learning-exercises)

---

## 1. What is DVC and Why You Need It

### The Core Problem

```
Without DVC:
  ┌─────────────────────────────────────────────────────┐
  │  Git repo has code ✓                                │
  │  Git repo has model weights (500MB) ✗  ← too large  │
  │  Git repo has training data (10GB)  ✗  ← too large  │
  │  Nobody knows which data = which model ✗            │
  └─────────────────────────────────────────────────────┘

With DVC:
  ┌─────────────────────────────────────────────────────┐
  │  Git tracks: code + tiny .dvc pointer files ✓       │
  │  S3 / GCS stores: actual large files ✓              │
  │  DVC links: exact data version ↔ exact code ✓       │
  └─────────────────────────────────────────────────────┘
```

### Git vs DVC

| Feature | Git | DVC |
|---|---|---|
| Tracks | Source code, configs | Large data files, models |
| Storage | Local `.git/` folder | Remote: S3, GCS, Azure |
| Pointer | Commit SHA | `.dvc` metadata file |
| Binary diff | Poor | N/A (tracks by hash) |
| Reproducibility | Code only | Code + Data + Pipeline |

### Real-World Use Cases

- Netflix: versioning training datasets for recommendation models
- Banking: regulatory compliance (audit trail of which data trained which model)
- Healthcare: reproducible ML experiments for FDA submissions
- E-commerce: A/B tested models tied to specific dataset snapshots

### DVC Architecture (Text Diagram)

```
  Developer Machine
  ┌──────────────────────────────────────────┐
  │  Working Directory                        │
  │  ├── data/raw/train.csv      ← real file │
  │  ├── data/raw/train.csv.dvc  ← pointer   │
  │  ├── models/model.pkl        ← real file │
  │  ├── models/model.pkl.dvc    ← pointer   │
  │  ├── dvc.yaml                ← pipeline  │
  │  └── .dvc/cache/             ← local cache│
  └──────────┬───────────────────────────────┘
             │ dvc push / dvc pull
             ▼
  AWS S3 Bucket  (or GCS / Azure / SSH)
  ┌──────────────────────────────────────────┐
  │  s3://my-bucket/dvc-store/               │
  │  └── ab/                                 │
  │      └── cdef1234...  ← hashed content   │
  └──────────────────────────────────────────┘
             │
             │ git push / git pull (only .dvc files)
             ▼
  GitHub / GitLab
  ┌──────────────────────────────────────────┐
  │  Repo contains ONLY pointer .dvc files   │
  │  NOT the actual large data files         │
  └──────────────────────────────────────────┘
```

---

## 2. Installation

### Step 1 — Create a Python virtual environment

```bash
# Update system packages first
sudo apt update && sudo apt upgrade -y

# Install Python and venv
sudo apt install python3 python3-pip python3-venv git -y

# Create your project working directory
mkdir ~/mlops-project
cd ~/mlops-project

# Create a virtual environment named 'venv'
python3 -m venv venv

# Activate the virtual environment
source venv/bin/activate

# Your prompt should now show (venv)
# (venv) ubuntu@server:~/mlops-project$
```

**Why virtual environment?** It isolates DVC and project dependencies from the system Python, preventing version conflicts across projects.

### Step 2 — Install DVC with S3 support

```bash
# Install DVC core + AWS S3 backend in one command
pip install "dvc[s3]"

# This installs:
#   dvc          — core DVC package
#   boto3        — AWS SDK for Python (S3 access)
#   s3fs         — S3 filesystem interface

# Verify installation
dvc --version
# Expected output: 3.x.x  (version number)

# See all available commands
dvc --help
```

### Step 3 — Install and configure AWS CLI

```bash
# Install AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Verify
aws --version
# Expected: aws-cli/2.x.x Python/3.x.x Linux/...
```

### Common Installation Issues

| Error | Cause | Fix |
|---|---|---|
| `dvc: command not found` | venv not activated | `source venv/bin/activate` |
| `ERROR: Could not install packages` | pip too old | `pip install --upgrade pip` |
| `ImportError: No module named boto3` | Installed `dvc` not `dvc[s3]` | `pip install "dvc[s3]"` |

---

## 3. Git Repository Setup — From Zero

This section walks through creating a Git repository exactly as companies do before adding DVC.

### Step 1 — Create project directory structure

```bash
# Make sure you're in your project root
cd ~/mlops-project

# Create the standard ML project folder structure
mkdir -p data/raw data/processed models src notebooks reports

# Explanation of each folder:
# data/raw/       — original, immutable source data
# data/processed/ — cleaned, transformed data
# models/         — trained model artifacts (.pkl, .h5, etc.)
# src/            — Python source code (training, evaluation scripts)
# notebooks/      — Jupyter notebooks for exploration
# reports/        — metrics reports, evaluation results
```

### Step 2 — Initialize Git repository

```bash
# Initialize Git (creates the hidden .git/ folder)
git init

# Output:
# Initialized empty Git repository in ~/mlops-project/.git/

# Verify Git was initialized
ls -la
# You will see: .git/  data/  models/  src/  notebooks/  reports/
```

**What `git init` creates:**

```
.git/
├── HEAD          ← points to current branch (refs/heads/main)
├── config        ← local Git configuration
├── description   ← used by GitWeb (ignore for now)
├── hooks/        ← client-side hook scripts
├── info/         ← exclude file for ignored patterns
├── objects/      ← all Git objects (blobs, trees, commits)
└── refs/         ← references: branches and tags
```

### Step 3 — Set your Git identity

```bash
# Required before first commit
git config user.name "Your Name"
git config user.email "you@company.com"

# Verify
git config --list
# user.name=Your Name
# user.email=you@company.com
```

### Step 4 — Create a .gitignore file

```bash
cat > .gitignore << 'EOF'
# Python
__pycache__/
*.py[cod]
*.egg-info/
dist/
build/
.eggs/

# Virtual environments
venv/
.venv/
env/

# Jupyter
.ipynb_checkpoints/
*.ipynb

# DVC (DVC manages these separately — do NOT commit actual data)
/data/raw/*
/data/processed/*
/models/*

# BUT we DO want to track .dvc pointer files
!*.dvc

# System
.DS_Store
.env
*.log

# IDE
.vscode/
.idea/
EOF
```

**Key rule:** We ignore the actual large files (`/data/raw/*`) but allow `.dvc` pointer files (`!*.dvc`). Git only sees the pointers; DVC manages the real files.

### Step 5 — Create README and requirements files

```bash
# Create README
cat > README.md << 'EOF'
# MLOps Project

## Setup
```bash
git clone <repo-url>
cd mlops-project
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
dvc pull
```

## Run Pipeline
```bash
dvc repro
```
EOF

# Create requirements.txt
cat > requirements.txt << 'EOF'
dvc[s3]==3.50.0
pandas==2.1.0
scikit-learn==1.3.0
numpy==1.24.0
PyYAML==6.0
EOF
```

### Step 6 — First Git commit

```bash
# Stage all files
git add .

# Check what is staged
git status
# On branch master
# Changes to be committed:
#   new file:   .gitignore
#   new file:   README.md
#   new file:   requirements.txt

# Create the first commit
git commit -m "feat: initial project structure"

# Output:
# [master (root-commit) a1b2c3d] feat: initial project structure
#  3 files changed, 45 insertions(+)
#  create mode 100644 .gitignore
#  create mode 100644 README.md
#  create mode 100644 requirements.txt
```

### Step 7 — Connect to GitHub remote

```bash
# Create a new repo on GitHub first (via browser or GitHub CLI)
# Then add the remote:
git remote add origin https://github.com/yourname/mlops-project.git

# Rename default branch to main (modern convention)
git branch -M main

# Push to GitHub
git push -u origin main

# -u sets upstream so future 'git push' works without arguments
```

---

## 4. DVC Initialization

### Step 1 — Initialize DVC inside the Git repo

```bash
# Must be inside a Git repo to initialize DVC
dvc init

# Output:
# Initialized DVC repository.
#
# You can now commit the changes to git.
#
#   +---------------------------------------------------------------------+
#   |                                                                     |
#   |        DVC has enabled anonymous aggregate usage analytics.         |
#   |     Read the analytics documentation (and how to opt out) here:    |
#   |             <https://dvc.org/doc/user-guide/analytics>              |
#   |                                                                     |
#   +---------------------------------------------------------------------+
#
# What's next?
#         - Check out the documentation: https://dvc.org/doc
#         - Get help and share ideas: https://discuss.dvc.org
#         - Star us on GitHub: https://github.com/iterative/dvc
```

### What DVC init creates

```bash
ls -la .dvc/
# .dvc/
# ├── .gitignore     ← tells Git to ignore DVC cache (the actual file data)
# ├── config         ← DVC configuration (remotes, settings)
# └── tmp/           ← temporary DVC files

cat .dvc/.gitignore
# /config.local
# /tmp
# /cache
```

**Why `.dvc/cache` is in .gitignore:** The cache holds actual file content (can be GBs). Git should never track it — only DVC manages it.

### Step 2 — Commit DVC initialization to Git

```bash
git add .dvc/ .dvcignore
git commit -m "feat: initialize DVC"
```

Now your project has both Git (code tracking) and DVC (data tracking) initialized.

---

## 5. Dataset Versioning — Hands-On

### Create a sample dataset

```bash
# Create a sample CSV dataset (simulating real training data)
python3 - << 'EOF'
import pandas as pd
import numpy as np

np.random.seed(42)
n = 1000

df = pd.DataFrame({
    'feature_1': np.random.randn(n),
    'feature_2': np.random.randn(n),
    'feature_3': np.random.uniform(0, 100, n),
    'label': np.random.choice([0, 1], n)
})

df.to_csv('data/raw/train.csv', index=False)
print(f"Dataset created: {len(df)} rows")
print(df.head())
EOF

# Verify
ls -lh data/raw/
# -rw-rw-r-- 1 ubuntu ubuntu 42K data/raw/train.csv
```

### Track the dataset with DVC

```bash
# This is the core DVC command for adding files
dvc add data/raw/train.csv

# Output:
# 100% Adding...|████████████████████████████████|1/1 [00:00,  2.35file/s]
#
# To track the changes with git, run:
#   git add data/raw/.gitignore data/raw/train.csv.dvc
#
# To enable auto staging, run:
#   dvc config core.autostage true
```

**What happened internally:**

```
1. DVC computed SHA256 hash of train.csv
   Hash: ab/cdef1234567890abcdef1234567890

2. DVC MOVED train.csv into local cache:
   .dvc/cache/files/md5/ab/cdef1234...

3. DVC created a SYMLINK (or copy) back:
   data/raw/train.csv → .dvc/cache/files/md5/ab/cdef...

4. DVC wrote a pointer file:
   data/raw/train.csv.dvc
```

### Inspect the .dvc pointer file

```bash
cat data/raw/train.csv.dvc
# outs:
# - md5: abcdef1234567890abcdef1234567890
#   size: 42156
#   hash: md5
#   path: train.csv
```

This tiny file (< 200 bytes) is what Git tracks. It points to the actual 42KB file stored in the DVC cache.

### Commit the pointer file to Git

```bash
# Add the .dvc file and updated .gitignore
git add data/raw/train.csv.dvc data/raw/.gitignore
git commit -m "data: add initial training dataset v1 (1000 rows)"
```

### Simulate dataset update (Version 2)

```bash
# Update the dataset — add 500 more rows
python3 - << 'EOF'
import pandas as pd
import numpy as np

# Load existing
df = pd.read_csv('data/raw/train.csv')

# Add new rows
np.random.seed(99)
n_new = 500
new_rows = pd.DataFrame({
    'feature_1': np.random.randn(n_new),
    'feature_2': np.random.randn(n_new),
    'feature_3': np.random.uniform(0, 100, n_new),
    'label': np.random.choice([0, 1], n_new)
})

df_v2 = pd.concat([df, new_rows], ignore_index=True)
df_v2.to_csv('data/raw/train.csv', index=False)
print(f"Updated dataset: {len(df_v2)} rows")
EOF

# Track the updated version
dvc add data/raw/train.csv

# Commit new version
git add data/raw/train.csv.dvc
git commit -m "data: update training dataset v2 (1500 rows)"
```

### Restore an old dataset version

```bash
# See all commits
git log --oneline
# a4b5c6d data: update training dataset v2 (1500 rows)
# 1a2b3c4 data: add initial training dataset v1 (1000 rows)
# ...

# Go back to v1
git checkout 1a2b3c4 -- data/raw/train.csv.dvc

# Tell DVC to restore the actual file that matches the old pointer
dvc checkout

# Verify it's back to v1
wc -l data/raw/train.csv
# 1001   (1000 rows + header)

# Go back to latest
git checkout main -- data/raw/train.csv.dvc
dvc checkout
```

---

## 6. AWS S3 Bucket Setup — From Zero

This section covers creating an S3 bucket and IAM permissions from scratch, exactly as a DevOps engineer would do it in production.

### Step 1 — Create an IAM User for DVC

**In AWS Console:**

1. Go to **IAM** → **Users** → **Create user**
2. Username: `dvc-mlops-user`
3. Access type: **Programmatic access** (Access key ID + Secret)
4. Attach policy: create a custom policy (see below)

**Custom IAM Policy for DVC** — least-privilege:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DVCBucketAccess",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:ListBucket",
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::my-dvc-store-bucket",
                "arn:aws:s3:::my-dvc-store-bucket/*"
            ]
        }
    ]
}
```

**Why least-privilege?** Never give `s3:*` or `AdministratorAccess`. DVC only needs get/put/delete/list on its specific bucket.

5. Download the **Access Key ID** and **Secret Access Key** — you cannot retrieve them later.

### Step 2 — Create S3 Bucket via AWS CLI

```bash
# Configure AWS CLI with your IAM credentials
aws configure
# AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
# AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
# Default region name [None]: ap-south-1
# Default output format [None]: json

# Verify credentials work
aws sts get-caller-identity
# {
#     "UserId": "AIDAIOSFODNN7EXAMPLE",
#     "Account": "123456789012",
#     "Arn": "arn:aws:iam::123456789012:user/dvc-mlops-user"
# }

# Create the S3 bucket
# Bucket names must be globally unique across all AWS accounts
aws s3 mb s3://my-dvc-store-bucket-2024 --region ap-south-1

# Output:
# make_bucket: my-dvc-store-bucket-2024

# Verify the bucket exists
aws s3 ls
# 2024-01-15 10:30:00 my-dvc-store-bucket-2024
```

### Step 3 — Configure S3 Bucket Security

```bash
# Block ALL public access (important for sensitive ML data)
aws s3api put-public-access-block \
    --bucket my-dvc-store-bucket-2024 \
    --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Enable versioning (allows S3-level file history as backup)
aws s3api put-bucket-versioning \
    --bucket my-dvc-store-bucket-2024 \
    --versioning-configuration Status=Enabled

# Enable server-side encryption (AES-256)
aws s3api put-bucket-encryption \
    --bucket my-dvc-store-bucket-2024 \
    --server-side-encryption-configuration '{
        "Rules": [{
            "ApplyServerSideEncryptionByDefault": {
                "SSEAlgorithm": "AES256"
            }
        }]
    }'

# Verify bucket configuration
aws s3api get-bucket-versioning --bucket my-dvc-store-bucket-2024
# {
#     "Status": "Enabled"
# }
```

### S3 Bucket Folder Structure (how DVC organizes data)

```
s3://my-dvc-store-bucket-2024/
└── dvc-store/                     ← DVC remote prefix
    └── files/
        └── md5/
            ├── ab/
            │   └── cdef1234567890abcdef1234567890  ← train.csv v1
            ├── cd/
            │   └── ef5678901234cdcdef5678901234    ← train.csv v2
            └── 12/
                └── 345678901234567890123456789012  ← model.pkl
```

DVC uses the first 2 characters of the MD5 hash as a directory prefix — this prevents having millions of files in one directory (a common filesystem performance problem).

---

## 7. Connect DVC to S3

### Configure DVC remote storage

```bash
# Add S3 as DVC remote (named 'myremote')
dvc remote add -d myremote s3://my-dvc-store-bucket-2024/dvc-store

# -d flag makes this the DEFAULT remote
# DVC will use it automatically for push/pull

# Verify configuration
cat .dvc/config
# [core]
#     remote = myremote
# ['remote "myremote"']
#     url = s3://my-dvc-store-bucket-2024/dvc-store

# If your EC2 instance uses an IAM role (recommended for production),
# no additional auth is needed. For local dev with credentials:
dvc remote modify myremote region ap-south-1

# Commit the remote config to Git so all teammates get it
git add .dvc/config
git commit -m "config: add S3 DVC remote storage"
```

### Using IAM Roles on EC2 (Production Best Practice)

In production, you never hard-code AWS credentials. Instead:

```bash
# On EC2, attach an IAM Role to the instance
# The role should have the same S3 policy shown in Step 1

# DVC automatically uses the instance role — no aws configure needed
# Verify with:
aws sts get-caller-identity  # Should show the role ARN
```

### Using Environment Variables (for CI/CD)

```bash
# In GitHub Actions / Jenkins, inject credentials as environment variables
export AWS_ACCESS_KEY_ID="AKIAIOSFODNN7EXAMPLE"
export AWS_SECRET_ACCESS_KEY="wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
export AWS_DEFAULT_REGION="ap-south-1"

# DVC reads these automatically via boto3
```

---

## 8. Push & Pull Data via S3

### Push local data to S3

```bash
# Push all tracked files to the default S3 remote
dvc push

# Output:
# Collecting                                         |1.00 [00:00, 1.58file/s]
# Pushing
# 1 file pushed

# Push a specific file only
dvc push data/raw/train.csv.dvc

# Verify on S3
aws s3 ls s3://my-dvc-store-bucket-2024/dvc-store/ --recursive
# 2024-01-15 10:45:12      42156 dvc-store/files/md5/ab/cdef1234...
```

### Pull data from S3

```bash
# On a new machine or after `git clone`:

# First, restore the pointer files via git
git pull

# Then, download the actual data from S3
dvc pull

# Output:
# Collecting                                         |1.00 [00:00,  5.2file/s]
# Fetching
# Building workspace index                           |1.00 [00:00,  2.3file/s]
# Comparing indexes                                  |2.00 [00:00, 30.4pair/s]
# Downloading
# 1 file downloaded

# Pull a specific file
dvc pull data/raw/train.csv.dvc

# Verify the file is restored
ls -lh data/raw/
# -rw-rw-r-- 1 ubuntu ubuntu 42K data/raw/train.csv
```

### Understanding the DVC data flow

```
dvc add train.csv
    └── Computes MD5 hash
    └── Copies file to .dvc/cache/
    └── Creates train.csv.dvc pointer

git commit (train.csv.dvc)
    └── Stores pointer in Git history

dvc push
    └── Uploads .dvc/cache/ contents → S3

dvc pull (on another machine)
    └── Reads train.csv.dvc pointer from Git
    └── Downloads matching hash from S3
    └── Copies to .dvc/cache/ and working directory
```

---

## 9. Real Team Collaboration Workflow

### Developer A — Adding and sharing data

```bash
# === DEVELOPER A's MACHINE ===

# 1. Create the dataset
python3 src/download_data.py  # or however data is acquired

# 2. Track with DVC
dvc add data/raw/train.csv

# 3. Push data to S3 FIRST (so Developer B can pull it)
dvc push

# 4. Then push code to GitHub
git add data/raw/train.csv.dvc data/raw/.gitignore
git commit -m "data: add training dataset v1"
git push origin main

# ✅ Correct order: dvc push BEFORE git push
# ❌ Wrong order: git push first — Developer B would see the pointer
#                 but the actual data isn't on S3 yet
```

### Developer B — Cloning and getting data

```bash
# === DEVELOPER B's MACHINE ===

# 1. Clone the repository (gets code + .dvc pointer files)
git clone https://github.com/yourname/mlops-project.git
cd mlops-project

# 2. Set up Python environment
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# 3. Configure AWS credentials
aws configure  # or use IAM role if on EC2

# 4. Pull the actual data from S3
dvc pull

# DVC reads the .dvc files, finds the hashes, downloads from S3
# Output: 1 file downloaded

# 5. Verify
ls -lh data/raw/
# -rw-rw-r-- 1 ubuntu ubuntu 42K data/raw/train.csv
```

### Developer B — Making changes and sharing back

```bash
# Developer B processes the data
python3 src/preprocess.py  # generates data/processed/train_clean.csv

# Track the processed data
dvc add data/processed/train_clean.csv

# Push processed data to S3
dvc push

# Commit and push to Git
git add data/processed/train_clean.csv.dvc data/processed/.gitignore
git commit -m "data: add preprocessed dataset"
git push origin main
```

---

## 10. ML Pipeline with dvc.yaml

### Project structure for a pipeline

```
mlops-project/
├── data/
│   ├── raw/train.csv
│   └── processed/
├── models/
├── src/
│   ├── preprocess.py
│   ├── train.py
│   └── evaluate.py
├── reports/
│   └── metrics.json
├── params.yaml          ← pipeline parameters
├── dvc.yaml             ← pipeline definition
└── requirements.txt
```

### params.yaml — centralize all parameters

```yaml
# params.yaml
preprocess:
  test_size: 0.2
  random_state: 42

train:
  model_type: random_forest
  n_estimators: 100
  max_depth: 5
  random_state: 42

evaluate:
  threshold: 0.5
```

### src/preprocess.py

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
import yaml
import os

# Load parameters
with open("params.yaml") as f:
    params = yaml.safe_load(f)

p = params["preprocess"]

# Load raw data
df = pd.read_csv("data/raw/train.csv")
print(f"Loaded {len(df)} rows")

# Simple feature engineering
df["feature_1_squared"] = df["feature_1"] ** 2
df["feature_interaction"] = df["feature_1"] * df["feature_2"]

# Split
X = df.drop("label", axis=1)
y = df["label"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=p["test_size"],
    random_state=p["random_state"]
)

# Save
os.makedirs("data/processed", exist_ok=True)
X_train.to_csv("data/processed/X_train.csv", index=False)
X_test.to_csv("data/processed/X_test.csv", index=False)
y_train.to_csv("data/processed/y_train.csv", index=False)
y_test.to_csv("data/processed/y_test.csv", index=False)

print(f"Train size: {len(X_train)}, Test size: {len(X_test)}")
```

### src/train.py

```python
import pandas as pd
import pickle
import yaml
import json
import os
from sklearn.ensemble import RandomForestClassifier

with open("params.yaml") as f:
    params = yaml.safe_load(f)

p = params["train"]

# Load processed data
X_train = pd.read_csv("data/processed/X_train.csv")
y_train = pd.read_csv("data/processed/y_train.csv").values.ravel()

# Train model
model = RandomForestClassifier(
    n_estimators=p["n_estimators"],
    max_depth=p["max_depth"],
    random_state=p["random_state"]
)
model.fit(X_train, y_train)
print(f"Trained {p['model_type']} with {p['n_estimators']} trees")

# Save model
os.makedirs("models", exist_ok=True)
with open("models/model.pkl", "wb") as f:
    pickle.dump(model, f)

print("Model saved to models/model.pkl")
```

### src/evaluate.py

```python
import pandas as pd
import pickle
import json
import yaml
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score

with open("params.yaml") as f:
    params = yaml.safe_load(f)

# Load model
with open("models/model.pkl", "rb") as f:
    model = pickle.load(f)

# Load test data
X_test = pd.read_csv("data/processed/X_test.csv")
y_test = pd.read_csv("data/processed/y_test.csv").values.ravel()

# Predict and evaluate
y_pred = model.predict(X_test)

metrics = {
    "accuracy":  round(accuracy_score(y_test, y_pred), 4),
    "precision": round(precision_score(y_test, y_pred, zero_division=0), 4),
    "recall":    round(recall_score(y_test, y_pred, zero_division=0), 4),
    "f1":        round(f1_score(y_test, y_pred, zero_division=0), 4)
}

# Save metrics
import os
os.makedirs("reports", exist_ok=True)
with open("reports/metrics.json", "w") as f:
    json.dump(metrics, f, indent=2)

print("Metrics:")
for k, v in metrics.items():
    print(f"  {k}: {v}")
```

### dvc.yaml — define the pipeline

```yaml
stages:
  preprocess:
    cmd: python src/preprocess.py
    deps:
      - src/preprocess.py
      - data/raw/train.csv
    params:
      - preprocess
    outs:
      - data/processed/X_train.csv
      - data/processed/X_test.csv
      - data/processed/y_train.csv
      - data/processed/y_test.csv

  train:
    cmd: python src/train.py
    deps:
      - src/train.py
      - data/processed/X_train.csv
      - data/processed/y_train.csv
    params:
      - train
    outs:
      - models/model.pkl

  evaluate:
    cmd: python src/evaluate.py
    deps:
      - src/evaluate.py
      - models/model.pkl
      - data/processed/X_test.csv
      - data/processed/y_test.csv
    params:
      - evaluate
    metrics:
      - reports/metrics.json:
          cache: false
```

### Run the pipeline

```bash
# Run all stages (only runs stages whose deps/params changed)
dvc repro

# Output:
# Running stage 'preprocess':
# > python src/preprocess.py
# Loaded 1500 rows
# Train size: 1200, Test size: 300
#
# Running stage 'train':
# > python src/train.py
# Trained random_forest with 100 trees
# Model saved to models/model.pkl
#
# Running stage 'evaluate':
# > python src/evaluate.py
# Metrics:
#   accuracy: 0.8233
#   precision: 0.8156
#   recall: 0.7944
#   f1: 0.8049
#
# To track the changes with git, run:
#   git add reports/metrics.json dvc.lock

# View the pipeline DAG
dvc dag

# Output (text diagram):
#         +------------------+
#         | data/raw/train.csv|
#         +------------------+
#                  *
#                  *
#         +-------------+
#         | preprocess  |
#         +-------------+
#            **      **
#           *            *
#        ***              ***
#   +-------+          +-------+
#   | train |          | (test)|
#   +-------+          +-------+
#       *
#       *
# +----------+
# | evaluate |
# +----------+

# Commit the pipeline results
git add dvc.yaml dvc.lock params.yaml reports/metrics.json
git commit -m "pipeline: run v1 - accuracy 0.8233"
dvc push  # push model.pkl and processed data to S3
```

### dvc repro Intelligence

```bash
# Change a parameter
vim params.yaml  # change n_estimators from 100 to 200

# DVC knows only 'train' and 'evaluate' need to re-run (not preprocess)
dvc repro
# Stage 'preprocess' didn't change, skipping
# Running stage 'train': ...
# Running stage 'evaluate': ...
```

---

## 11. Experiment Tracking

```bash
# Run experiment with different parameters (without modifying files)
dvc exp run --set-param train.n_estimators=200

# Run multiple experiments
dvc exp run --set-param train.n_estimators=50
dvc exp run --set-param train.n_estimators=200 --set-param train.max_depth=10

# Show all experiments
dvc exp show
# ┏━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━┓
# ┃ Experiment   ┃ accuracy ┃ n_estimators         ┃
# ┡━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━┩
# │ main         │ 0.8233   │ 100                  │
# │ exp-abc123   │ 0.8012   │ 50                   │
# │ exp-def456   │ 0.8445   │ 200                  │
# └──────────────┴──────────┴──────────────────────┘

# Compare two experiments
dvc exp diff exp-abc123 exp-def456

# Apply (promote) the best experiment to main
dvc exp apply exp-def456

# Save it as a Git commit
git add .
git commit -m "experiment: promote n_estimators=200, accuracy=0.8445"
```

---

## 12. Metrics and Parameters

```bash
# Show current metrics
dvc metrics show
# reports/metrics.json:
#   accuracy: 0.8445
#   precision: 0.8312
#   recall: 0.8201
#   f1: 0.8256

# Compare metrics between Git commits
git stash  # or checkout old commit
dvc metrics diff HEAD~1

# Output:
# Path                   Metric    Old     New    Change   % Change
# reports/metrics.json   accuracy  0.8233  0.8445  0.0212   2.58%
# reports/metrics.json   f1        0.8049  0.8256  0.0207   2.57%

# Show parameters
dvc params show
# params.yaml:
#   preprocess.test_size: 0.2
#   train.n_estimators: 200
#   train.max_depth: 5
```

---

## 13. Production Best Practices

### Folder Structure (company standard)

```
mlops-project/
├── .dvc/
│   ├── config                  ← remote storage config
│   └── .gitignore
├── .github/
│   └── workflows/
│       └── dvc-pipeline.yml    ← CI/CD
├── data/
│   ├── raw/
│   │   ├── .gitignore
│   │   └── train.csv.dvc       ← tracked by DVC
│   └── processed/
│       ├── .gitignore
│       └── *.dvc
├── models/
│   ├── .gitignore
│   └── model.pkl.dvc
├── src/
│   ├── preprocess.py
│   ├── train.py
│   └── evaluate.py
├── reports/
│   └── metrics.json            ← tracked by Git (small file)
├── notebooks/
│   └── exploration.ipynb
├── tests/
│   └── test_pipeline.py
├── dvc.yaml
├── dvc.lock                    ← auto-generated, commit to Git
├── params.yaml
├── requirements.txt
└── README.md
```

### Git Branching with DVC

```bash
# Feature branch workflow
git checkout -b feature/new-model-architecture

# Experiment on the branch
vim src/train.py  # modify model
dvc repro
dvc push  # push new model artifacts to S3

git add .
git commit -m "experiment: try gradient boosting model"
git push origin feature/new-model-architecture

# After review, merge to main
git checkout main
git merge feature/new-model-architecture

# Rollback to previous model (if new one is worse)
git revert HEAD
dvc checkout  # restore the data/models matching the reverted commit
```

### S3 Cost Optimization

```bash
# Use S3 Intelligent-Tiering for data older than 30 days
aws s3api put-bucket-lifecycle-configuration \
    --bucket my-dvc-store-bucket-2024 \
    --lifecycle-configuration '{
        "Rules": [{
            "ID": "move-to-intelligent-tiering",
            "Status": "Enabled",
            "Transitions": [{
                "Days": 30,
                "StorageClass": "INTELLIGENT_TIERING"
            }],
            "Filter": {"Prefix": "dvc-store/"}
        }]
    }'

# For archived experiments (very old data), transition to Glacier
# This can reduce storage costs by 80%+
```

---

## 14. Troubleshooting

### Error 1: Remote not configured

```bash
# Error:
# ERROR: failed to push data to the cloud – Remote storage is not set up

# Fix:
dvc remote add -d myremote s3://your-bucket/dvc-store
git add .dvc/config && git commit -m "config: add DVC remote"
```

### Error 2: S3 Authentication Failed

```bash
# Error:
# ERROR: Authentication failure: Unable to locate credentials

# Fix — check credentials are set:
aws configure list
# If empty, reconfigure:
aws configure

# Or export environment variables:
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."

# Test S3 access directly:
aws s3 ls s3://your-bucket/
```

### Error 3: Missing cache (file not found after git checkout)

```bash
# Error:
# ERROR: failed to pull data from the cloud – [Errno 2] No such file or directory

# Cause: the .dvc file was committed but data was never pushed to S3

# Fix — on the machine that has the data:
dvc push

# Then on your machine:
dvc pull
```

### Error 4: Git conflict in dvc.lock

```bash
# Error: CONFLICT in dvc.lock

# Fix — accept the incoming version and re-run pipeline:
git checkout --theirs dvc.lock
git add dvc.lock
dvc repro  # re-run to regenerate correct dvc.lock
git add dvc.lock
git commit -m "fix: resolve dvc.lock conflict"
```

### Error 5: Corrupted cache

```bash
# Error: Hash mismatch

# Fix:
dvc cache repro  # validates and repairs local cache
# or
rm -rf .dvc/cache && dvc pull  # nuclear option: re-download everything
```

### Error 6: Permission denied on S3

```bash
# Error: botocore.exceptions.ClientError: AccessDenied

# Check your IAM policy includes these actions:
# s3:GetObject, s3:PutObject, s3:DeleteObject, s3:ListBucket

# Check bucket name and region match:
dvc remote modify myremote region ap-south-1
```

### Error 7: Pipeline stage not re-running

```bash
# Expected stage to re-run but DVC says "skipping"

# Force re-run a specific stage:
dvc repro --force evaluate

# Force re-run all stages:
dvc repro --force

# Check what DVC thinks changed:
dvc status
```

---

## 15. CI/CD Integration

### GitHub Actions workflow

```yaml
# .github/workflows/dvc-pipeline.yml
name: DVC ML Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  run-pipeline:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-south-1

      - name: Pull DVC data from S3
        run: dvc pull

      - name: Run DVC pipeline
        run: dvc repro

      - name: Show metrics
        run: dvc metrics show

      - name: Push updated artifacts to S3
        if: github.ref == 'refs/heads/main'
        run: dvc push

      - name: Commit dvc.lock if changed
        if: github.ref == 'refs/heads/main'
        run: |
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add dvc.lock reports/metrics.json
          git diff --cached --quiet || git commit -m "ci: update dvc.lock and metrics [skip ci]"
          git push
```

**Important:** Store `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in GitHub repo **Secrets** (Settings → Secrets and variables → Actions), never in code.

---

## 16. Complete End-to-End Practice Project

Follow these commands in order on a clean Ubuntu machine to practice everything:

```bash
# ===== SETUP =====
mkdir ~/dvc-practice && cd ~/dvc-practice
python3 -m venv venv && source venv/bin/activate
pip install "dvc[s3]" pandas scikit-learn pyyaml

# ===== GIT INIT =====
git init
git config user.name "Your Name"
git config user.email "you@example.com"
mkdir -p data/raw data/processed models src reports

# ===== DVC INIT =====
dvc init
git add .
git commit -m "feat: init git and dvc"

# ===== CREATE DATA =====
python3 -c "
import pandas as pd, numpy as np
np.random.seed(42)
n=2000
pd.DataFrame({'f1':np.random.randn(n),'f2':np.random.randn(n),'label':np.random.choice([0,1],n)}).to_csv('data/raw/train.csv',index=False)
print('Data created')
"

# ===== TRACK DATA =====
dvc add data/raw/train.csv
git add data/raw/train.csv.dvc data/raw/.gitignore
git commit -m "data: add training dataset"

# ===== AWS S3 SETUP =====
aws configure  # enter your credentials
BUCKET="dvc-practice-$(date +%s)"  # unique bucket name
aws s3 mb s3://$BUCKET --region ap-south-1
echo "Bucket: $BUCKET"

# ===== CONFIGURE DVC REMOTE =====
dvc remote add -d myremote s3://$BUCKET/dvc-store
dvc remote modify myremote region ap-south-1
git add .dvc/config
git commit -m "config: add S3 DVC remote"

# ===== PUSH DATA =====
dvc push
echo "Data is now on S3!"

# ===== CREATE PIPELINE =====
cat > params.yaml << 'EOF'
train:
  n_estimators: 100
  max_depth: 5
  test_size: 0.2
  random_state: 42
EOF

cat > src/train.py << 'EOF'
import pandas as pd, pickle, yaml, json, os
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, f1_score

with open("params.yaml") as f:
    p = yaml.safe_load(f)["train"]

df = pd.read_csv("data/raw/train.csv")
X, y = df.drop("label",axis=1), df["label"]
Xtr,Xte,ytr,yte = train_test_split(X,y,test_size=p["test_size"],random_state=p["random_state"])

model = RandomForestClassifier(n_estimators=p["n_estimators"],max_depth=p["max_depth"],random_state=p["random_state"])
model.fit(Xtr,ytr)
ypred = model.predict(Xte)

os.makedirs("models",exist_ok=True)
with open("models/model.pkl","wb") as f: pickle.dump(model,f)

os.makedirs("reports",exist_ok=True)
metrics = {"accuracy":round(accuracy_score(yte,ypred),4),"f1":round(f1_score(yte,ypred),4)}
with open("reports/metrics.json","w") as f: json.dump(metrics,f,indent=2)
print(metrics)
EOF

cat > dvc.yaml << 'EOF'
stages:
  train:
    cmd: python src/train.py
    deps:
      - src/train.py
      - data/raw/train.csv
    params:
      - train
    outs:
      - models/model.pkl
    metrics:
      - reports/metrics.json:
          cache: false
EOF

# ===== RUN PIPELINE =====
dvc repro
dvc dag
dvc metrics show

# ===== EXPERIMENT =====
dvc exp run --set-param train.n_estimators=200
dvc exp show

# ===== COMMIT AND PUSH =====
git add dvc.yaml dvc.lock params.yaml reports/metrics.json src/train.py
git commit -m "pipeline: complete ML pipeline with metrics"
dvc push

echo "🎉 End-to-end DVC project complete!"
```

---

## 17. Command Cheat Sheet

### Core Commands

| Command | What it does | When to use |
|---|---|---|
| `dvc init` | Initialize DVC in a Git repo | Once per project |
| `dvc add <file>` | Track a file with DVC | When adding new data/model files |
| `dvc push` | Upload DVC-tracked files to remote storage | After `dvc add` or pipeline run |
| `dvc pull` | Download DVC-tracked files from remote | After `git clone` or `git pull` |
| `dvc checkout` | Restore files matching current `.dvc` pointers | After `git checkout` to another branch/commit |
| `dvc repro` | Run the pipeline (only changed stages) | After changing data, code, or params |
| `dvc dag` | Show pipeline as a directed acyclic graph | To visualize dependencies |
| `dvc status` | Show what has changed vs last commit | Before pushing |
| `dvc metrics show` | Display current metric values | After evaluation |
| `dvc metrics diff` | Compare metrics between commits | Code review |
| `dvc exp run` | Run an experiment with param overrides | Hyperparameter search |
| `dvc exp show` | Table of all experiments | Choose best experiment |
| `dvc exp apply` | Promote an experiment to workspace | After selecting best exp |
| `dvc remote add` | Register a remote storage (S3, GCS, etc.) | During project setup |
| `dvc cache repro` | Validate and repair local cache | When cache corruption suspected |
| `dvc gc` | Garbage collect unused cached files | Periodically to free disk |

### Flags Reference

```bash
dvc remote add -d    # -d = set as default remote
dvc push --all-tags  # push all Git-tagged versions
dvc pull --run-cache # also pull cached pipeline outputs
dvc repro --force    # force re-run all stages
dvc repro -s train   # run only the 'train' stage
dvc exp run -n exp1  # name the experiment 'exp1'
```

---

## 18. Learning Exercises

### Beginner Level

1. Initialize a new Git + DVC project from scratch with the full folder structure.
2. Create a CSV file with 500 rows, track it with DVC, modify it to 1000 rows, track the update, and restore the original.
3. Create an S3 bucket, configure it as a DVC remote, and do a push/pull cycle.
4. Use `git log` and `dvc checkout` to travel between two data versions.

### Intermediate Level

5. Create a 2-stage DVC pipeline (preprocess → train) with `dvc.yaml`.
6. Modify a parameter in `params.yaml`, run `dvc repro`, and observe which stages re-run.
7. Run 3 experiments with different `n_estimators` values, compare with `dvc exp show`, and promote the best.
8. Simulate Developer A/B collaboration: Developer A pushes data; Developer B clones and pulls.

### Advanced Level

9. Set up a GitHub Actions workflow that runs `dvc repro` on every push to main.
10. Implement Git branching — create a `feature/new-model` branch, experiment, and merge to main.
11. Add S3 lifecycle policies to move DVC artifacts older than 60 days to Glacier.
12. Simulate a corrupted cache scenario and recover using `dvc pull`.

### Production Level

13. Integrate DVC with MLflow for experiment tracking — log DVC run metadata to MLflow.
14. Build a complete CI/CD pipeline: GitHub push → GitHub Actions → DVC repro → auto-commit metrics → Slack notification.
15. Implement a DVC remote per environment (dev/staging/prod) with different S3 buckets.
16. Write a `Makefile` wrapping common DVC + Git commands for your team.

---

## Appendix: DVC + MLflow Integration (Quick Reference)

```python
# In src/train.py, add MLflow logging alongside DVC
import mlflow

with mlflow.start_run():
    # Log DVC-tracked params
    mlflow.log_params(params["train"])

    # Train model (same as before)
    model.fit(X_train, y_train)

    # Log metrics to BOTH DVC (metrics.json) and MLflow
    mlflow.log_metrics(metrics)

    # Log model artifact to MLflow (separate from DVC)
    mlflow.sklearn.log_model(model, "model")
```

DVC handles **data lineage** (which data → which model), while MLflow handles **experiment UI** (interactive charts, model registry). They complement each other perfectly in production.

---

*Document generated for DVC v3.x | Ubuntu 22.04/24.04 | AWS CLI v2 | Python 3.10+*

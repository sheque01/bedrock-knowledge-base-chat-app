# Bedrock Knowledge Base Chat Application

A full-stack Retrieval-Augmented Generation (RAG) chat application built on AWS using Amazon Bedrock, Aurora Serverless PostgreSQL, Terraform, and Streamlit.

This project demonstrates how to design and deploy a production-style LLM system that retrieves domain-specific knowledge from a managed vector database and generates context-aware responses through Amazon Bedrock.

---

## Project Overview

This application allows users to query a domain-specific knowledge base (Heavy Machinery documentation) through a Streamlit chat interface.

The system uses:

- Amazon Bedrock (Claude models) for text generation  
- Amazon Bedrock Knowledge Base for retrieval  
- Aurora Serverless PostgreSQL for vector storage  
- Amazon S3 for document storage  
- Terraform for infrastructure provisioning  
- Streamlit for the frontend interface  

The result is a Retrieval-Augmented Generation (RAG) pipeline deployed entirely on AWS infrastructure.

---

## Architecture Overview

High-level system flow:

1. User submits a question in the Streamlit chat UI  
2. The prompt is validated using an LLM-based guardrail  
3. Relevant documents are retrieved from the Bedrock Knowledge Base  
4. Retrieved context is appended to the user query  
5. The LLM generates a response grounded in retrieved data  

Infrastructure is provisioned using Terraform across two stacks:

- **Stack 1:** VPC, Aurora Serverless, S3, IAM roles  
- **Stack 2:** Bedrock Knowledge Base and supporting IAM roles  

---

## Tech Stack

- Python  
- Amazon Bedrock  
- Amazon Bedrock Knowledge Base  
- Aurora Serverless PostgreSQL  
- Amazon S3  
- Terraform  
- Streamlit  
- boto3  

---

## Repository Structure

```
project-root/
│
├── app.py                  # Streamlit chat application
├── bedrock_utils.py        # Bedrock invocation and retrieval logic
├── requirements.txt        # Python dependencies
├── README.md
├── .gitignore
│
├── stack1/                 # Terraform: VPC, Aurora, S3
├── stack2/                 # Terraform: Bedrock Knowledge Base
├── modules/                # Reusable Terraform modules
├── scripts/                # SQL setup + S3 upload script
└── spec-sheets/            # Example documentation files
```

---

## Prerequisites

Before running this project, ensure you have:

- AWS CLI installed and configured  
- Terraform (v0.12 or later)  
- Python 3.10 or later  
- pip  

You must also have appropriate AWS permissions for:

- RDS  
- S3  
- IAM  
- Bedrock  
- VPC resources  

---

## Infrastructure Deployment

### Step 1 – Deploy Stack 1 (Core Infrastructure)

Navigate to the Stack 1 directory:

```
cd stack1
terraform init
terraform apply
```

This provisions:

- VPC  
- Aurora Serverless PostgreSQL cluster  
- S3 bucket  
- Required IAM roles  

After deployment, note the outputs (Aurora endpoint, bucket name, etc.).

---

### Step 2 – Prepare the Database

Run the SQL commands in:

```
scripts/aurora_sql.sql
```

This prepares the database for vector storage.

You can execute this using the Amazon RDS Query Editor.

---

### Step 3 – Deploy Stack 2 (Knowledge Base)

Navigate to Stack 2:

```
cd stack2
terraform init
terraform apply
```

Use outputs from Stack 1 to configure variables as needed.

This provisions:

- Bedrock Knowledge Base  
- Required IAM roles  

---

### Step 4 – Upload Documents to S3

Place PDF documents in:

```
spec-sheets/
```

Update the bucket name inside:

```
scripts/upload_to_s3.py
```

Then run:

```
python scripts/upload_to_s3.py
```

After uploading, sync the Knowledge Base data source in the AWS console.

---

## Running the Chat Application Locally

1. Clone the repository:

```
git clone https://github.com/yourusername/bedrock-knowledge-base-chat-app.git
cd bedrock-knowledge-base-chat-app
```

2. Create a virtual environment:

Mac/Linux:
```
python -m venv venv
source venv/bin/activate
```

Windows:
```
python -m venv venv
venv\Scripts\activate
```

3. Install dependencies:

```
pip install -r requirements.txt
```

4. Run the Streamlit app:

```
streamlit run app.py
```

---

## Application Features

- LLM-powered chat interface  
- Retrieval-Augmented Generation (RAG)  
- Prompt classification guardrail using LLM  
- Configurable model selection  
- Adjustable temperature and top_p parameters  
- Vector search retrieval from Knowledge Base  

---

## What This Project Demonstrates

- Retrieval-Augmented Generation architecture  
- Infrastructure as Code using Terraform  
- Cloud-native system design on AWS  
- LLM guardrails and prompt validation  
- Model parameter tuning  
- End-to-end integration between storage, database, and LLM  

---

## Security Notes

- No AWS credentials are stored in this repository  
- Terraform state files are excluded via .gitignore  
- AWS credentials must be configured locally using AWS CLI  

---

## License

This project is licensed under the MIT License.

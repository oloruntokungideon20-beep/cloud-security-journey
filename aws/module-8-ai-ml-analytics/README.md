# Module 8: AI/ML and Data Analytics 
No hands-on lab this time, so I focused on mapping out how AWS actually turns raw data into real-time intelligence. Here’s my breakdown:
## AI vs. ML
- AI is the broad field of building systems that perform human-like tasks.
- ML is a subset of AI—training machines on historical data patterns to make predictions without explicit rules (e.g., fraud detection, trend prediction, caller routing).
## THE AWS AI/ML STACK
### AI Services (Pre-trained, ready to use)
- Comprehend: text insights & sentiment
- Polly: text to speech
- Transcribe: speech to text
- Translate: language translation
- Kendra: intelligent enterprise search
- Rekognition: image & video analysis
- Lex: voice & text chatbots
- Personalize: real-time recommendations

### ML Services:
Amazon SageMaker AI to build, train, and deploy custom models without managing underlying infrastructure.
### ML Frameworks & Infrastructure:
Full control for teams running custom training environments.
## GENERATIVE AI
Deep learning is a subset of ML that uses layers of artificial neural networks. Generative AI builds on deep learning and is powered by foundation models, such as LLMs.
- SageMaker JumpStart speeds up ML deployments with pre-built solutions.
- Amazon Bedrock gives access to foundation models like Claude and Stable Diffusion through a single API.
## DATA ANALYTICS
Turning raw data into decisions (clinical trials, lending risk, insurance).
- ETL: Extract, Transform, Load
- Ingestion: Kinesis Data Streams (real-time) & Data Firehose (near real-time)
- Storage: Amazon S3 data lakes
- Cataloguing: AWS Glue Data Catalog
## PUTTING IT TOGETHER 
<img width="1241" height="887" alt="image" src="https://github.com/user-attachments/assets/cf496fe8-0444-4fe3-b7d9-afa3bafcc934" />

Think of an e-commerce recommendation pipeline:
DynamoDB (customer data) → Kinesis Data Streams → Data Firehose + Lambda (converts JSON to CSV) → S3 (data lake) → AWS Glue (cataloguing) → Athena (querying) → SageMaker AI (trains the recommendation model).
## Security takeaway:
Every step in a pipeline like this touches customer data. As someone leaning into cloud security, seeing the full architecture makes it clear why least-privilege IAM, encryption in transit/at rest, and strict S3 bucket policies matter so much before you ever feed data into a model.

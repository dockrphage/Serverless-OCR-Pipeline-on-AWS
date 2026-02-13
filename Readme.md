
# ** Serverless OCR Pipeline on AWS (S3 → Lambda → Textract)**

# 🧪 Serverless OCR Pipeline on AWS  
**Event‑Driven Document Processing with S3, Lambda, and Textract**

This lab walks us through building a **serverless OCR (Optical Character Recognition) pipeline** using AWS managed services.  
When a user uploads an image or PDF to S3, a Lambda function automatically triggers, extracts text and tables using Amazon Textract, and logs the results to CloudWatch.

This is a **beginner‑safe, production‑style, reproducible lab** suitable for DevOps, Cloud, and Serverless learning.

---

# 📌 **Architecture**

```
          +----------------------+
          |   User Uploads File |
          +----------+-----------+
                     |
                     v
          +----------+-----------+
          |      Amazon S3       |
          |  (Upload Trigger)    |
          +----------+-----------+
                     |
                     v
          +----------+-----------+
          |       AWS Lambda     |
          |  Python 3.10 Handler |
          +----------+-----------+
                     |
                     v
          +----------+-----------+
          |     Amazon Textract  |
          |  OCR + Table Extract |
          +----------+-----------+
                     |
                     v
          +----------------------+
          |   CloudWatch Logs    |
          +----------------------+
```

---

# 🎯 **Learning Objectives**
By completing this lab, we will learn:

- Event‑driven architecture using S3 → Lambda triggers  
- IAM role design and permission troubleshooting  
- Handling S3 object key encoding issues  
- Extracting structured tables using Textract `CELL` blocks  
- Production‑style logging and observability patterns  

---

# 🧰 **Prerequisites**

- AWS account  
- IAM user with admin or equivalent permissions  
- Basic Python familiarity  
- Sample images or PDFs containing text/tables  

---

# 🚀 **LAB STEPS**

---

# **1. Create an S3 Bucket**

### **Console Steps**
1. Go to **S3 → Create bucket**
2. Bucket name:  
   ```
   serverless-ocr-lab
   ```
3. Region: preferred region 
4. Block Public Access: **enabled**  
5. Create bucket

### **Verification**
Upload any file to confirm the bucket works.

---

# **2. Create IAM Role for Lambda**

### **IAM → Roles → Create Role**
- Trusted entity: **Lambda**
- Attach AWS managed policies:
  - `AmazonS3ReadOnlyAccess`
  - `AmazonTextractFullAccess`
  - `CloudWatchLogsFullAccess`

### **Add Inline Policy** (restrict to  bucket)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::serverless-ocr-lab-*/**"
    }
  ]
}
```

### **Verification**
Role should show:
- S3 read  
- Textract full  
- CloudWatch logs  

---

# **3. Create the Lambda Function**

### **Lambda → Create Function**
- Name: `ocr-processor`
- Runtime: **Python 3.10**
- Architecture: x86_64
- Execution role: select the IAM role created above

---

# **4. Add S3 Trigger**

Inside Lambda:

1. **Add Trigger**
2. Select S3 bucket
3. Event type: **PUT**
4. Suffix filter: `.jpg`, `.png`, `.jpeg`, `.pdf`

---

# **5. Add Lambda Code**

Replace the default code with:

```python
import json
import boto3
import urllib.parse

s3 = boto3.client('s3')
textract = boto3.client('textract')

def lambda_handler(event, context):
    print("Event:", json.dumps(event))

    bucket = event['Records'][0]['s3']['bucket']['name']
    key = urllib.parse.unquote_plus(event['Records'][0]['s3']['object']['key'])

    print(f"Processing file: s3://{bucket}/{key}")

    # Call Textract
    response = textract.analyze_document(
        Document={'S3Object': {'Bucket': bucket, 'Name': key}},
        FeatureTypes=['TABLES', 'FORMS']
    )

    blocks = response['Blocks']

    # Extract text lines
    text_lines = [b['Text'] for b in blocks if b['BlockType'] == 'LINE']

    print("Extracted Text:")
    for line in text_lines:
        print(line)

    # Extract table cells
    print("Extracted Table Cells:")
    for block in blocks:
        if block['BlockType'] == 'CELL':
            print(f"Row {block['RowIndex']} Col {block['ColumnIndex']} → {block.get('Text', '')}")

    return {"status": "success"}
```

---

# **6. Test the Pipeline**

### **Upload a file to S3**
Upload any image or PDF containing text.

### **Expected Behavior**
- Lambda triggers automatically  
- Textract processes the file  
- CloudWatch logs show:
  - File name  
  - Extracted text  
  - Table cells  

---

# **7. Verify in CloudWatch**

### **CloudWatch → Logs → /aws/lambda/ocr-processor**

Look for:

- Event JSON  
- Correct S3 key  
- Textract output  
- Table extraction logs  

---

# 🛠️ **Troubleshooting**

### **❗ NoSuchKey**
Cause: S3 object key encoding  
Fix: `urllib.parse.unquote_plus()` (already included)

---

### **❗ AccessDenied from Textract**
Check IAM role:
- Must include Textract full access  
- Must include S3 read permissions  

---

### **❗ Lambda timeout**
Increase timeout to **30 seconds**.

---

### **❗ Large PDFs fail**
Textract synchronous API only supports small files.  
Use **Async Textract** for multi‑page PDFs (see stretch goals).

---

# 🧩 **Stretch Goals**

### **1. Store OCR results in DynamoDB**
Create a table and store structured output.

### **2. Use Textract Async API**
Supports:
- Multi‑page PDFs  
- Large documents  

### **3. Add SNS notifications**
Notify users when OCR completes.

### **4. Build a front‑end upload form**
Use S3 presigned URLs.

---

# 📦 **Repository Structure (Suggested)**

```
.
├── lambda/
│   └── handler.py
├── samples/
│   └── invoice.png
├── README.md
└── architecture.png (optional)
```

---

# 🏁 **Conclusion**

We now have a fully functional **serverless OCR pipeline** using AWS managed services.  
This pattern is widely used in:

- Invoice processing  
- Document digitization  
- Automated data extraction  
- Serverless back-office workflows  



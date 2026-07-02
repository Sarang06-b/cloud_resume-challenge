# cloud_resume-challenge

#Architecture:
User → Amazon CloudFront (CDN + HTTPS) → Amazon S3 (Static Website Hosting)
                    │
                    ▼
        Amazon API Gateway → AWS Lambda → Amazon DynamoDB
                (REST API)      (Function)    (Visitor Count)

                

# AWS Well-Architected Review – CloudCafé (2402901520310)

- **Security:** Enforced least-privilege IAM permissions (`CloudCafeS3WebsiteOnly-2402901520310`) with MFA on `cafe-dev-2402901520310`, kept logs/backup buckets private with Block Public Access, and verified default `SSE-S3` encryption.
- **Reliability:** Enabled S3 Bucket Versioning on `cloudcafe-site-2402901520310` to restore older file versions and copied website objects to a separate backup bucket (`cloudcafe-backup-2402901520310`).
- **Performance Efficiency:** Hosted static HTML/CSS directly on Amazon S3 with no server overhead.
- **Cost Optimization:** Used serverless S3 static hosting, set a $3 monthly AWS Budget alert (`training-budget-2402901520310`), and added a lifecycle rule (`archive-rule-2402901520310`) transitioning `archive/` files to Standard-IA (30d), Glacier Flexible Retrieval (90d), and expiration (365d).
- **Operational Excellence:** Enabled S3 Server Access Logging (`s3://cloudcafe-logs-2402901520310/site-logs/`), organized IaC policies in GitHub (`iac/`), and validated permissions with IAM Policy Simulator.
- **Sustainability:** Eliminated idle EC2 compute by serving static assets serverlessly on S3 and automatically expiring temporary archived objects after 365 days.

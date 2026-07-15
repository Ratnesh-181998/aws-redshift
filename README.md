# AWS Redshift
Amazon Redshift is a fully managed, petabyte-scale cloud data warehouse service. It uses massively parallel processing (MPP) and columnar storage to run complex SQL analytics on massive datasets. You can deploy it as a Provisioned Cluster (for predictable workloads) or as Redshift Serverless (which scales automatically)

- http://aws.amazon.com/redshift/
- https://aws.amazon.com/redshift/
- https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html
- https://docs.aws.amazon.com/redshift/
- https://docs.aws.amazon.com/redshift/latest/gsg/getting-started.html

---

- https://github.com/awslabs/amazon-redshift-utils
- https://github.com/aws-samples/getting-started-with-amazon-redshift-data-api
- https://github.com/topics/redshift
- https://github.com/aws/amazon-redshift-python-driver
- https://github.com/aws-samples/amazon-redshift-infrastructure-automation
- https://github.com/sharpbracket/redshift
- https://github.com/aws/awesome-redshift
  
---

## Core CapabilitiesRedshift Serverless: 
- Automatically provisions capacity and scales resources based on active query volume, letting you pay only for what you use.
- Redshift Spectrum: Allows you to directly query unstructured data in Amazon S3 using standard SQL without needing to load or transform it.
- Zero-ETL Integrations: Enables near real-time analytics by automatically replicating transactional data from operational databases (like Amazon Aurora or DynamoDB) without building complex pipelines.Built-in.
- AI & ML: Integrates with Amazon SageMaker and Amazon Bedrock to run machine learning models and use Redshift as a structured knowledge base for generative AI outputs.


---

## Pricing Models
- Provisioned: Billed per cluster based on the node type (e.g., RA3 or DC2) and duration used.
- Serverless: Billed per Redshift Processing Unit (RPU) hour for the compute used to run your queries, plus standard S3 storage fees for the managed data.
- To get started, spin up an instance using the AWS Management Console, then use the built-in Query Editor v2 to write SQL and explore your data.

---

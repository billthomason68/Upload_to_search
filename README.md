# Upload to Search

An AWS Lambda function that indexes documents from S3 into Amazon OpenSearch Service for search. When files are uploaded to a configured S3 bucket, the function parses them and adds them to an OpenSearch index.

## Project Structure

| File | Description |
|------|-------------|
| `lambda_function.py` | Lambda handler that processes S3 uploads and indexes documents to OpenSearch |
| `upload-to-search.yaml` | AWS SAM (Serverless Application Model) template defining the Lambda function |
| `buildspec.yml` | AWS CodeBuild specification for packaging and deploying the application |

## How It Works

1. **S3 trigger**: The Lambda function is invoked when files are uploaded to an S3 bucket.
2. **Document parsing**: Each file is expected to have this format:
   - Line 0: Title
   - Line 1: Author
   - Line 2: Date
   - Lines 3+: Document body
3. **OpenSearch indexing**: Parsed documents are posted to Amazon OpenSearch with fields for Title, Author, Date, Body, and Summary.

## Requirements

- Python 3.9+ (Lambda runtime)
- `boto3` (AWS SDK)
- `requests`
- `requests_aws4auth` (AWS Signature Version 4 authentication for OpenSearch)

## Deployment

The project uses AWS CodeBuild with the provided `buildspec.yml`:

1. **CodeBuild** packages the SAM template with `aws cloudformation package`
2. Artifacts are uploaded to the S3 bucket `wbt-search-engine-artifacts`
3. The packaged template (`upload.yaml`) is generated for deployment

### Lambda Configuration

- **Handler**: `lambda_function.handler`
- **Runtime**: Python 3.9
- **Memory**: 512 MB
- **Timeout**: 900 seconds
- **IAM Role**: Requires S3 read access and OpenSearch write access

## Configuration

The Lambda function currently uses hardcoded values (you may want to move these to environment variables):

- **Region**: `ap-northeast-1`
- **OpenSearch host**: Configured in `lambda_function.py`
- **Index name**: `mygoogle`

## Building Locally

```bash
aws cloudformation package \
  --template-file upload-to-search.yaml \
  --s3-bucket wbt-search-engine-artifacts \
  --output-template-file upload.yaml
```

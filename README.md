AWS S3 + CloudFront — Static Website Hosting
A static website hosted on Amazon S3 and served globally through a CloudFront CDN distribution with a custom bucket policy for access control.
Live site: https://d2whjx4xizmrfl.cloudfront.net

What Was Built

S3 bucket created and configured for static website hosting
Static files (HTML, CSS, JS) uploaded to the bucket
Block public access disabled to allow website traffic
Bucket policy configured — public read access + CloudFront service principal
CloudFront distribution created with S3 website endpoint as origin
S3 versioning enabled for object version history


Infrastructure Summary
ResourceName / ValueS3 buckets3-pf-bucketRegioneu-north-1 (Stockholm)Static hosting endpointhttp://s3-pf-bucket.s3-website.eu-north-1.amazonaws.comCloudFront distributionPortfolioCloudFront domaind2whjx4xizmrfl.cloudfront.netDistribution IDEGMVWGHFDH0H3Price classAll edge locationsOrigin protocolHTTP only (port 80)

Step-by-Step Setup
1. Create S3 Bucket

Go to S3 → Create bucket
Name: s3-pf-bucket, Region: eu-north-1
Uncheck "Block all public access" — required for static hosting
Create bucket

2. Enable Static Website Hosting

Bucket → Properties → Static website hosting → Enable
Hosting type: Bucket hosting
Index document: index.html
Save

3. Upload Files
Upload index.html, style.css, main.js via console or AWS CLI:
bashaws s3 sync ./your-site-folder s3://s3-pf-bucket
4. Configure Bucket Policy
Bucket → Permissions → Bucket policy → paste this:
json{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::s3-pf-bucket/*"
    },
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::s3-pf-bucket/*",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:cloudfront::707803365787:distribution/E36LLGOOFTU8YA"
        }
      }
    }
  ]
}
5. Enable Versioning
Bucket → Properties → Bucket Versioning → Enable
6. Create CloudFront Distribution

Go to CloudFront → Create distribution
Origin domain: s3-pf-bucket.s3-website.eu-north-1.amazonaws.com
Protocol: HTTP only
Price class: Use all edge locations
Create distribution — takes ~5 minutes to deploy
Access the site at the distribution domain name


How It Works
User
  │
  │  HTTPS request
  ▼
CloudFront edge location (nearest to user)
  │
  │  Cache miss → origin request
  ▼
S3 static website endpoint
(s3-pf-bucket, eu-north-1)
CloudFront caches content at edge locations worldwide. Users get the content from the nearest edge location instead of hitting the S3 bucket directly every time — faster load times and reduced S3 request costs.

Design Decisions
Why use CloudFront in front of S3?
S3 static hosting alone serves from a single region (eu-north-1). CloudFront caches at 400+ edge locations globally, reducing latency for visitors regardless of where they are. It also adds HTTPS support, which S3 static hosting alone does not provide.
Two bucket policy statements
The first (PublicReadGetObject) allows anyone to read objects directly. The second (AllowCloudFrontServicePrincipal) explicitly grants CloudFront access tied to a specific distribution ARN — this means even if someone knew the S3 URL, access control is scoped to the CloudFront distribution.
Versioning enabled
S3 versioning keeps a history of every uploaded object. If a file is accidentally overwritten or deleted, the previous version can be restored. Adds no cost unless you actually have multiple versions stored.

Screenshots
ResourceScreenshotS3 bucketShow ImageUploaded objectsShow ImageStatic hosting enabledShow ImageBlock public access offShow ImageBucket policyShow ImageCloudFront distributionShow ImageCloudFront origin configShow Image

Services Used
Amazon S3 · CloudFront · S3 Static Website Hosting · Bucket Policies · S3 Versioning

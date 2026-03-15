# AWS S3 + CloudFront — Static Website Hosting

A static website hosted on Amazon S3 and served globally through a CloudFront CDN distribution with a custom bucket policy for access control.

**Live site:** https://d2whjx4xizmrfl.cloudfront.net

---

## What Was Done

- Created an S3 bucket and configured it for static website hosting
- Uploaded static files (HTML, CSS, JS) to the bucket
- Disabled block public access to allow website traffic
- Configured bucket policy — public read access + CloudFront service principal
- Enabled S3 versioning for object version history
- Created a CloudFront distribution with the S3 website endpoint as origin

---

## Infrastructure Summary

| Resource | Name / Value |
|---|---|
| S3 bucket | s3-pf-bucket |
| Region | eu-north-1 (Stockholm) |
| Static hosting endpoint | http://s3-pf-bucket.s3-website.eu-north-1.amazonaws.com |
| CloudFront distribution | Portfolio |
| CloudFront domain | d2whjx4xizmrfl.cloudfront.net |
| Distribution ID | EGMVWGHFDH0H3 |
| Price class | All edge locations |
| Origin protocol | HTTP only (port 80) |

---

## Step-by-Step Commands

### 1. Create S3 Bucket

- Go to S3 → Create bucket
- Name: `s3-pf-bucket`, Region: `eu-north-1`
- Uncheck "Block all public access"
- Create bucket

### 2. Enable Static Website Hosting

- Bucket → Properties → Static website hosting → Enable
- Hosting type: Bucket hosting
- Index document: `index.html`
- Save

### 3. Upload Files

```bash
aws s3 sync ./your-site-folder s3://s3-pf-bucket
```

Or upload manually via the console.

### 4. Configure Bucket Policy

Bucket → Permissions → Bucket policy → paste this:

```json
{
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
```

### 5. Enable Versioning

- Bucket → Properties → Bucket Versioning → Enable

### 6. Create CloudFront Distribution

- Go to CloudFront → Create distribution
- Origin domain: `s3-pf-bucket.s3-website.eu-north-1.amazonaws.com`
- Protocol: HTTP only
- Price class: Use all edge locations
- Create distribution — takes ~5 minutes to deploy
- Access the site at the distribution domain name

---

## How It Works

```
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
```

CloudFront caches content at edge locations worldwide. Users get content from the nearest edge location instead of hitting the S3 bucket directly — faster load times and reduced S3 request costs.

---

## Design Decisions

**Why CloudFront in front of S3?**
S3 static hosting alone serves from a single region (eu-north-1). CloudFront caches at 400+ edge locations globally, reducing latency for visitors regardless of where they are. It also adds HTTPS support, which S3 static hosting alone does not provide.

**Two bucket policy statements**
The first (`PublicReadGetObject`) allows anyone to read objects directly. The second (`AllowCloudFrontServicePrincipal`) explicitly grants CloudFront access tied to a specific distribution ARN — access control is scoped to this distribution only.

**Versioning enabled**
S3 versioning keeps a history of every uploaded object. If a file is accidentally overwritten or deleted, the previous version can be restored.

---

## Screenshots

| Resource | Screenshot |
|---|---|
| S3 bucket | ![Bucket](screenshots/01-s3-bucket.png) |
| Uploaded objects | ![Objects](screenshots/02-s3-objects.png) |
| Static hosting enabled | ![Hosting](screenshots/03-static-hosting.png) |
| Block public access off | ![Public Access](screenshots/04-public-access.png) |
| Bucket policy | ![Policy](screenshots/05-bucket-policy.png) |
| Versioning enabled | ![Versioning](screenshots/06-versioning.png) |
| CloudFront distribution | ![CloudFront](screenshots/07-cloudfront.png) |
| CloudFront origin config | ![Origin](screenshots/08-cloudfront-origin.png) |

---

## Services Used

`Amazon S3` · `CloudFront` · `S3 Static Website Hosting` · `Bucket Policies` · `S3 Versioning`

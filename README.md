# CloudLaunch Assignment - Task 1

## 📌 Project Overview
CloudLaunch is a lightweight product showcasing a basic static website and secure storage for internal documents using AWS S3 and IAM.

---

## 🗂️ S3 Buckets
- **1cloudlaunch-bucket**
  - Hosts static website (index.html).
  - Static website hosting enabled.
  - Public read-only access via bucket policy.
  - Website URL: http://1cloudlaunch-bucket.s3-website-eu-west-1.amazonaws.com/
- **1cloudlaunch-private-bucket**
  - Private storage.
  - Access only for IAM user `cloudlaunch-user` with **GetObject** and **PutObject** permissions.
  - No public access.

- **1cloudlaunch-visible**
  - Private storage.
  - IAM user can **ListBucket** only (see bucket exists), but cannot access contents.

---

## 👤 IAM User: `cloudlaunch-user`
- Console access: Enabled with enforced password reset.
- Permissions via custom policy:
  - **ListBucket** on all three buckets.
  - **GetObject** on `1cloudlaunch-bucket`.
  - **GetObject + PutObject** on `1cloudlaunch-private-bucket`.
  - **No access** to objects in `1cloudlaunch-visible`.
  - **No DeleteObject permissions anywhere**.

---

## 📜 IAM Policy JSON
```json
{
  "Version": "2012-10-17",
  "Statement": [
      {
          "Sid": "ListAllBuckets",
          "Effect": "Allow",
          "Action": [
              "s3:ListBucket"
          ],
          "Resource": [
              "arn:aws:s3:::1cloudlaunch-bucket",
              "arn:aws:s3:::1cloudlaunch-bucket",
              "arn:aws:s3:::1cloudlaunch-visible"
          ]
      },
      {
          "Sid": "GetObjectFromSiteBucket",
          "Effect": "Allow",
          "Action": [
              "s3:GetObject"
          ],
          "Resource": "arn:aws:s3:::1cloudlaunch-bucket/*"
      },
      {
          "Sid": "GetPutObjectPrivateBucket",
          "Effect": "Allow",
          "Action": [
              "s3:GetObject",
              "s3:PutObject"
          ],
          "Resource": "arn:aws:s3:::1cloudlaunch-private-bucket/*"
      },
      {
          "Sid": "DenyDeleteEverywhere",
          "Effect": "Deny",
          "Action": [
              "s3:DeleteObject",
              "s3:DeleteObjectVersion"
          ],
          "Resource": [
              "arn:aws:s3:::1cloudlaunch-bucket/*",
              "arn:aws:s3:::1cloudlaunch-private-bucket/*",
              "arn:aws:s3:::1cloudlaunch-visible/*"
          ]
      },
      {
          "Sid": "DenyAccessToVisibleOnlyBucketContent",
          "Effect": "Deny",
          "Action": [
              "s3:GetObject",
              "s3:PutObject"
          ],
          "Resource": "arn:aws:s3:::1cloudlaunch-visible/*"
      }
  ]
}
```

---

## 🌍 Website Access
- Static Site URL: http://1cloudlaunch-bucket.s3-website-eu-west-1.amazonaws.com/
---

## 📂 Repo Structure
```
cloudlaunch-assignment/
├── policies/
│   └── cloudlaunch-policy.json
├── site/
│   ├── index.html
└── README.md
```

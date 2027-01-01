# Zero-Secret S3 Deployments with GitHub Actions OIDC

Companion code for the dev.to article:
**[Zero-Secret S3 Deployments: Automating React/Vite Builds with GitHub Actions OIDC and AWS IAM Assume Role](https://dev.to/saif_urrahman/zero-secret-s3-deployments-automating-reactvite-builds-with-github-actions-oidc-and-aws-iam-3p82)**

Instead of storing long-lived `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` values in GitHub Secrets, this setup uses **OpenID Connect (OIDC)** so GitHub Actions exchanges a short-lived signed JWT for temporary AWS credentials scoped strictly to your `main` branch and target S3 bucket.

## What This Demonstrates

- GitHub Actions OIDC federation with AWS IAM (`sts:AssumeRoleWithWebIdentity`) — zero stored AWS keys
- Branch-scoped IAM trust policy (`repo:<org>/<repo>:ref:refs/heads/main`)
- Least-privilege S3 permissions policy (bucket ARN vs object ARN done right), plus optional CloudFront invalidation
- Split `Cache-Control` S3 sync: hashed Vite assets cached 1 year immutable, `index.html` always revalidated
- Fail-fast build-time `.env` validation for Vite variables

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy-s3.yml           # GitHub Actions workflow (build + OIDC + split S3 sync)
├── aws/
│   ├── iam-trust-policy.json       # OIDC trust policy scoped to main branch
│   └── iam-permissions-policy.json # Least-privilege S3 (+ optional CloudFront) permissions
└── README.md
```

## How It Works

```text
Push to main
   │
   ▼
GitHub Actions Runner (id-token: write)
   │  1. Requests short-lived OIDC JWT from GitHub
   ▼
AWS STS (sts:AssumeRoleWithWebIdentity)
   │  2. Verifies aud + sub (repo + refs/heads/main)
   │  3. Returns temporary IAM Role credentials
   ▼
Build & Deploy
   ├─ npm ci && npm run typecheck && npm run lint && npm run build
   ├─ aws s3 sync dist/assets -> max-age=31536000, immutable
   ├─ aws s3 sync dist        -> no-cache, no-store, must-revalidate
   └─ (Optional) aws cloudfront create-invalidation
```

## Quick Setup

### 1. Create the GitHub OIDC Identity Provider in AWS IAM
1. Open **AWS Console → IAM → Identity providers → Add provider**.
2. Select **OpenID Connect**.
3. **Provider URL:** `https://token.actions.githubusercontent.com`
4. **Audience:** `sts.amazonaws.com`
5. Click **Add provider**.

### 2. Create the IAM Role & Policies
1. Replace the placeholders in [`aws/iam-trust-policy.json`](./aws/iam-trust-policy.json):
   - `YOUR_AWS_ACCOUNT_ID`
   - `YOUR_GITHUB_ORG/YOUR_REPO_NAME`
2. Replace the placeholders in [`aws/iam-permissions-policy.json`](./aws/iam-permissions-policy.json):
   - `YOUR_S3_BUCKET_NAME`
   - `YOUR_AWS_ACCOUNT_ID` & `YOUR_CLOUDFRONT_DISTRIBUTION_ID` (or remove the CloudFront statement if not using CloudFront)
3. Create an IAM Role (e.g., `github-actions-s3-deploy`) using the trust policy and attach the permissions policy.
4. Copy the Role ARN (`arn:aws:iam::<ACCOUNT_ID>:role/github-actions-s3-deploy`).

### 3. Configure GitHub Repository Secrets & Variables
In your GitHub repository, go to **Settings → Secrets and variables → Actions**:

**Secrets**
| Name | Value |
|------|-------|
| `AWS_ROLE_ARN` | `arn:aws:iam::123456789012:role/github-actions-s3-deploy` |

**Variables**
| Name | Required | Example |
|------|----------|---------|
| `S3_BUCKET_NAME` | Yes | `my-frontend-s3-site` |
| `AWS_REGION` | No (defaults to `us-east-1`) | `us-east-1` |
| `VITE_API_BASE_URL` | Yes | `https://api.example.com` |
| `VITE_WIDGET_SCRIPT_BASE_URL` | No | `https://cdn.example.com` |
| `CLOUDFRONT_DISTRIBUTION_ID` | No | `E1234567890ABC` |

### 4. Add the Workflow
Copy [`.github/workflows/deploy-s3.yml`](./.github/workflows/deploy-s3.yml) into your React/Vite project's `.github/workflows/` directory and push to `main`.

## Common Gotchas

- **`Not authorized to perform sts:AssumeRoleWithWebIdentity`**: Double-check the `sub` claim in your trust policy. It is case-sensitive and must match `repo:<org>/<repo>:ref:refs/heads/main`.
- **Missing `id-token: write`**: Without it in workflow/job `permissions`, GitHub will not mint the OIDC token.
- **Stale UI after deploy**: Make sure `dist/assets` and root files (`index.html`, standalone scripts) use separate `aws s3 sync` commands with different `Cache-Control` headers.

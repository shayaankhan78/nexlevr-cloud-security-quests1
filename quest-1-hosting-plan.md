# Quest 1: Startup Cloud Hosting & Infrastructure Plan

## 1. Startup Baseline & Assumptions
* **Mock Startup:** PayPulse (Early-stage B2B SaaS / FinTech web platform)
* **Team & Scale:** 10 internal staff, ~10,000 monthly active users (MAU), 50 GB relational database, 250 GB object/file storage, and 99.9% availability target.

---

## 2. Hosting & Cost Comparison

| Component | Option A: Managed PaaS (Fast Launch) | Est. Monthly Cost (A) | Option B: AWS Native (Full Control) | Est. Monthly Cost (B) |
| :--- | :--- | :--- | :--- | :--- |
| **Marketing Website** | Vercel Pro (Next.js + Global CDN) | ~$20/mo | AWS Amplify / S3 + CloudFront | ~$10/mo |
| **Web Application** | Render / Railway (2x container instances) | ~$50/mo | AWS ECS Fargate (2x 0.5 vCPU, 1GB RAM) | ~$65/mo |
| **Database** | Supabase Pro (Managed PostgreSQL + PITR) | ~$25/mo | Amazon RDS PostgreSQL (`db.t4g.small` Multi-AZ) | ~$55/mo |
| **File Storage** | Cloudflare R2 (250 GB, zero egress fees) | ~$4/mo | Amazon S3 Standard (250 GB + requests) | ~$12/mo |
| **Business Email** | Google Workspace Business Starter (10 users) | ~$72/mo | Microsoft 365 Business Basic (10 users) | ~$60/mo |
| **Estimated Total** | | **~$171/mo** | | **~$202/mo** |

---

## 3. Security & Operational Risks

### Option A (Managed PaaS) Risks
* **Network Isolation & Compliance Limits:** Shared multi-tenant PaaS environments make private VPC peering, granular subnet firewalling, and strict enterprise compliance (SOC 2 / ISO 27001) harder to customize.
* **Mitigation:** Enforce SSO/MFA across Vercel, Render, Supabase, and Cloudflare; use least-privilege scoped API tokens; and enable automated daily Point-in-Time Recovery (PITR) backups.

### Option B (AWS Native) Risks
* **IAM & Storage Misconfiguration:** Overly permissive IAM roles or misconfigured S3 bucket policies can expose sensitive customer data.
* **Unpredictable Egress & NAT Costs:** High outbound data transfer or misconfigured NAT Gateways can cause sudden bill spikes.
* **Mitigation:** Enable S3 Block Public Access at the AWS account level, enforce IAM least privilege with MFA, turn on AWS CloudTrail and GuardDuty, and configure AWS Budgets billing alerts.

---

## 4. Recommended Setup (Win Condition)
* **Decision:** Deploy **Option A (Managed PaaS + Cloudflare R2 + Google Workspace)** at **~$171/month** for the first 6–12 months.
* **Why It Wins:**
  1. **Lower Fixed & Egress Costs:** Saves ~$31/mo on baseline infrastructure and avoids unpredictable AWS data egress charges via Cloudflare R2.
  2. **Built-in Edge Security:** Automatic TLS certificates, DDoS mitigation, and managed OS patching reduce operational attack surface for a lean team.
  3. **Clear Scaling Path:** Migrate to **Option B (AWS ECS + RDS)** once user traffic exceeds 50,000 MAU or enterprise clients mandate dedicated VPC network isolation.

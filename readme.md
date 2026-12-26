# Corporate static web portal with global distribution

## Overview
Static institutional website hosted on S3 and served globally via CloudFront, with a custom domain managed through Route 53 and HTTPS provided by ACM, for a consulting firm with a presence in Colombia and Spain.

## How to Navigate the Project
If you are reviewing this project for the first time, the recommended order is:

- Overview Understand: the scenario presented.

- Project Structure: Shows how the files and documents are structured.

- Business requirement: Business use case explaining the situation.

- Architecture: Review the architecture proposal, goals and the diagrams.

- Project Cost Estimation.

### Project Structure

## Business requirement
A ONG operating in different countries needs to modernize its main website to overcome the limitations of its current shared hosting, which causes occasional downtime, slow load times across regions, poor performance visibility, and a lack of security and global distribution. Additionally, the marketing team relies on manual processes and third parties for content updates, slowing down campaigns, while management wants a low-cost, low-maintenance solution with no server administration.

At this stage, the company only needs a modern static corporate site featuring core sections—such as services, projects, case studies, and a contact form—rather than a dynamic or transactional application. However, it must deliver fast global loading, HTTPS, a custom domain, solid security controls, and the ability to handle traffic spikes from advertising campaigns. Ultimately, this initial version should serve as a scalable cloud foundation for future enhancements, such as automated deployments, stronger security, advanced forms, or a dynamic layer.

### Problem to resolve
Problems to be addressed:
- Occasional outages of the current shared hosting, along with slow load times for users outside the primary country.
- Limited visibility into site performance, with no clear strategy for security or global content distribution.
- Slow, manual, or third-party-dependent deployment of changes.
- Management desires low operating costs and prefers not to handle server administration, patching, or complex infrastructure.

## Architecture
Design and implement a static web hosting solution on AWS to publish a corporate portal with global distribution, secure HTTPS access, and an architecture that decouples storage from content delivery. The solution must address a real business need: providing a reliable, fast, and easy-to-manage institutional website, without the need for traditional server administration.

The challenge lies in building a professional foundation for publishing static content in the cloud, integrating services for storage, distribution, DNS, certificates, and access control.

The goal is not merely to display a webpage online, but to develop a credible proposal for a company looking to enhance its digital presence through a modern, efficient, and scalable architecture. The solution must reflect well-justified technical decisions regarding security, cost, performance, and ease of operation.

![alt text](webs3cloudfront.png)
> S3, CloudFront, Global Accelerator, Route 53, IAM, AWS Storage, Networking, Cloud Security, FinOps.

### Architecture decisions
- S3 was chosen to store the static website due to its low cost, while CloudFront is used to serve the website globally. This ensures a clear separation between storage and distribution.
- Access to the bucket is secured via IAM, and versioning is enabled.
- To ensure proper domain usage, the domain is registered in Route 53, and TLS certificates are managed to maintain encryption in transit.
- Regarding cost-effectiveness and scalability, S3 and CloudFront are ideal for hosting static websites, offering low costs, high availability, and scalability.
- All activity is logged and monitored using CloudWatch, with alerts configured to ensure proper oversight and immediate response in the event of any errors.

### Project cost estimation

#### AWS Cost Estimate Summary — *Web Static Lovearms*

**Assumptions:** Static website (~3 MB per visit, including assets), up to **10,000 visits/month** (~30 GB outbound data transfer, ~150,000 HTTPS requests/month).

**Region:** US East (Ohio) | **Upfront Cost:** $0.00 USD

| Service | Calculator Estimate | Notes / Free Tier Impact |
| --- | --- | --- |
| **Amazon S3** | $0.03 / mo | 0.03 GB storage + 10,000 GET requests + 30 GB S3 Select data |
| **Amazon CloudFront** | $2.70 / mo | 30 GB transfer + 150,000 HTTPS requests *(covered by Free Tier: 1 TB & 10M reqs mo — actual cost: **$0.00**)* |
| **WAF** | $8.00 / mo |  Application secure from the most common web threats and security vulnerabilities using AWS WAF. |
| **AWS Certificate Manager** | $0.00 / mo | Public SSL/TLS certificate (free) |
| **Amazon Route 53** | $0.50 / mo | 1 hosted zone (subdomain delegated from Cloudflare) |
| **Amazon CloudWatch** | $0.00 / mo | Basic metrics (within Free Tier) |

**Totals:**

* **AWS Calculator Raw Total:** **$3.23 USD/month** (**$38.76 USD/year**) without WAF
* **AWS Calculator Raw Total:** **$11.23 USD/month** (**$134.76 USD/year**) with WAF
* **Expected Effective Cost:** **~$0.53 USD/month** (**~$6.36 USD/year**), since CloudFront's always-free tier (1 TB and 10M requests/month) is not automatically deducted by the calculator. *(Route 53 can also be reduced to $0.00 if DNS is managed directly in Cloudflare.)*

The AWS calculator was used. The JSON and PDF files for "web static lovearms" detail the calculator's results.

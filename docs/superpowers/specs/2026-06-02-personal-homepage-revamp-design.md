# Personal Homepage Revamp Design

## Goal

Revamp `home/` into a modern, professional personal homepage aligned with the latest CV. The site should position Yue Koon Fung, Kelvin as a senior DevOps and platform engineer with strong Kubernetes, GitOps, multi-cloud, observability, security, and AI platform delivery experience.

## Audience

The primary audience is recruiters, engineering managers, platform leaders, and technical stakeholders evaluating Kelvin for senior DevOps, platform engineering, cloud infrastructure, or MLOps-adjacent roles. The page should be fast to scan, credible, and focused on recent impact.

## Content Strategy

The homepage will become a single-page professional profile rather than a personal experiment gallery. It will preserve core contact channels and public GitHub/LinkedIn links while replacing the older casual copy, Matrix-style background, AngularJS routing, and outdated project list.

Key positioning:

- Senior DevOps / Platform Engineer based in Hong Kong.
- 8+ years designing and operating scalable cloud and Kubernetes platforms.
- Production experience across AWS, GCP, Alibaba Cloud, EKS, GKE, Terraform, ArgoCD, GitLab CI, Nomad, Consul, Prometheus, LGTM/ELK, and Vault.
- Recent SandboxVR work supporting global cloud and on-prem clusters across 80+ locations.
- Financial-services AI platform experience spanning document intelligence, data pipelines, model training workflows, and production inference serving.

## Page Structure

### Hero

The first viewport will show Kelvin's name, professional title, concise summary, and primary actions. The summary should make the DevOps/platform identity clear immediately and mention cloud-native platforms, Kubernetes, GitOps, and production AI/ML infrastructure.

Primary calls to action:

- Email Kelvin.
- Open GitHub.
- Open LinkedIn.
- Optionally download or view CV if a public CV file is added later.

### Impact Strip

Use four compact metrics to make the profile scannable:

- 8+ years in cloud, DevOps, and platform engineering.
- 80+ SandboxVR locations supported by global cloud/on-prem operations.
- AWS, GCP, and Alibaba Cloud experience.
- Kubernetes, GitOps, observability, and IaC specialization.

### Expertise

Use a concise grid with four professional focus areas:

- Cloud architecture and Kubernetes platforms.
- DevOps, GitOps, IaC, and release automation.
- Observability, reliability, SLOs, alerts, and runbooks.
- Security, compliance, cost governance, and financial-services delivery.

### Featured Work

This section will highlight differentiating work that should not be buried in the timeline.

Featured item 1: AI / Document Intelligence Platform for Financial Services.

- Built and operated document intelligence systems for a local Hong Kong bank.
- Supported production inference serving on Kubernetes.
- Used AWS Glue for data pipeline workflows.
- Used Amazon SageMaker for model pipeline and inference serving work.
- Collaborated with data scientists on cnvrg.io for model training workflows and MLOps operations.
- Present the bank anonymously as "a local Hong Kong bank" to avoid exposing client-sensitive details.

Featured item 2: Global Location Platform Operations for SandboxVR.

- Designed and operated cloud and on-prem clusters for VR gaming operations across 80+ locations.
- Used Terraform, ArgoCD, GitOps, Nomad, Consul, and observability tooling to improve consistency, traceability, and incident response.

### Experience Timeline

Show recent and relevant roles first with compact descriptions:

- SandboxVR, Senior DevOps Engineer, 2024/09 to present.
- Apoidea Group, DevOps Lead / Senior DevOps Engineer, 2021/07 to 2024/09.
- Lalamove, DevOps Engineer, 2020/07 to 2021/07.
- South China Morning Post, Senior Engineer I / Web Developer, 2014/08 to 2020/07.
- Earlier web development roles summarized briefly.

The timeline should emphasize outcomes, platform scope, collaboration, and leadership rather than listing every technology repeatedly.

### Certifications And Education

Include:

- Google Professional Cloud Architect.
- Alibaba Cloud Architect.
- Certified Kubernetes Administrator.
- MongoDB Certified DBA.
- BSc Computer Science, The Chinese University of Hong Kong.

### Contact

Use direct professional wording:

- Email: `kyue1005@gmail.com`.
- GitHub: `https://github.com/kyue1005`.
- LinkedIn: `https://www.linkedin.com/in/kyue1005/`.
- Location: Hong Kong.

Do not publish phone number on the homepage unless explicitly requested.

## Visual Direction

The site should feel modern, mature, and infrastructure-focused without becoming visually heavy. Use restrained colors, strong typography, clear spacing, and subtle technical texture. Avoid the old terminal/matrix aesthetic as the main identity because it reads more hobbyist than senior professional.

Recommended style:

- Light or neutral professional background with dark text.
- Accent colors inspired by cloud/platform tooling, such as deep blue, graphite, and green highlights.
- Dense but readable sections for quick scanning.
- No decorative cards inside cards.
- Responsive layout that works well on mobile and desktop.

## Technical Design

Keep the implementation static and Cloudflare Pages-friendly.

- Replace AngularJS routing with a single semantic `index.html`.
- Remove jQuery and AngularJS runtime dependencies.
- Remove the old canvas Matrix animation from the default page.
- Keep CSS in `home/stylesheets/style.css`.
- Keep JavaScript minimal; use only small progressive enhancements if needed.
- Preserve favicon and existing path structure so the Cloudflare Pages deployment can continue serving `home/`.

## Accessibility And SEO

- Use semantic headings and landmarks.
- Use accessible link text and focus states.
- Ensure color contrast is professional and readable.
- Add modern metadata: title, description, Open Graph basics, and canonical URL.
- Keep external links using `rel="noopener noreferrer"` when opening in a new tab.

## Verification

Before handoff:

- Serve `home/` locally.
- Verify desktop and mobile layouts with a browser screenshot workflow.
- Check that no text overlaps or overflows.
- Confirm links for email, GitHub, LinkedIn, and blog if retained.
- Confirm Cloudflare Pages can still deploy as static files without a build step.

## Out Of Scope

- Migrating to Astro, Next.js, or another framework.
- Adding a CMS or blog migration.
- Naming confidential bank clients.
- Publishing the phone number without explicit approval.
- Pushing changes to GitHub without explicit approval.

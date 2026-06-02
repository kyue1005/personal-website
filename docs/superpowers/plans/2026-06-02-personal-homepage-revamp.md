# Personal Homepage Revamp Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the legacy AngularJS homepage with a modern static professional profile aligned to Kelvin's latest CV and AI/platform experience.

**Architecture:** Implement a single semantic HTML page under `home/index.html`, with all styling in `home/stylesheets/style.css` and no framework/runtime dependency. Keep Cloudflare Pages deployment static and preserve existing public paths for legacy experiment pages outside `home/`.

**Tech Stack:** Static HTML5, CSS3, minimal vanilla JavaScript only if needed, local static server for verification.

---

## File Structure

- Modify: `home/index.html`
  - Owns all page content, metadata, navigation anchors, hero, impact metrics, expertise, featured work, experience, certifications, and contact.
- Modify: `home/stylesheets/style.css`
  - Owns reset, layout, typography, responsive rules, colors, cards, timelines, buttons, and focus states.
- Modify: `home/js/main.js`
  - Remove AngularJS route/controller code and leave only a tiny optional script for active nav or smooth enhancement if needed.
- Modify: `home/js/visual.js`
  - Disable the old Matrix canvas effect so it no longer runs on the professional homepage.
- Leave: `home/pages/*.html`
  - Legacy route fragments can remain unused to avoid broad deletion in this pass.
- Leave: `home/sass/style.scss`
  - Existing Compass source is stale. Update compiled CSS directly because there is no current build setup.

## Task 1: Static Content Shell

**Files:**
- Modify: `home/index.html`

- [ ] **Step 1: Replace legacy dependencies and Angular container**

Replace `home/index.html` with a complete semantic static page:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Kelvin Yue | Senior DevOps & Platform Engineer</title>
    <meta name="description" content="Senior DevOps and Platform Engineer in Hong Kong specializing in Kubernetes, GitOps, multi-cloud infrastructure, observability, and AI platform delivery.">
    <meta name="theme-color" content="#0f172a">
    <meta property="og:title" content="Kelvin Yue | Senior DevOps & Platform Engineer">
    <meta property="og:description" content="Kubernetes, GitOps, multi-cloud, observability, and AI platform delivery for production systems.">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://snakeyue.com/">
    <link rel="canonical" href="https://snakeyue.com/">
    <link rel="Shortcut Icon" type="image/x-icon" href="images/favicon.ico">
    <link rel="stylesheet" href="stylesheets/style.css">
  </head>
  <body>
    <header class="site-header">
      <nav class="nav" aria-label="Primary navigation">
        <a class="brand" href="#top" aria-label="Kelvin Yue home">Kelvin Yue</a>
        <div class="nav-links">
          <a href="#expertise">Expertise</a>
          <a href="#featured-work">Featured Work</a>
          <a href="#experience">Experience</a>
          <a href="#contact">Contact</a>
        </div>
      </nav>
    </header>

    <main id="top">
      <section class="hero section">
        <div class="hero-copy">
          <p class="eyebrow">Hong Kong based senior platform engineer</p>
          <h1>Cloud, Kubernetes, and AI platform delivery for production systems.</h1>
          <p class="hero-summary">I design and operate scalable infrastructure across AWS, GCP, Alibaba Cloud, and hybrid environments, with deep experience in Kubernetes, GitOps, observability, security, and production AI/ML workloads.</p>
          <div class="hero-actions" aria-label="Primary contact links">
            <a class="button primary" href="mailto:kyue1005@gmail.com">Email me</a>
            <a class="button" href="https://github.com/kyue1005" target="_blank" rel="noopener noreferrer">GitHub</a>
            <a class="button" href="https://www.linkedin.com/in/kyue1005/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
          </div>
        </div>
        <aside class="hero-panel" aria-label="Professional summary">
          <p class="panel-label">Current focus</p>
          <ul>
            <li>Global cloud and on-prem platforms for SandboxVR</li>
            <li>GitOps and infrastructure automation across Kubernetes environments</li>
            <li>AI document intelligence, MLOps, and inference serving for financial services</li>
          </ul>
        </aside>
      </section>

      <section class="impact section" aria-label="Professional impact highlights">
        <div><strong>8+</strong><span>years in cloud, DevOps, and platform engineering</span></div>
        <div><strong>80+</strong><span>locations supported across global VR operations</span></div>
        <div><strong>3</strong><span>major cloud platforms: AWS, GCP, Alibaba Cloud</span></div>
        <div><strong>CKA</strong><span>certified Kubernetes and GitOps practitioner</span></div>
      </section>

      <section id="expertise" class="section">
        <div class="section-heading">
          <p class="eyebrow">Expertise</p>
          <h2>Platform engineering for reliable, auditable systems.</h2>
        </div>
        <div class="grid four">
          <article class="card"><h3>Cloud Architecture</h3><p>AWS, GCP, Alibaba Cloud, hybrid environments, multi-region design, networking, IAM, and managed services.</p></article>
          <article class="card"><h3>Kubernetes & GitOps</h3><p>EKS, GKE, ArgoCD, Terraform, GitLab CI, release automation, and repeatable infrastructure workflows.</p></article>
          <article class="card"><h3>Observability & Reliability</h3><p>Prometheus, LGTM/ELK, alerts, runbooks, SLO-oriented operations, and incident response practices.</p></article>
          <article class="card"><h3>Security & Governance</h3><p>Least-privilege access, secret management, ISO 27001/9001 audit participation, and cost governance.</p></article>
        </div>
      </section>

      <section id="featured-work" class="section">
        <div class="section-heading">
          <p class="eyebrow">Featured work</p>
          <h2>Infrastructure depth with AI platform delivery experience.</h2>
        </div>
        <div class="feature-list">
          <article class="feature">
            <div>
              <p class="feature-kicker">Financial services AI platform</p>
              <h3>Document intelligence system for a local Hong Kong bank</h3>
            </div>
            <p>Built and operated document intelligence systems in a secure financial-services environment, supporting Kubernetes inference serving, AWS Glue data workflows, Amazon SageMaker model pipelines, and cnvrg.io model training collaboration with data scientists.</p>
          </article>
          <article class="feature">
            <div>
              <p class="feature-kicker">Global location platform operations</p>
              <h3>Cloud and on-prem platforms for SandboxVR</h3>
            </div>
            <p>Designed and operated global cloud and store infrastructure across 80+ locations using Terraform, ArgoCD, GitOps, Nomad, Consul, and observability tooling to improve deployment consistency and operational traceability.</p>
          </article>
        </div>
      </section>

      <section id="experience" class="section">
        <div class="section-heading">
          <p class="eyebrow">Experience</p>
          <h2>Recent roles focused on platform scale, automation, and operational quality.</h2>
        </div>
        <div class="timeline">
          <article class="role"><div><h3>SandboxVR</h3><p>Senior DevOps Engineer · 2024/09 - Present</p></div><p>Designing and operating cloud and on-prem clusters for VR gaming operations, improving deployment consistency through Terraform, ArgoCD, GitOps, and monitoring practices.</p></article>
          <article class="role"><div><h3>Apoidea Group</h3><p>DevOps Lead / Senior DevOps Engineer · 2021/07 - 2024/09</p></div><p>Led DevOps delivery for AI-powered financial-services products, multi-account AWS environments, ISO audit participation, secure GitOps workflows, and MLOps platform collaboration.</p></article>
          <article class="role"><div><h3>Lalamove</h3><p>DevOps Engineer · 2020/07 - 2021/07</p></div><p>Managed regional EKS clusters, GitOps workflows, Terraform-managed infrastructure, Kafka on Kubernetes, and application modernization for 24/7 logistics systems.</p></article>
          <article class="role"><div><h3>South China Morning Post</h3><p>Senior Engineer I / Web Developer · 2014/08 - 2020/07</p></div><p>Delivered CI/CD pipelines, Kubernetes operations, CDN acceleration, monitoring, Vault-based secret management, Drupal systems, and customer-facing Node.js applications.</p></article>
        </div>
      </section>

      <section class="section split-section">
        <div>
          <p class="eyebrow">Certifications</p>
          <h2>Validated cloud and infrastructure credentials.</h2>
        </div>
        <ul class="pill-list">
          <li>Google Professional Cloud Architect</li>
          <li>Alibaba Cloud Architect</li>
          <li>Certified Kubernetes Administrator</li>
          <li>MongoDB Certified DBA</li>
        </ul>
      </section>

      <section id="contact" class="section contact-section">
        <div>
          <p class="eyebrow">Contact</p>
          <h2>Available for senior DevOps, platform engineering, and cloud infrastructure conversations.</h2>
          <p>Based in Hong Kong. Fluent in English and Cantonese, conversational in Mandarin.</p>
        </div>
        <div class="contact-links">
          <a href="mailto:kyue1005@gmail.com">kyue1005@gmail.com</a>
          <a href="https://github.com/kyue1005" target="_blank" rel="noopener noreferrer">github.com/kyue1005</a>
          <a href="https://www.linkedin.com/in/kyue1005/" target="_blank" rel="noopener noreferrer">linkedin.com/in/kyue1005</a>
        </div>
      </section>
    </main>

    <script src="js/main.js"></script>
  </body>
</html>
```

- [ ] **Step 2: Check shell content**

Run: `sed -n '1,260p' home/index.html`

Expected: The file contains no `ng-app`, no AngularJS scripts, no jQuery script, no Font Awesome script, and includes the hero, impact, expertise, featured work, experience, certification, and contact sections.

## Task 2: Professional Styling

**Files:**
- Modify: `home/stylesheets/style.css`

- [ ] **Step 1: Replace legacy Matrix styling with responsive professional CSS**

Replace the CSS file with reset, typography, layout, color system, responsive sections, cards, timeline, buttons, and accessibility states.

- [ ] **Step 2: Run static checks**

Run: `rg -n "#43c728|courier|canvas|ng-|matrix|Angular|font-awesome" home/stylesheets/style.css home/index.html`

Expected: no matches for legacy styling or framework references.

## Task 3: Remove Legacy Runtime Behavior

**Files:**
- Modify: `home/js/main.js`
- Modify: `home/js/visual.js`

- [ ] **Step 1: Replace `home/js/main.js` with minimal enhancement**

Use a small script that updates the current year if an element exists and leaves the page functional without JavaScript.

```javascript
(function () {
  var year = document.querySelector('[data-current-year]');
  if (year) {
    year.textContent = new Date().getFullYear();
  }
})();
```

- [ ] **Step 2: Disable old canvas effect**

Replace `home/js/visual.js` with:

```javascript
// Legacy canvas background intentionally disabled for the professional homepage.
```

- [ ] **Step 3: Check runtime references**

Run: `rg -n "angular|ngRoute|jQuery|\\$\\(|ga\\(|canvas|getContext|requestAnimationFrame" home`

Expected: only archived legacy fragments may match under `home/pages/`; active `home/index.html`, `home/js/main.js`, and `home/js/visual.js` should not use those runtimes.

## Task 4: Local Verification

**Files:**
- Verify: `home/index.html`
- Verify: `home/stylesheets/style.css`
- Verify: `home/js/main.js`

- [ ] **Step 1: Serve the site locally**

Run: `python3 -m http.server 4173 --directory home`

Expected: server starts and serves `http://127.0.0.1:4173/`.

- [ ] **Step 2: Browser check desktop and mobile**

Open `http://127.0.0.1:4173/` in the in-app browser. Verify:

- Hero content is visible in the first viewport.
- Navigation links scroll to the correct sections.
- Featured Work contains the document intelligence, Kubernetes inference, AWS Glue, SageMaker, cnvrg.io, and SandboxVR content.
- Text does not overlap at desktop or mobile widths.
- Buttons and links are readable and clickable.

- [ ] **Step 3: Confirm static deployment assumptions**

Run: `find home -maxdepth 2 -type f`

Expected: deployment remains static, with no build step required.

## Task 5: Commit Implementation

**Files:**
- Commit: `home/index.html`
- Commit: `home/stylesheets/style.css`
- Commit: `home/js/main.js`
- Commit: `home/js/visual.js`

- [ ] **Step 1: Review git diff**

Run: `git diff -- home/index.html home/stylesheets/style.css home/js/main.js home/js/visual.js`

Expected: diff only changes the homepage and its active CSS/JS.

- [ ] **Step 2: Commit**

Run:

```bash
git add home/index.html home/stylesheets/style.css home/js/main.js home/js/visual.js
git commit -m "feat: revamp professional homepage"
```

Expected: local commit created. Do not push.

## Self-Review

- Spec coverage: The plan covers the approved professional positioning, AI/document intelligence featured work, static Cloudflare-compatible implementation, accessibility/SEO metadata, and local verification.
- Placeholder scan: No placeholder tasks remain; implementation steps name exact files and commands.
- Type consistency: The plan uses only static HTML/CSS/JS file paths and no unresolved function or component names.

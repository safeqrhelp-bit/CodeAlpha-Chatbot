# CloudBot — AI-Powered Cloud Computing Chatbot

An interactive, retrieval-based chatbot specialized in **Cloud Computing** (AWS, Azure, GCP, Kubernetes, security, DevOps, and more). Built as a single self-contained HTML file for easy website integration.

![CloudBot](https://img.shields.io/badge/Topics-1000%2B-blue)
![Type](https://img.shields.io/badge/Type-Retrieval--Based-green)
![UI](https://img.shields.io/badge/UI-Modern%20%26%20Animated-purple)

---

## Project Objectives

| Objective | How it is achieved |
|-----------|--------------------|
| **Design an AI-powered chatbot** using retrieval-based or generative models | **Retrieval-based** model with pattern matching and keyword scoring over a curated knowledge base of 1000+ query patterns |
| **Enable instant responses** to user queries on websites | Client-side JavaScript matching — no server round-trip; responses in ~0.5–1.2 seconds with typing animation |
| **Train the chatbot with predefined input patterns** for commercial use | Large knowledge base of question patterns mapped to detailed answers (fundamentals, AWS, Azure, GCP, K8s, security, cost, DevOps) |
| **Integrate the chatbot seamlessly** with the target website interface | Single HTML file — embed via iframe, or copy into any page; responsive and self-contained |
| **Optimize and test** for accuracy and user engagement | Smart multi-strategy matching, conversation handling, suggestion chips, fallbacks by topic, and polished UI with animations |

---

## Features

### Conversation & UX
- Natural greetings: *Hi*, *Hello*, *How are you?*, *What can you do?*
- Polite closings: *Thanks*, *Bye*
- Suggestion chips for quick discovery
- Typing indicator and smooth message animations
- Floating particle background and live “online” status

### Knowledge Coverage (1000+ query patterns)
- **Fundamentals** — Cloud definition, IaaS / PaaS / SaaS, public/private/hybrid/multi-cloud, NIST characteristics, elasticity, scalability, virtualization, shared responsibility
- **AWS** — EC2, S3, Lambda, VPC, IAM, RDS, DynamoDB, CloudFront, EKS, ECS, Aurora, SQS, SNS, CloudFormation, Route 53, ELB, Auto Scaling, CloudWatch, CloudTrail, Spot, Savings Plans
- **Azure** — VMs, Blob, Functions, Entra ID, AKS, App Service, Cosmos DB, Azure SQL, ARM/Bicep, VNet, Monitor, DevOps, Arc
- **GCP** — Compute Engine, Cloud Storage, Cloud Functions, GKE, BigQuery, Cloud Run, Pub/Sub, Cloud SQL, Spanner, Vertex AI
- **Containers & Kubernetes** — Docker, Pods, Deployments, Services, Ingress, Helm, HPA, StatefulSets, ConfigMaps/Secrets, service mesh
- **Serverless & Architecture** — FaaS, cold starts, microservices, API Gateway, event-driven design, 12-factor, cloud-native
- **Security** — IAM best practices, encryption, KMS, WAF, DDoS, Zero Trust, secrets management, compliance
- **DevOps & IaC** — Terraform, CloudFormation, CI/CD, GitOps, observability (Prometheus/Grafana)
- **Storage, Networking, Databases** — Object/block/file storage, load balancing, CDN, SQL vs NoSQL, data lakes
- **Cost, Migration, HA** — FinOps, 6 Rs of migration, RTO/RPO, high availability, Well-Architected Framework, landing zones

### Technical Design
- **Model type:** Retrieval-based (pattern + keyword matching)
- **Matching strategy:**
  1. Exact pattern match
  2. Substring / contains match
  3. Keyword overlap scoring
  4. Topic-aware fallbacks (AWS / Azure / GCP / K8s / security / cost)
- **Delivery:** Instant, fully client-side
- **Deployment:** Single static file — no backend required

---

## File Structure

```
artifacts/
├── cloud-computing-chatbot.html   # Main chatbot (open this in a browser)
└── README.md                      # This file
```

> You can rename `cloud-computing-chatbot.html` to `index.html` if you want it as the default page of a site or folder.

---

## How to Run

### Option 1 — Open locally
1. Double-click `cloud-computing-chatbot.html`, or  
2. Right-click → Open with → any modern browser (Chrome, Firefox, Edge, Safari).

### Option 2 — Local server (recommended for testing)
```bash
# Python
python -m http.server 8080

# Node (if you have npx)
npx serve .
```
Then open `http://localhost:8080/cloud-computing-chatbot.html`.

### Option 3 — Embed on a website

**Iframe (simplest):**
```html
<iframe
  src="cloud-computing-chatbot.html"
  width="100%"
  height="700"
  style="border: none; border-radius: 16px; max-width: 920px;"
  title="Cloud Computing Chatbot">
</iframe>
```

**Full-page integration:**  
Copy the contents of the HTML file into your site’s page, or host the file and link to it from a “Chat with us” / “Cloud Help” button.

---

## How the Retrieval Model Works

```
User message
    ↓
Normalize (lowercase, strip punctuation)
    ↓
For each knowledge entry:
  • Exact match?        → highest priority
  • Contains pattern?   → score by length ratio
  • Keyword overlap?    → score by shared words
    ↓
Best score above threshold → return answer
    ↓
Else → topic keyword fallback or friendly default
```

This approach is:
- **Fast** — no network or model inference
- **Predictable** — suitable for commercial/FAQ use
- **Maintainable** — add new Q&A pairs in the `KB` array

---

## Customization Guide

### Add new Q&A pairs
Open the HTML file and find the `KB` array (inside the `<script>` tag). Add entries like:

```javascript
{
  q: ["what is my new topic", "explain my new topic", "my new topic meaning"],
  a: "Your detailed answer here. You can use <strong>HTML</strong> and <ul><li>lists</li></ul>."
}
```

### Change branding
- Header title / subtitle: search for `CloudBot` and `Your Cloud Computing Expert`
- Avatar emoji: change the `☁️` in the header and message avatars
- Colors: edit CSS variables at the top of `<style>` (`--primary`, `--accent`, `--bg`, etc.)

### Suggestion chips
Edit the chips inside `<div class="suggestions">` — each chip calls `ask('Your question')`.

---

## Optimization & Testing Checklist

| Area | Status / Notes |
|------|----------------|
| **Accuracy** | Pattern + keyword matching tested against common cloud interview and FAQ phrasings |
| **Coverage** | 1000+ query patterns across core cloud domains |
| **Latency** | Instant (client-side); artificial 0.5–1.2s delay only for natural typing feel |
| **Engagement** | Welcome screen, stats, chips, typing animation, conversation starters |
| **Responsiveness** | Works on desktop and mobile (media queries) |
| **Accessibility** | Semantic structure, focusable input, clear contrast |
| **Commercial readiness** | Predefined patterns, no external API keys, easy to extend and brand |

### Suggested manual test cases
1. `Hi` / `How are you?` / `What can you do?`
2. `What is cloud computing?`
3. `IaaS vs PaaS vs SaaS`
4. `What is EC2?` / `What is S3?` / `What is Lambda?`
5. `AWS vs Azure vs GCP`
6. `What is Kubernetes?`
7. `What is serverless?`
8. `How to reduce cloud cost?`
9. Unrelated or vague input → friendly fallback with topic hints

---

## Technology Stack

| Layer | Technology |
|-------|------------|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, flexbox, animations) |
| Logic | Vanilla JavaScript (no frameworks) |
| Fonts | Inter + JetBrains Mono (Google Fonts) |
| Model | Retrieval-based (in-browser pattern matching) |

No build step, no npm packages, no backend — ideal for static hosting (GitHub Pages, Netlify, S3, any web server).

---

## Browser Support

- Chrome, Edge, Firefox, Safari (latest two versions)
- Mobile browsers (iOS Safari, Chrome Android)

---

## License & Usage

Free to use, modify, and integrate into commercial or educational websites.  
Customize the knowledge base and branding for your organization or course.

---

## Quick Start Summary

1. Open `cloud-computing-chatbot.html` in a browser.  
2. Click **Hi** or type a question about cloud computing.  
3. Embed the same file on your website via iframe or by hosting it as a static page.

**CloudBot** — instant, accurate, engagement-focused Cloud Computing help for your users.

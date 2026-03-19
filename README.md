# TrackAI Interactive Mockups

Professional, interactive HTML mockup website for **TrackAI** — an AI-powered location tracking and journey monitoring application built on AWS.

🔗 **Live Demo**: [https://jprime81.github.io/trackai-mockups/](https://jprime81.github.io/trackai-mockups/)

---

## Features

- 📱 **9 interactive HTML pages** — mobile mockups, AWS architecture diagrams, use case scenarios
- 🎨 **Responsive design** — works on mobile, tablet, and desktop
- 📸 **Screenshot-ready** — optimized for high-resolution captures and PDF export
- 🚀 **No dependencies** — pure HTML/CSS, works offline in any browser
- 🏗️ **AWS architecture** — detailed diagrams of all services
- ✨ **CSS animations** — pulsing SOS button, fade-in effects, hover states

---

## Pages

| File | Description |
|------|-------------|
| `index.html` | Landing page with hero section and navigation grid |
| `mobile-home.html` | iPhone mockup — active journey tracking screen |
| `mobile-emergency.html` | iPhone mockup — SOS emergency mode with pulsing button |
| `mobile-family.html` | iPhone mockup — family dashboard with member status |
| `architecture.html` | Full AWS architecture diagram with 8 layers |
| `data-flow.html` | Real-time data flow with timeline and latency markers |
| `component-diagram.html` | 14 AWS component blocks with specs |
| `use-case-hiking.html` | Hiking scenario with 5-step signal-loss timeline |
| `design-system.html` | Colors, typography, buttons, and component showcase |
| `styles.css` | Shared responsive styles with animations |

---

## Local Setup

No build process required! Just open any file in your browser:

```bash
# Clone the repository
git clone https://github.com/jprime81/trackai-mockups.git
cd trackai-mockups

# Open the landing page
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or simply double-click `index.html` in your file explorer.

---

## Screenshot / PDF Export

**Take a screenshot:**
1. Open the page in Chrome or Firefox
2. Press `F12` → toggle device toolbar for mobile frames
3. Use browser's built-in screenshot (Chrome DevTools → `Ctrl+Shift+P` → "Capture full size screenshot")

**Export to PDF:**
1. Open the page in your browser
2. Press `Ctrl+P` (Windows) or `Cmd+P` (macOS)
3. Choose "Save as PDF"
4. Select "Background graphics" for full color output

---

## GitHub Pages Deployment

1. Go to your repository **Settings**
2. Click **Pages** in the left sidebar
3. Under **Source**, select **Deploy from branch**
4. Choose **main** branch, **/ (root)** folder
5. Click **Save**
6. Your site will be live at: `https://jprime81.github.io/trackai-mockups/`

---

## Technology Stack

- **HTML5** — semantic markup with proper structure
- **CSS3** — custom properties, grid, flexbox, animations
- **SVG** — inline scalable vector graphics for diagrams
- No JavaScript frameworks, no build tools, no external dependencies

---

## Repository Structure

```
trackai-mockups/
├── index.html              # Landing page
├── mobile-home.html        # Mobile: journey tracking
├── mobile-emergency.html   # Mobile: SOS emergency
├── mobile-family.html      # Mobile: family dashboard
├── architecture.html       # AWS architecture diagram
├── data-flow.html          # Data flow visualization
├── component-diagram.html  # System components
├── use-case-hiking.html    # Hiking use case timeline
├── design-system.html      # Design tokens & components
├── styles.css              # Shared styles
└── README.md               # This file
```

---

## AWS Services Featured

**Core Infrastructure:** API Gateway, AppSync, Cognito, Amplify  
**Data Pipeline:** Kinesis Data Streams, Lambda, EventBridge, Step Functions  
**AI/ML:** SageMaker, Bedrock, Amazon Location Service  
**Storage:** DynamoDB, S3, Timestream  
**Notifications:** SNS, SES, Pinpoint  
**Edge & Security:** IoT Greengrass, WAF, KMS, GuardDuty  
**Observability:** CloudWatch, X-Ray, QuickSight  

---

## License

MIT License — feel free to use and adapt for your projects.

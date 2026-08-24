Got it! Here's the LaunchBot Pro Wiki Sidebar - complete documentation with all sections:

---

📚 LAUNCHBOT PRO WIKI

---

🔹 SIDEBAR NAVIGATION

```
📖 LAUNCHBOT PRO
├── 🏠 Home
├── 🚀 Quick Start
├── 📦 Installation
├── ⚙️ Configuration
├── 🎯 Usage Guide
├── 📝 Project Templates
├── 🖼️ Screenshot Guidelines
├── 🔧 Troubleshooting
├── 📊 Bulk Generation
├── 🛠️ API Reference
├── 🔒 Security
├── 📈 Performance
├── ❓ FAQ
└── 📞 Support
```

---

🔹 FULL WIKI CONTENT

---

🏠 Home

LaunchBot Pro is an automated project creation agent for launch platforms. It creates projects with:

· ✅ Rich descriptions
· ✅ Multiple screenshots
· ✅ Category selection
· ✅ Tag management
· ✅ Auto-submission for review

Version: 2.0.0
License: MIT
Author: LaunchBot Team

---

🚀 Quick Start

```bash
# 1. Clone or create folder
mkdir launchbot-pro && cd launchbot-pro

# 2. Install dependencies
npm install puppeteer

# 3. Create config.json
# 4. Add screenshots to ./screenshots/
# 5. Run agent
node agent.js
```

First project in 5 minutes!

---

📦 Installation

Prerequisites

· Node.js v14+
· npm v6+
· Chrome/Chromium (auto-installed)

Steps

```bash
# Create project
mkdir launchbot-pro
cd launchbot-pro

# Initialize
npm init -y

# Install puppeteer
npm install puppeteer

# Create files
touch agent.js config.json
```

---

⚙️ Configuration

config.json Structure

```json
{
  "platformUrl": "https://your-platform.com",
  "sessionCookie": "YOUR_SESSION_COOKIE",
  "agentName": "LaunchBot Pro v2.0",
  "headless": false,
  "delayBetweenProjects": 2000,
  "maxRetries": 3,
  "projects": [
    {
      "name": "Project Name",
      "description": "Detailed project description...",
      "category": "Category",
      "tags": ["tag1", "tag2"],
      "screenshots": ["./screenshots/image1.png"]
    }
  ]
}
```

Getting Session Cookie

1. Open Chrome → Your Platform
2. Press F12 → Application tab
3. Cookies → https://your-platform.com
4. Copy session value

---

🎯 Usage Guide

Basic Usage

```bash
node agent.js
```

Headless Mode

```json
{
  "headless": true
}
```

Custom Delay

```json
{
  "delayBetweenProjects": 5000  // 5 seconds
}
```

Max Retries

```json
{
  "maxRetries": 5
}
```

---

📝 Project Templates

AI/ML Projects

```json
{
  "name": "AI Analytics Dashboard",
  "description": "Real-time business intelligence with ML predictions, automated reporting, and interactive data visualization.",
  "category": "Analytics",
  "tags": ["AI", "Machine Learning", "Dashboard"],
  "screenshots": ["./screenshots/ai_1.png"]
}
```

DeFi Projects

```json
{
  "name": "DeFi Yield Optimizer",
  "description": "Automated yield farming across 20+ protocols with auto-compounding and risk assessment.",
  "category": "DeFi",
  "tags": ["Blockchain", "DeFi", "Yield"],
  "screenshots": ["./screenshots/defi_1.png"]
}
```

NFT Projects

```json
{
  "name": "NFT Generative Art Studio",
  "description": "Create and mint generative NFT collections with AI art generation and rarity calculator.",
  "category": "NFT",
  "tags": ["NFT", "Art", "Generative"],
  "screenshots": ["./screenshots/nft_1.png"]
}
```

Web3 Projects

```json
{
  "name": "Web3 Social Platform",
  "description": "Decentralized social platform with token-gated communities and NFT-based membership.",
  "category": "Web3",
  "tags": ["Web3", "Social", "Decentralized"],
  "screenshots": ["./screenshots/web3_1.png"]
}
```

---

🖼️ Screenshot Guidelines

Recommended Formats

· Format: PNG or JPG
· Resolution: 1200x800 minimum
· Size: < 5MB per file

Naming Convention

```
screenshots/
├── project1_main.png
├── project1_dashboard.png
├── project1_mobile.png
└── project2_main.png
```

Best Practices

· 📱 Include mobile view
· 🖥️ Include desktop view
· 📊 Show key features
· 🎨 Use consistent branding

---

🔧 Troubleshooting

Common Issues

Issue Solution
❌ Cookie expired Refresh cookie in browser
❌ Element not found Update selectors in agent.js
❌ Upload fails Check file paths exist
❌ Timeout error Increase timeout values
❌ Headless issues Run in non-headless mode

Debug Mode

```javascript
// Add to agent.js
this.page.on('console', msg => console.log('PAGE LOG:', msg.text()));
```

---

📊 Bulk Generation

Generate 100 Projects

```bash
node bulk-generator.js
```

Custom Bulk Script

```javascript
// Generate projects dynamically
const projects = [];
for (let i = 0; i < 50; i++) {
  projects.push({
    name: `Project ${i}`,
    description: `Auto-generated project #${i}`,
    category: ['AI','DeFi','NFT'][i%3],
    tags: ['bulk', `tag${i%10}`],
    screenshots: ['./screenshots/default.png']
  });
}
config.projects = projects;
```

---

🛠️ API Reference

Class: LaunchBotPro

Methods

Method Description
init() Initialize browser and authenticate
createProject(project) Create single project
run() Run all projects
close() Close browser

Properties

Property Type Description
browser Object Puppeteer browser instance
page Object Puppeteer page instance
created Number Successful creations
failed Number Failed creations

---

🔒 Security

Best Practices

· ✅ Never commit cookies to git
· ✅ Use environment variables
· ✅ Keep config.json in .gitignore
· ✅ Use HTTPS endpoints
· ✅ Rotate cookies regularly

.gitignore

```
node_modules/
config.json
logs/
*.log
screenshots/
.DS_Store
```

Environment Variables

```bash
export SESSION_COOKIE="your_cookie"
export PLATFORM_URL="https://your-platform.com"
```

---

📈 Performance

Optimization Tips

Setting Recommended Impact
Headless true ⚡ Faster
Delay 1000ms ⚡ Faster
Retries 3 🔄 Balanced
Concurrency 1 🛡️ Stable

Speed Metrics

· Single project: ~5-8 seconds
· 10 projects: ~60-80 seconds
· 100 projects: ~10-12 minutes

---

❓ FAQ

Q: Can I run this 24/7?
A: Yes! Use headless mode and PM2 for production.

Q: What platforms are supported?
A: Any platform with similar create project flow.

Q: Can I add more screenshots?
A: Yes, add as many as needed in array.

Q: Is this free?
A: Yes, MIT licensed.

Q: Can I customize selectors?
A: Yes, edit the page selectors in agent.js.

---

📞 Support

Contact

· 📧 Email: support@launchbot.io
· 🐦 Twitter: @LaunchBotPro
· 💬 Discord: LaunchBot Community

Resources

· 📖 Full Documentation
· 🎥 Video Tutorials
· 🧪 Test Environment
· 📝 Changelog

---

🔄 Version History

Version Date Changes
2.0.0 2024 Full rewrite, rich descriptions
1.5.0 2023 Added bulk generation
1.0.0 2023 Initial release

---

📋 Quick Commands Reference

```bash
# Installation
npm install puppeteer

# Run agent
node agent.js

# Generate bulk projects
node bulk-generator.js

# Run in background
nohup node agent.js &

# Monitor logs
tail -f logs/launchbot.log

# Kill process
pkill -f "node agent.js"
```

---

🎯 Success Checklist

☐ Node.js installed
☐ puppeteer installed
☐ config.json created
☐ Session cookie added
☐ Screenshots ready
☐ Platform URL correct
☐ Test run successful
☐ Bulk mode ready

---

📌 Wiki Sidebar Complete!

All sections are ready for your LaunchBot Pro documentation. This includes everything from quick start to advanced usage, troubleshooting, and API reference.

Want me to add any specific section or expand on any topic? 🚀
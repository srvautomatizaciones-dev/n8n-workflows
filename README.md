# 🔄 n8n Workflow Templates

[![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

Production-ready n8n workflow templates for business automation. Built by [AutomatiXa](https://automatixa.com).

## 📁 Categories

| Category | Description | Workflows |
|----------|-------------|:---------:|
| 🏥 [Healthcare](./healthcare/) | Clinical chatbots, appointment systems, GDPR-compliant | Coming soon |
| 🛒 [E-commerce](./ecommerce/) | Order processing, inventory sync, CRM integration | Coming soon |
| 🏠 [Real Estate](./real-estate/) | Booking/Airbnb sync, check-in automation | Coming soon |
| 📄 [Productivity](./productivity/) | OCR, transcription, document management | Coming soon |
| 📢 [Marketing](./marketing/) | Lead scraping, enrichment, CRM sync | Coming soon |
| 🏭 [Industrial](./industrial/) | Product configurators, inventory management | Coming soon |
| 🍔 [Gastronomy](./gastronomy/) | Menu bots, schedule management | Coming soon |

## 🚀 Quick Start

1. Download the JSON file for your desired workflow
2. In n8n, go to **Workflows** → **Import from File**
3. Configure your credentials
4. Activate the workflow

## 📋 Workflow Structure

Each workflow includes:

```
workflow-name/
├── workflow.json      # n8n importable workflow
├── README.md          # Setup instructions
├── credentials.md     # Required credentials list
└── screenshots/       # Visual documentation
```

## ⚙️ Requirements

- n8n v1.0+ (Cloud or Self-hosted)
- Node.js 18+ (for self-hosted)
- Specific API credentials per workflow

## 🔐 Security Notes

- All workflows are sanitized (no hardcoded credentials)
- Sensitive data uses environment variables
- GDPR-compliant patterns for healthcare workflows

## 📖 Documentation

Full documentation available at [automatixa.com/docs](https://automatixa.com)

## 🤝 Contributing

Contributions welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/srvautomatizaciones-dev">Santiago Velázquez</a> @ AutomatiXa</sub>
</div>
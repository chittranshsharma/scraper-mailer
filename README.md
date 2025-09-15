# Local Google Maps Leads Scraper & n8n Email Campaign

An automated pipeline to find local businesses from Google Maps, extract public emails and contact info from their websites (entirely locally without expensive Google API keys), and push them to an n8n cold email outreach campaign.

## 🚀 Pipeline Flow
1. **Google Maps Scraper**: Launches a chromium browser via Playwright, searches for specified categories and locations (e.g. `interior designers in Mumbai`), and scrolls results to capture business metadata (name, website, phone, address, rating).
2. **Contact Info Harvest**: Concurrently scrapes the homepage and subpages (`/contact`, `/contact-us`, `/about`) of each identified website to locate business emails.
3. **Webhook Sync**: Automatically batches and POSTs leads sequentially to an n8n webhook endpoint with customizable delays (default 10s) to keep email delivery look natural.
4. **n8n Campaign**: Receives leads via a webhook, cleans up company names (removing taglines/locations), personalizes a beautiful dark-themed outreach email, and queues the email via Gmail.

---

## 🛠️ Installation & Setup

### 1. Requirements & Dependencies
Make sure you have Python 3.8+ installed.

```bash
# Clone the repository (or copy the files)
cd contacts-scraper-public

# Install Python requirements
pip install -r requirements.txt

# Install Playwright browser dependencies
playwright install chromium
```

### 2. Configure Environment
1. Copy the template configuration file:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and fill in your webhook URL:
   ```env
   N8N_WEBHOOK_URL=https://your-n8n-domain.com/webhook/your-leads-webhook
   ```

---

## 💻 Running the Scraper

The script provides a flexible CLI interface:

### Basic usage
Specify single or multiple locations:
```bash
python maps_email_scraper.py --location "Kanpur"
python maps_email_scraper.py --location "Kanpur,London,New York" --limit 30
```

### Worldwide Mode
Run across a built-in list of ~40 global business hubs:
```bash
python maps_email_scraper.py --worldwide --categories "dentists" --limit 20 --output leads.csv
```

### Options Overview
- `--categories`: Comma-separated list of niches (e.g., `"law firms,restaurants"`).
- `--location`: Comma-separated locations.
- `--worldwide`: Check major global hubs.
- `--limit`: Max results per category per search query (default 50).
- `--output`: File path to write results (default `leads.csv`).
- `--n8n-webhook`: Override the `.env` / script constant webhook URL.

---

## 🔗 n8n Campaign Setup

To use the automated email outreach:
1. Copy the contents of `n8n_email_campaign.json`.
2. Open your n8n workspace, click **Workflows** -> **Import from file...** or simply paste the JSON directly into your n8n editor.
3. Configure the following parameters:
   - **Gmail node**: Authenticate your Google/Gmail account.
   - **Personalise Email node (Code)**: Update the template signatures and placeholders (Name, Email, Website, Phone, Company) with your own credentials.
4. Activate the workflow.

# CAM Report Generation System

A Flask-based REST API that generates **Credit Appraisal Memorandum (CAM) reports** for invoice financing decisions. The system pulls real-time GST (Goods and Services Tax) data from Google BigQuery, scores borrowers and trading partners across multiple financial dimensions, and produces a structured credit recommendation — all without requiring traditional bank statements or audited financials.

---

## What This Project Does

When a lender receives an invoice financing request, they need to quickly assess:
- Is the borrower GST-compliant?
- How frequently do the borrower and trader transact?
- Is the invoice amount in line with historical norms?
- Are supporting documents (e-invoice, e-way bill, GRN) present?

This system automates that entire process. Given a borrower GSTIN, trader GSTIN, invoice amount, and a few optional flags, it returns a full CAM report with a credit score, risk analysis, and an approve/reject recommendation — stored as JSON in Google Cloud Storage.

---

## Repository Name Suggestions

Pick one that fits the tone you want on your profile:

| Name | Best for |
|---|---|
| `cam-report-api` | Clean and professional — recommended |
| `gst-credit-scoring` | If you want to highlight the GST/fintech angle |
| `invoice-financing-engine` | If you want to emphasise the use case |
| `gst-cam-generator` | More descriptive of the exact output |

---

## Project Structure

```
cam-report-api/
│
├── camreport_gcp.py        # Main Flask API — GCP version (BigQuery + GCS)
├── camreport_v11.py        # Earlier version with Redis graph integration
├── camreport_new.py        # AWS Athena variant of the pipeline
│
├── config_gcp.json         # Cloud & DB configuration (template — fill in your own values)
├── config_weights.json     # Scoring weights for the credit model
│
└── README.md
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| API Framework | Python, Flask |
| Primary Data Store | Google BigQuery |
| File Storage | Google Cloud Storage (GCS) |
| Alternative Cloud | AWS S3 + Athena (camreport_new) |
| Graph DB (v11) | Redis + RedisGraph |
| Relational DB | PostgreSQL |
| Data Processing | Pandas, NumPy |
| Auth | GCP Service Account (via `google-oauth2`) |

---

## How the Credit Score Is Calculated

The scoring engine (`calculate_credit_score`) combines a **base score** and an **enhancement score**.

### Base Score (weighted sum of 7 factors)

| Factor | Weight | Description |
|---|---|---|
| Recency Score | 0.25 | How recently the borrower and trader transacted (last 12 months, split into 4 quarters) |
| Operational Vintage | 0.25 | How long the borrower has been filing GST returns |
| Invoice Frequency | 0.18 | Number of invoices between borrower and trader in the last 12 months |
| Current Invoice Amount | 0.20 | How the requested invoice compares to the borrower's historical average |
| Invoice to Cash Flow | 0.10 | EMA of the borrower's invoice-to-cashflow ratio (liquidity proxy) |
| Borrower Tax Compliance | 0.01 | GST compliance score derived from GSTR1 and GSTR3B filing delays |
| Trader Tax Compliance | 0.01 | Same, but for the trading partner |

Weights are configurable in `config_weights.json`.

### Enhancement Score (optional, adds up to 25%)

If supporting documents are provided and verified, the base score gets a boost:

| Document | Weight |
|---|---|
| GRN (Goods Receipt Note) | 25% |
| E-Invoice | 25% |
| E-Way Bill | 25% |
| Trader Partner Confirmation | 25% |

---

## GST Compliance Scoring Logic

Filing delays on GSTR1 and GSTR3B are scored as follows:

**Monthly filers:**
- ≤ 30 days late → 10.0
- 31–60 days → 7.0
- 61–90 days → 4.0
- 91+ days → 2.0

**Quarterly filers:** Same bands, adjusted for quarter-end dates.

Scores are averaged across the last 3 financial years.

---

## API Endpoint

### `POST /generate_cam_report`

**Request body:**
```json
{
  "invoice_data": {
    "borrower_gst": "YOUR_BORROWER_GSTIN",
    "trader_gst": "YOUR_TRADER_GSTIN",
    "current_invoice_amount": 500000,
    "finance_type": "seller",
    "invoice_number": "INV-2024-001",
    "due_date": "2024-06-30"
  },
  "additional_metrics": {
    "grn_present": true,
    "e_invoice_present": true,
    "e_way_bill_present": false,
    "trader_partner_confirmation": false
  }
}
```

**Response:** A full CAM report JSON with these sections:
- `Credit_Score_Summary` — final score and approve/reject status
- `Executive_Summary` — transaction overview and recommendation
- `Borrower_Profile` — company name, annual turnover, business history
- `Trading_History_on_Platform` — transaction volume, KYC compliance
- `Transaction_Details` — invoice info, counterparty, size analysis
- `Trading_Data_Analysis` — transaction patterns, compliance indicators, financial health
- `Verification_Risk_Mitigation` — document verification impact
- `Conclusion` — approved amount (80% of invoice), margin, interest rate

The report is also uploaded to GCS at:
```
camreport_dev/camreports-pdf/{borrower_gst}_{date}/{trader_gst}/json/{transaction_id}.json
```

---

## Setup

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/cam-report-api.git
cd cam-report-api
```

### 2. Install dependencies
```bash
pip install flask pandas numpy google-cloud-bigquery google-cloud-storage google-auth boto3 psycopg2-binary python-dateutil redis redisgraph sqlalchemy
```

### 3. Configure credentials

Copy the config template and fill in your own values:
```bash
cp config_gcp.json config_gcp.local.json
```

Edit `config_gcp.local.json` and fill in:
- Your GCP project ID and service account credentials
- Your PostgreSQL host and password
- Your AWS credentials (if using the AWS variant)

> ⚠️ Never commit a config file with real credentials. Add it to `.gitignore`.

### 4. Run the API
```bash
python camreport_gcp.py
```

The server starts on `http://0.0.0.0:8114`.

---

## Configuration Files

### `config_gcp.json` (template)
Holds cloud provider selection (`aws` or `gcp`), GCP service account credentials, S3/GCS bucket names, and PostgreSQL connection details. All sensitive values are replaced with placeholders — fill in your own before running.

### `config_weights.json`
Controls the credit scoring model weights. You can tune these without changing any code:
```json
{
  "base_weights": { ... },
  "additional_weights": { ... },
  "recency_weights": { "1_3_months": 0.5, "2_3_months": 0.3, ... }
}
```

---

## Key Design Decisions

**Why GST data instead of bank statements?**
GST returns are filed regularly, government-verified, and capture revenue, compliance, and transaction patterns — making them a reliable alternative to traditional financial documents for short-tenure invoice financing.

**Why EMA for cash flow?**
A 3-period Exponential Moving Average smooths out seasonal spikes in the invoice-to-cashflow ratio and gives more weight to recent months, which is more predictive for short-term credit risk.

**Why IQR outlier handling?**
Invoice amounts can spike due to one-off bulk orders. The system detects outliers using the IQR method and replaces them with the non-outlier mean to prevent a single anomalous invoice from distorting the credit score.

---

## Notes for Reviewers

- The three Python files (`camreport_gcp`, `camreport_new`, `camreport_v11`) represent different stages of development — GCP-native, AWS-native, and a Redis graph-integrated version respectively.
- All credentials in `config_gcp.json` are placeholders. The original file was sanitised before upload.
- The scoring weights in `config_weights.json` are intentionally exposed — they are meant to be tuneable by credit risk teams without a code deployment.

# TeeTimeBot

Automated tee time booking for Cypress Lake Country Club via their Clubhouse Online portal. Runs as a scheduled AWS Lambda function every Saturday at 6:00 AM ET, using Playwright for browser automation and Google Sheets for booking configuration.

## How It Works

1. Loads booking preferences from Google Sheets (time, hole, transport, priority)
2. Spawns parallel browser instances (one per tee time to book)
3. Each worker logs in, navigates to the tee times page, and selects next Saturday's date
4. Workers wait until tee times open (default 6:00 AM ET), then simultaneously attempt to book
5. Each worker tries preferences in priority order until one succeeds or all are exhausted

## Setup

### Prerequisites

- Python 3.12+
- Chromium (installed via Playwright)

### Install Dependencies

```bash
pip install -r requirements.txt
playwright install chromium
```

### Configure Credentials

Create a `.env` file in the project root:

```
CLUBHOUSE_USERNAME=your_username
CLUBHOUSE_PASSWORD=your_password
CLUBHOUSE_URL=https://cypresslakecc.clubhouseonline-e3.com/Member-Central
GOOGLE_SHEET_ID=your_sheet_id
GOOGLE_CREDENTIALS={"type": "service_account", ...}
```

## Running Locally

```bash
# Run with browser visible
python clubhouse_bot.py

# Run headless
python clubhouse_bot.py --headless

# Run headless with video recording
python clubhouse_bot.py --headless --record-video

# Set a custom tee time open time (24h format, default 06:00)
python clubhouse_bot.py --headless --tee-time-open 06:00
```

## AWS Lambda

### Testing via AWS CLI

Invoke the dev Lambda with a custom tee time open:

```bash
aws lambda invoke \
  --function-name teetimebot-dev \
  --payload '{"tee_time_open": "06:00"}' \
  --cli-binary-format raw-in-base64-out \
  --cli-read-timeout 300 \
  /dev/stdout
```

Invoke the prod Lambda:

```bash
aws lambda invoke \
  --function-name teetimebot-scheduled \
  --payload '{"tee_time_open": "06:00"}' \
  --cli-binary-format raw-in-base64-out \
  --cli-read-timeout 300 \
  /dev/stdout
```

Invoke with default settings (no payload):

```bash
aws lambda invoke \
  --function-name teetimebot-dev \
  --cli-read-timeout 300 \
  /dev/stdout
```

View recent Lambda logs:

```bash
aws logs tail /aws/lambda/teetimebot-dev --since 30m --follow
aws logs tail /aws/lambda/teetimebot-scheduled --since 30m --follow
```

### Lambda Event Payload

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `tee_time_open` | string | `"06:00"` | Time tee times open (HH:MM, 24h format) |

## Docker

```bash
docker build -t teetimebot:latest .
docker run \
  -e CLUBHOUSE_USERNAME=... \
  -e CLUBHOUSE_PASSWORD=... \
  teetimebot:latest
```

## Infrastructure (CDK)

The AWS infrastructure is defined in `infra/` using CDK (TypeScript):

- **Lambda** (Docker image, 2048MB, 180s timeout) — runs the booking bot
- **EventBridge Scheduler** — triggers prod Lambda every Saturday at 5:59 AM ET
- **ECR Repository** — stores Docker images
- **S3 Bucket** — stores session recording videos (30-day lifecycle)
- **GitHub OIDC** — CI/CD authentication

### CDK Commands

```bash
cd infra && npm ci
npm run build        # Compile TypeScript
npx cdk synth        # Synthesize CloudFormation template
npx cdk diff         # Preview changes
npx cdk deploy       # Deploy stack
```

## Project Structure

```
TeeTimeBot/
├── clubhouse_bot.py         # Browser automation (login, navigation, booking)
├── parallel_booking.py      # Parallel worker coordinator
├── config_reader.py         # Google Sheets config reader
├── lambda_handler.py        # AWS Lambda entry point
├── requirements.txt         # Python dependencies
├── Dockerfile               # Lambda container image
├── infra/                   # AWS CDK infrastructure (TypeScript)
│   ├── bin/teetimebot.ts    # CDK app entry point
│   └── lib/teetimebot-stack.ts  # Stack definition
└── .github/workflows/
    ├── deploy.yml           # Prod CI/CD (main branch)
    └── deploy-dev.yml       # Dev CI/CD (feature branches)
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `CLUBHOUSE_USERNAME` | Yes | Clubhouse Online username |
| `CLUBHOUSE_PASSWORD` | Yes | Clubhouse Online password |
| `CLUBHOUSE_URL` | No | Portal URL (has default) |
| `GOOGLE_SHEET_ID` | No | Google Sheets spreadsheet ID |
| `GOOGLE_CREDENTIALS` | No | Service account credentials JSON |
| `S3_VIDEO_BUCKET` | No | S3 bucket for video recordings (set by CDK) |

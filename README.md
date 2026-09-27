# Vandar payment adapter

This service adapts Vandar's IPG API to Shop's payment contract at
`/api/vandar/v1`. It records the Mirza payment UID separately from Vandar's
payment token and marks a payment successful only after verification. Payment
amounts are rial.

Copy `.env.example` to `.env` and set `VANDAR_API_KEY`. The public callback
origin is `PUBLIC_BASE_URL`. Health is available at `/api/vandar/v1/health`;
readiness returns unavailable until the merchant is configured.

Run the adapter tests with `PYTHONPATH=. uv run --with-requirements
requirements-dev.txt pytest -q`.

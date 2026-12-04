# M-Pesa checkout with Flask and PayHero

A small Flask demo that sends an M-Pesa STK Push through PayHero. The customer enters an amount in Kenyan shillings, approves the prompt on their phone, and sees the payment result in the browser. [Live demo](https://payherodemo.moseskeraso.co.ke/)

## Run locally

You'll need Python 3 with virtual environment support, PayHero API credentials, and a PayHero channel ID.

```bash
git clone https://github.com/devmoseslabs/payhero_flask_mpesa.git
cd payhero_flask_mpesa
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

Set these values in your local `.env` before starting Flask.

| Variable | Value |
| --- | --- |
| `API_USERNAME` | PayHero API username |
| `API_PASSWORD` | PayHero API password |
| `PAYHERO_CHANNEL_ID` | Channel ID for receiving payments |
| `CALLBACK_URL` | Public HTTPS URL ending in `/callback`. For local development, point a public tunnel at port 7000. |
| `SECRET_KEY` | A random secret for Flask |

Run `python app.py` and open [the local checkout](http://localhost:7000). This command starts Flask in debug mode for development.

## Payment flow

1. Enter a whole amount of at least KES 1 and the nine digits after `+254`, starting with `7` or `1`. The form generates an editable eight-character payment reference.
2. The checkout submits `amount`, `phone_number` (including `254`), and `external_reference` as form fields to `POST /pay`. Flask requests an STK Push from PayHero.
3. Approve the prompt on your phone. PayHero sends the result to `/callback`, where Flask updates the transaction.
4. The checkout polls `GET /reconcile/<reference>` using the external reference. It shows the result when the payment completes, fails, is cancelled, or times out.

## Transaction storage

Flask creates its SQLite database at `/tmp/transactions.db`. On Vercel, this storage is temporary and local to each function instance. A later status check can return “Payment not found locally” if it reaches another instance.

The app also attempts to write callback payloads to `callback_logs.json` in the working directory. Keep this file and your `.env` private because they can contain payment details and credentials, respectively.

## Contact and license

[Contact DevMoses on WhatsApp](https://wa.me/254706850664) · [MIT License](LICENSE)

<p align="center">
  <a href="https://payhero.co.ke/"><img src="docs/images/payhero.png" alt="PayHero Kenya" width="180"></a>
</p>

# M-Pesa checkout with Flask and PayHero

A small Flask demo that sends an M-Pesa STK Push through PayHero. The customer enters an amount in Kenyan shillings, approves the prompt on their phone, and sees the payment result in the browser. [Live demo](https://payherodemo.moseskeraso.co.ke/)

An **STK Push** is the M-Pesa approval prompt delivered to the customer's phone. The customer enters their PIN on the phone. Flask first learns whether PayHero accepted the request and later learns the outcome of the payment.

## Where to start reading

| File | What to look for |
| --- | --- |
| [templates/index.html](templates/index.html) | The checkout form, its styles, and the JavaScript that submits the form and displays the result. There is no frontend build step. |
| [app.py](app.py) | The Flask routes that receive requests, the calls to PayHero, and the functions that read and write payment records. |
| [requirements.txt](requirements.txt) | Flask serves the app, Requests calls PayHero, and python-dotenv loads local settings. SQLite comes with Python. |
| [.env.example](.env.example) | A starting point for the local configuration. Put your actual credentials in the private copy named `.env`. |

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

## Follow one payment through the code

Suppose a customer enters **KES 100**, types `712345678` after the displayed country code, and uses `DEMO1234` as the reference. These values illustrate how data moves through the app.

### 1. The browser prepares the request

Opening `GET /` runs the Flask function `index()`, which serves the checkout template. Its `newReference()` function fills in an editable eight-character reference. The form accepts whole shillings starting at 1, a nine-digit mobile number starting with 7 or 1, and eight letters or digits for the reference.

On submission, JavaScript disables the button, adds Kenya’s country code, uppercases the reference, and sends three form fields to `POST /pay` without reloading the page.

| Form field | Example received by Flask |
| --- | --- |
| `amount` | `100` |
| `phone_number` | `254712345678` |
| `external_reference` | `DEMO1234` |

### 2. Flask asks PayHero to send the prompt

In `app.py`, `process_payment()` reads the fields from `request.form`. It parses the amount as a positive integer, checks the phone prefix and length, and checks the reference length. Invalid input returns HTTP 400 with an error message before the app contacts PayHero.

Flask then builds a JSON request with the validated fields, channel ID, provider (`m-pesa`), and callback URL. It authenticates to PayHero using the API username and password on the server. When PayHero accepts the request, Flask records the payment as `initiated` and returns two references. The checkout uses `reference` (here, `DEMO1234`) for tracking. The separate `payhero_reference` comes from PayHero.

### 3. PayHero reports the outcome

A **callback** is a request PayHero sends to Flask after the phone interaction. The `callback()` function at `/callback` reads the external reference and result code, then looks up the matching payment. For a typical callback with a nested `response` object, the code interprets numeric results as follows.

| Result code | Status saved | Meaning in this app |
| --- | --- | --- |
| `0` | `completed` | Payment succeeded. The reason includes the M-Pesa receipt number when supplied. |
| `1` | `failed` | Payment failed. The description can indicate insufficient funds. |
| `1031`, `1032` | `cancelled` | The request was cancelled. |
| `1037` | `timeout` | The payment prompt expired. |
| Other supplied code | `failed` | The reason includes the code and provider description. |

### 4. The browser checks for a final result

The callback reaches the server. To update the open page, the browser’s `track()` function waits five seconds between checks and calls `GET /reconcile/DEMO1234` up to 60 times. This repeated checking is called **polling**.

In Flask, `reconcile_payment()` first looks up the external reference in SQLite. A final status can be returned immediately. For an unresolved record, Flask can ask PayHero for the transaction status and update the row. The browser displays the final result and plays confetti for a completed payment when motion preferences allow it. If polling ends without a final result, the page asks the customer to check their M-Pesa messages.

## How Flask stores a transaction

`init_db()` runs when Flask loads the module and creates the `payments` table if needed. Each row contains the phone number, amount, unique external reference, status, reason, and timestamps. Three helpers connect this table to the routes.

| Function in `app.py` | Role |
| --- | --- |
| `add_payment()` | Inserts the initial row. If the reference already exists, it looks up the existing row ID. Use a fresh reference for each new payment. |
| `get_payment_by_reference()` | Reads the row used by reconciliation. |
| `update_payment_status()` | Updates the matching row’s status, reason, and last-updated timestamp. |

The database path is fixed in `app.py` as `/tmp/transactions.db`. On Vercel, this storage is temporary and local to each function instance. The callback handler also calls `log_callback()`, which attempts to keep the latest 1,000 callback entries in `callback_logs.json` in the working directory. Keep callback logs private because they can contain phone numbers, receipt numbers, and raw payment data.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| The form rejects the amount | Enter `100` for KES 100. Decimal input such as `100.00` is rejected. |
| The prompt was sent but the page keeps waiting | Check the phone for the approval prompt. Confirm that `CALLBACK_URL` points to the running app’s public `/callback` route. PayHero needs to reach it from outside your machine. |
| “Payment not found locally” | Check that you used the external reference. On Vercel, the request can also reach an instance that does not have the original SQLite row. |
| “Status unconfirmed” | The browser could not establish a final result. Check the M-Pesa messages before starting another payment. |

## Contact and license

<p>
  <a href="https://wa.me/254706850664"><img alt="Chat with DevMoses on WhatsApp" src="https://img.shields.io/badge/WhatsApp-Chat_with_DevMoses-167748?style=flat-square&amp;logo=whatsapp&amp;logoColor=white"></a>
  <a href="LICENSE"><img alt="Read the MIT License" src="https://img.shields.io/badge/License-MIT-334155?style=flat-square&amp;logo=opensourceinitiative&amp;logoColor=white"></a>
</p>

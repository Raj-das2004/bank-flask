# Linux Flask: Account opening check

Adds a face match and liveness step to a bank account opening flow. I put this together in Python for Linux Flask.

Runs after the document upload. The compliance team gets the score and the liveness verdict.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Quick start

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

Thanks for reading. Pull requests with small fixes are fine.

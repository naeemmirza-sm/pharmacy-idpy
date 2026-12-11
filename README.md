# Pickup identity check (ID reader Python)

Here is a ID reader Python project in Python that handles this case. Confirms who is collecting a prescription that needs ID.

Counter staff run one capture. A failed check sends the customer to a pharmacist.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

Feel free to copy any of this into your own project.

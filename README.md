# School pickup check in ID reader Python

Makes sure the adult collecting a child is on the approved list. This is the ID reader Python version, written in Python.

Staff capture a face at the gate and the match runs against the approved guardians.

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

## Notes

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

I tested this on a couple of devices only. Your results may differ.

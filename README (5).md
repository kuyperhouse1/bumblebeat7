
# Bumblebeat — Heart-Sound Stability (v2.2.1)

**Wellness feedback only — not diagnosis.** You vs You with:
- Aligned cycle template (cross-correlation + iterative refinement)
- Template whitening residual **delta** vs your own baseline
- Murmur band (150–600 Hz) delta
- **Stricter caps (gates)** when deltas are notable
- **Debug line** shows which gates were applied
- 6-decimal metrics to avoid rounding to 0.0000

## Files
- `bumblebeat_streamlit_app_v2_2_1.py`
- `requirements.txt`

## Run locally
```bash
pip install -r requirements.txt
streamlit run bumblebeat_streamlit_app_v2_2_1.py
```

## Deploy on Streamlit Cloud
1. Push files to GitHub.
2. Streamlit → Community Cloud → New app → main file `bumblebeat_streamlit_app_v2_2_1.py`.
3. Deploy.

## Tip
If you upgraded from an older version, **rebuild your baseline** (3 files) so the new token includes the updated fields.

# TradeSight Export Analytics

Data analytics deliverables and Jupyter notebooks for **TradeSight Export Analytics**.

## Repository Structure

| Work | File | Description | Commit Message |
|------|------|-------------|----------------|
| Work 1 | `work_1.ipynb` | _(add description)_ | `feat: add work 1 analysis` |
| Work 2 | `work_2.ipynb` | _(add description)_ | `feat: add work 2 analysis` |

## Uploading Two Separate Works with Two Separate Commits

```bash
# 1. Clone the repository (only once)
git clone https://github.com/FRANKLINROHIT/TradeSight-Export-Analytics.git
cd TradeSight-Export-Analytics

# 2. Upload Work 1 with its own commit message
git add work_1.ipynb
git commit -m "feat: add work 1 analysis"
git push

# 3. Upload Work 2 with its own commit message
git add work_2.ipynb
git commit -m "feat: add work 2 analysis"
git push
```

## Notes

- Keep API keys, passwords, and `.env` files out of Git (already ignored in `.gitignore`).
- Clear unnecessary large cell outputs before committing `.ipynb` files so diffs stay clean.

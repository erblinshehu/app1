
# Vercel Quick ML (Next.js + FastAPI on Vercel)

A minimal example of a ML app you can deploy on **Vercel**.  
Frontend: **Next.js**. Backend: **FastAPI** Serverless Functions (Python runtime).

## Features
- Upload CSV, pick target column
- Auto-detect classification vs regression
- Train RandomForest model server-side
- Return metrics + a base64-encoded model blob (no persistence)
- Make predictions by sending the model blob + a feature JSON to `/api/predict`

## Local Dev
```bash
npm i
npm run dev
# in another terminal (optional): vercel dev  # if you want full Vercel env
```

## Deploy
- Push this repo to GitHub
- Import to Vercel
- Ensure `requirements.txt` exists at project root (for Python functions)
- Deploy
```

### Notes
- For production SaaS, persist models using Vercel Blob, Postgres, or S3, and add auth & quotas.

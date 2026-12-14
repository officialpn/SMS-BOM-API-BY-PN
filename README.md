# SMS Bomber API

⚠️ Educational purposes only. Do not use on anyone without permission.

## Deploy on Vercel

1. Fork this repo
2. Go to vercel.com → Import repo
3. Deploy

## Usage

POST request:

```bash
curl -X POST https://your-project.vercel.app/api/bomb \
  -H "Content-Type: application/json" \
  -d '{"number":"9876543210","count":1}'
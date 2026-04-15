# FLOW Video API — Documentation Site

Landing page + API docs cho FLOW Video API service.

## Deploy lên GitHub Pages

```bash
# 1. Tạo repo trên GitHub
# Ví dụ: https://github.com/username/flow-video-api

# 2. Push code
cd flow-api-docs
git init
git add .
git commit -m "Initial docs"
git remote add origin https://github.com/username/flow-video-api.git
git push -u origin main

# 3. Enable GitHub Pages
# Settings → Pages → Source: main → /root → Save
# URL: https://username.github.io/flow-video-api/
```

## Deploy lên Vercel (miễn phí)

```bash
# 1. Install Vercel CLI
npm i -g vercel

# 2. Deploy
cd flow-api-docs
vercel --prod
```

## Deploy lên Netlify

Drag & drop folder `flow-api-docs` vào [app.netlify.com/drop](https://app.netlify.com/drop)

## Cấu hình

Trên website docs, nhập URL server API vào ô "API Server" → tất cả code example sẽ tự cập nhật.

## File structure

```
flow-api-docs/
├── index.html    # Landing page + API docs (single file)
└── README.md     # This file
```

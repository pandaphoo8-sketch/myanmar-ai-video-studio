# Myanmar AI Video Studio — starter
Mobile-friendly Next.js upload page, upload API, and Remotion placeholder.

## Local run
Requires Node.js 20+.
1. Extract this ZIP.
2. Run `npm install`
3. Copy `.env.example` to `.env.local` and add server-side secrets if needed.
4. Run `npm run dev`
5. Open http://localhost:3000

## Important
This is the initial working scaffold: upload UI and local upload endpoint work when run on a Node server. It is NOT yet the complete AI video generator. The autonomous AI analysis, Burmese TTS, cloud storage, persistent queue, FFmpeg worker, Remotion rendering, and final MP4 download still need implementation and deployment. Free hosting has sleep, storage, request-duration and compute limits. Never commit API keys. Use only video you own or are authorized to process.
# FactCheck Agent

Turn a claim, YouTube video, or screenshot into a quick, source-backed fact-check. FactCheck Agent uses Gemini to extract and assess a claim, and Tavily to search the web for supporting context.

> **A research assistant, not an authority.** Model-generated verdicts can be wrong or incomplete. Check the linked sources yourself, especially for health, safety, and breaking-news claims.

## Try it locally

You’ll need Python and API keys for [Google AI Studio](https://aistudio.google.com/) and [Tavily](https://tavily.com/).

1. Clone this repository and install its dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Copy `.env.example` to `.env` and add your keys as `Google_key` and `Tavily_Apikey`.
3. Start the app:

   ```bash
   python ace_academy_project.py
   ```

4. Open the local Gradio URL printed in your terminal.

Keep `.env` private; never commit API keys.

## What it can check

- **Text claims:** paste a concise, verifiable claim.
- **YouTube videos:** paste a video or Shorts URL. The app uses available captions; videos without accessible captions can’t be checked.
- **Screenshots:** upload an image containing a claim.

The app extracts a claim, searches the web, then asks Gemini to summarize the evidence. Its current verdict labels are **FACTUAL** and **MAKEOVER** (used for false, misleading, or fabricated claims).

## Data and limitations

This app sends claim text to Gemini for analysis and sends search queries to Tavily. Uploaded screenshots are sent to Gemini’s File API. YouTube captions are fetched for claim extraction and may also be sent to Gemini. Don’t submit private or sensitive material.

Search results are not a guarantee of reliability or completeness, and the model may misread a claim or overstate what the sources establish. Treat the verdict as a starting point for your own verification.

## Built with

Python · Gradio · Google Gemini · Tavily · YouTube Transcript API

## License

MIT — see [LICENSE](LICENSE).

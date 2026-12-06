# Your Daily Dose of Yellow ☀

A colourful, shareable activity picker and 365-day happiness tracker from Yellow Notes.

## Full app
- 500+ starter activity ideas
- Random activity picker with time, energy, budget, category and setting filters
- Unlimited spins and multiple activities logged on the same day
- 365-day calendar checklist
- Add your own activities
- Favourites, memory notes and happiness feelings
- Export/import personal data as JSON backup
- Personal progress stored in each visitor's browser

## Small Yellow Notes website widget
`embed-widget.html` is a lightweight standalone activity picker designed to be embedded on the Yellow Notes website.

### Easiest way to embed
1. Host `embed-widget.html` on Vercel or GitHub Pages.
2. Add this iframe where you want the widget to appear:

```html
<iframe
  src="YOUR_HOSTED_WIDGET_URL"
  title="Your Daily Dose of Yellow"
  width="100%"
  height="490"
  style="border:0; border-radius:24px; max-width:560px;"
  loading="lazy">
</iframe>
```

You can also copy the widget HTML directly into a page if your website builder supports custom HTML.

## Deploy the full app on Vercel
1. Create a GitHub repository and upload all files in this folder.
2. In Vercel, choose Add New → Project and import the repository.
3. Framework preset: Other. Build command: leave blank. Output directory: `.`.
4. Deploy. New commits pushed to GitHub can trigger redeployment.

## Local preview
Run `python -m http.server 8000` from this folder and open `http://localhost:8000`.

## Privacy
The full app stores each visitor's activity log and custom ideas in their own browser using localStorage. The small embed widget does not save personal data. Users can export a JSON backup from the full app.

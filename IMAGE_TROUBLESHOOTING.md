# Image Generation Troubleshooting Guide

## What Should Happen

When you generate a blog, the system creates **3 AI images**:
1. **Feature Image** (16:9) - Shows in blog card and at top of preview
2. **Content Image 1** (1:1) - Appears 1/3 through the article
3. **Content Image 2** (1:1) - Appears 2/3 through the article

## How to Check if Images Are Being Generated

### Step 1: Open Browser Console
Press `F12` or right-click → Inspect → Console tab

### Step 2: Generate a New Blog
When you submit a URL, watch the console for these messages:

```
🎨 Starting AI image generation for: [Blog Title]
📝 Image Prompts:
  1. Feature: [prompt preview]
  2. Content 1: [prompt preview]
  3. Content 2: [prompt preview]

🚀 Requesting image via proxy: "[prompt]..."
🚀 Requesting image via proxy: "[prompt]..."
🚀 Requesting image via proxy: "[prompt]..."

✅ Image Generation Results:
  Feature Image: ✓ Generated / ✗ Failed
  Content Image 1: ✓ Generated / ✗ Failed
  Content Image 2: ✓ Generated / ✗ Failed

💾 Saving to database:
  Feature Image: ✓ Included / ✗ Missing
  Content Images Count: 2

🎉 Blog saved successfully with 2 content images!
```

### Step 3: Open Blog Preview
When you click on a blog card, check console for:

```
📸 Blog Preview Images:
  Feature Image: [URL or null]
  Content Images: [array of URLs]
  Total Content Images: 2
```

## Common Issues & Solutions

### Issue 1: No Images Generated (All ✗ Failed)
**Cause:** Missing or invalid Freepik API key

**Solution:**
1. Get API key from https://www.freepik.com/api
2. Add to `.env` file:
   ```
   VITE_FREEPIK_API_KEY=your-actual-key-here
   ```
3. Restart dev server: `npm run dev`

### Issue 2: Feature Image Shows, Content Images Don't
**Cause:** Content images failed to generate but feature image succeeded

**Check Console:** Look for which images show "✗ Failed"

**Solution:**
- If API rate limit: Wait a few minutes and try again
- If timeout: Images may take 30-60 seconds to generate
- If CORS error: The proxy (corsproxy.io) might be down

### Issue 3: Images Generated But Not Showing in Preview
**Cause:** Image URLs are broken or CORS blocked

**Check Console:** Look for image load errors:
```
❌ Image failed to load: [URL]
```

**Solution:**
- Check if URLs are valid (should start with `https://` or `data:image/`)
- Try opening the URL directly in browser
- Check if Freepik API quota is exceeded

### Issue 4: "Content Images Count: 0"
**Cause:** Both content images failed to generate

**Solution:**
1. Check Freepik API key is valid
2. Check API quota/rate limits
3. Try generating blog again (images are generated fresh each time)

## Testing Without Freepik API

If you don't have a Freepik API key, the system will:
- Show placeholder for feature image with "NO IMAGE" text
- Skip content images (they won't appear in article)
- Blog will still generate successfully with text content

## Manual Database Check

To verify images are saved in database:

1. Go to Supabase Dashboard
2. Open Table Editor → `blogs` table
3. Find your blog post
4. Check columns:
   - `feature_image`: Should contain URL or base64 string
   - `blog_images`: Should be array with 2 URLs

## Need Help?

If images still don't work after checking above:
1. Share console logs (F12 → Console → copy all messages)
2. Check `.env` file has correct API key
3. Verify Freepik API key is active at https://www.freepik.com/api

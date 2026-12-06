# Handicrafts Form to Product Page, Heritage Blog and Video

An n8n workflow for **Plantrea (Wynorg Nursery)** that turns one simple form into a live product page, a heritage blog post and a short video, with no manual work after submitting.

## The problem
Listing one handicraft meant writing the product description, a blog post, a video script, editing photos, and posting to several platforms. Each item took a long time, so adding new products was slow.

## How it works
1. **Form:** the seller uploads 3 to 8 photos and fills in the details: item type, material, size, price, shipping type and an optional story.
2. **Photos:** images are prepared and uploaded to the WordPress media library.
3. **Product page:** an AI agent (Google Gemini) writes the product copy, and the workflow creates the WooCommerce product with the right shipping class.
4. **Heritage blog:** a second AI agent writes a story-style blog post about the item and publishes it.
5. **Video:** a third AI agent writes a short script. A voiceover is generated, and the video is rendered with Shotstack. The workflow waits for the render and checks its status.
6. **Publishing:** the finished video is uploaded to YouTube Shorts, and can also go to Facebook and Instagram (switchable on or off).
7. **Blog update:** the video is embedded back into the blog post.
8. **Record and cleanup:** the item is logged to a Google Sheet and temporary media is deleted.
9. **Alerts:** Telegram messages tell the owner when the listing is live, and when anything fails.

## Why it is built this way
- **One form, many outputs:** one entry creates the product, blog and video.
- **Facts only:** the AI prompts use only the details the seller entered, so the copy does not invent claims.
- **Failure alerts:** failed renders and failed steps send an alert instead of failing silently.
- **Switches:** social posting can be turned on or off from one Config node.
- **Clean-up:** temporary files are deleted after publishing.

## Tools used
n8n, Google Gemini, WooCommerce, WordPress, Shotstack, YouTube, Facebook and Instagram APIs, Telegram, Google Sheets

## Files
- `workflow.json`: sanitized export (55 nodes). All IDs, keys and chat IDs are replaced with placeholders.
- `screenshot.png`: the workflow canvas.

## To use it
Import `workflow.json` into n8n, create your own credentials, and fill in the placeholders in the **Config** node.

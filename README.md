# NEWHILL website

A plain static website: no build step, no database. Everything is in this folder.

```
index.html        the whole site (grid, project pages, animations)
media/            every video and thumbnail
favicon.svg, favicon-32.png, apple-touch-icon.png   tab / phone icons
og-image.png      the picture shown when the link is shared
404.html          "page not found" page
netlify.toml      hosting settings for Netlify (caching)
robots.txt        lets Google index the site
```

## 1. Put it online (Netlify, the easiest way)

1. Go to https://app.netlify.com and create a free account.
2. Choose **Add new site > Deploy manually** and drag this whole folder (unzipped) onto the page.
3. You get a link like `something.netlify.app`. Open it on a phone and a computer and click through the projects.
4. **Site configuration > Domain management** lets you connect your own domain.

Updating later: drag the updated folder onto the site's **Deploys** page.

### With GitHub (so every change goes live automatically)
1. Create a GitHub repository and upload everything in this folder to it.
2. In Netlify choose **Add new site > Import an existing project**, pick the repository, and leave the build command empty. Publish directory: `.`
3. From then on, every change you save to GitHub is published by Netlify.

## 2. After you have your domain
Open `index.html` and find this line near the top:

    <meta property="og:image" content="/og-image.png">

Change it to the full address, for example `https://yourdomain.com/og-image.png`.
Then link previews (WhatsApp, Instagram, iMessage, X) will show the picture. Also edit the two
"NEWHILL — selected work." descriptions near it to say what you want Google to show.

## 3. Add a new project
1. Put the files in `media/`. Thumbnail: a JPG about 1100 px wide. Video: an H.264 MP4, ideally 1600 px wide or less
   (use HandBrake or any converter; aim for about 3–8 MB).
2. In `index.html`, find `<section class="work"`. Directly after that line, paste this block.
   The first block in the list is the top-left tile, and the page splits into pages of 18 by itself.

```html
<a class="tile" href="#/my-project">
  <img class="thumb" alt="My Project" src="media/my-project-thumb.jpg">
  <video class="full" hidden playsinline preload="none" data-ar="1920/1080" src="media/my-project.mp4"></video>
  <div class="cap"><b>My Project</b><span>Category</span></div>
</a>
```

* `href="#/my-project"` must be unique for every project (lowercase, dashes, no spaces).
* `data-ar` is the video's width/height, for example `1080/1920` for a vertical video, `1920/1080` for a wide one.
* If the thumbnail is very bright, use `class="tile pale"` so the white title stays readable.
* More videos or images under the main one: add `<video class="x" hidden playsinline preload="none" data-ar="1920/1080" src="media/...">`
  or `<img class="x" hidden alt="" data-ar="1920/1080" src="media/...">`. Two vertical videos side by side:
  give both `data-row="1"`.
* To rename a project, change the text in `<b>` and the `alt`. To reorder, move the whole `<a class="tile"> ... </a>` block.
  To delete one, remove its block (and its files in `media/`).

## Good to know
* The first page load is mostly the header video (about 6 MB). Videos on project pages only download when someone opens that project.
* The font (Inter Tight) loads from Google Fonts. If you want the site to work without Google, ask for a self-hosted version.
* If the videos start costing a lot of bandwidth, move them to a video host (Bunny Stream, Cloudflare Stream, Vimeo) and put those links in `src`.

# Deploying OrganizeWithStyle

Three free options to get your site live. GitHub Pages is the fastest.

---

## Option 1: GitHub Pages (Recommended — Fastest)

### Step-by-step:

1. **Create a GitHub account** (if you don't have one) at github.com

2. **Create a new repository:**
   - Go to github.com/new
   - Name it `organizewithstyle` (or any name you like)
   - Set it to **Public**
   - Do NOT initialize with a README
   - Click **Create repository**

3. **Upload your site files:**
   - On the repo page, click **"uploading an existing file"**
   - Drag and drop ALL files from the `site/` folder (index.html, about.html, styles.css, posts/ folder, etc.)
   - Make sure the `posts/` folder and all its HTML files are included
   - Click **Commit changes**

4. **Enable GitHub Pages:**
   - Go to your repo's **Settings** tab
   - Click **Pages** in the left sidebar
   - Under "Source", select **Deploy from a branch**
   - Select the **main** branch and **/ (root)** folder
   - Click **Save**

5. **Wait 1-2 minutes**, then your site will be live at:
   ```
   https://YOUR-USERNAME.github.io/organizewithstyle/
   ```

### Using a custom domain (optional):
1. Buy a domain (e.g., organizewithstyle.com) from Namecheap, Google Domains, etc.
2. In your repo Settings > Pages, enter your custom domain
3. Add these DNS records at your domain registrar:
   - Type: CNAME, Name: www, Value: YOUR-USERNAME.github.io
   - Type: A records pointing to GitHub's IPs:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
4. Check "Enforce HTTPS" in GitHub Pages settings

---

## Option 2: Netlify (Free)

1. Go to netlify.com and sign up (GitHub login works)
2. Click **"Add new site"** > **"Deploy manually"**
3. Drag and drop the entire `site/` folder
4. Your site is live instantly at a random Netlify URL
5. Go to **Site settings** > **Change site name** to customize the URL
6. Optional: Add a custom domain under **Domain settings**

---

## Option 3: Vercel (Free)

1. Go to vercel.com and sign up
2. Click **"Add New"** > **"Project"**
3. Choose **"Import Third-Party Git Repository"** or use the CLI:
   ```bash
   npm i -g vercel
   cd site/
   vercel
   ```
4. Follow the prompts — your site will be live in under a minute
5. Optional: Add a custom domain in the project settings

---

## After Deploying

### Update URLs in your site:
Before applying to Amazon Associates, do a find-and-replace across all HTML files:
- Replace `https://organizewithstyle.com` with your actual live URL
- This updates canonical URLs, Open Graph tags, and sitemap references

### What to enter in Amazon Associates:
1. Go to affiliate-program.amazon.com
2. Sign up for Amazon Associates
3. When asked for your website URL, enter your live site URL:
   - GitHub Pages: `https://YOUR-USERNAME.github.io/organizewithstyle/`
   - Netlify: `https://your-site-name.netlify.app`
   - Vercel: `https://your-site-name.vercel.app`
   - Custom domain: `https://organizewithstyle.com`

### After Amazon approves you:
1. Go to your Amazon Associates dashboard
2. Use the SiteStripe or Product Links tool to generate affiliate links
3. Replace all `[AFFILIATE_LINK]` placeholders in the HTML files with your real affiliate links
4. Replace `placeholder-product.jpg` images with actual product images from Amazon
5. Re-upload/commit the updated files

### Adding real images:
1. Create or source images for each blog post (hero images, product photos, Pinterest pins)
2. Save them in the `images/` folder
3. Update the `src` attributes and image placeholders in the HTML
4. For Pinterest pins, create tall images (1000x1500px) using Canva (free)

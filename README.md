# FoodConnect - Corporate Food Vendor Finder

## 🚀 How to Deploy to Vercel

### Method 1: Using Vercel Website (Easiest)

1. **Create Vercel Account**
   - Go to https://vercel.com
   - Sign up with GitHub, GitLab, or Bitbucket (free)

2. **Deploy the Project**
   - Click "Add New" → "Project"
   - Click "Browse" or drag this entire folder
   - Vercel will auto-detect the configuration
   - Click "Deploy"
   - Done! You'll get a URL like: `https://foodconnect.vercel.app`

### Method 2: Using Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Navigate to project folder
cd foodconnect-vercel

# Deploy
vercel

# Follow the prompts:
# - Set up and deploy? Y
# - Which scope? (select your account)
# - Link to existing project? N
# - What's your project's name? foodconnect
# - In which directory is your code located? ./
# - Want to override the settings? N
```

### Method 3: Using GitHub (Recommended for Auto-Updates)

1. **Create GitHub Repository**
   - Go to https://github.com/new
   - Repository name: `foodconnect`
   - Make it public
   - Don't initialize with README

2. **Upload Files to GitHub**
   - Upload all files from this folder to the repository
   - Or use Git commands:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/foodconnect.git
   git push -u origin main
   ```

3. **Connect to Vercel**
   - Go to https://vercel.com
   - Click "Add New" → "Project"
   - Import your GitHub repository
   - Click "Deploy"
   - Now every time you update GitHub, Vercel auto-deploys!

---

## 🌐 Custom Domain Setup

### After deployment, add your custom domain:

1. Go to your Vercel project dashboard
2. Click "Settings" → "Domains"
3. Add your domain (e.g., `foodconnect.com`)
4. Follow DNS configuration instructions
5. Vercel provides free SSL certificate automatically!

---

## 📁 Project Structure

```
foodconnect-vercel/
├── index.html          # Main website file
├── package.json        # Project metadata
├── vercel.json         # Vercel configuration
└── README.md           # This file
```

---

## 🎨 Customization

### To customize the website:

1. Open `index.html` in any text editor
2. Modify:
   - Company name, contact info in the footer
   - Images (search for `https://images.unsplash.com`)
   - Colors (search for `orange-500`, `orange-600`, etc.)
   - Text content in any section
3. Save and redeploy

---

## 🆘 Troubleshooting

**Issue: Site not loading**
- Check if `index.html` is in the root folder
- Verify `vercel.json` exists

**Issue: Images not showing**
- Images use Unsplash CDN (requires internet)
- They should work automatically

**Issue: Form not submitting**
- Currently shows success modal (frontend only)
- To capture form data, you'll need a backend (contact me!)

---

## 📧 Support

For deployment help or customization:
- Email: hello@foodconnect.com
- Create an issue on GitHub

---

## 📄 License

MIT License - Feel free to use and modify!

---

## 🎯 Next Steps

1. ✅ Deploy to Vercel
2. ✅ Get your URL (e.g., foodconnect.vercel.app)
3. ✅ Share with clients!
4. 🔜 Buy custom domain (optional)
5. 🔜 Add backend for form submissions (optional)
6. 🔜 Add vendor portal (optional)

**Your website is ready to go live! 🚀**

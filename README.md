# Kashi Naturals Website

A premium, modern website for Kashi Naturals - traditional cold-pressed mustard oil and pure desi ghee from Varanasi, India.

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Navigate to frontend folder**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server**
   ```bash
   npm start
   # or
   yarn start
   ```

4. **Open your browser**
   - The website will automatically open at `http://localhost:3000`

### Build for Production

```bash
npm run build
# or
yarn build
```

The optimized production files will be in the `build/` folder.

## 📁 Project Structure

```
frontend/
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── components/         # React components
│   │   ├── Header.jsx      # Navigation header
│   │   ├── Hero.jsx        # Hero section
│   │   ├── About.jsx       # About section
│   │   ├── Products.jsx    # Products showcase
│   │   ├── WhyChooseUs.jsx # Features section
│   │   ├── Benefits.jsx    # Health benefits
│   │   ├── Process.jsx     # Production process
│   │   ├── Testimonials.jsx# Customer reviews
│   │   ├── Contact.jsx     # Contact form
│   │   └── Footer.jsx      # Footer section
│   ├── App.js              # Main App component
│   ├── App.css             # Custom styles
│   ├── index.js            # Entry point
│   └── index.css           # Global styles
├── package.json            # Dependencies
├── tailwind.config.js      # Tailwind configuration
├── craco.config.js         # CRACO configuration
└── .env                    # Environment variables
```

## ✨ Features

- ✅ Fully responsive design
- ✅ WhatsApp integration for orders (8707310827)
- ✅ Smooth scroll navigation
- ✅ Premium warm color theme
- ✅ Product showcase with detailed benefits
- ✅ Customer testimonials
- ✅ Contact form with WhatsApp integration
- ✅ SEO-friendly structure
- ✅ Fast loading and optimized

## 🎨 Customization

### Update WhatsApp Number
Search and replace `8707310827` in:
- `src/components/Products.jsx`
- `src/components/Contact.jsx`
- `src/components/Header.jsx`

### Change Colors
Edit `src/App.css`:
```css
:root {
  --bg-page: #FFF9F2;
  --mustard-yellow: #E6B845;
  --earth-brown: #8B6F47;
  --natural-green: #7A9B76;
  --warm-cream: #FFF4E6;
}
```

### Update Content
Edit the respective component files in `src/components/` to change:
- Product descriptions
- Testimonials
- Benefits
- Company information

### Replace Images
All images are from Unsplash. Replace the image URLs in component files with your own images.

## 🌐 Deployment

### Netlify
1. Push code to GitHub
2. Connect repository to Netlify
3. Build command: `npm run build`
4. Publish directory: `build`

### Vercel
1. Push code to GitHub
2. Import project in Vercel
3. Build command: `npm run build`
4. Output directory: `build`

### Traditional Hosting
1. Run `npm run build`
2. Upload `build/` folder contents to your server
3. Configure server to serve `index.html` for all routes

## 📞 Contact

- **Phone:** +91 87073 10827
- **Email:** info@kashinaturals.com
- **Location:** Varanasi, Uttar Pradesh, India

## 📝 License

© 2024 Kashi Naturals. All rights reserved.

## 🛠️ Tech Stack

- React 19
- Tailwind CSS
- Lucide React (Icons)
- CRACO (Create React App Configuration Override)
- Radix UI Components

---

**Built with ❤️ for Kashi Naturals**

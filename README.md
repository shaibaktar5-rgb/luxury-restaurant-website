# BecDos - Premium Restaurant Website

A luxury, high-end restaurant website for BecDos, a premium dining destination in Barpeta Road, Assam. Built with cutting-edge web technologies for a stunning, immersive user experience.

## 🌟 Features

- **Premium Hero Section**: Cinematic 3D-inspired hero with smooth animations
- **Dynamic Services Display**: Eye-catching service cards with hover effects
- **Premium Menu System**: Interactive menu with category filters and detail modals
- **Beautiful Gallery**: Masonry grid gallery with lightbox and video support
- **Popular Times Analytics**: Custom dashboard-style popular times visualization
- **Location Information**: Integrated location display with map placeholder
- **Reservation System**: Elegant booking form with validation
- **Contact Forms**: Multiple contact options and submission handling
- **Smooth Animations**: Sophisticated motion effects throughout
- **Fully Responsive**: Perfect on desktop, tablet, and mobile
- **Dark Luxury Theme**: Premium dark mode with gold/amber accents
- **Glassmorphism Design**: Modern glass-effect cards and containers
- **Scroll Animations**: Reveal animations and parallax effects
- **API Integration**: Backend support for form submissions

## 🛠️ Tech Stack

**Frontend:**
- React 18 + Vite
- Tailwind CSS (custom luxury theme)
- Framer Motion (animations)
- React Icons
- Axios (API calls)

**Backend (Optional):**
- Node.js + Express
- CORS enabled
- JSON-based data storage
- Form submission APIs

**Development:**
- ES6+ JavaScript
- Modular component architecture
- Custom hooks for reusability

## 📁 Project Structure

```
restaurant-website/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── Navbar.jsx
│   │   ├── Hero.jsx
│   │   ├── Services.jsx
│   │   ├── LocationInfo.jsx
│   │   ├── PopularTimes.jsx
│   │   ├── Menu.jsx
│   │   ├── Gallery.jsx
│   │   ├── FeaturedExperience.jsx
│   │   ├── Reservation.jsx
│   │   ├── Contact.jsx
│   │   ├── Footer.jsx
│   │   ├── ScrollProgress.jsx
│   │   ├── BackToTop.jsx
│   │   └── FloatingButton.jsx
│   ├── pages/               # Page components
│   │   └── Home.jsx
│   ├── data/                # Mock data and business info
│   │   ├── businessInfo.js
│   │   ├── menu.js
│   │   └── gallery.js
│   ├── hooks/               # Custom React hooks
│   │   └── index.js
│   ├── utils/               # Utility functions
│   │   ├── api.js
│   │   └── constants.js
│   ├── assets/              # Static assets
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── public/                  # Static files
├── server/                  # Backend (optional)
│   ├── server.js
│   ├── package.json
│   └── data/               # Stored submissions
├── index.html
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── package.json
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ and npm 8+
- Git

### Installation

1. **Clone or extract the project**
   ```bash
   cd restaurant-website
   ```

2. **Install frontend dependencies**
   ```bash
   npm install
   ```

3. **Install backend dependencies (optional)**
   ```bash
   cd server
   npm install
   cd ..
   ```

### Running the Website

#### Development Mode (Frontend Only)
```bash
npm run dev
```
The website will open automatically at `http://localhost:5173`

#### With Backend Server (Optional)

In one terminal, start the backend:
```bash
npm run server
```
Backend runs at `http://localhost:3001`

In another terminal, start the frontend:
```bash
npm run dev
```

#### Production Build
```bash
npm run build
```
The optimized build will be in the `dist/` folder.

## 🎨 Customization

### Business Information
Edit `src/data/businessInfo.js` to update:
- Restaurant name and details
- Address and phone
- Business hours
- Social media links
- Website links

### Menu Items
Edit `src/data/menu.js` to add/modify:
- Menu categories
- Dish details, prices, ratings
- Images and descriptions
- Bestseller badges

### Gallery
Edit `src/data/gallery.js` to update:
- Gallery images and videos
- Categories
- Media types

### Colors & Theme
Edit `tailwind.config.js` to customize:
- Gold/amber colors (primary accent)
- Dark background colors
- Typography styles
- Custom animations

### Images & Videos
Replace placeholder images with your own:
- Hero section images
- Menu dish photos
- Gallery images
- Restaurant photos

Since the site uses placeholder URLs (`https://via.placeholder.com`), you can easily replace them with real images by updating the image URLs in the data files.

## 📱 Responsive Design

The website is fully responsive:
- **Desktop**: Full experience with all animations
- **Tablet**: Optimized touch interactions
- **Mobile**: Stacked layouts, touch-friendly buttons

## ✨ Key Sections

### 1. **Navbar**
- Sticky navigation with scroll-aware transparency
- Progress bar indicator
- Mobile menu with slide-in animation

### 2. **Hero**
- Fullscreen premium cinematic hero
- 3D-inspired background with animations
- Multiple CTA buttons
- Floating dish cards

### 3. **Services**
- 3 core services with icons
- Hover effects and animations
- Glassmorphism cards

### 4. **Location Info**
- Business information display
- Contact cards (phone, address, price)
- Map placeholder
- Action buttons

### 5. **Popular Times**
- Custom analytics-style chart
- Animated bars
- Day selection
- Premium styling

### 6. **Menu**
- Category filtering
- 16+ sample dishes
- Price tags and ratings
- Bestseller badges
- Modal detail view

### 7. **Gallery**
- 7 category tabs
- Masonry grid layout
- Lightbox modals
- Video support

### 8. **Featured Experience**
- Chef's signature section
- Artistic presentation
- Premium CTA

### 9. **Reservation**
- Complete booking form
- Date/time selection
- Guest count
- Special requests
- Success notifications

### 10. **Contact**
- Quick contact info cards
- Contact form
- Email, phone, location details

### 11. **Footer**
- Logo and branding
- Quick links
- Hours
- Contact info
- Social icons

## 🔧 API Endpoints (Backend)

When running the backend server:

**Health Check:**
```
GET /health
```

**Reservations:**
```
POST /reservations
GET /reservations
```

**Contact:**
```
POST /contact
GET /contact
```

All endpoints return JSON responses with success status and data.

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📖 Features Explained

### Scroll Progress Indicator
A gold gradient bar at the top shows scroll progress through the page.

### Floating Action Button
"Reserve" button for quick access to reservations from any page location.

### Back to Top Button
Smoothly scroll to top when viewing lower sections.

### Smooth Scroll
Entire site uses smooth scrolling for premium feel.

### Reveal Animations
Sections animate in as you scroll into view using Intersection Observer.

### Parallax Effects
Background elements move at different speeds for depth.

### Glassmorphism
Cards and containers use frosted glass effects for premium aesthetic.

### Micro-interactions
Hover effects, button animations, and smooth transitions everywhere.

## 🎯 Performance

- Optimized bundle with Vite
- Code splitting for faster loads
- Lazy loading support
- Smooth 60fps animations
- Mobile-optimized

## 📝 License

This project is created for BecDos Restaurant. All rights reserved.

## 🤝 Support

For customization needs or updates:
1. Modify data files in `src/data/`
2. Edit components in `src/components/`
3. Update theme in `tailwind.config.js`
4. Replace placeholder images with your own

## 🚀 Deployment

### Vercel (Recommended)
```bash
npm i -g vercel
vercel
```

### Netlify
```bash
npm i -g netlify-cli
netlify deploy --prod --dir=dist
```

### Traditional Hosting
1. Build: `npm run build`
2. Upload `dist/` folder to your hosting
3. Configure server for SPA (all routes → index.html)

## 📞 Contact

**Business Location:**
BSNL Office, Near GLC College Rd, opposite to Water Tank, Chandanpur, Barpeta Road, Sat Bainer Tup, Assam 781315

**Phone:** 075770 75778

**Website:** becdos.com

---

**Built with luxury, precision, and modern web technology** ✨

Designed to showcase premium dining experience. This website is 10x better than typical restaurant sites with professional animations, immersive design, and seamless user experience.

Enjoy! 🍽️

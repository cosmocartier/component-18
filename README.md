# SofiHealth Product Scroll Animation

A modern, interactive web application showcasing the GRND Shaker product with advanced scroll-triggered animations and 3D visualization.

## 🚀 Overview

This application creates an immersive product showcase experience featuring:
- **3D Product Visualization** using Three.js
- **Advanced Scroll Animations** powered by GSAP
- **Smooth Scrolling** with Lenis
- **Responsive Design** for all devices
- **Interactive Tooltips** with staggered animations

## ✨ Features

### Core Functionality
- **3D Model Display**: Interactive GRND Shaker model with continuous rotation
- **Scroll-Triggered Animations**: Text reveals, circular masks, and parallax effects
- **Product Information**: Two interactive tooltips highlighting key features
- **Responsive Layout**: Optimized for desktop and mobile devices

### Animation Highlights
- Character-by-character text animations
- Circular reveal masks
- Staggered tooltip animations
- Smooth 3D model rotation
- Parallax scrolling effects

## 🛠️ Technology Stack

- **Frontend**: Vanilla JavaScript (ES6+)
- **3D Graphics**: Three.js
- **Animations**: GSAP (GreenSock Animation Platform)
- **Smooth Scrolling**: Lenis
- **Build Tool**: Vite
- **3D Model Format**: GLTF/GLB
- **Styling**: CSS3 with custom animations
- **Icons**: Ionicons

## 📁 Project Structure

```
component-18/
├── index.html              # Main HTML file
├── script.js               # JavaScript application logic
├── styles.css              # CSS styles and animations
├── package.json            # Dependencies and scripts
├── package-lock.json       # Locked dependency versions
├── README.md               # This file
└── public/
    └── shaker.glb          # 3D model file (19MB)
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** (version 16 or higher)
- **npm** (comes with Node.js)
- Modern web browser with WebGL support

### Installation

1. **Clone or download the project**
   ```bash
   # If using git
   git clone <repository-url>
   cd component-18
   
   # Or simply navigate to the project directory
   cd component-18
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` (or the URL shown in your terminal)

### Development Commands

```bash
# Start development server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🌐 Server Deployment

### Option 1: Static Hosting (Recommended)

This application can be deployed to any static hosting service:

#### **Netlify**
1. Build the project: `npm run build`
2. Upload the `dist` folder to Netlify
3. Or connect your Git repository for automatic deployments

#### **Vercel**
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel` in the project directory
3. Follow the prompts

#### **GitHub Pages**
1. Build the project: `npm run build`
2. Push the `dist` folder to a GitHub repository
3. Enable GitHub Pages in repository settings

#### **AWS S3 + CloudFront**
1. Build the project: `npm run build`
2. Upload `dist` contents to S3 bucket
3. Configure CloudFront for CDN

### Option 2: Traditional Web Server

#### **Apache**
1. Build the project: `npm run build`
2. Upload `dist` contents to your web server
3. Ensure `.htaccess` handles client-side routing:

```apache
RewriteEngine On
RewriteBase /
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

#### **Nginx**
1. Build the project: `npm run build`
2. Upload `dist` contents to your server
3. Configure nginx:

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /path/to/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|glb)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### Option 3: Docker Deployment

Create a `Dockerfile`:

```dockerfile
# Use nginx as base image
FROM nginx:alpine

# Build the application
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Copy built files to nginx
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Create `nginx.conf`:

```nginx
events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;

        location / {
            try_files $uri $uri/ /index.html;
        }

        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|glb)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }
}
```

Build and run:
```bash
docker build -t sofihealth-animation .
docker run -p 80:80 sofihealth-animation
```

## 📦 Dependencies

### Production Dependencies
- **gsap** (^3.13.0) - Animation library
- **lenis** (^1.3.4) - Smooth scrolling
- **three** (^0.177.0) - 3D graphics library

### Development Dependencies
- **vite** (^6.3.5) - Build tool and dev server

## 🔧 Configuration

### Environment Variables
No environment variables are required for this application.

### Build Configuration
The project uses Vite's default configuration. Customize in `vite.config.js` if needed:

```javascript
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    outDir: 'dist',
    assetsDir: 'assets',
    sourcemap: false
  }
})
```

## 🎨 Customization

### Changing the 3D Model
1. Replace `public/shaker.glb` with your own GLB/GLTF file
2. Update the model path in `script.js` if needed
3. Adjust lighting and camera positioning as required

### Modifying Animations
- Edit scroll triggers in `script.js`
- Modify GSAP animations and timing
- Adjust CSS animations in `styles.css`

### Styling Changes
- Update colors in `styles.css`
- Modify typography and layout
- Adjust responsive breakpoints

## 🐛 Troubleshooting

### Common Issues

**3D Model Not Loading**
- Ensure the GLB file is in the `public` directory
- Check browser console for loading errors
- Verify WebGL support in your browser

**Animations Not Working**
- Check if GSAP and ScrollTrigger are properly loaded
- Verify scroll trigger elements exist in DOM
- Check browser console for JavaScript errors

**Performance Issues**
- Reduce 3D model complexity
- Optimize texture sizes
- Enable hardware acceleration in browser

**Mobile Issues**
- Test on actual mobile devices
- Check viewport meta tag
- Verify touch event handling

## 📱 Browser Support

- **Chrome**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+

Requires WebGL support for 3D functionality.

## 📄 License

This project is licensed under the ISC License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For technical support or questions:
- Check the troubleshooting section above
- Review browser console for error messages
- Ensure all dependencies are properly installed

---

**Note**: This application is designed for modern browsers with WebGL support. For optimal experience, use the latest versions of Chrome, Firefox, Safari, or Edge.

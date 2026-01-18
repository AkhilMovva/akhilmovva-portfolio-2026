# Akhil Movva - Portfolio Website

A modern, animated portfolio website showcasing professional experience, skills, and projects. Built with React, Framer Motion, and Tailwind CSS.

## ✨ Features

- **Dark/Light Theme Toggle** - Seamless theme switching with persistent state
- **Smooth Animations** - Framer Motion animations for engaging user experience
- **Responsive Design** - Mobile-first approach with Tailwind CSS
- **Professional Layout** - Hero section with profile image, experience timeline, skills showcase
- **Contact Form** - Integrated with Formspree for direct email submissions
- **Animated Section Dividers** - Visual breaks with gradient animations
- **Floating Accent Elements** - Subtle side animations for visual depth

## 🛠️ Tech Stack

- **Frontend Framework**: React 18
- **Animation Library**: Framer Motion
- **Styling**: Tailwind CSS (CDN)
- **Icons**: Lucide React
- **Form Backend**: Formspree
- **Build Tool**: Create React App
- **Hosting**: Netlify

## 📋 Sections

1. **Hero** - Introduction with profile image and call-to-action
2. **SRE Platform Stack** - CI/CD, Infrastructure, Observability, Reliability flow
3. **Highlighted Work** - Featured project showcase
4. **Technical Expertise** - Skills with proficiency bars
5. **SRE Philosophy** - Core principles (Reliability First, Observability Driven, Automate Everything)
6. **Experience Timeline** - Detailed work history with achievements
7. **Contact Form** - Direct contact integration
8. **Footer** - Social media links

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd akhilmovva-portfolio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```
   The app will open at `http://localhost:3000`

## 📦 Available Scripts

### `npm start`

Runs the app in development mode. Open [http://localhost:3000](http://localhost:3000) to view in your browser. The page will reload when you make changes.

### `npm run build`

Builds the app for production to the `build` folder. It correctly bundles React in production mode and optimizes the build for the best performance.

```bash
npm run build
```

### `npm test`

Launches the test runner in interactive watch mode.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

## 🎨 Customization

### Update Profile Information

Edit `/src/App.js` and update the following:

1. **Name and Title**
   ```javascript
   <motion.h1>Your Name</motion.h1>
   <span className="text-sky-400 font-semibold">Your Title</span>
   ```

2. **Bio Section**
   ```javascript
   <p className={`mt-6 max-w-2xl ${text}`}>
     Your bio here...
   </p>
   ```

3. **Experience Entries**
   ```javascript
   <Experience
     company="Company Name"
     role="Your Role"
     period="2024 – Present"
     points={[
       "Achievement 1",
       "Achievement 2",
     ]}
     dark={dark}
     icon="⭐"
     index={0}
   />
   ```

4. **Skills** - Update `SkillCard` components with your technical skills and proficiency levels (0-100)

5. **Projects** - Update `Project` components with your highlighted work

### Profile Image

Replace `/public/profile.jpg` with your own image. The image is:
- Displayed as a circle
- Brightness adjusted based on theme (75% dark mode, 110% light mode)
- Animated with a pulsing glow effect

### Contact Form

The form uses Formspree for email submissions. Update the form action in `/src/App.js`:
```javascript
<form action="https://formspree.io/f/YOUR_FORMSPREE_ID" method="POST">
```

Get your Formspree ID from [formspree.io](https://formspree.io)

### Social Links

Update footer links:
```javascript
<motion.a href="mailto:your-email@example.com">
<motion.a href="https://github.com/yourusername">
<motion.a href="https://www.linkedin.com/in/yourusername">
```

## 🎯 Theme Colors

Colors are defined using Tailwind classes (sky, blue, indigo). To change the color scheme:
1. Find `sky-400`, `blue-500`, `indigo-500` throughout the code
2. Replace with your preferred Tailwind colors
3. Update the theme color variables in the component

## 🚀 Deployment

### Netlify (Recommended)

1. **Build locally**
   ```bash
   npm run build
   ```

2. **Deploy**
   - Visit [netlify.com](https://netlify.com)
   - Sign in/create account
   - Go to Sites → Drag & drop your `build/` folder
   - Your site will be live in ~30 seconds

3. **Connect GitHub** (optional)
   - For automatic deployments on push
   - In Netlify: Site Settings → Build & deploy → Connect to Git

### Other Hosting Options

- **Vercel**: `vercel deploy`
- **GitHub Pages**: Follow Create React App deployment guide
- **AWS S3 + CloudFront**: Static site hosting

## 📱 Responsive Design

All sections use Tailwind's `md:` breakpoints for mobile-first responsive layouts:
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 🔧 Troubleshooting

**Build fails with Tailwind errors**
- The site uses Tailwind CDN in `/public/index.html`
- Ensure `<script src="https://cdn.tailwindcss.com"></script>` is present

**Images not loading**
- Check that `/public/profile.jpg` exists
- Image path should be `/profile.jpg` (public folder reference)

**Form not submitting**
- Verify Formspree ID is correct
- Check CORS settings in Formspree dashboard

## 📄 License

This project is open source and available under the MIT License.

## 📞 Contact

- Email: akhilmovva6852@gmail.com
- LinkedIn: [linkedin.com/in/akhilmovva](https://www.linkedin.com/in/akhilmovva)
- GitHub: [github.com/akhilmovva](https://github.com/akhilmovva)

---

Built with ❤️ using React, Framer Motion, and Tailwind CSS

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)

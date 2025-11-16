# 🔐 Next.js Authentication System

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-16.0-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-19.2-blue?style=for-the-badge&logo=react)
![NextAuth](https://img.shields.io/badge/NextAuth-5.0-green?style=for-the-badge)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.0-38bdf8?style=for-the-badge&logo=tailwind-css)

**A modern, secure authentication application with OAuth integration**

*University Assignment Project*

</div>

---

## 📋 Project Information

- **Student Name:** Rao Anas
- **Project Type:** Web Development Assignment
- **Framework:** Next.js 16 with App Router
- **Authentication:** NextAuth.js v5 (Auth.js)
- **Styling:** Tailwind CSS v4

---

## ✨ Features

### 🔑 Authentication
- ✅ **Google OAuth Integration** - Secure sign-in with Google accounts
- ✅ **GitHub OAuth Integration** - Sign in using GitHub credentials
- ✅ **Session Management** - Secure session handling with NextAuth
- ✅ **Protected Routes** - Automatic redirect for unauthenticated users
- ✅ **Secure Logout** - Safe session termination

### 🎨 User Interface
- ✅ **Modern Design** - Beautiful gradient-based UI with glassmorphism effects
- ✅ **Responsive Layout** - Fully responsive design for all devices
- ✅ **Smooth Animations** - Elegant transitions and hover effects
- ✅ **User Profile Display** - Shows authenticated user information
- ✅ **Status Indicators** - Visual feedback for authentication status

### 🛡️ Security
- ✅ **Environment Variables** - Secure credential management
- ✅ **HTTPS Ready** - Production-ready security configurations
- ✅ **Session Encryption** - Secure session storage
- ✅ **OAuth 2.0** - Industry-standard authentication protocol

---

## 🚀 Tech Stack

| Category | Technology |
|----------|-----------|
| **Framework** | Next.js 16.0.3 |
| **Runtime** | React 19.2.0 |
| **Authentication** | NextAuth.js v5 (Auth.js) |
| **Styling** | Tailwind CSS v4 |
| **Fonts** | Geist Sans & Geist Mono |
| **Deployment** | Vercel (Recommended) |

---

## 📦 Installation & Setup

### Prerequisites
- Node.js 18+ installed
- npm or yarn package manager
- Google OAuth credentials
- GitHub OAuth credentials

### Step 1: Clone the Repository

```bash
git clone https://github.com/rao-anas/nextjs-auth-sys.git
cd nextjs-auth-sys
```

### Step 2: Install Dependencies

```bash
npm install
# or
yarn install
# or
pnpm install
```

### Step 3: Configure Environment Variables

Create a `.env` file in the root directory:

```env
# NextAuth Secret (Generate with: openssl rand -base64 32)
AUTH_SECRET=your-generated-secret-here

# Google OAuth Credentials
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-client-secret

# GitHub OAuth Credentials
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret
```

### Step 4: Configure OAuth Providers

#### Google OAuth Setup
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URI: `http://localhost:3000/api/auth/callback/google`

#### GitHub OAuth Setup
1. Go to GitHub Settings → Developer settings → OAuth Apps
2. Create a new OAuth App
3. Set Authorization callback URL: `http://localhost:3000/api/auth/callback/github`
4. Copy Client ID and Client Secret

### Step 5: Run Development Server

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```
nextjs-auth/
├── app/
│   ├── (auth)/
│   │   ├── layout.js          # Auth layout wrapper
│   │   └── signin/
│   │       └── page.js        # Sign-in page
│   ├── api/
│   │   └── auth/
│   │       └── [...nextauth]/
│   │           └── route.js   # NextAuth API route
│   ├── layout.js              # Root layout
│   ├── page.js                # Home page (protected)
│   ├── not-found.js           # 404 page
│   ├── error.js               # Error page
│   ├── loading.js             # Loading page
│   └── globals.css             # Global styles
├── components/
│   └── navbar.jsx             # Navigation component
├── auth.js                    # NextAuth configuration
├── next.config.mjs            # Next.js configuration
├── package.json               # Dependencies
└── README.md                  # This file
```

---

## 🎯 Usage

### Sign In
1. Navigate to `/signin` or click "Sign In" in the navbar
2. Choose your preferred authentication method:
   - **Google** - Sign in with your Google account
   - **GitHub** - Sign in with your GitHub account
3. Authorize the application
4. You'll be redirected to the home page upon successful authentication

### Home Page
- Displays your profile information
- Shows authentication status
- Provides logout functionality

### Sign Out
- Click the "Sign Out" button in the navbar
- Session will be terminated
- You'll be redirected to the sign-in page

---

## 🎨 Design Features

### Color Scheme
- **Primary Gradient:** Blue to Purple (`from-blue-500 to-purple-600`)
- **Background:** Soft gradient (`from-blue-50 via-indigo-50 to-purple-50`)
- **Cards:** Glassmorphism effect with backdrop blur

### UI Components
- Modern button designs with hover effects
- Smooth transitions and animations
- Responsive grid layouts
- Professional typography using Geist fonts

---

## 🔒 Security Considerations

1. **Environment Variables** - Never commit `.env` file to version control
2. **AUTH_SECRET** - Use a strong, randomly generated secret
3. **OAuth Credentials** - Keep client secrets secure
4. **HTTPS** - Always use HTTPS in production
5. **Session Management** - NextAuth handles secure session storage

---

## 🚢 Deployment

### Deploy to Vercel (Recommended)

1. Push your code to GitHub
2. Import project on [Vercel](https://vercel.com)
3. Add environment variables in Vercel dashboard
4. Deploy!

### Environment Variables for Production

Make sure to update OAuth redirect URIs:
- Google: `https://yourdomain.com/api/auth/callback/google`
- GitHub: `https://yourdomain.com/api/auth/callback/github`

---

## 📝 Assignment Details

**Project:** Authentication System with OAuth Integration  
**Student:** Rao Anas  
**Framework:** Next.js with NextAuth.js  
**Features Implemented:**
- ✅ Google OAuth authentication
- ✅ GitHub OAuth authentication
- ✅ Modern, responsive UI/UX design
- ✅ Secure session management
- ✅ Protected routes
- ✅ User profile display

---

## 🛠️ Development

### Available Scripts

```bash
# Development server
npm run dev

# Production build
npm run build

# Start production server
npm start
```

### Build for Production

```bash
npm run build
npm start
```

---

## 📚 Learning Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [NextAuth.js Documentation](https://authjs.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [OAuth 2.0 Specification](https://oauth.net/2/)

---

## 🤝 Contributing

This is a university assignment project. For questions or feedback, please contact the student.

---

## 📄 License

This project is created for educational purposes as part of a university assignment.

---

## 👤 Author

**Rao Anas**

- GitHub: [@rao-anas](https://github.com/rao-anas)
- Project Repository: [nextjs-auth-sys](https://github.com/rao-anas/nextjs-auth-sys)

---

<div align="center">

**Built with ❤️ for University Assignment**

*Thank you for reviewing this project!*

</div>

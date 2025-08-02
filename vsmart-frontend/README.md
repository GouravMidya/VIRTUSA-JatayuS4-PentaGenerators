# vSmart Match Frontend

<div align="center">
  <img src="public/vsmartmatch.svg" alt="vSmart Match Logo" width="200" height="200">
  
  **A precision hiring platform that matches candidates with job descriptions using automated skill extraction and advanced GenAI systems.**
</div>

## 🚀 Overview

vSmart Match is an intelligent recruitment platform that revolutionizes the hiring process by leveraging advanced AI and machine learning techniques. The platform provides automated skill extraction, semantic matching, and comprehensive candidate-job compatibility analysis to streamline recruitment for both employers and job seekers.

## ✨ Key Features

### For Recruiters
- **Intelligent Job Posting**: Create detailed job descriptions with automated skill extraction
- **Advanced Candidate Matching**: AI-powered ranking and compatibility scoring
- **Real-time Match Reports**: Comprehensive analysis of candidate suitability
- **Candidate Management**: Track applications and manage recruitment pipeline
- **Interactive Dashboard**: Visual analytics and recruitment insights

### For Candidates
- **Resume Upload & Analysis**: Automated skill extraction from resumes
- **Job Recommendations**: Personalized job suggestions based on profile
- **Match Compatibility**: Detailed compatibility scores with job requirements
- **Profile Management**: Comprehensive candidate profile system
- **Application Tracking**: Monitor application status and feedback

## 🛠️ Tech Stack

### Frontend
- **Framework**: Next.js 15.1.7 with App Router
- **Language**: JavaScript (React 19)
- **Styling**: Tailwind CSS with custom animations
- **UI Components**: Radix UI primitives
- **Icons**: Lucide React
- **Charts**: Recharts for data visualization

### Backend Integration
- **Authentication**: Firebase Auth with NextAuth.js
- **Database**: Firebase Firestore
- **API Client**: Axios for HTTP requests
- **State Management**: React Context API

### Development Tools
- **Linting**: ESLint with Next.js config
- **Build Tool**: Turbopack for fast development
- **Styling**: PostCSS with Tailwind CSS
- **Package Manager**: npm

## 🏗️ Project Structure

```
vsmartmatch-frontend/
├── app/                          # Next.js App Router pages
│   ├── api/                      # API routes
│   │   ├── candidate/            # Candidate-related endpoints
│   │   ├── company/              # Company-related endpoints
│   │   └── job-suggestions/      # Job recommendation API
│   ├── candidate/                # Candidate portal pages
│   ├── company/                  # Company portal pages
│   ├── signin/                   # Authentication pages
│   └── signup/
├── components/                   # Reusable React components
│   ├── ui/                       # UI component library
│   └── ...                       # Feature-specific components
├── context/                      # React Context providers
├── firebase/                     # Firebase configuration
├── lib/                          # Utility libraries and API clients
└── public/                       # Static assets
    └── team_photos/              # Team member photos
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Firebase project setup

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd vsmartmatch-frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Environment Setup**
Create a `.env.local` file in the root directory:
```env
NEXT_PUBLIC_API_BASE_URL=your_backend_api_url
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_firebase_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id
```

4. **Run the development server**
```bash
npm run dev
```

5. **Open your browser**
Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 📱 Available Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build the application for production
- `npm run start` - Start the production server
- `npm run lint` - Run ESLint for code quality checks

## 🔗 API Integration

The frontend integrates with a backend API for core functionality:

- **Candidate Management**: Profile creation, resume upload, job applications
- **Company Operations**: Job posting, candidate search, match reporting
- **ML Services**: Skill extraction, job suggestions, compatibility scoring
- **Analytics**: Recruitment metrics and performance tracking

## 🎨 UI/UX Features

- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Dark/Light Themes**: Adaptive theming system
- **Smooth Animations**: Custom CSS animations and transitions
- **Interactive Components**: Rich UI components with Radix UI
- **Accessibility**: WCAG 2.1 compliant interface design

## 👥 Team

- **Ayush** - [Team Photo](public/team_photos/ayush.jpg)
- **Gourav** - [Team Photo](public/team_photos/gourav.png)
- **Krithik** - [Team Photo](public/team_photos/krithik.png)
- **Meet** - [Team Photo](public/team_photos/meet.png)
- **Prathamesh** - [Team Photo](public/team_photos/prathamesh.jpg)

## 🚀 Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Configure environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Manual Deployment
```bash
npm run build
npm run start
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is private and proprietary. All rights reserved.

## 🆘 Support

For support and questions, please contact the development team or create an issue in the repository.

---

**Built with ❤️ by the vSmart Match Team**

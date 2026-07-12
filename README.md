# Powercheck-ng
Real-time power supply tracker for Nigeria. Secure Firebase auth, carrier detection, mobile-first. Built with Vanilla JS.
# PowerCheckNG ⚡🇳🇬

Real-time power supply tracker for Nigeria. Secure Firebase auth, carrier detection, mobile-first. Built with Vanilla JS.

**Live Demo:** https://olor-netizen.github.io/Powercheck-ng

## ✨ Features

- **🔒 Secure Authentication**: Email, Google, and Phone login via Firebase. Must verify before access.
- **📱 Carrier Detection**: Auto-identifies MTN, Airtel, Glo, and 9mobile on phone sign-up. Shows network badge.
- **👋 Personalized Dashboard**: Time-based greeting - "Good morning/afternoon/evening, [Name] 👋"
- **🌓 Light/Dark Mode**: Toggle theme with localStorage persistence.
- **📍 Mobile-First**: Optimized for Nigerian users. Fast on 3G/4G networks.
- **🚫 No Backend**: 100% client-side. Hosted free on GitHub Pages.

## 🛠️ Tech Stack

- **Frontend**: HTML5, TailwindCSS, Vanilla JavaScript
- **Auth**: Firebase Authentication v10
- **Hosting**: GitHub Pages
- **Icons**: Heroicons

## 🚀 Quick Start

1. **Clone the repo**
   ```bash
   git clone https://github.com/Olor-netizen/Powercheck-ng.git

  Setup FirebaseCreate project at Firebase ConsoleEnable Authentication → Email, Google, PhoneAdd your domain to Authorized domains: olor-netizen.github.ioCopy config and replace in index.htmlDeployPush to GitHubSettings → Pages → Deploy from main branch /root🔐 Firebase Setup RequiredReplace this in index.html:
  const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
🎯 Use CaseHelps Nigerian communities track and report electricity supply in real-time. Restricted access prevents spam and ensures only verified users submit power status updates.📄 LicenseMIT License - feel free to fork and customize.🤝 ContributingFound a bug? Have a feature idea? Open an issue or submit a PR.Built for Nigeria, by Nigerians 🇳🇬

# మన పాల్వంచ (Mana Palvancha) - Community Platform

## Project Overview
A comprehensive community platform for Palvancha town created by Jameer Ahmed. The app serves as a central hub for local services, news, classifieds, and community engagement.

## User Preferences
- Owner: Jameer Ahmed
- Profile Photo: Professional photo in black suit with red shirt
- App Logo: Circular Palvancha skyline with cooling tower
- Language: Telugu and English support
- Design: Colorful card-based layout inspired by municipal app design
- Monetization: Focus on local business partnerships and classified ads

## Project Architecture

### Frontend (React + Vite)
- Modern responsive web application
- Mobile-first design for Android/iOS compatibility
- Card-based layout with colorful sections
- Telugu language support
- Owner profile integration

### Backend (Express.js)
- RESTful API for all data operations
- In-memory storage for development
- File upload support for images
- CRUD operations for all content types

### Core Features
1. **About Palvancha** - Town information and history
2. **News & Events** - Local news and community events
3. **Gallery** - Photo collection of town and events
4. **Advertisement (ప్రకటనలు)** - Buy/sell/trade platform
5. **Education** - Schools and educational services
6. **Jobs** - Local employment opportunities
7. **Healthcare** - Medical services and facilities
8. **Services** - Local business and professional services
9. **Transportation** - Travel and logistics information
10. **Entertainment** - Recreation and cultural activities
11. **Shopping** - Local shops and markets
12. **Restaurants** - Dining and food services
13. **సంఘాలు** - Local organizations and groups (Telugu only)
14. **Sports** - Sports activities and tournaments
15. **Door Delivery** - Home delivery services
16. **Real Estate** - Property buying/selling/rental
17. **Events & Functions** - Wedding, religious, and cultural events
18. **Public Issues** - Community problem reporting and tracking

### Monetization Strategy
- Local business listings (₹500-2000/month)
- Classified ad fees (₹50-100 per posting)
- Job listing fees (₹200-500 per posting)
- Event promotion (₹500-1500 per event)
- Banner advertising (₹1000-3000/month per business)

## Recent Changes
- Initial project setup and planning
- Asset integration (profile photo and logo)
- Telugu language corrections (పాల్వంచ spelling)
- Section organization and monetization planning
- Fixed profile picture and logo to use correct attached assets instead of placeholder images
- Created mobile app version using Expo React Native for Play Store deployment
- Implemented 5-tab mobile interface with Home, News, Classifieds, Services, and More sections
- Configured app for Android deployment with package name: com.jameerahmed.manapalvancha
- Added full functionality for adding news and events with professional modal forms
- Fixed photo change functionality and image caching issues
- Created comprehensive self-editing guide for independent app modifications
- Redesigned web app interface to match municipal app style with clean colorful cards
- Consolidated emergency services into single comprehensive card
- Added Door Delivery services with grocery, food, pharmacy, and other categories
- Implemented hamburger navigation menu (three lines) for easy service access
- Changed "Classifieds" to "Advertisement" for clearer branding
- Updated "Communities & Societies" to Telugu-only "సంఘాలు"
- Added Real Estate services with property listings and categories
- Added Events & Functions section for weddings, religious, and cultural events
- Added Public Issues section for community problem reporting and tracking
- Added comprehensive content contribution system allowing community members to add news, events, photos, classifieds, job listings, and business profiles
- Created Contribute page with community guidelines and stats showing 500+ members and 1,200+ posts
- Added Revenue Services card to government services section alongside electricity and municipality services
- Implemented QR code and URL sharing capability for easy mobile access
- Created comprehensive self-editing guide for independent app modifications by Jameer Ahmed
- **Major Design Redesign (Jan 2025)**: Transformed app from dark theme to modern bright design with gradient hero header, floating animations, refined typography, smaller card fonts, dedicated logout section, and improved visual hierarchy - user confirmed "it looks good"
- **Image Asset Fix (Jan 2025)**: Resolved cross-domain image loading issues by implementing Express static asset serving from both attached_assets and public folders - ensures consistent display of correct profile photo and logo across Replit preview domain and shared workspace URL

## Technical Stack
- Frontend: React, TypeScript, Tailwind CSS, Wouter
- Backend: Node.js, Express, TypeScript
- Database: In-memory storage (development)
- UI: shadcn/ui components
- Icons: Lucide React
- State Management: TanStack Query

## Assets
- Profile Photo: `attached_assets/jameer-suit_1755005572752.jpg`
- App Logo: `attached_assets/palvancha new_1755005704082.jpg`
- Reference Images: Municipal app layout and neon Palvancha sign
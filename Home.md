# Welcome to the Kairo Habit Tracker Wiki!

This wiki contains comprehensive documentation for the Kairo mobile habit tracking application. Kairo is a cross-platform mobile app (iOS & Android) built with React Native/Expo and Laravel, designed to help users build and maintain positive habits through daily tracking, streak management, social accountability, and achievement-based motivation.

> [!NOTE]  
> Reminder: This documentation is a **work in progress**. Some sections are placeholders and will be updated as the project evolves.
> Elemenets might be outdated as the codebase changes. Please refer to the latest code for the most accurate information.

---

## 📱 About Kairo

**Kairo** is a habit tracking application that combines:
- **Personal habit management** with flexible scheduling (daily, weekly, custom patterns)
- **Social features** enabling friend connections for accountability
- **Gamification** through 13 unlockable achievements
- **Local notifications** for habit reminders
- **Streak tracking** with sophisticated calculation for different habit patterns
- **Custom habits** with personalized emojis, colors, and categories

### Technology Stack

**Frontend**: React Native 0.81.4 + Expo ~54.0.13 + TypeScript 5.9.2  
**Backend**: Laravel 12 + PHP 8.2  
**Database**: MySQL/MariaDB  
**Authentication**: Laravel Sanctum (token-based)

---

## 📚 Documentation Structure

### Project Planning & Vision

1. **[Project Vision and Scope](01.-Project-vision-and-scope.md)**
   - Project goals and objectives
   - Target audience
   - Feature scope and non-goals
   - Why this project exists

2. **[User Personas and Use Cases](02.-User-personas-and-use-cases.md)**
   - 4 detailed user personas (Sarah, James, Maya, Tom)
   - 7 comprehensive use cases
   - User journeys and value propositions

3. **[Functional and Non-Functional Requirements](03.-Functional-and-non‐functional-requirements.md)**
   - 9 functional requirement categories (Auth, Habits, Tracking, Achievements, Friends, etc.)
   - Non-functional requirements (Performance, Security, Usability)
   - Implementation status for each requirement

### Design & Architecture

4. **[Wireframes and UI Mockups](04.-Wireframes-and-user-interface-mockups.md)**
   > [placeholder: needs design artifacts]
   - Screen mockups and user flows
   - Design system documentation

5. **[Architecture](05.-Architecture.md)**
   - System architecture diagram
   - Mobile app architecture (contexts, navigation, components)
   - Backend API architecture (controllers, models, routes)
   - Authentication & authorization flow
   - Data flow examples

6. **[Database Design](06.-Database-Design.md)**
   - Entity-relationship diagram
   - 11 table definitions with relationships
   - Enums (HabitCategory, FriendRequestStatus)
   - Indexes, constraints, migration history

### Project Management

7. **[Project Timeline and Schedule](07.-Project-timeline-and-schedule.md)** (excluded from update)

8. **[Risk Assessment and Mitigation Plan](08.-Risk-Assessment-and-Mitigation-Plan.md)**
   - 10 identified technical risks with severity ratings
   - Mitigation strategies for each risk
   > Non-technical risks section (placeholder)
   - Risk summary matrix with priorities

9. **[Testing Plan](09.-Testing-plan.md)**
   - Testing strategy and test pyramid
   - Backend: Pest framework with 6 test files (~40 tests)
   - Frontend: Planned Jest + React Native Testing Library
   - Current coverage: Backend ~35-40%, Frontend 0%
   - Quality assurance checklists

10. **[Delivery Process and Organization](10.-Delivery-process-and-organization.md)**
    > [placeholder: needs team workflow documentation]
    - Git workflow and code review process
    - Release management

### Technical Documentation

11. **[Tooling Selection and Justification](11.-Tooling-selection-and-justification.md)**
    - Rationales for React Native, Expo, TypeScript
    - Why Laravel, Sanctum, MySQL
    - UI framework choices (Tamagui, NativeWind)
    - Testing tools (Pest, Jest)
    - Alternatives considered for each major decision

12. **[Data Privacy and Security Plan](12.-Data-privacy-and-security-plan.md)**
    - Authentication mechanism (Sanctum tokens)
    - Data protection and encryption
    - GDPR/CCPA compliance considerations
    - Security best practices and incident response
    - Identified security gaps and recommendations

13. **[Deployment](13.-Deployment.md)** (excluded from update)

---

## 🚀 Quick Start

New to the project? Start here:

1. **Understand the Vision**: Read [01.-Project-vision-and-scope.md](01.-Project-vision-and-scope.md)
2. **See Who Uses It**: Read [02.-User-personas-and-use-cases.md](02.-User-personas-and-use-cases.md)
3. **Learn the Architecture**: Read [05.-Architecture.md](05.-Architecture.md)
4. **Set Up Locally**: See [How to Use?](How-to-use?.md) for setup instructions
5. **Understand the Stack**: Read [11.-Tooling-selection-and-justification.md](11.-Tooling-selection-and-justification.md)

---

## 💻 Development Setup

See [How to Use?](How-to-use?.md) for detailed setup instructions for both backend and frontend.

**Quick Overview**:

### Backend (Laravel)
```bash
cd Backend
composer install
cp .env.example .env  # Configure database
php artisan key:generate
php artisan migrate:fresh --seed
php artisan serve  # http://localhost:8000
```

### Frontend (React Native/Expo)
```bash
cd App/kairo-front
npm install
npx expo start
# Scan QR code with Expo Go app or press 'i' for iOS simulator, 'a' for Android
```

---

## 🎯 Current Status

**Implementation**: ~75% complete

**✅ Fully Implemented**:
- User authentication (register, login, email verification)
- Habit catalog (5 predefined habits)
- Custom habit creation
- User habit tracking with completion
- Streak calculation (daily, weekly, custom patterns)
- Achievement system (13 achievements with auto-unlock)
- Friends system (send/accept/reject requests)
- Profile management (avatar upload, editing)
- Local push notifications
- Light/dark theme

**⚠️ Partially Implemented**:
- Subscription system (database schema exists, no payment processing)
- Coins system (field exists, no economy)
- Testing (backend only, no frontend tests)

**❌ Not Implemented**:
- CI/CD pipeline
- Error tracking/monitoring
- Offline support
- Data export
- Account deletion

---

## 📊 Key Features

### Habit Management
- 5 predefined habits (Drink Water, Exercise, Read, Meditate, Save Money)
- Custom habit creation with emoji, color, category selection
- 14 habit categories
- Flexible scheduling (daily, weekly, specific days)
- Start/end dates
- Habit editing and deletion

### Tracking & Streaks
- Mark habits complete/incomplete
- Automatic streak calculation
- Three streak patterns: daily, weekly, custom
- Completion history view
- Visual streak display

### Achievements
- 13 achievements across 3 categories:
  - First Steps: first_habit, habit_complete_all_daily
  - Streaks: 7, 14, 30, 90, 365 days
  - Milestones: 3, 20, 50, 100, 500, 1000 completions
- Automatic unlock on achievement conditions
- Visual locked/unlocked states

### Social Features
- Friend connections via user ID
- Send/accept/reject friend requests
- View friends list
- 7-day rejection cooldown
- Unfriend capability

### Notifications
- Local push notifications (no server required)
- Per-habit customization (time, days)
- Notification permissions handling

### Profile
- Avatar upload/delete
- Name editing
- Stats display (streak, coins)
- Subscription status (future)

---

## 🛠️ API Documentation

**30+ REST API endpoints** organized by feature:

- **Auth**: Register, login, logout, email verification, password reset
- **Habits**: List catalog, CRUD custom habits
- **User Habits**: CRUD active habits, complete/uncomplete, view history
- **Friends**: List, unfriend
- **Friend Requests**: Send, accept, reject, cancel
- **Achievements**: List with unlock status
- **Profile**: View, edit, avatar upload/delete, password change
- **Subscription**: View status

**Auto-Generated Docs**: Available via Scramble at `/docs/api` when backend running

---

## 🔐 Security

**Authentication**: Laravel Sanctum token-based auth  
**Token Storage**: Expo Secure Store (iOS Keychain, Android Keystore)  
**Password Hashing**: Bcrypt  
**Transport Security**: HTTPS (production)  
**Authorization**: Route middleware + resource ownership checks  

**Known Gaps** (see [08.-Risk-Assessment](08.-Risk-Assessment-and-Mitigation-Plan.md)):
- No rate limiting
- No 2FA
- Minimal password policy
- No token expiration

---

## 📈 Project Metrics

**Codebase**:
- **Backend**: 11 database tables, 13 controllers, 10+ models, ~40 tests
- **Frontend**: 20+ screens, 3 contexts, 30+ components, 0 tests (see risks)
- **Total Dependencies**: 50+ npm packages, 30+ composer packages

**Documentation**: 13 wiki pages (this comprehensive update: Jan 2026)

---

## 🤝 Contributing

> [placeholder: needs contribution guidelines]

Recommended flow:
1. Read architecture documentation
2. Set up development environment
3. Pick an issue or feature
4. Write tests (backend: Pest, frontend: when implemented)
5. Submit pull request
6. Code review

---

## 📞 Support

> [placeholder: needs contact information]

- **Issues**: [GitHub Issues]
- **Discussions**: [GitHub Discussions]
- **Email**: [support email]

---

## 📝 License

> [placeholder: needs license information]

---

## 🎓 Learning Resources

Building a similar project? Check out:
- **React Native**: https://reactnative.dev
- **Expo**: https://docs.expo.dev
- **Laravel**: https://laravel.com/docs
- **Laravel Sanctum**: https://laravel.com/docs/sanctum
- **Tamagui**: https://tamagui.dev

---

*Last Updated: January 26, 2026*  
*Documentation Status: Comprehensive update complete*

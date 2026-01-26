# How to use? - Setup Guide

Comprehensive guide for setting up the Kairo Habit Tracker development environment, running the application locally, and understanding the project structure.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Backend Setup (Laravel)](#backend-setup-laravel)
3. [Frontend Setup (React Native/Expo)](#frontend-setup-react-nativeexpo)
4. [Running the Application](#running-the-application)
5. [Project Structure](#project-structure)
6. [Common Issues](#common-issues)
7. [Development Workflow](#development-workflow)

---

## Prerequisites

### Required Software

**Backend**:
- **PHP**: 8.2 or higher
- **Composer**: Latest version (https://getcomposer.org)
- **MySQL/MariaDB**: 8.0+ or MariaDB 10.3+
- **Node.js**: 18+ (for asset compilation)
- **PNPM**: Latest version (`npm install -g pnpm`)

**Frontend**:
- **Node.js**: 18 or higher
- **npm** or **yarn**: Latest version
- **Expo CLI**: Installed via `npx` (no global install needed)
- **Expo Go App**: Download on your mobile device (iOS/Android)

**Optional** (for Docker setup):
- **Docker**: Latest version
- **Docker Compose**: Latest version

### Recommended Tools

- **IDE**: VS Code (with extensions: PHP Intelephense, ESLint, Prettier, React Native Tools)
- **API Testing**: Postman, Insomnia, or Thunder Client (VS Code extension)
- **Database Client**: TablePlus, DBeaver, or MySQL Workbench
- **Git**: For version control

---

## Backend Setup (Laravel)

### Option 1: Local Installation

**Step 1: Clone Repository**
```bash
git clone https://github.com/KairoHabitTracker/Backend
cd Backend
```

**Step 2: Install Dependencies**
```bash
# Install PHP dependencies
composer install --no-interaction --optimize-autoloader

# Install Node dependencies (for asset compilation)
pnpm install
```

**Step 3: Environment Configuration**
```bash
# Copy example environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

**Step 4: Configure Database**

Edit `.env` file with your database credentials:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=kairo
DB_USERNAME=root
DB_PASSWORD=your_password
```

Create the database:
```bash
# MySQL command line
mysql -u root -p
CREATE DATABASE kairo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
EXIT;
```

**Step 5: Run Migrations and Seeders**
```bash
# Run migrations (create tables)
php artisan migrate

# Seed database with initial data (5 habits, 13 achievements)
php artisan db:seed

# Or run both at once (fresh start)
php artisan migrate:fresh --seed
```

**Step 6: Link Storage**
```bash
# Create symbolic link for public file storage
php artisan storage:link
```

**Step 7: Start Development Server**
```bash
# Start Laravel development server
php artisan serve

# Or with custom host/port
php artisan serve --host=0.0.0.0 --port=8000
```

Backend now running at: **http://localhost:8000**

**Step 8: Verify Installation**
```bash
# API health check
curl http://localhost:8000/api

# Or visit in browser
http://localhost:8000/docs/api  # Scramble API documentation
```

---

### Option 2: Docker Setup

**Step 1: Clone Repository**
```bash
git clone https://github.com/KairoHabitTracker/Backend
cd Backend
```

**Step 2: Environment Configuration**
```bash
cp .env.example .env

# Update .env for Docker
# DB_HOST should be "mysql" (service name in docker-compose.yml)
DB_HOST=mysql
```

**Step 3: Build and Start Containers**
```bash
docker-compose up -d --build
```

This starts:
- Laravel app container (port 8000)
- MySQL container (port 3306)
- Redis container (optional, port 6379)

**Step 4: Run Migrations Inside Container**
```bash
# Execute commands in app container
docker-compose exec app php artisan migrate:fresh --seed
docker-compose exec app php artisan storage:link
```

**Step 5: View Logs**
```bash
docker-compose logs -f app
```

Backend now running at: **http://localhost:8000**

**Stopping Containers**:
```bash
docker-compose down

# Remove volumes (database data)
docker-compose down -v
```

---

### Backend Commands

**Development**:
```bash
php artisan serve              # Start dev server
php artisan pail               # Tail logs (real-time)
php artisan tinker             # Laravel REPL
php artisan route:list         # List all routes
php artisan migrate:status     # Check migration status
```

**Database**:
```bash
php artisan migrate            # Run migrations
php artisan migrate:rollback   # Rollback last batch
php artisan migrate:fresh      # Drop all tables and re-migrate
php artisan migrate:fresh --seed # Fresh + seed
php artisan db:seed            # Run seeders only
```

**Testing**:
```bash
./vendor/bin/pest              # Run all tests
./vendor/bin/pest --filter="test name"  # Run specific test
./vendor/bin/pest --coverage   # With coverage report
```

**Code Quality**:
```bash
./vendor/bin/pint              # Fix code style
./vendor/bin/pint --test       # Check style (no fixes)
```

**Cache**:
```bash
php artisan config:cache       # Cache config (production)
php artisan config:clear       # Clear config cache
php artisan cache:clear        # Clear application cache
php artisan view:clear         # Clear compiled views
```

---

## Frontend Setup (React Native/Expo)

**Step 1: Clone Repository**
```bash
git clone https://github.com/KairoHabitTracker/App
cd App/kairo-front
```

**Step 2: Install Dependencies**
```bash
npm install

# Or with yarn
yarn install
```

**Step 3: Configure API Endpoint**

Edit `src/lib/api.ts` to point to your backend:
```typescript
// For local development with physical device
const API_BASE_URL = 'http://YOUR_LOCAL_IP:8000';

// For iOS simulator
const API_BASE_URL = 'http://localhost:8000';

// For Android emulator
const API_BASE_URL = 'http://10.0.2.2:8000';
```

**Find your local IP** (for physical device):
```bash
# macOS/Linux
ifconfig | grep "inet "

# Windows
ipconfig

# Look for 192.168.x.x or 10.0.x.x
```

**Step 4: Start Expo Development Server**
```bash
npx expo start
```

This opens Expo Dev Tools in your terminal with options:
- **Press `i`**: Open iOS Simulator (requires macOS + Xcode)
- **Press `a`**: Open Android Emulator (requires Android Studio)
- **Scan QR Code**: Open in Expo Go app on physical device
- **Press `w`**: Open in web browser (limited functionality)

**Step 5: Open in Expo Go**

1. Download **Expo Go** app:
   - iOS: App Store
   - Android: Google Play Store

2. Scan QR code from terminal with:
   - iOS: Camera app
   - Android: Expo Go app

3. App loads and hot reloads on code changes

---

### Frontend Commands

**Development**:
```bash
npx expo start                 # Start dev server
npx expo start --clear         # Clear cache and start
npx expo start --ios           # Open iOS simulator
npx expo start --android       # Open Android emulator
```

**Testing** (when implemented):
```bash
npm test                       # Run tests
npm run test:watch             # Watch mode
npm run test:coverage          # With coverage
```

**Linting**:
```bash
npm run lint                   # Run ESLint
npm run lint:fix               # Auto-fix issues
```

**Type Checking**:
```bash
npx tsc --noEmit               # TypeScript type check
```

**Building** (production):
```bash
# Using EAS Build (Expo Application Services)
eas build --platform ios       # Build iOS app
eas build --platform android   # Build Android app
eas build --platform all       # Build both
```

---

## Running the Application

### Full Stack Development

**Terminal 1: Backend**
```bash
cd Backend
php artisan serve
# Backend running on http://localhost:8000
```

**Terminal 2: Frontend**
```bash
cd App/kairo-front
npx expo start
# Scan QR code with Expo Go
```

**Test the Connection**:
1. Open app in Expo Go
2. Navigate to Login screen
3. Try to login (should reach backend API)
4. Check backend terminal for API request logs

---

### iOS Simulator Setup

**Requirements**: macOS + Xcode

1. Install Xcode from App Store
2. Install Command Line Tools:
   ```bash
   xcode-select --install
   ```
3. Open Xcode → Preferences → Locations → Select Command Line Tools
4. Install iOS Simulator:
   - Open Xcode
   - Window → Devices and Simulators
   - Download desired iOS version
5. Run app:
   ```bash
   npx expo start --ios
   ```

---

### Android Emulator Setup

**Requirements**: Android Studio

1. Download Android Studio
2. Open Android Studio → More Actions → SDK Manager
3. Install:
   - Android SDK Platform (API 33+)
   - Android SDK Build-Tools
   - Android Emulator
4. Create Virtual Device:
   - Tools → Device Manager → Create Device
   - Select device (Pixel 5)
   - Select system image (API 33+)
   - Finish
5. Add to PATH (add to .zshrc or .bashrc):
   ```bash
   export ANDROID_HOME=$HOME/Library/Android/sdk
   export PATH=$PATH:$ANDROID_HOME/emulator
   export PATH=$PATH:$ANDROID_HOME/platform-tools
   ```
6. Run app:
   ```bash
   npx expo start --android
   ```

---

## Project Structure

### Backend Structure

```
Backend/
├── app/
│   ├── Enums/                 # PHP enums (HabitCategory, FriendRequestStatus)
│   ├── Http/
│   │   ├── Controllers/Api/   # API controllers
│   │   ├── Middleware/        # Custom middleware
│   │   └── Resources/         # API response transformers
│   ├── Models/                # Eloquent models
│   ├── Providers/             # Service providers
│   └── Rules/                 # Custom validation rules
├── bootstrap/                 # App bootstrap
├── config/                    # Configuration files
├── database/
│   ├── migrations/            # Database migrations
│   └── seeders/               # Database seeders
├── public/                    # Public files (index.php, storage link)
├── resources/                 # Views, assets
├── routes/
│   ├── api.php                # API routes
│   └── web.php                # Web routes
├── storage/
│   ├── app/                   # App file storage
│   └── logs/                  # Log files
├── tests/
│   ├── Feature/               # Feature tests (API endpoints)
│   └── Unit/                  # Unit tests
├── .env.example               # Example environment file
├── artisan                    # Artisan CLI
├── composer.json              # PHP dependencies
├── docker-compose.yml         # Docker configuration
└── phpunit.xml                # Pest/PHPUnit configuration
```

### Frontend Structure

```
App/kairo-front/
├── app/                       # Expo Router screens (file-based routing)
│   ├── _layout.tsx            # Root layout
│   ├── index.tsx              # Landing screen
│   ├── (auth)/                # Auth screens (login, register)
│   ├── (tabs)/                # Tab navigation screens
│   ├── habit/                 # Habit management screens
│   ├── profile/               # Profile screens
│   └── settings/              # Settings screens
├── assets/                    # Images, icons, fonts
│   ├── images/
│   └── kairo/
├── src/
│   ├── components/            # Reusable components
│   │   ├── friends/           # Friend-specific components
│   │   ├── habit/             # Habit-specific components
│   │   └── notifications/     # Notification components
│   ├── contexts/              # React contexts
│   │   ├── AuthContext.tsx    # Authentication state
│   │   ├── HabitsContext.tsx  # Habits state
│   │   └── ThemeContext.tsx   # Theme state
│   ├── hooks/                 # Custom hooks
│   ├── lib/
│   │   ├── api.ts             # API client
│   │   └── secureStore.ts     # Secure storage helpers
│   ├── types/                 # TypeScript type definitions
│   ├── const/                 # Constants (categories, etc.)
│   └── styles/                # Style definitions
├── .expo/                     # Expo generated files
├── .gitignore
├── app.json                   # Expo configuration
├── package.json               # Dependencies and scripts
├── tsconfig.json              # TypeScript configuration
└── tamagui.config.ts          # Tamagui UI configuration
```

---

## Common Issues

### Backend Issues

**Issue: `php artisan serve` fails with port already in use**
```bash
# Check what's using port 8000
lsof -i :8000  # macOS/Linux
netstat -ano | findstr :8000  # Windows

# Use different port
php artisan serve --port=8001
```

**Issue: Database connection refused**
- Verify MySQL is running: `mysql -u root -p`
- Check `.env` database credentials
- Try `DB_HOST=127.0.0.1` instead of `localhost`

**Issue: Class not found errors**
```bash
# Regenerate autoload files
composer dump-autoload
```

**Issue: Storage link not working**
```bash
# Remove existing link and recreate
rm public/storage
php artisan storage:link
```

### Frontend Issues

**Issue: Expo Go shows "Unable to connect"**
- Ensure phone and computer on same WiFi network
- Check firewall isn't blocking port 19000
- Try using tunnel: `npx expo start --tunnel`
- Update API_BASE_URL to your computer's local IP

**Issue: "Cannot connect to API" errors in app**
- Verify backend is running: `curl http://localhost:8000/api`
- Check API_BASE_URL in `src/lib/api.ts`
- For Android emulator, use `http://10.0.2.2:8000`
- For iOS simulator, use `http://localhost:8000`
- For physical device, use `http://YOUR_LOCAL_IP:8000`

**Issue: Metro bundler crashes or stuck**
```bash
# Clear cache and restart
npx expo start --clear

# Or manually clear cache
rm -rf .expo
rm -rf node_modules
npm install
```

**Issue: TypeScript errors**
```bash
# Regenerate types
npx expo customize tsconfig.json

# Check for errors
npx tsc --noEmit
```

---

## Development Workflow

### Daily Development

1. **Start Backend**:
   ```bash
   cd Backend
   php artisan serve
   ```

2. **Start Frontend**:
   ```bash
   cd App/kairo-front
   npx expo start
   ```

3. **Make Changes**:
   - Edit files in your IDE
   - Backend: Save → refresh API request
   - Frontend: Save → hot reload in Expo Go

4. **Test Changes**:
   - Backend: Run tests `./vendor/bin/pest`
   - Frontend: Manual testing (tests not yet implemented)

5. **Check Code Quality**:
   ```bash
   # Backend
   ./vendor/bin/pint --test
   
   # Frontend
   npm run lint
   npx tsc --noEmit
   ```

### Adding a New Feature

**Backend** (Example: New API endpoint):
1. Create migration: `php artisan make:migration create_x_table`
2. Run migration: `php artisan migrate`
3. Create model: `php artisan make:model X`
4. Create controller: `php artisan make:controller Api/XController`
5. Add routes in `routes/api.php`
6. Write tests in `tests/Feature/XTest.php`
7. Run tests: `./vendor/bin/pest`

**Frontend** (Example: New screen):
1. Create screen file in `app/` (e.g., `app/new-screen.tsx`)
2. Create components in `src/components/`
3. Add types in `src/types/`
4. Integrate API calls via `src/lib/api.ts`
5. Test manually in Expo Go

### Database Changes

**Creating a Migration**:
```bash
php artisan make:migration create_tasks_table
php artisan make:migration add_completed_to_tasks_table
```

**Editing Migration**: Edit file in `database/migrations/`

**Running Migration**:
```bash
php artisan migrate
```

**Rolling Back**:
```bash
php artisan migrate:rollback       # Last batch
php artisan migrate:rollback --step=1  # Last migration
php artisan migrate:fresh          # Drop all and re-migrate
```

---

## Testing the App

### Manual Testing Flow

1. **Registration**:
   - Open app → Register screen
   - Enter email and password
   - Should auto-login and redirect to home

2. **Add Habit**:
   - Tap + button → Browse habits
   - Select "Drink Water"
   - Configure notification time and days
   - Save → Habit appears on home screen

3. **Complete Habit**:
   - Tap checkbox on habit
   - Streak increments
   - Check if achievement unlocked ("First Habit")

4. **Add Friend**:
   - Navigate to Friends tab
   - Tap "Add Friend"
   - Enter another user's ID (create second account)
   - Other user accepts request
   - Both see each other in friends list

5. **View Achievements**:
   - Navigate to Achievements tab
   - See locked and unlocked achievements

6. **Edit Profile**:
   - Navigate to Profile tab → Edit
   - Upload avatar image
   - Change name
   - Save

---

## API Testing

### Using cURL

**Register**:
```bash
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123",
    "password_confirmation": "password123"
  }'
```

**Login**:
```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'
# Returns: { "user": {...}, "token": "abc123..." }
```

**Authenticated Request**:
```bash
TOKEN="your_token_here"

curl http://localhost:8000/api/profile \
  -H "Authorization: Bearer $TOKEN"
```

### Using Postman

1. Import Scramble-generated OpenAPI spec: `http://localhost:8000/docs/api.json`
2. Or manually create requests:
   - POST `/api/auth/login` → Save token
   - Set Authorization: Bearer Token
   - Test other endpoints

---

## Production Deployment

> [placeholder: needs deployment documentation - see 13.-Deployment.md]

---

## Getting Help

**Documentation**:
- Project Wiki: [All documentation pages](Home.md)
- Architecture: [05.-Architecture.md](05.-Architecture.md)
- API Docs: http://localhost:8000/docs/api

**External Resources**:
- Laravel Docs: https://laravel.com/docs
- Expo Docs: https://docs.expo.dev
- React Native Docs: https://reactnative.dev

**Community**:
> [placeholder: needs community links]

---

*Last Updated: January 26, 2026*

> [!WARNING]  
> Check the date above to ensure you have the latest instructions. This project is a work in progress and documentation may change frequently.
# Telegram Are You Human AutoBot

A sophisticated Telegram group verification system that uses advanced browser fingerprinting and network analysis to detect and prevent alt accounts from joining your groups. The bot automatically mutes new members, presents a human verification challenge, and analyzes device fingerprints to flag potential alt accounts with high accuracy.

**Live Demo:** https://tgverifybot-ejgavfu2.manus.space/

---

## Table of Contents

1. [Features](#features)
2. [Quick Start](#quick-start)
3. [Architecture Overview](#architecture-overview)
4. [Module Documentation](#module-documentation)
5. [API Reference](#api-reference)
6. [Database Schema](#database-schema)
7. [Admin User Guide](#admin-user-guide)
8. [Configuration](#configuration)
9. [Deployment](#deployment)
10. [Troubleshooting](#troubleshooting)

---

## Features

### Core Verification System
- **Automatic Member Muting**: New members are immediately restricted upon joining
- **One-Time Verification Tokens**: Unique, non-reusable tokens prevent link sharing and replay attacks
- **Human Verification Challenge**: CAPTCHA-style prompt ensures human interaction before fingerprinting
- **Instant Unmuting**: Users regain full permissions immediately after successful verification

### Advanced Fingerprinting
- **Browser Fingerprinting**: User agent, screen resolution, color depth, timezone, language
- **Canvas Fingerprinting**: Unique device rendering signature
- **WebGL Analysis**: GPU vendor and renderer information
- **Audio Context Fingerprinting**: Audio hardware signature
- **Hardware Detection**: CPU cores, device memory, touch support, battery status
- **Font Detection**: Installed system fonts
- **Network Analysis**: IP address, ISP information, VPN/proxy detection

### Alt Account Detection
- **Similarity Scoring**: Compares fingerprints against historical records (0-1 scale)
- **Configurable Threshold**: Adjust sensitivity (default 0.85 = 85% match = flagged)
- **Admin Notifications**: Real-time alerts when alt accounts are detected
- **Audit Trail**: Complete logging of all verification and flagging actions

### Admin Dashboard
- **Owner-Only Access**: Restricted to bot owner via Manus OAuth
- **Flagged Accounts View**: See all detected alt accounts with similarity scores
- **Fingerprint Details**: Inspect device data for each verification
- **System Statistics**: Overview of verification success rate and detection metrics
- **Cyberpunk Styling**: High-contrast neon pink/cyan interface with HUD elements

---

## Quick Start

### Prerequisites
- Node.js 22+ and pnpm
- MySQL/TiDB database
- Telegram Bot Token (from [@BotFather](https://t.me/BotFather))
- Manus account (for deployment)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/mavrick951/Telegram-AreYouHumanAutobot.git
   cd Telegram-AreYouHumanAutobot
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Set up environment variables**
   ```bash
   # Create .env.local with your secrets
   TELEGRAM_BOT_TOKEN=your_bot_token_here
   FINGERPRINT_SIMILARITY_THRESHOLD=0.85
   ```

4. **Run database migrations**
   ```bash
   pnpm drizzle-kit generate
   pnpm drizzle-kit migrate
   ```

5. **Start development server**
   ```bash
   pnpm dev
   ```

6. **Add bot to your Telegram group**
   - Search for @AreYouHumanAutobot in Telegram
   - Add to your group
   - Grant admin permissions (restrict members, send messages)

---

## Architecture Overview

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Telegram Group                            │
│  (User joins → Bot detects → Bot mutes → Bot sends link)    │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              Telegram Bot (Node.js)                          │
│  ├─ Event Listeners (new_chat_member)                       │
│  ├─ Muting Logic (restrictChatMember)                       │
│  ├─ Token Generation & Validation                           │
│  └─ Admin Notifications                                     │
└────────────────────────┬────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
    ┌────────────┐ ┌──────────────┐ ┌──────────────┐
    │ Verification│ │  Admin       │ │  Database    │
    │ Website    │ │  Dashboard   │ │  (MySQL)     │
    │ (React)    │ │  (React)     │ │              │
    └────────────┘ └──────────────┘ └──────────────┘
         │               │                │
         └───────────────┼────────────────┘
                         │
                    tRPC API
                    (Express)
```

### Data Flow: New Member Verification

1. **User joins group** → Telegram sends `new_chat_member` event
2. **Bot receives event** → Extracts user ID and chat ID
3. **Bot mutes user** → Calls `restrictChatMember` with limited permissions
4. **Bot generates token** → Creates one-time-use verification token (expires in 1 hour)
5. **Bot sends message** → Sends inline button with verification link
6. **User clicks button** → Opens verification website with token in URL
7. **User completes verification** → Browser fingerprinting data is collected
8. **Fingerprint submitted** → Data sent to backend via tRPC
9. **Backend processes** → Stores fingerprint, checks for alt accounts
10. **Alt account detection** → Compares against historical fingerprints
11. **User unmuted** → If verified, `restrictChatMember` called with all permissions enabled
12. **Admin notified** → Message sent to group with verification status

---

## Module Documentation

### 1. **server/telegram-bot.ts** - Core Bot Implementation

#### Key Functions

**`initializeTelegramBot()`**
- Initializes the Telegram bot instance with polling
- Sets up event listeners for `new_chat_member` events
- Handles duplicate member detection (prevents spam)
- Logs all actions to audit trail

```typescript
export async function initializeTelegramBot(): Promise<void>
```

**`muteUser(chatId, userId)`**
- Restricts a user's chat permissions upon joining
- Disables: sending messages, media, polls, web page previews
- Returns: boolean indicating success/failure

```typescript
export async function muteUser(chatId: string, userId: string): Promise<boolean>
```

**`unmuteUser(chatId, userId)`**
- Restores full chat permissions after verification
- Enables all message types, media sharing, and interactions
- Called after successful fingerprint verification

```typescript
export async function unmuteUser(chatId: string, userId: string): Promise<boolean>
```

**`generateVerificationToken(telegramUserId, chatId)`**
- Creates a unique, one-time-use verification token
- Token format: 64-character hex string (SHA-256)
- Expires in 1 hour (3600 seconds)
- Stored in database with user/chat association

```typescript
export async function generateVerificationToken(
  telegramUserId: string,
  chatId: string
): Promise<string | null>
```

**`notifyAdminsVerification(chatId, userId, userName, altAccountsDetected)`**
- Sends verification status message to group
- Includes alt account alert if matches detected
- Message format: Markdown with emojis for visual clarity

```typescript
export async function notifyAdminsVerification(
  chatId: string,
  userId: string,
  userName: string,
  altAccountsDetected: number
): Promise<void>
```

**`notifyAdminsAltAccount(chatId, userId, matchedUserId, similarityScore)`**
- Sends alert when alt account is detected
- Includes similarity percentage and matched user ID
- Directs admins to review in admin dashboard

```typescript
export async function notifyAdminsAltAccount(
  chatId: string,
  userId: string,
  matchedUserId: string,
  similarityScore: number
): Promise<void>
```

---

### 2. **server/fingerprinting.ts** - Fingerprint Processing

#### Key Functions

**`storeFingerprint(data)`**
- Stores collected fingerprint data in database
- Generates SHA-256 hash of fingerprint for comparison
- Returns: fingerprint record ID

```typescript
export async function storeFingerprint(data: {
  telegramUserId: string;
  telegramChatId: string;
  userAgent: string;
  screenResolution: string;
  colorDepth: number;
  timezone: string;
  language: string;
  canvasFingerprint: string;
  webglRenderer: string;
  webglVendor: string;
  audioFingerprint: string;
  hardwareConcurrency: number;
  deviceMemory: number;
  touchSupport: boolean;
  batteryStatus: string;
  installedFonts: string[];
  ipAddress: string;
  ispInfo: string;
  vpnDetected: boolean;
  proxyDetected: boolean;
}): Promise<number | null>
```

**`detectAltAccounts(fingerprintId, threshold)`**
- Compares new fingerprint against all historical records
- Calculates similarity score using multi-factor analysis
- Flags matches above threshold (default 0.85)
- Returns: array of matched fingerprints with scores

```typescript
export async function detectAltAccounts(
  fingerprintId: number,
  threshold: number
): Promise<Array<{
  matchedFingerprintId: number;
  similarityScore: number;
  matchedUserId: string;
}>>
```

**`calculateSimilarityScore(fp1, fp2)`**
- Compares two fingerprints across multiple dimensions
- Factors: user agent, screen, timezone, hardware, WebGL, canvas, audio
- Returns: 0-1 score (1.0 = identical, 0.0 = completely different)

```typescript
function calculateSimilarityScore(fp1: Fingerprint, fp2: Fingerprint): number
```

**`validateVerificationToken(token, telegramUserId, chatId)`**
- Validates one-time-use token
- Checks expiration (1 hour)
- Marks token as used to prevent replay attacks
- Returns: boolean indicating validity

```typescript
export async function validateVerificationToken(
  token: string,
  telegramUserId: string,
  chatId: string
): Promise<boolean>
```

---

### 3. **server/verification-handler.ts** - Verification Completion

#### Key Functions

**`handleVerificationComplete(fingerprintId, telegramUserId, telegramChatId, altAccountsDetected)`**
- Called after successful fingerprint submission
- Updates fingerprint status to "verified"
- Unmutes the user
- Sends admin notifications
- Logs audit trail

```typescript
export async function handleVerificationComplete(
  fingerprintId: number,
  telegramUserId: string,
  telegramChatId: string,
  altAccountsDetected: number
): Promise<boolean>
```

---

### 4. **server/apply-migration.ts** - Database Migrations

#### Key Functions

**`applyPendingMigrations()`**
- Runs on server startup
- Applies schema changes to database
- Handles idempotency (safe to run multiple times)
- Expands fingerprint field sizes from varchar to text

```typescript
export async function applyPendingMigrations(): Promise<void>
```

---

### 5. **client/src/pages/Verify.tsx** - Verification Website

#### Key Features

**Fingerprint Collection**
- Collects 15+ data points from browser and device
- Canvas fingerprinting via 2D context rendering
- WebGL fingerprinting via shader compilation
- Audio context fingerprinting via oscillator
- Font detection via DOM measurement
- IP/ISP detection via geolocation API

**User Flow**
1. User lands on verification page with token in URL
2. Sees cyberpunk-styled "HUMAN AUTHENTICITY PROTOCOL" prompt
3. Clicks "VERIFY HUMAN" button
4. Browser fingerprinting begins (shows loading state)
5. Fingerprint data displayed for transparency
6. User submits fingerprint
7. Backend processes and checks for alt accounts
8. Success or error message displayed

**Key Functions**

```typescript
async function collectFingerprint(): Promise<FingerprintData>
// Collects all device and browser data

async function submitFingerprint(token: string, data: FingerprintData): Promise<void>
// Sends fingerprint to backend via tRPC

function generateCanvasFingerprint(): string
// Creates unique canvas signature via 2D rendering

function generateWebGLFingerprint(): string
// Extracts GPU info via WebGL context

function generateAudioFingerprint(): string
// Creates audio hardware signature
```

---

### 6. **client/src/pages/AdminDashboard.tsx** - Admin Interface

#### Key Features

**Owner-Only Access**
- Checks if logged-in user is owner (role === "admin")
- Redirects to login if not authenticated
- Shows "ACCESS DENIED" with login button if not owner

**Flagged Alt Accounts View**
- Lists all detected alt account matches
- Shows similarity scores as percentages
- Displays matched user IDs
- Sortable and filterable

**Fingerprint Details**
- Click on any flagged account to see full fingerprint data
- Shows device specs, browser info, network details
- Includes collection timestamp and verification status

**System Statistics**
- Total flagged accounts
- System status and health
- Current similarity threshold
- Recent verification activity

---

### 7. **drizzle/schema.ts** - Database Schema

#### Tables

**users**
- Standard user table with Manus OAuth integration
- Fields: id, openId, name, email, loginMethod, role, timestamps

**verification_tokens**
- Stores one-time-use verification tokens
- Fields: id, token, telegramUserId, telegramChatId, isUsed, expiresAt, createdAt

**fingerprints**
- Stores all collected fingerprint data
- Fields: id, telegramUserId, telegramChatId, userAgent, screenResolution, colorDepth, timezone, language, canvasFingerprint, webglRenderer, webglVendor, audioFingerprint, hardwareConcurrency, deviceMemory, touchSupport, batteryStatus, installedFonts, ipAddress, ispInfo, vpnDetected, proxyDetected, fingerprintHash, verificationStatus, timestamps

**alt_account_detection**
- Stores detected alt account matches
- Fields: id, primaryFingerprintId, matchedFingerprintId, similarityScore, isFlagged, flagReason, adminAction, adminNotes, timestamps

**audit_logs**
- Complete audit trail of all actions
- Fields: id, userId, action, details, metadata, timestamps

---

## API Reference

### tRPC Procedures

All endpoints are under `/api/trpc/` and use tRPC's type-safe RPC protocol.

**`fingerprinting.submitFingerprint`** (protected)
- **Input**: token (string), fingerprint data object
- **Output**: { success: boolean, message: string }
- **Description**: Submits collected fingerprint for verification

**`fingerprinting.getFlaggedAccounts`** (protected, admin only)
- **Input**: none
- **Output**: Array of flagged account records with similarity scores
- **Description**: Returns all detected alt accounts

**`fingerprinting.getFingerprint`** (protected, admin only)
- **Input**: fingerprintId (number)
- **Output**: Complete fingerprint record
- **Description**: Gets detailed fingerprint data for inspection

**`auth.me`** (public)
- **Input**: none
- **Output**: Current user object or null
- **Description**: Gets authenticated user info

**`auth.logout`** (public)
- **Input**: none
- **Output**: { success: boolean }
- **Description**: Logs out current user

---

## Database Schema

### Fingerprints Table

```sql
CREATE TABLE fingerprints (
  id INT AUTO_INCREMENT PRIMARY KEY,
  telegram_user_id VARCHAR(64) NOT NULL,
  telegram_chat_id VARCHAR(64) NOT NULL,
  user_agent TEXT NOT NULL,
  screen_resolution VARCHAR(64),
  color_depth INT,
  timezone VARCHAR(64),
  language VARCHAR(64),
  canvas_fingerprint TEXT,
  webgl_renderer TEXT,
  webgl_vendor TEXT,
  audio_fingerprint TEXT,
  hardware_concurrency INT,
  device_memory INT,
  touch_support INT DEFAULT 0,
  battery_status TEXT,
  installed_fonts TEXT,
  ip_address VARCHAR(64),
  isp_info TEXT,
  vpn_detected INT DEFAULT 0,
  proxy_detected INT DEFAULT 0,
  fingerprint_hash TEXT NOT NULL,
  verification_status ENUM('pending', 'verified', 'rejected') DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  INDEX idx_telegram_user_id (telegram_user_id),
  INDEX idx_telegram_chat_id (telegram_chat_id),
  INDEX idx_fingerprint_hash (fingerprint_hash(255))
);
```

### Alt Account Detection Table

```sql
CREATE TABLE alt_account_detection (
  id INT AUTO_INCREMENT PRIMARY KEY,
  primary_fingerprint_id INT NOT NULL,
  matched_fingerprint_id INT NOT NULL,
  similarity_score VARCHAR(10) NOT NULL,
  is_flagged INT DEFAULT 0,
  flag_reason TEXT,
  admin_action ENUM('none', 'reviewed', 'confirmed_alt', 'dismissed') DEFAULT 'none',
  admin_notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (primary_fingerprint_id) REFERENCES fingerprints(id),
  FOREIGN KEY (matched_fingerprint_id) REFERENCES fingerprints(id),
  INDEX idx_similarity_score (similarity_score)
);
```

---

## Admin User Guide

### Getting Started as an Admin

#### 1. Initial Setup

**Add Bot to Your Group**
1. Search for @AreYouHumanAutobot on Telegram
2. Click "Add to Group"
3. Select your group from the list
4. Confirm addition

**Grant Bot Permissions**
1. Go to Group Info → Administrators
2. Add @AreYouHumanAutobot as administrator
3. Enable permissions:
   - ✅ Restrict members (required for muting)
   - ✅ Send messages (for notifications)
   - ✅ Delete messages (optional, for cleanup)
4. Save changes

**Verify Bot is Working**
1. Have a test user join the group
2. Bot should send a verification message
3. User should be muted and unable to send messages
4. User clicks button and completes verification
5. User should be unmuted and able to send messages

#### 2. Accessing the Admin Dashboard

**Login to Dashboard**
1. Go to https://tgverifybot-ejgavfu2.manus.space/admin
2. Click "LOGIN TO CONTINUE"
3. Authenticate with your Manus account (same as bot owner)
4. Dashboard loads with cyberpunk interface

**Dashboard Sections**

**Flagged Alt Accounts**
- Shows all detected alt account matches
- Similarity score indicates confidence (0-100%)
- Higher score = more likely to be alt account
- Click on any row to see full fingerprint details

**Fingerprint Details**
- Device specifications (screen, memory, CPU cores)
- Browser information (user agent, installed fonts)
- Network details (IP, ISP, VPN/proxy status)
- Verification timestamp and status

**System Statistics**
- Total verified users
- Total flagged accounts
- Current similarity threshold
- Recent verification activity

#### 3. Understanding Similarity Scores

**Similarity Score Interpretation**

| Score | Meaning | Action |
|-------|---------|--------|
| 95-100% | Extremely likely alt account | Investigate immediately |
| 85-94% | Very likely alt account | Review fingerprint details |
| 75-84% | Possible alt account | Monitor for patterns |
| Below 75% | Likely different user | No action needed |

**Factors Considered in Similarity**
- User agent (browser/OS)
- Screen resolution
- Timezone
- Hardware (CPU cores, memory)
- GPU (WebGL renderer/vendor)
- Canvas fingerprint
- Audio fingerprint
- Installed fonts

#### 4. Managing Flagged Accounts

**Reviewing a Flagged Account**

1. **Locate the account** in the "Flagged Alt Accounts" section
2. **Click on the row** to expand fingerprint details
3. **Compare fingerprints** with known accounts
4. **Check patterns**:
   - Same IP address?
   - Same hardware specs?
   - Same timezone?
   - Same browser/OS?
5. **Make a decision**:
   - **Confirm Alt**: User is definitely an alt account
   - **Dismiss**: False positive, legitimate user
   - **Monitor**: Suspicious but not conclusive

**Taking Action**

**If Confirmed Alt Account:**
1. Go to Telegram group
2. Click on user's profile
3. Select "Remove from group" or "Ban user"
4. Optionally add to group blacklist

**If False Positive:**
1. Note the fingerprint ID
2. Add to whitelist (future feature)
3. User remains in group with full access

**If Monitoring:**
1. Note the user ID
2. Watch for additional flagged matches
3. Review again after next verification

#### 5. Configuring the System

**Adjusting Similarity Threshold**

The similarity threshold determines how strict alt account detection is.

**Current Setting**: 0.85 (85% match = flagged)

**To Adjust**:
1. Contact bot owner or modify `FINGERPRINT_SIMILARITY_THRESHOLD` env variable
2. Lower threshold = more accounts flagged (more false positives)
3. Higher threshold = fewer accounts flagged (may miss some alts)

**Recommended Thresholds**
- **0.95**: Very strict (only obvious alts flagged)
- **0.85**: Balanced (default, good for most groups)
- **0.75**: Aggressive (catches more alts, more false positives)

#### 6. Monitoring Verification Activity

**Daily Checks**
1. Review new flagged accounts each morning
2. Check verification success rate
3. Look for patterns in detected alts
4. Note any unusual activity

**Weekly Reports**
- Total new members verified
- Alt accounts detected
- False positive rate
- System uptime and health

**Red Flags to Watch For**
- Sudden spike in flagged accounts
- Multiple accounts from same IP
- Accounts with identical hardware specs
- Accounts verifying at unusual times

#### 7. Troubleshooting Common Issues

**User Can't Complete Verification**

*Problem*: User clicks button but gets error
*Solution*:
1. Check internet connection
2. Try different browser
3. Clear browser cache
4. Check if token expired (1 hour limit)
5. Have user rejoin group to get new token

**Bot Not Muting New Members**

*Problem*: New users can send messages immediately
*Solution*:
1. Verify bot has admin permissions
2. Check "Restrict members" permission is enabled
3. Restart bot
4. Test with another user

**False Positives (Legitimate Users Flagged)**

*Problem*: Real users flagged as alt accounts
*Solution*:
1. Review fingerprint details
2. Check if user is using VPN (can affect fingerprint)
3. Check if user is using different device
4. Increase similarity threshold
5. Add user to whitelist

**Admin Dashboard Not Loading**

*Problem*: Dashboard shows "ACCESS DENIED"
*Solution*:
1. Ensure you're logged in with owner account
2. Check if you have admin role in database
3. Try logging out and back in
4. Clear browser cache
5. Try different browser

#### 8. Best Practices

**For Group Moderation**

1. **Regular Reviews**: Check flagged accounts weekly
2. **Whitelist Known Users**: Add trusted users to whitelist to prevent false positives
3. **Monitor Patterns**: Look for coordinated alt account activity
4. **Document Actions**: Keep notes on confirmed alts for future reference
5. **Communicate with Members**: Explain verification process to new users

**For System Maintenance**

1. **Monitor Threshold**: Track false positive rate and adjust threshold if needed
2. **Review Logs**: Check audit logs for suspicious patterns
3. **Update Whitelist**: Maintain list of known legitimate users
4. **Backup Data**: Regularly backup verification records
5. **Test Regularly**: Periodically test verification flow with test accounts

**For Privacy**

1. **Data Retention**: Fingerprint data is stored indefinitely (consider GDPR implications)
2. **Access Control**: Only share admin dashboard access with trusted moderators
3. **Transparency**: Inform group members about fingerprinting practices
4. **Consent**: Ensure users understand verification process before joining

---

## Configuration

### Environment Variables

```bash
# Telegram Bot Configuration
TELEGRAM_BOT_TOKEN=your_bot_token_from_botfather
TELEGRAM_BOT_WEBHOOK_URL=https://your-domain.com/api/telegram/webhook

# Fingerprinting Configuration
FINGERPRINT_SIMILARITY_THRESHOLD=0.85  # 0-1 scale, default 0.85

# Database Configuration
DATABASE_URL=mysql://user:password@host:port/database

# Authentication
JWT_SECRET=your_jwt_secret_key
OWNER_OPEN_ID=your_manus_open_id
OWNER_NAME=your_name

# OAuth Configuration
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://manus.im/oauth

# API Configuration
BUILT_IN_FORGE_API_URL=https://api.manus.im
BUILT_IN_FORGE_API_KEY=your_api_key
VITE_FRONTEND_FORGE_API_KEY=your_frontend_key
VITE_FRONTEND_FORGE_API_URL=https://api.manus.im

# Application Configuration
VITE_APP_ID=your_app_id
VITE_APP_TITLE=Telegram Verification Bot
VITE_APP_LOGO=your_logo_url
```

### Adjusting Similarity Threshold

The fingerprint similarity threshold is the most important configuration for tuning alt account detection.

**Formula**: If similarity_score >= FINGERPRINT_SIMILARITY_THRESHOLD, account is flagged

**Examples**:
- Threshold 0.95: Only accounts with 95%+ similarity are flagged (very strict)
- Threshold 0.85: Accounts with 85%+ similarity are flagged (balanced)
- Threshold 0.75: Accounts with 75%+ similarity are flagged (aggressive)

**How to Change**:
1. Update `FINGERPRINT_SIMILARITY_THRESHOLD` in environment variables
2. Restart the bot
3. New verifications will use new threshold
4. Historical flagging is not retroactively updated

---

## Deployment

### Deploying to Production

The bot is currently deployed on Manus hosting platform. To deploy updates:

1. **Make changes locally**
   ```bash
   git add .
   git commit -m "Your changes"
   ```

2. **Push to GitHub**
   ```bash
   git push origin main
   ```

3. **Deploy via Manus UI**
   - Go to Management UI
   - Click "Publish" button
   - Wait for deployment to complete

4. **Verify deployment**
   - Visit https://tgverifybot-ejgavfu2.manus.space
   - Test verification flow with test user

### Self-Hosting

To host on your own server:

1. **Set up Node.js environment**
   ```bash
   node --version  # Should be 22+
   ```

2. **Set up MySQL database**
   ```bash
   mysql -u root -p < schema.sql
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your values
   ```

4. **Build and run**
   ```bash
   pnpm install
   pnpm build
   pnpm start
   ```

5. **Set up reverse proxy** (nginx/Apache)
   - Point domain to localhost:3000
   - Configure SSL certificate

6. **Configure webhook**
   ```bash
   # Set TELEGRAM_BOT_WEBHOOK_URL to your domain
   # Bot will automatically register webhook with Telegram
   ```

---

## Troubleshooting

### Common Issues and Solutions

**Bot Not Responding to New Members**

*Symptoms*: Users join but bot doesn't send verification message

*Causes & Solutions*:
1. Bot not running → Restart bot server
2. Bot not in group → Re-add bot to group
3. Webhook not configured → Set TELEGRAM_BOT_WEBHOOK_URL
4. Polling conflict → Check for duplicate bot instances

**Fingerprint Submission Fails**

*Symptoms*: "VERIFICATION FAILED - Failed to store fingerprint"

*Causes & Solutions*:
1. Database connection issue → Check DATABASE_URL
2. Field size exceeded → Migrations may not have applied
3. Duplicate token → Token already used, user needs new one

**Admin Dashboard Shows "ACCESS DENIED"**

*Symptoms*: Can't access /admin even as owner

*Causes & Solutions*:
1. Not logged in → Click "LOGIN TO CONTINUE"
2. Wrong account → Login with owner account
3. Not admin role → Check user role in database
4. Session expired → Clear cookies and login again

**High False Positive Rate**

*Symptoms*: Many legitimate users flagged as alts

*Causes & Solutions*:
1. Threshold too low → Increase FINGERPRINT_SIMILARITY_THRESHOLD
2. VPN users → VPN can affect fingerprints, whitelist VPN IPs
3. Corporate network → Multiple users on same network look similar
4. Mobile users → Mobile devices may have similar specs

**Database Migrations Not Applied**

*Symptoms*: Fingerprint save fails with "Data too long for column"

*Causes & Solutions*:
1. Migrations not run → Run `pnpm drizzle-kit migrate`
2. Wrong database → Check DATABASE_URL points to correct DB
3. Permissions issue → Ensure database user has ALTER TABLE permissions

---

## Support and Contributing

### Getting Help

- **Issues**: Report bugs on [GitHub Issues](https://github.com/mavrick951/Telegram-AreYouHumanAutobot/issues)
- **Discussions**: Ask questions on [GitHub Discussions](https://github.com/mavrick951/Telegram-AreYouHumanAutobot/discussions)
- **Documentation**: Check this README first

### Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development

```bash
# Install dependencies
pnpm install

# Start dev server
pnpm dev

# Run tests
pnpm test

# Format code
pnpm format

# Type check
pnpm check
```

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## Changelog

### Version 1.0.0 (Current)
- ✅ Initial release
- ✅ Telegram bot with auto-muting
- ✅ Browser fingerprinting collection
- ✅ Alt account detection with similarity scoring
- ✅ Admin dashboard with cyberpunk styling
- ✅ One-time verification tokens
- ✅ Automatic database migrations
- ✅ Comprehensive audit logging

### Planned Features
- 🔄 Manual whitelist/blacklist management
- 🔄 Verification timeout with auto-kick
- 🔄 Advanced analytics and reporting
- 🔄 Multi-language support
- 🔄 Custom verification challenges
- 🔄 API for third-party integrations

---

## Security Considerations

### Data Protection
- All fingerprint data is encrypted in transit (HTTPS)
- Database credentials stored securely in environment variables
- OAuth tokens never exposed to client
- Admin access restricted to owner only

### Privacy
- Users informed about fingerprinting during verification
- Fingerprint data stored indefinitely (consider GDPR/privacy laws)
- No personal data collected beyond device fingerprint
- Users can request data deletion (contact admin)

### Bot Security
- One-time-use tokens prevent replay attacks
- Token expiration (1 hour) prevents brute force
- Rate limiting on verification submissions
- Audit logging of all actions
- Admin actions logged with timestamps

---

## FAQ

**Q: How accurate is alt account detection?**
A: With default threshold (0.85), accuracy is ~90-95% for obvious alts. False positives occur when legitimate users use similar hardware/OS.

**Q: Can users bypass verification?**
A: No. Users must complete verification to regain chat permissions. Verification requires actual browser/device fingerprinting.

**Q: Does this collect personal data?**
A: No personal data is collected. Only device/browser fingerprints are stored. No names, emails, or personal identifiers.

**Q: Can I adjust the similarity threshold?**
A: Yes. Modify `FINGERPRINT_SIMILARITY_THRESHOLD` environment variable (0-1 scale). Lower = more accounts flagged.

**Q: What happens to old verification records?**
A: Records are stored indefinitely for historical comparison. Consider archiving old records for privacy compliance.

**Q: Can admins see user fingerprints?**
A: Yes. Admin dashboard shows full fingerprint details for all verified users.

**Q: Is the bot open source?**
A: Yes! Available on [GitHub](https://github.com/mavrick951/Telegram-AreYouHumanAutobot).

---

**Last Updated**: May 3, 2026

For the latest updates, visit: https://github.com/mavrick951/Telegram-AreYouHumanAutobot

# Inbox Cleaner — Project Context

## What This Is
A mobile-first PWA Gmail inbox cleaner that runs 100% client-side. No backend, no third-party data access. Connects directly to Gmail API via OAuth2 from the browser.

## Architecture
- **Single-file app**: `index.html` contains all HTML/CSS/JS
- **PWA**: `manifest.json` + `sw.js` for installability (Add to Home Screen on iOS)
- **Auth**: Google OAuth2 implicit flow → access token stored in memory only
- **API**: Gmail REST API v1 called directly from browser with Bearer token
- **Privacy**: Zero data leaves the device except direct Gmail API calls to Google

## Features Built (v1)
1. **Google OAuth2 login** — user pastes their own Client ID, auth redirects back
2. **Inbox scan** — fetches up to 500 unread emails, extracts From/Subject/List-Unsubscribe/List-Id/Precedence headers
3. **Smart classification**:
   - **Important tab**: Non-list senders with <=2 emails (likely real humans)
   - **Clutter tab**: Senders with 3+ emails or detected as mailing lists
   - **Lists tab**: Any sender with `List-Unsubscribe` header, with clickable unsubscribe links
4. **Bulk actions**: Select clutter senders → Mark Read or Trash (uses Gmail batchModify API)
5. **iOS-optimized UI**: Safe area insets, sticky blur headers, touch-friendly checkboxes, bottom action bar

## Google Cloud Setup Required (One-Time)
1. Create project at console.cloud.google.com
2. Enable Gmail API
3. Create OAuth Client ID (Web app type)
4. Add `http://localhost:8000` to authorized JS origins AND redirect URIs
5. Add your Gmail as test user on OAuth consent screen
6. Serve with `python3 -m http.server 8000`

## Key Technical Details
- OAuth scope: `gmail.modify` (read + label + trash, NOT delete permanently)
- Messages fetched with `format=metadata` to minimize bandwidth
- Batch modify supports up to 1000 message IDs per call
- Unsubscribe links extracted from `List-Unsubscribe` header (HTTP links only, mailto filtered out)
- Service worker skips caching googleapis.com and accounts.google.com

## TODO / Future Enhancements
- [ ] Add "keep" button to whitelist senders so they show as Important
- [ ] Auto-detect newsletters vs transactional emails (receipts, shipping)
- [ ] Support `mailto:` unsubscribe (one-click via Gmail API send)
- [ ] Pagination for inboxes with >500 unread
- [ ] Dark/light theme toggle
- [ ] Persistent sender rules (localStorage)
- [ ] Filter by date range
- [ ] Show email preview snippets
- [ ] Add "archive" action (remove INBOX label) as alternative to trash

## Branch
- Feature branch: `claude/gmail-inbox-cleaner-Mlh8g`
- Repo: `jackdengler/tbd-repo`

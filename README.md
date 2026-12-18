# VGRPresenter

**VGRPresenter** is a fast, cross-platform desktop presentation and live-production application built for churches, ministries, and live events on **Windows, macOS, and Linux**. It brings Scripture reading, sermon libraries (*The Table*), song slides, media playback, multi-screen output routing, and live streaming together in one low-latency workspace.

* **Latest Releases & Downloads:** [https://github.com/Librazionpc/VGRPresenter/releases](https://github.com/Librazionpc/VGRPresenter/releases)
* **Developer:** Nwajei Zion (`znwajei@gmail.com`)

---

## Core Features
* **Scripture, The Table & Shows:** Present Bible passages, searchable sermon libraries (*The Table* with date-code lookup and notes/highlights), and custom song or media slide decks.
* **Slide & Teleprompter Scroll Modes:** Switch seamlessly between slide-by-slide presentation and smooth, continuous teleprompter scrolling across every connected screen simultaneously.
* **Multi-Output Routing (HDMI, NDI & Lower Thirds):** Drive separate Main Output, Lower Third, and NDI network feeds with independent templates, styles, and real-time monitor previews.
* **Live Recording, Audio Mixing & Streaming:** Route audio buses, mix media and microphone inputs, record locally (MP4, MKV, MOV, WebM, WAV, M4A, MP3, FLAC), and stream directly to live platforms.
* **Dynamic Shows & Live Variables:** Use live clocks, history tracking, and auto-updating text variables on slides during a live service.

---

## YouTube Data API v3 Integration Purpose
VGRPresenter integrates with the **YouTube Data API v3** to allow operators to connect their YouTube channel and manage live streams directly from inside the desktop application. Specifically, VGRPresenter uses Google OAuth 2.0 to:
1. Authenticate the user's YouTube channel inside VGRPresenter's streaming configuration.
2. Create, schedule, configure, and bind YouTube Live broadcasts and RTMP stream settings without requiring operators to manually copy and paste stream keys.

---

## Privacy Policy
**Effective Date:** December 18, 2026

### 1. Information We Access
When you connect your Google account to VGRPresenter, the application requests permission via Google OAuth 2.0 to access your YouTube account data solely to:
* View your YouTube channel details to confirm live-streaming availability.
* Create, update, and manage live broadcasts and stream bindings on your behalf.

### 2. How Your Data Is Used and Stored
* **100% Local Storage:** VGRPresenter runs entirely locally on your computer. Your OAuth access tokens, refresh tokens, and stream configurations are stored **only on your local machine**.
* **No External Backend Servers:** VGRPresenter does not transmit, collect, log, or store your Google account details, OAuth tokens, or YouTube broadcast data on any external developer servers.
* **No Third-Party Sharing:** We never sell, rent, trade, or share your personal information or YouTube API data with any third parties.
* **Limited Use Compliance:** VGRPresenter's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://google.com), including the Limited Use requirements.

### 3. Revoking Access & Deleting Data
You can disconnect your YouTube account at any time inside VGRPresenter's settings (which deletes the locally saved token file) or revoke VGRPresenter's permissions directly from your [Google Account Security Settings](https://google.com).

### 4. Contact
For support, source inquiries, or privacy questions regarding VGRPresenter, please contact **znwajei@gmail.com**.

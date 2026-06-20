# Development Guide - AR Photo-to-Video

This guide covers local development, debugging, testing, and common issues.

---

## 🛠️ Local Development Setup

### Prerequisites
- Modern browser (Chrome 60+, Safari 12+, Firefox 55+)
- Node.js 14+ (optional, for local server)
- Text editor (VSCode recommended)

### Getting Started

**Option A: Using Python (built-in on Mac/Linux)**
```bash
cd ar-photo-to-video
python -m http.server 8000
# Then open: http://localhost:8000
```

**Option B: Using Node.js**
```bash
npm install
npm start
# Then open: http://localhost:8000
```

**Option C: VS Code Live Server**
- Install "Live Server" extension
- Right-click index.html → "Open with Live Server"
- Opens at http://localhost:5500

---

## 🐛 Debugging Guide

### Enable Console Logs

Open DevTools (`F12` or `Cmd+Option+I`):

**Console Tab** shows:
- ✓ App initialization logs
- ✓ File upload progress
- ✓ MindAR compilation status
- ✓ Session storage status
- ✗ Errors (red)

**Key logs to watch:**
```
✓ Database initialized
✓ App initialized
(user uploads photo)
✓ Photo validation: Ready to compile
(user clicks Generate)
🔧 Compiling image with MindAR...
✓ Target compiled, size: 250000 bytes
💾 Storing session data...
✓ AR Experience generated! Session ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### Inspect IndexedDB

**In DevTools:**
1. Go to **Application** tab
2. Left sidebar → **IndexedDB**
3. Expand "ARPhotoVideo" database
4. Click "sessions" object store
5. See all stored sessions with timestamps

**Each session contains:**
- sessionId (primary key)
- photoFile (Blob)
- videoFile (Blob)
- photoName, videoName (metadata)
- createdAt, expiresAt (timestamps)

**To clear IndexedDB:**
```javascript
// Paste in Console tab
const db = new ARDatabase();
await db.init();
// Clear single session
await db.db.transaction(['sessions'], 'readwrite')
  .objectStore('sessions')
  .delete('xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx');
// Clear all sessions
await db.db.transaction(['sessions'], 'readwrite')
  .objectStore('sessions')
  .clear();
```

### Monitor Network Activity

**Application Tab → Network:**
- No API calls should appear (everything is client-side)
- See CDN loads for MindAR, A-Frame, QR library
- Monitor IndexedDB transactions

### Test MindAR Compilation

**In Console:**
```javascript
// Check if MindAR is loaded
console.log(window.MindARImageTarget); // Should not be undefined

// Manually compile a test image
fetch('some-test-image.jpg')
  .then(r => r.blob())
  .then(blob => new FileReader().readAsArrayBuffer(blob))
  .then(arrayBuffer => {
    return window.MindARImageTarget.Compiler.compile({
      imageBuffer: arrayBuffer
    });
  })
  .then(targetData => {
    console.log('✓ Compilation successful!');
    console.log('Target size:', targetData.length, 'bytes');
  })
  .catch(err => console.error('❌ Compilation failed:', err));
```

---

## 📱 Mobile Testing

### Test on Real Phone (Local Network)

```bash
# Get your computer's IP
# macOS/Linux: ifconfig | grep inet
# Windows: ipconfig | findstr IPv4

# Start server on all interfaces
python -m http.server 8000 --bind 0.0.0.0

# On phone (same WiFi):
# Open: http://YOUR_IP_ADDRESS:8000
```

### Remote Testing via Vercel Preview

```bash
# Deploy a preview link
vercel

# You get a temporary URL
# Share with testers for feedback
```

### Android Testing

1. Enable USB Debugging on phone
2. Connect via USB
3. In Chrome: `chrome://inspect`
4. Click "Inspect" on device preview
5. Opens DevTools remotely

### iOS Testing

1. Connect iPhone via USB
2. Open Safari on iPhone
3. In Mac Safari: Develop → [iPhone] → [page]
4. Opens remote inspector

---

## 🧪 Testing Scenarios

### Test Case 1: Basic Upload → AR

**Steps:**
1. Open index.html
2. Upload a detailed photo (e.g., magazine cover, printed art)
3. Upload a video (mp4 or webm)
4. Click "Generate AR Experience"
5. See QR code generated
6. Copy link
7. Open link on another device
8. Point camera at original photo
9. Video should play

**Expected:**
- ✓ QR code appears
- ✓ Link contains session ID
- ✓ AR viewer loads
- ✓ Status changes: "searching..." → "found!" 
- ✓ Video plays when photo detected

---

### Test Case 2: Low-Detail Photo Warning

**Setup:**
- Use a blank/solid-color image
- Upload it

**Expected:**
- ⚠️ Validation warning appears:
  - "This photo has low detail. Choose one with more texture/contrast for better tracking."

**Check Code:** In `app.js`, see `FileValidator.estimateImageSimplicity()`

---

### Test Case 3: Video Pause/Resume

**Steps:**
1. Start AR viewer
2. Point at target photo → video plays
3. Move camera away → video pauses
4. Point back at photo → video resumes
5. Repeat 3-4 times

**Expected:**
- ✓ Video pauses (not stops) when target lost
- ✓ Video resumes from where it paused
- ✓ No delays or stuttering

**Check Code:** In `ar-viewer.js`, see `ARScene.setupEventListeners()`

---

### Test Case 4: Browser Compatibility

Test on:
- [ ] Chrome (Desktop + Android)
- [ ] Safari (Desktop + iOS)
- [ ] Firefox
- [ ] Edge

**Known issues:**
- ❌ IE 11: No WebGL support (incompatible)
- ⚠️ Safari: May require user gesture to play video

---

### Test Case 5: File Size Limits

**Photo Tests:**
- [ ] 500 KB photo → ✓ Works
- [ ] 5 MB photo → ✓ Works (max)
- [ ] 10 MB photo → ✗ Rejected

**Video Tests:**
- [ ] 10 MB video (30 sec) → ✓ Works
- [ ] 50 MB video (2 min) → ✓ Works (max)
- [ ] 100 MB video → ✗ Rejected

---

## 🔧 Common Development Issues

### Issue: "MindAR is undefined"

**Cause:** CDN not loaded

**Fix:** 
```html
<!-- In ar-viewer.html, check script tag is present -->
<script src="https://cdn.jsdelivr.net/npm/mind-ar@1.0.6/dist/mindar-image.prod.js"></script>
```

**Debug:**
```javascript
// In Console
console.log(window.MindARImageTarget);
// Should output object with .Compiler property
```

---

### Issue: "Camera not working"

**Possible causes:**
1. Not HTTPS (required for camera access)
2. Browser permission denied
3. Camera already in use (another app/tab)

**Fixes:**
1. Use localhost:8000 (OK for local testing)
2. Check browser permissions:
   - Chrome: Settings → Privacy → Camera
   - Safari: System Prefs → Security → Camera
3. Close other apps using camera

---

### Issue: "Video won't autoplay"

**Cause:** Browser autoplay restrictions (video must be muted)

**Status:** Already fixed in code:
```javascript
// In VideoManager.setupVideo()
videoEl.muted = true; // Required for autoplay
```

**If still not playing:**
```javascript
// In ar-viewer.js Console:
ARViewerState.videoElement.play()
  .then(() => console.log('✓ Playing'))
  .catch(err => console.error('❌ Play failed:', err));
```

---

### Issue: "Session not found"

**Causes:**
1. IndexedDB cleared (browser storage reset)
2. Link from different browser/device
3. Session expired (7 days old)

**Debug:**
```javascript
// Check if session exists:
const db = new ARDatabase();
await db.init();
const session = await db.getSession('SESSION_ID_HERE');
console.log('Session:', session);
```

---

### Issue: "A-Frame scene is black/not loading"

**Causes:**
1. WebGL not supported
2. A-Frame library not loaded
3. Scene initialization timeout

**Debug:**
```javascript
// In Console
console.log('WebGL:', !!document.getElementById('ar-scene').renderer);
console.log('A-Frame:', !!window.AFRAME);
console.log('Scenes:', AFRAME.scenes.length);
```

---

## 🎯 Performance Optimization

### Profiling with DevTools

**Performance Tab:**
1. Click record
2. Perform action (upload, generate, scan)
3. Stop recording
4. Analyze flame chart

**Look for:**
- Long MindAR compilation (2-5s normal)
- Long IndexedDB operations (should be <100ms)
- Frame drops during AR tracking (watch FPS)

### Bottleneck Fixes

**Slow photo validation:**
- Reduce image sample size in `FileValidator.estimateImageSimplicity()`
- Change canvas from 200x200 to 100x100

**Slow video playback:**
- Use lower resolution video
- Use H.264 codec (better compression)
- Reduce video frame rate (24fps instead of 30fps)

**Slow AR tracking:**
- Simplify A-Frame scene (remove extra entities)
- Use smaller texture sizes
- Reduce target image complexity

---

## 📊 Metrics to Track

**During development, monitor:**

| Metric | Target | How to Measure |
|--------|--------|-----------------|
| MindAR compilation | < 5 sec | Console logs + DevTools timer |
| Session storage | < 100 ms | IndexedDB DevTools time |
| Target detection | < 200 ms | AR startup time |
| AR FPS | 20-30 | DevTools Performance graph |
| QR generation | < 100 ms | DevTools timing |
| File upload | Instant | HTML5 FileReader |

---

## 🚀 Before Deploying to Production

Checklist:

- [ ] Test on 3+ real phones
- [ ] Clear IndexedDB between tests
- [ ] Check all console errors are gone
- [ ] Verify HTTPS will work (Vercel/Netlify)
- [ ] Test QR code scanning on real devices
- [ ] Check session expiry works (test old links)
- [ ] Monitor localStorage usage (<10 MB)
- [ ] Test with slow internet (DevTools throttle to 3G)

---

## 🆘 Getting Help

**For MindAR issues:**
- https://hiukim.github.io/mind-ar-js-doc/
- Check example: https://github.com/hiukim/mind-ar-js/tree/master/examples

**For A-Frame issues:**
- https://aframe.io/docs/
- https://github.com/aframevr/aframe

**For WebGL/Canvas issues:**
- https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API
- Khronos WebGL specs

---

## 📝 Code Comments

Key sections with detailed comments:

| File | Section | Why it matters |
|------|---------|-----------------|
| app.js | `MindARCompiler.compileImage()` | Browser-based compilation |
| app.js | `ARDatabase` class | Client-side file storage |
| ar-viewer.js | `ARScene.init()` | A-Frame + MindAR setup |
| ar-viewer.js | `setupEventListeners()` | Target detection events |
| ar-viewer.html | A-Frame tags | 3D scene structure |

Search for `INTEGRATION NOTE:` comments in code to understand key MindAR integration points.

---

**Happy debugging! 🎯**

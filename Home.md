## 1. Scope & Core Principles

* The system is a **single Node.js + TypeScript application**.
* One server is preferrably responsible for:

  * Serving the web application (frontend).
  * Receiving remote input events.
  * Injecting input on the host machine.
* There are **no separate backend and frontend services**.
* Intended for **LAN usage**.
* The web interface is delivered as a **Progressive Web App (PWA)**.

---

## 2. Constraints & Non-Negotiables

### Technical Constraints

* Node.js + TypeScript only.
* **No object-oriented programming**.
* Modular structure is required.
* Prefer existing libraries over large custom implementations.
* The application must rely **only on Node dependencies**.
* No system-level dependencies may be assumed to exist.
* The app must remain **cross-platform**.

### Development Workflow

* During development:

  * The entire workflow is **containerized end-to-end**.
  * No local dependencies are installed on the host system.

---

## 3. Server Lifecycle & Configuration

### 3.1 Startup Defaults

* Default bind IP: `0.0.0.0`
* Default port: `3000` (Serves both HTTP and WebSocket via Upgrade)

### 3.2 Persistent Configuration

* IP and port settings persist across restarts.
* Defaults are applied only when no saved configuration exists.

---

## 4. Core Input Functionality (Highest Priority)

This must be implemented and verified before UI polish or configuration UX.

* Remote cursor movement.
* Remote mouse clicks (left and right).
* Remote scrolling.
* Remote keyboard input using the **system’s default keyboard** on the client.

---

## 5. Web Application (PWA)

### 5.1 General

* The web application is installable as a PWA.
* Once installed, the user does not need to:

  * Re-scan a QR code.
  * Revisit the URL manually for regular use.

### 5.2 Routes

* `/trackpad`: main remote control interface.
* `/settings`: configuration interface.

---

## 6. Settings Interface (`/settings`)

### 6.1 Settings Page

* Browser-accessible `/settings` route.
* Displays:

  * Editable IP address.
  * Editable port.
* Default values shown on first launch.
* User can modify and save values.

### 6.2 Connection Access Info

* Displays:

  * Clickable link:
    `<LAN_IP>:<PORT>/trackpad`
  * QR code encoding the same URL.
* On save:

  * Link is regenerated.
  * QR code is regenerated.

---

## 8. Trackpad Page Layout (`/trackpad`)

* Layout order (top → bottom):

  1. Navbar (trackpad/settings)
  2. Trackpad area
  3. Control keys + extra keys
  4. Keyboard

---

## 9. Trackpad Area

* Cursor Mode: Acts as trackpad.
* Scroll Mode: Scroll in any direction for one-finger

---

## 10. Control Keys Section

### 10.1 Controls

* Modifier control with states:

  > Intended for combinations (e.g. Ctrl, Shift, Ctrl+Shift+V).

  * Hold
  * Lock
  * Release
* Copy
* Paste
> For one finger usage
* Mode toggle (Cursor / Scroll)
* Right click

---

## 11. Extra Keys Section

* Keys commonly missing from mobile keyboards.
* Includes (but is not limited to):

  * Backspace
  * Delete
  * Windows / Meta
  * Ctrl
  * Shift
  * Alt
  * Tab
  * Fn
  * Media keys
  * Arrow keys

---

## 12. Keyboard Input

* Uses the **client device’s system keyboard**.
* No custom keyboard UI is implemented.
* Keyboard input is sent **directly to the server**.

### Visibility (If Possible)

* The keyboard should:

  * Remain visible.
  * Input directly to the server without extra steps.
* This behavior is conditional and not guaranteed.

---

## 13. Packaging & Distribution

### Desktop Packaging (Optional Paths)

* The application may be packaged using:

  * **Tauri**, if achievable without deep Rust knowledge.
  * Otherwise, **Electron**.

### Platform Distribution

* Linux:

  * Distributed **only as Flatpak**.
* Other desktop platforms:

  * Distributed as standalone executables.

---

## 14. Future Expansion

### 14.1 Gamepad

* Remote gamepad support.
* Multiple simultaneous connections.

### 14.2 OCR

* Handwritten input recognition.

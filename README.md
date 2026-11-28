# 🎤 TalkForm

**Fill out forms by speaking, not typing.**

TalkForm is a voice-first form application. Users pick a form, speak their answers, review and edit them, and submit. Admins build and manage forms without writing code and can search every submission in one place.

---

## The Problem

Paper and typed forms are slow and error-prone in the places they're used most:

- **Field and industrial work.** Technicians and operators complete safety checklists and job cards while wearing gloves, standing next to machinery, or on a phone in bad light. Typing is awkward and often skipped or rushed.
- **High-volume checklists.** Pre-use inspections can have 30+ items. Filling them in by hand takes time, so quality drops.
- **Building forms is a developer task.** Changing a form usually means asking someone technical to change code.
- **Records are scattered.** Paper forms get lost, and there is no easy way to search past submissions.

## The Goal

Make completing a form as fast as having a conversation, and make building a form as easy as filling in a list.

| Goal | How TalkForm approaches it |
|---|---|
| Fast completion | Speech-to-form: speak a field, or the whole form, and the value is filled in |
| No-code form creation | Admin dashboard to define fields, types, and required rules |
| Trustworthy data | Every value can be edited manually before submitting |
| Easy retrieval | Search across forms and submissions for both users and admins |
| Mobile-first | Responsive UI with large touch targets |

---

## Features

### For users
- Browse available forms and search them by name, description, or field
- **Fill a whole form by voice**: the app prompts each field in turn
- **Fill one field at a time**: a mic button next to every field
- Voice checkboxes: say "yes", "confirmed", "okay", etc.
- Edit any value manually before submitting
- View and search your own past submissions
- Export a completed form

### For admins
- Secure login to a separate admin dashboard
- Create and delete forms (name, description, fields)
- Field types: **text, long text, date, checkbox, signature**
- Mark each field as required or optional
- View **all submissions from all users**, filter by form, and search by any value
- Export all submissions to CSV
- Dashboard stats for total forms and submissions

### General
- Monochrome premium design with **light and dark mode**
- Follows your system theme by default, with a manual toggle that is remembered
- Role-based views: users cannot see admin features

---

## Built-in Forms

TalkForm ships with these forms preloaded:

1. **Engineering Job Card**: work orders, parts, hours, sign-off
2. **Pre-Use Checklist: LDV** (Light Duty Vehicle)
3. **Pre-Use Checklist: RDT** (Rigid Dump Truck)
4. **Pre-Use Checklist: ADT** (Articulated Dump Truck)
5. **Pre-Work Risk Assessment**: hazards, controls, emergency procedures

---

## Tech Stack

- **HTML, CSS, vanilla JavaScript** in a single file, with no build step and no dependencies
- **Web Speech API**: `SpeechRecognition` for voice input, `SpeechSynthesis` for spoken prompts
- **localStorage / sessionStorage** for data and sessions (demo storage)
- **CSS variables** for theming

---

## Getting Started

No installation is needed.

```bash
git clone https://github.com/theotshabalala051-create/talkform.git
cd talkform
```

Open `index.html` in a supported browser. For best results (and so the microphone permission works reliably), serve it over `localhost` or HTTPS:

```bash
npx serve .
# or
python3 -m http.server 8000
```

### Demo credentials

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| User | `user` | `user123` |

> ⚠️ These are hard-coded for demonstration only. See [Security](#security-notes).

### Resetting data

Everything is stored in your browser. To reset to the built-in forms, run this in the browser console and refresh:

```js
localStorage.removeItem('talkformForms');
localStorage.removeItem('submissions');
```

---

## How It Works

**Admin flow**
`Log in → Create form → Add fields (type + required) → Save → Form appears in the user app`

**User flow**
`Log in → Select form → Speak answers → Edit if needed → Submit / Export`

**Voice modes**
- **Full-form mode**: the main mic button walks through each field, speaking a prompt and capturing the answer.
- **Single-field mode**: the mic beside a field records just that field, then stops. This is useful for corrections.

---

## Browser Support

Voice input depends on the Web Speech API:

| Browser | Voice input |
|---|---|
| Chrome / Edge (desktop and Android) | ✅ Supported |
| Safari | ⚠️ Partial |
| Firefox | ❌ Not supported (forms can still be filled manually) |

---

## Security Notes

This is an **MVP / prototype**. Do not use it as-is for sensitive data.

- Credentials are hard-coded in client-side JavaScript.
- All data lives in the browser's `localStorage`, so it is not encrypted or shared between devices.
- Never put API keys in client-side code. If you add AI or cloud features, route them through a backend proxy.

A production version needs real authentication, a server-side database, and role enforcement on the backend.

---

## Current Limitations

- **Signature capture:** the signature field renders, but drawing is not wired up in the current build.
- **Edit form:** editing an existing form is not yet implemented (create and delete work).
- **Export:** "Export as PDF" currently downloads a plain `.txt` file.
- **Submission viewer:** details currently open in a basic alert instead of a full view.
- **Single device:** no backend, so there is no cross-device sync.

---

## Roadmap

- [ ] Working signature capture (touch and mouse)
- [ ] Edit existing forms
- [ ] Real PDF export
- [ ] Share via email / WhatsApp
- [ ] Photo-to-form: extract fields from a photo of a paper form
- [ ] Offline mode with automatic sync
- [ ] Backend with real authentication and database
- [ ] Field validation rules (number ranges, formats)
- [ ] Natural-language parsing, so one sentence can fill several fields
- [ ] Multi-language voice input
- [ ] Admin assistant to query submissions in plain language

---

## Project Structure

```
talkform/
├── index.html    # App: markup, styles, and logic
└── README.md
```

---

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you'd like to change.

## License


👤 Author
Theo ML Tshabalala www.linkedin.com/in/motlalepula-lawrence-tshabalala-67b625168

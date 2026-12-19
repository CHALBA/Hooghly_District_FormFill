# Hooghly District FormFill

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat&logo=windows)
![AutoHotkey](https://img.shields.io/badge/AutoHotkey-v2.0-334455?style=flat)
![Status](https://img.shields.io/badge/Remote%20Control-Enabled-brightgreen?style=flat)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat)

Automated Google Form data-entry utility (**AutoHotkey v2.0**) for **Hooghly District** field reports with smart WhatsApp SMS parsing and remote **ON/OFF** status control.

---

## ✨ Key Features

- **Smart Non-IHB Auto-Fill (`Home`)**: Extracts Name, Phone Number, Address, Block, Dealer Name, and Retailer Name for Mason, Engineer, Contractor, Retailer, and Dealer entries while skipping intermediate status/consumption fields.
- **Full Hooghly IHB Form Auto-Fill (`Numpad 8`)**: Parses 15 fields including IHB contact details, site status, Mason/Engineer details, existing brand, convert status, ELEGANT TMT consumed, consumed month/date, lifting source, dealer/retailer names, and remarks.
- **Label-Only Guard**: Prevents raw labels or empty placeholders from being pasted into consumption, date/month, or source fields.
- **Instant Reset (`F9`)**: Clears clipboard/state, resets the remote status cache timer, plays a reset tone, and reloads the active page (`Ctrl + R`).
- **Remote Lockdown Control**: Checks `status.json` before executing hotkeys and displays an administrative notice if disabled.

---

## ⌨️ Hotkeys & Controls

| Hotkey | Action | Description |
| :--- | :--- | :--- |
| `Home` | **Non-IHB Fill** | Fills Mason / Engineer / Contractor / Retailer / Dealer fields |
| `Numpad 8` | **IHB Full Fill** | Fills the 15-field Hooghly IHB Google Form |
| `F9` | **Full Reset** | Resets script state, clears status cache & clipboard, and refreshes the page |

---

## ⚙️ Remote ON / OFF Control

This utility reads live status and lockdown notices from `status.json`:

```json
{
  "enabled": true,
  "title": "ACCESS REVOKED — ADMINISTRATIVE LOCKDOWN",
  "status": "SUSPENDED / DISABLED",
  "message": "Remote access for this automation utility has been temporarily revoked by central administration.",
  "admin": "ABHIMUNYA DAS",
  "role": "System Administrator & Lead Automation Architect",
  "directive": "All automated form-filling hotkeys (Home, Numpad 8) are strictly blocked until official re-authorization.",
  "contact": "Contact Administrator ABHIMUNYA DAS directly with your District/Team ID to request reactivation or clearance."
}

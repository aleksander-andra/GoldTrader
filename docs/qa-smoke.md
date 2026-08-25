# GoldTrader UI Smoke Test Scenarios

Source of truth for smoke tests run after a deploy of https://gold-trader-one.vercel.app/

## How to Run

- **Manual**: Follow the scenarios below step by step in a browser.
- **Grok Bot**: Use the skill "GoldTrader smoke po upgrade".

> **Important**: Do not include credentials in this file. Do not delete assets or accept signals during testing.

---

## AUTH

| ID | Area | Steps | Expected Result |
|----|------|-------|-----------------|
| GT-A1 | Login OK | Open `/`, enter email + test password, click **Zaloguj się** | Dashboard with role badge visible, no "Invalid login credentials" error |
| GT-A2 | Wrong password | Enter valid email, wrong password, submit | Error message displayed, no dashboard. **Known fail**: error is English instead of Polish |
| GT-A3 | Empty form | Navigate to `/auth/login`, submit empty form | Required-field validation messages shown |
| GT-A4 | Reset without email | Click **Nie pamiętasz hasła?**, submit with empty email field | Message: "Podaj adres email, aby zresetować hasło." |
| GT-A5 | Register visible | Navigate to `/auth/register` | Page shows Email field, "Hasło min 6" hint, **Utwórz konto** button. Do not actually register. |

---

## DASHBOARD

| ID | Area | Steps | Expected Result |
|----|------|-------|-----------------|
| GT-D1 | After login | Log in and observe dashboard | Chart for XAUUSD visible, current price displayed, AI recommendation shown. Note: auth-flash of logged-out nav may occur. |
| GT-D2 | Currency/unit | Change currency USD → EUR, change unit oz → g | Price and chart update correctly, no NaN values |
| GT-D3 | Active signals consistency | Compare active signals on dashboard vs `/admin/signals` | Signal counts and data should be consistent |
| GT-D4 | Forecast date | Check the "as-of" date on forecast | Date should not be months stale vs today (or clearly labeled historical-only). **Known fail**: shows 2026-04-01 |

---

## ADMIN

| ID | Area | Steps | Expected Result |
|----|------|-------|-----------------|
| GT-S1 | Generate signals | Navigate to `/admin/signals`, click **Generuj** once (do not click Akceptuj/Odrzuć) | Success message displayed, candidate table populated |
| GT-S2 | Dashboard/signals routes | Navigate to `/dashboard` and `/signals` | Pages load with in-app content or redirect; must not show raw Vercel 404. **Known fail** |
| GT-AS1 | Assets list | Navigate to `/admin/assets` | XAUUSD and XAGUSD listed with **Edytuj** and **Usuń** buttons. Do not delete. |
| GT-AS2 | Empty symbol blocked | Attempt to save an asset with empty Symbol field | Validation blocks save, nothing persisted |

---

## CHATBOT

| ID | Area | Steps | Expected Result |
|----|------|-------|-----------------|
| GT-C1 | Chatbot loads | Navigate to `/chatbot` | Assistant interface loads with capabilities panel |
| GT-C2 | Empty send | Click send with empty message | No-op, no message sent |
| GT-C3 | Price query | Send: "Jaka jest aktualna cena XAUUSD?" | Response contains number + currency, markdown rendered (not literal `**`). **Known fail** |
| GT-C4 | Follow-up FX | Send: "A ile to w PLN?" | Response includes PLN amount, does not ask user for FX rate. **Known fail** |
| GT-C5 | Nonsense input | Send nonsense/gibberish | Polite refusal or clarification, no crash |
| GT-C6 | Long macro answer | Ask a complex macro question | Answer is complete or has continue control, not truncated mid-sentence. **Known fail** |
| GT-C7 | Example prompts | Check example prompts in UI | Prompts are clickable buttons. **Known fail**: displayed as plain text |

---

## CROSS

| ID | Area | Steps | Expected Result |
|----|------|-------|-----------------|
| GT-X1 | Settings route | Navigate to `/settings` | Page loads with in-app content or redirect; must not show raw Vercel 404. **Known fail** |
| GT-X2 | Logout flow | Log out, then navigate to `/` | Login form displayed, no dashboard data visible |

# Architecture

This document describes how the programs actually work, including parts that are written but not connected. Function names are given so you can find them by searching the code.

- [Overview](#overview)
- [SlotVisitHelp.py: single user](#slotvisithelppy-single-user)
- [Session and token](#session-and-token)
- [booking_bot.py: multiple users](#booking_botpy-multiple-users)
- [Files on disk](#files-on-disk)
- [Known limitations](#known-limitations)

## Overview

```mermaid
flowchart LR
    U[User in Telegram] <--> T[Telegram Bot API]
    T <--> B[Python bot, asyncio]
    B <--> P[Playwright] <--> C[Google Chrome]
    C <--> S[e-consul.gov.ua, user portal]
    C <--> I[id.e-consul.gov.ua, sign-in]
    I <--> A[Diia, BankID or key file]
    B <--> D[(Files on disk)]
```

The bot does not use a public booking API. It works with the site the way a person does: it opens pages, clicks buttons and reads text. Changes in the site's layout are therefore the main cause of breakage.

| Layer | Built with |
|---|---|
| Driving the site | Playwright (async) and installed Chrome |
| Talking to the user | `python-telegram-bot` |
| Settings and secrets | `.env` via `python-dotenv` |
| Storage | JSON files, no database |

The programs do not import each other. They share only ideas, some copied logic and the `user_data_archives` folder, and the formats inside that folder differ.

## SlotVisitHelp.py: single user

One process, one browser, one chat (`MY_TELEGRAM_ID`). The whole scenario runs sequentially, and the bot fetches Telegram replies itself through `get_updates`.

### Main loop

`main()` loads the previous data and token, then repeatedly starts the browser and calls `try_access()`:

```mermaid
flowchart TD
    A[Start Chrome with the saved session] --> B{Session alive?<br/>check_session_validity}
    B -- yes --> F[Application and slot search<br/>perform_consular_steps]
    B -- no, token exists --> C[Inject the token<br/>apply_oauth_session]
    C -- worked --> F
    C -- failed --> D[Sign-in: login_and_persist]
    B -- no, no token --> D
    D --> F
    F -- slot found --> G[Booking<br/>book_available_slot]
    G -- failed --> M[Manual mode<br/>manual_mode]
    F -- any error or session reset --> A
```

`try_access()` catches step errors itself, so after an error the loop restarts the browser immediately, without a pause. If a slot was found but could not be booked, `manual_mode()` starts: the browser stays open and commands are entered in the console.

### Scenario steps

| Step | What happens | Page | Function |
|---|---|---|---|
| 1 | Choosing the sign-in method. Diia and key file finish at this step | `id.e-consul.gov.ua` | `perform_login_steps` |
| 2–5 | BankID only: choosing monobank, QR code in Telegram, consent to share data | `id.gov.ua`, `api.monobank.ua` | `perform_login_steps` |
| 6 | Opening "Запис на візит" (Appointments) | `/messages` → `/visits` | `perform_consular_steps` |
| 7 | Creating a new application | `/visits` | same |
| 8 | Sex and date of birth | `/tasks/<id>/applicantInfo` | same |
| 9 | Country and consulate | `/tasks/<id>/placeOfVisitInfo` | same |
| 10 | Service and recipient (the applicant or a child) | `/tasks/<id>/consularServiceInfo` | same |
| 11 | Searching for slots in a loop | `/tasks/<id>/dateAndTimeVisitInfo` | same |
| 12 | Choosing the week and time, confirming | same page | `book_available_slot` |

Answers from steps 1 and 8–10 are collected in the `USER_DATA` dictionary. Before step 11 `save_user_data_archive()` saves them to an archive, so the next run asks nothing again (unless `--new` is given).

### Search and booking

1. The bot waits until the message "Відбувається пошук активних слотів..." (Searching for active slots) disappears.
2. If "На жаль, зараз немає вільного часу" (Unfortunately, no free time right now) appears, it reloads the page, waits 5 seconds and tries again.
3. If the message is absent, it checks that the calendar has month tabs. Without them it is a false positive and the search continues.
4. It goes through the months, opens the first week with free places, takes the first free slot and clicks "Підтвердити" (Confirm).
5. It sends the result and screenshots to Telegram.

If the site returns to the service page, the bot clicks "Далі" (Next) and continues. If the site redirects to the sign-in page, the attempt is aborted and the main loop starts over.

## Session and token

### How it works on the site

- After sign-in the site keeps a JWT in `localStorage['token']` on `e-consul.gov.ua` and sends it in the `token` header with requests to `my.e-consul.gov.ua`.
- The token is valid for 24 hours (checked on the live site in December 2026).
- The site's code can accept a renewed token: if a response has a `new_token` header, the page replaces the old token with it. How often the server does this, and whether a session has an overall limit, has not been measured yet.
- The QR code is needed only to sign in. It does not affect how long the session lasts.

### What the bot does

```mermaid
sequenceDiagram
    participant S as Server
    participant C as Page in Chrome
    participant B as Bot
    participant D as Disk
    C->>S: request with token
    S-->>C: response with new_token
    C->>C: localStorage['token'] = new token
    B->>C: reads the token (on response and every 30 s)
    B->>D: session_state.json and oauth_tokens.json
    Note over B,D: after a restart the bot continues with the latest token
```

| Function | Role |
|---|---|
| `start_session_tracking` | Listens to server responses and checks the token every 30 seconds |
| `persist_session` | Writes the token and browser state to disk if the token changed |
| `login_and_persist` | Performs the sign-in and waits for the new token. Background saving is off meanwhile |
| `check_session_validity` | Decides whether the session is alive |
| `log_token_event`, `show_session_lifetime` | Write and display the lifetime log |

The bot does not renew the token itself. It only makes sure that a token renewed by the site is not lost.

A session counts as alive if, three checks in a row, the `#main-container` block is visible, `localStorage` has a token and the site has not redirected to `id.e-consul.gov.ua`. Classes such as `jss44` are not suitable for this: they are generated when the site is built, and they change.

### Lifetime log

`active_keys_data/token_lifetime.jsonl` has one record per event. It contains only token fingerprints, never the tokens.

| Event | Meaning |
|---|---|
| `login` | New sign-in |
| `restored` | Restart without a new sign-in |
| `renewed` | The site received a new token |
| `alive` | The server accepts the token (at most once an hour) |
| `rejected` | The server answered 401 |
| `login_required` | A new sign-in was needed |

`python SlotVisitHelp.py --show-rotation-log` prints a summary.

## booking_bot.py: multiple users

One process serves many chats. `ConversationHandler` runs the dialogue, and workers do the browser work.

```mermaid
flowchart LR
    U1[User 1] --> H[Setup dialogue<br/>ConversationHandler]
    U2[User 2] --> H
    H -->|finalize_setup| Q[(task_queue)]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
    W1 & W2 & W3 --> R[run_booking_session<br/>separate Chrome profile]
```

**Setup.** On `/book_new` the bot asks for the sign-in method, for the file and password if a key is chosen, then for sex, date of birth, country, consulate, service and recipient. `/book` starts a search with the previous data. The finished task goes into `task_queue`.

**Workers.** There are 3 at start (`WORKER_COUNT`). If more than two tasks are queued, `auto_scale_workers` can add more, up to 10. A worker takes a task and calls `run_booking_session`.

**Run result.** `run_booking_session` returns a `BookingResult`. A run is repeated only if "Підтвердити" (Confirm) was definitely not clicked, otherwise the bot could take a second slot.

| Result | When | What the worker does (`process_user_task`) |
|---|---|---|
| `SUCCESS` | The site confirmed the booking | Finishes the task |
| `UNCONFIRMED` | Confirm was clicked but the site's answer was not recognised | Finishes the task. The bot asks the user to check "Мої візити" (My visits) |
| `SESSION_PAUSED` | The session is paused | Takes the next user |
| `AUTH_REQUIRED` | A person has to sign in | Finishes the task |
| `FAILED` | It did not work, but nothing was confirmed | Repeats, up to 3 runs in total (`MAX_SESSION_RESTARTS`) |
| Unknown | Should not happen | Finishes the task and logs an error |

`SessionResetException` (the site left the slots page) is treated as `FAILED`.

**Pause and rotation.** If there are no slots after 3 reloads and there are other users in the system, `save_browser_session` puts the session into `paused_sessions`. The browser stays open. After 3 minutes (`SESSION_RETRY_INTERVAL`) a free worker picks it up, reopens the same slots page and continues without signing in. If the sign-in has expired by then, the bot signs in again by itself with a key file, and asks the user to sign in for Diia and BankID. Up to 5 sessions can be paused: a sixth closes the oldest one, whose task returns to the queue.

**Cancelling.** `/cancel` and the "❌ Скасувати завдання" (Cancel task) button remove the task from the queue, stop a running search and close the browser, even if it is paused. The exception: once Confirm has been clicked, the request has gone to the site, so the bot refuses to cancel and waits for the result. Closing the browser sometimes takes up to 30 seconds. If `/book` is sent right after a cancel, the new search starts when the previous browser has closed.

**Sign-in.** With a key file the bot signs in by itself (`auto_reauth_with_key`). For Diia and BankID it opens a browser window on the computer it runs on and waits 5 minutes for someone to sign in there. This program does not send the QR code to Telegram, and it deletes the previous profile before signing in, so a QR code is needed on every new run. After any sign-in `open_slots_page` creates an application and fills it in up to the slots page.

**Network errors.** `is_network_error` tells connection failures from other errors, and `retry_network_operation` repeats an action up to 3 times. If that does not help and the slots page was already open, the session is paused together with its browser. If it was not reached yet, the browser is closed and the task returns to the queue.

**Reference data.** Countries, consulates and services come from `countries_data.json`. The administrator updates them with `/update_lists`: the bot opens a browser, waits for sign-in and collects the lists from the site.

**Support.** Ordinary user messages are forwarded to the administrator (`OWNER_TELEGRAM_ID`), and a reply to a forwarded message goes back to the user.

## Files on disk

Everything except `countries_data.json` is excluded from Git.

| Path | Written by | Contents |
|---|---|---|
| `.env` | you | Bot tokens and IDs |
| `sessions_data/session_state.json` | SlotVisitHelp | Cookies and `localStorage`, effectively an open session |
| `active_keys_data/oauth_tokens.json` | SlotVisitHelp | Current token, its expiry and the sign-in time |
| `active_keys_data/token_lifetime.jsonl` | SlotVisitHelp | Session lifetime log |
| `active_keys_data/refresh_audit.jsonl` | SlotVisitHelp | Fingerprints of replaced tokens |
| `active_keys_data/<process-id>/` | SlotVisitHelp | Working copy of the key file |
| `user_data_archives/<time>_process_<id>/` | SlotVisitHelp | Application details, **key and password in plain text** |
| `user_data_archives/<telegram-id>/` | booking_bot | The same for each user |
| `user_keys/` | booking_bot | Key files sent by users |
| `browser_profiles/<telegram-id>/` | booking_bot | Chrome profiles |
| `persistent_sessions/<telegram-id>/` | booking_bot | Cookies and `localStorage` during a pause, key file sign-in only. Effectively an open session |
| `screenshots_data/` | both | Screenshots, which may show personal data |
| `bot_activity.log` | booking_bot | Log. Request URLs in it contain the Telegram bot token |
| `countries_data.json` | booking_bot | Countries, consulates and services |

## Known limitations

### SlotVisitHelp.py

- **Step 7 depends on the button text.** The bot looks for "Записатись на візит" or "Записатися на візит" (Book a visit). If the site renames the button or opens in another language, the step fails.
- **There is no pause after errors.** `main()` has pauses of 15 and 60–300 seconds and a manual mode after three errors in a row, but `try_access()` catches exceptions earlier. In practice they apply only to failures outside it, for example if Chrome did not start. With a persistent error the bot keeps restarting in a loop.
- **`--proactive-refresh`, `--test-refresh` and similar modes call guessed addresses** (`/api/auth/refresh` and others). The site's main code has no such addresses, and they used to answer 403.
- **`--safe-hours-only` together with `--resilient-mode` crashes:** `get_safe_hours_window()` returns `True` or `False`, while the caller expects a dictionary. The "safe hours" themselves are an assumption, not a rule of the site.
- **Never called:** `resilient_session_check`, `wait_for_safe_window`, `calculate_session_budget`, `schedule_token_maintenance`.
- **Saving a renewed token has been tested only on a simulated site.** A renewal has not been observed on the live e-Consul yet.

### booking_bot.py

- **Sessions are paused even when workers are free.** The bot checks whether there are other users, not whether they are waiting for a worker. With two users and three workers, both searches therefore run with 3-minute breaks.
- **Result recognition, pausing, cancelling and key file sign-in have been tested only on a simulated site**, not on the live e-Consul.
- **The 45-minute limit per user does not work:** `check_worker_timeouts` is never called. `priority_queue` is not used either.
- **The queue and paused sessions live in memory** and are lost on restart.
- **Saving a renewed token** has not been ported here from `SlotVisitHelp.py`.

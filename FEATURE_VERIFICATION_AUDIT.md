# FeedSmart End-to-End Feature Verification Audit

**Role:** Senior Full-Stack QA Engineer
**Scope:** Flask backend (`app.py`) vs frontend templates (`templates/*.html`)
**Constraint:** No files modified, no database records changed, no commits pushed.

---

## 1. Complete Feature Status Matrix

| Feature | Role | Status | Evidence |
|---------|------|--------|----------|
| Registration | Student | PARTIALLY IMPLEMENTED | Backend: `/register` (GET/POST) in `app.py` requires `session['otp_verified']` before insert. Frontend: `templates/register.html` was **not provided** in the file list content, so its form fields and OTP flow cannot be inspected. |
| Email OTP | Student | PARTIALLY IMPLEMENTED | Backend: `/send_otp` (POST) and `/verify_otp` (POST) exist in `app.py`; uses Brevo API and session storage with 5-minute expiry. Frontend: `templates/register.html` not provided; cannot verify AJAX calls to these endpoints. |
| Login/logout | Student + Admin | FULLY IMPLEMENTED | Backend: `/login` (GET/POST) and `/logout` in `app.py`. Frontend: `templates/login.html` exists with POST form to `/login`; logout link present in both `student.html` and `admin.html`. |
| Forgot password | Student | FRONTEND ONLY | Backend: **no `/forgot` route** in `app.py`. Frontend: `templates/login.html` contains `<a href="/forgot">Forgot Password?</a>` and `templates/forgot.html` exists in the file list but its content was not provided. |
| Password reset | Student | FRONTEND ONLY | Backend: **no `/reset` route** in `app.py`. Frontend: `templates/reset.html` exists in file list but content was not provided. |
| Dashboard | Student | FULLY IMPLEMENTED | Backend: `/student` in `app.py` renders `student.html` with meals, opt-ins, attendance, wallet, feedback, announcements, bills. Frontend: `templates/student.html` exists (content truncated, but tabs for home/weekly/qr/bill/feedback/wallet are visible). |
| Dashboard | Admin | FULLY IMPLEMENTED | Backend: `/admin` in `app.py` renders `admin.html` with stats, scanner, config, menu, waste, feedback, announcements, students. Frontend: `templates/admin.html` exists (content truncated after students tab). |
| Menu viewing | Student | FULLY IMPLEMENTED | Backend: `/student` queries `menu` table for today and weekly. Frontend: `templates/student.html` renders today's meals and weekly menu grid. |
| Menu management | Admin | PARTIALLY IMPLEMENTED | Backend: `/admin/menu` route is **referenced by forms** in `admin.html` but the route function body is **truncated/not visible** in `app.py`. Frontend: add and delete menu forms exist. |
| Meal opt-in | Student | FULLY IMPLEMENTED | Backend: `/optin` (POST, JSON) in `app.py` handles cutoff, upsert into `opt_ins`, returns count. Frontend: `templates/student.html` has Opt In/Out buttons calling `setOptin()` (JS function not visible due to truncation). |
| Meal opt-out | Student | FULLY IMPLEMENTED | Backend: same `/optin` route with `status='out'`. Frontend: same as above. |
| QR code generation | Student | PARTIALLY IMPLEMENTED | Backend: **no route** to generate/serve student QR data; frontend `templates/student.html` includes `qrcode.js` and a `#qrcode` container, but the data source (e.g., `/student/qr` endpoint) is not visible in `app.py`. |
| QR attendance | Admin | PARTIALLY IMPLEMENTED | Backend: `/admin/scan` (POST, JSON) in `app.py` parses QR, checks duplicate, balance, opt-in, inserts into `attendance`. Function body is **truncated** after `scanne` (likely `scanned_by`). Frontend: scanner UI exists in `admin.html` with `jsQR`, camera start/stop, but the `fetch` call to `/admin/scan` is not visible due to truncation. |
| Wallet | Student | PARTIALLY IMPLEMENTED | Backend: user `mess_balance` exists; `/pay` credits wallet. **No route** to view wallet transactions or debit balance for meals (attendance cost is charged but not deducted from `mess_balance` in visible code). Frontend: wallet UI exists in `student.html` (truncated). |
| Adding money | Student | FULLY IMPLEMENTED | Backend: `/pay` (POST, JSON) in `app.py` updates `users.mess_balance`, inserts into `transactions` and `payments`. Frontend: pay card exists in `student.html`; JS handler not visible due to truncation. |
| Payments | Student + Admin | PARTIALLY IMPLEMENTED | Backend: `/pay` handles student top-ups. Admin payment management route **not visible** in `app.py`. Frontend: student pay UI exists; admin payments UI not visible (truncated). |
| Feedback | Student | FULLY IMPLEMENTED | Backend: `/feedback` (POST) in `app.py` inserts into `feedback` table. Frontend: feedback form exists in `student.html` (truncated). |
| Feedback management | Admin | PARTIALLY IMPLEMENTED | Backend: `/admin` queries `feedback` for stats and recent items. **No route** to delete/moderate feedback visible. Frontend: feedback tab exists in `admin.html` (truncated). |
| Monthly bills | Student | PARTIALLY IMPLEMENTED | Backend: `/download_bill` (GET) generates PDF from `attendance` filtered by month. **No route** to create/save `monthly_bills` records; bill is computed on-the-fly from attendance. Frontend: bill tab with dropdown and download button exists in `student.html`. |
| Monthly billing | Admin | NOT IMPLEMENTED | Backend: **no route** to generate monthly bills for all students. Frontend: not visible (truncated). |
| PDF download | Student | FULLY IMPLEMENTED | Backend: `/download_bill` in `app.py` builds PDF via ReportLab and returns `send_file`. Frontend: button links to `/download_bill?month=...`. |
| PDF generation | Admin | NOT IMPLEMENTED | Backend: **no admin PDF route**. Frontend: not visible. |
| Announcements | Student | FULLY IMPLEMENTED | Backend: `/admin` passes `anns` to template. Frontend: announcements rendered in `student.html`. |
| Announcements | Admin | PARTIALLY IMPLEMENTED | Backend: `/admin` queries announcements. **No route** to create/delete announcements visible in `app.py` (forms in `admin.html` POST to `/admin/announce` and `/admin/announce/delete`, but those route functions are not visible/truncated). |
| Student management | Admin | PARTIALLY IMPLEMENTED | Backend: `/admin` queries `students`. **No routes** to edit/delete students visible. Frontend: students tab exists in `admin.html` (truncated). |
| Meal management | Admin | PARTIALLY IMPLEMENTED | Backend: `/admin` queries `configs`. Form in `admin.html` POSTs to `/admin/config` but that route function is **not visible** in `app.py`. |
| QR scanning | Admin | PARTIALLY IMPLEMENTED | See QR attendance above. |
| Attendance monitoring | Admin | PARTIALLY IMPLEMENTED | Backend: `/admin` queries `attendance` for today. **No route** for attendance history/export visible. Frontend: attendance log table exists. |
| Wallet management | Admin | NOT IMPLEMENTED | Backend: **no route** to adjust student wallet balances. Frontend: not visible. |
| Reports | Admin | NOT IMPLEMENTED | Backend: **no reports routes**. Frontend: not visible. |

---

## 2. Missing and Broken Routes

| Route | Endpoint | Method | Issue | File |
|-------|----------|--------|-------|------|
| `/forgot` | `forgot` | GET/POST | Referenced by `templates/login.html` but **not defined** in `app.py`. | `app.py`, `templates/login.html` |
| `/reset` | `reset` | GET/POST | `templates/reset.html` exists but **no route** in `app.py`. | `app.py` |
| `/admin/config` | `admin_config` | POST | Form in `templates/admin.html` submits here; **route function not visible/truncated** in `app.py`. | `app.py`, `templates/admin.html` |
| `/admin/menu` | `admin_menu` | POST | Forms in `templates/admin.html` submit here (add/delete); **route function not visible/truncated** in `app.py`. | `app.py`, `templates/admin.html` |
| `/admin/announce` | `admin_announce` | POST | Form in `templates/admin.html` submits here; **route function not visible/truncated** in `app.py`. | `app.py`, `templates/admin.html` |
| `/admin/announce/delete` | `admin_announce_delete` | POST | Form in `templates/admin.html` submits here; **route function not visible/truncated** in `app.py`. | `app.py`, `templates/admin.html` |
| `/student/qr` (or similar) | — | GET | `templates/student.html` uses `qrcode.js` to render a QR, but **no backend route** to provide student QR data is visible in `app.py`. | `app.py`, `templates/student.html` |
| `/admin/scan` | `scan` | POST | Route exists but function body is **truncated** in `app.py` after `scanne`; cannot verify full implementation. | `app.py` |

---

## 3. Broken Frontend Integrations

| Template | Element | Intended Endpoint | Issue | File |
|----------|---------|-------------------|-------|------|
| `templates/login.html` | Forgot Password link | `/forgot` | Route missing in backend. | `templates/login.html`, `app.py` |
| `templates/admin.html` | Meal Config form | `/admin/config` | Route function not visible/truncated in backend. | `templates/admin.html`, `app.py` |
| `templates/admin.html` | Add/Delete Menu forms | `/admin/menu` | Route function not visible/truncated in backend. | `templates/admin.html`, `app.py` |
| `templates/admin.html` | Post Announcement form | `/admin/announce` | Route function not visible/truncated in backend. | `templates/admin.html`, `app.py` |
| `templates/admin.html` | Delete Announcement form | `/admin/announce/delete` | Route function not visible/truncated in backend. | `templates/admin.html`, `app.py` |
| `templates/student.html` | QR Code display | (none visible) | Frontend includes `qrcode.js` but no backend route to supply QR payload is visible. | `templates/student.html`, `app.py` |
| `templates/student.html` | Opt In/Out buttons | `/optin` | Backend route exists; JS `setOptin()` function is **not visible** due to template truncation, so wiring cannot be verified. | `templates/student.html`, `app.py` |
| `templates/student.html` | Pay button | `/pay` | Backend route exists; JS payment handler is **not visible** due to template truncation. | `templates/student.html`, `app.py` |
| `templates/admin.html` | QR Scanner | `/admin/scan` | Backend route exists but truncated; JS `fetch` to scan endpoint is **not visible** due to template truncation. | `templates/admin.html`, `app.py` |

---

## 4. Business Logic Risks

| Risk | Location | Details |
|------|----------|---------|
| **Opt-out after attendance** | `app.py` `/optin` | The route allows `status='out'` even if an attendance record already exists for that user/date/meal_type. There is no check to prevent opting out after being scanned in. |
| **Duplicate QR attendance** | `app.py` `/admin/scan` | A duplicate check exists (`SELECT ... FROM attendance WHERE user_id=%s AND date=%s AND meal_type=%s`), but because the function body is truncated, it cannot be confirmed whether the check runs before insert under race conditions. |
| **Multiple payments for one bill** | `app.py` `/pay` | `/pay` accepts any amount and credits `mess_balance` without linking to a specific `monthly_bills` record. A student could pay multiple times for the same month with no invoice reconciliation. |
| **Wallet balance manipulation** | `app.py` `/pay` | `/pay` trusts `amount` from the JSON body (`float(data.get('amount', 0))`). Only a check for `amount <= 0` exists; no maximum limit or server-side price validation. A malicious client could send an arbitrarily large amount. |
| **Incorrect monthly bill calculations** | `app.py` `/download_bill` and `/student` | Bill is computed by summing `cost_charged` from `attendance`. If attendance is scanned but the student later opts out, or if cost changes mid-month, the bill may be inaccurate. No reconciliation with `mess_config.cost` at bill time. |
| **Unauthorized admin actions** | `app.py` admin routes | `/admin` checks `role == 'admin'`, but truncated routes like `/admin/config`, `/admin/menu`, `/admin/announce` may lack role checks. Since their code is not visible, authorization cannot be verified. |
| **Duplicate feedback** | `app.py` `/feedback` | No unique constraint or application-level check prevents a student from submitting multiple feedback entries for the same date/meal_type. |
| **OTP expiry and reuse** | `app.py` `/verify_otp` | OTP expiry is checked (5 minutes). However, after successful verification, `otp` and `otp_time` are popped but `otp_verified` remains `True` in session until registration completes. If registration fails after OTP verification, the session may remain in a verified state. |
| **Student access to other students' records** | `app.py` `/student`, `/download_bill` | Both routes filter by `session['uid']` via `cu()`, so direct IDOR via URL parameters is not obvious. However, `/admin/scan` accepts any `uid` from QR data; if a student could intercept/scanner spoof, they could mark attendance for another student (admin-only route, but still a trust boundary issue). |

---

## 5. Ten Highest-Priority Issues

1. **Critical — Missing authentication routes:** `/forgot` and `/reset` are referenced by `templates/login.html` but do not exist in `app.py`. Password recovery is completely broken.
2. **Critical — Admin mutation routes missing/truncated:** `/admin/config`, `/admin/menu`, `/admin/announce`, and `/admin/announce/delete` are targeted by forms in `templates/admin.html`, but their route functions are not visible in `app.py` (truncated). Admin cannot save config, manage menu, or post announcements if these routes are absent.
3. **High — Wallet top-up lacks amount validation:** `/pay` accepts any positive float from the client with no upper bound, enabling potential balance manipulation.
4. **High — No prevention of opt-out after attendance:** `/optin` allows changing status to `out` even after an attendance record exists for the same meal.
5. **High — QR scanner implementation unverifiable:** `/admin/scan` is truncated in `app.py`; the frontend `fetch` call is not visible in `templates/admin.html`. Core attendance feature cannot be verified.
6. **High — Student QR generation route missing:** `templates/student.html` loads `qrcode.js` but no backend endpoint to provide QR data is visible in `app.py`.
7. **Medium — Duplicate feedback not prevented:** `/feedback` has no uniqueness check on `(user_id, date, meal_type)`.
8. **Medium — Monthly bill not reconciled:** `/download_bill` computes totals from `attendance` only; no link to `monthly_bills` table or verification against `mess_config` costs.
9. **Medium — OTP session state leakage:** `otp_verified` remains in session after OTP verification even if registration is abandoned or fails.
10. **Medium — `templates/student.html` and `templates/admin.html` are truncated:** Critical frontend logic (JS handlers for opt-in, pay, scanner, student management) cannot be inspected, making full end-to-end verification impossible.

---

## Notes
- `templates/register.html`, `templates/forgot.html`, and `templates/reset.html` were listed in the repository but their contents were **not provided** in the file dump. Any frontend assessment for registration, forgot password, and reset is marked as NOT VERIFIABLE from the available evidence.
- `templates/student.html` and `templates/admin.html` were **truncated** in the provided content. All JavaScript functions and lower-tab HTML (e.g., scanner fetch logic, student table actions, wallet payment AJAX) are assumed present but cannot be verified from the visible text.
- No files were modified, no database records were changed, and no git operations were performed.

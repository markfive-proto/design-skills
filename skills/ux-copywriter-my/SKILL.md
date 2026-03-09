---
name: ux-copywriter-my
description: This skill should be used when the user asks to "localize to Bahasa Malaysia", "fix UI copy", "improve error messages", "Malaysian-friendly copy", "rewrite UX text", "Manglish tone", "bilingual UI copy", or mentions improving button labels, error messages, empty states, onboarding text, or any UI copywriting for Malaysian/Southeast Asian markets. Reviews and rewrites UI text with culturally appropriate tone, bilingual BM/English consistency, and UX copywriting best practices.
---

# UX Copywriter — Malaysian Market

## Purpose

UI text is the last-mile of user experience. Vibe-coded projects often ship with generic, technical, or culturally inappropriate copy that alienates Malaysian users. Poor button labels, cryptic error messages, and empty states that offer no guidance erode trust and increase churn. This skill audits and rewrites all user-facing text for the Malaysian market, applying UX copywriting best practices, culturally appropriate tone, and bilingual Bahasa Malaysia (BM) / English consistency.

Treat every string a user reads as a design decision. A button label is not just a label — it is a micro-interaction that either builds confidence or creates hesitation. An error message is not just a notification — it is a moment of trust. An empty state is not just a blank screen — it is an opportunity to guide.

Run a complete copy audit across all user-facing text in the project. Categorize every piece of UI text, flag problems, and provide actionable rewrites in both BM and English.

## Copy Audit Categories

Organize the audit around five categories. Every piece of user-facing text in the project must fall into at least one.

### 1. Button Labels — Action-Oriented, Clear, Never Vague

Audit all button text across the entire project. Scan component files, page templates, and shared UI libraries for `<button>`, `<a>`, submit inputs, and any interactive element with a text label.

**Flag the following anti-patterns:**
- "Click Here" — vague, tells the user nothing about the outcome
- "Submit" — generic, does not describe what is being submitted
- "OK" — ambiguous confirmation with no context
- "Yes / No" — forces binary choice without describing the action
- "Proceed" — bureaucratic, unclear destination
- "Cancel" — acceptable only when paired with a specific action button
- Single-word buttons with no action context

**Rewrite to specific, outcome-driven labels:**
- "Submit" on a checkout form becomes "Bayar RM49.90" (Pay RM49.90) — include the amount when available
- "Submit" on a contact form becomes "Hantar Mesej" (Send Message)
- "OK" on a save confirmation becomes "Simpan Perubahan" (Save Changes)
- "Click Here" on a product link becomes "Lihat Butiran" (View Details)
- "Yes" on a delete confirmation becomes "Padam" (Delete) with a red destructive style
- "Proceed" on a signup flow becomes "Teruskan ke Langkah 2" (Continue to Step 2)
- "Add" on a cart button becomes "Tambah ke Troli" (Add to Cart) or "Tambah Sekarang" (Add Now)
- "Send" on an order flow becomes "Hantar Pesanan" (Send Order)

Context determines the label. A "Save" button in a settings panel should say "Simpan Tetapan" (Save Settings), not just "Simpan". A "Save" button on a profile editor should say "Kemaskini Profil" (Update Profile). Always attach the object to the verb.

### 2. Error Messages — Human, Not Technical

Audit all error displays, toast messages, form validation text, API error handlers, catch blocks that render user-facing text, and modal error dialogs.

**Flag the following anti-patterns:**
- "Error 422" — exposes technical status codes to end users
- "Request failed" — no explanation, no recovery path
- "Invalid input" — does not tell the user what is wrong or how to fix it
- "Something went wrong" — vague, anxiety-inducing, no next step
- "Null reference exception" — raw technical errors leaking to UI
- "Unauthorized" — HTTP jargon with no user context
- "Network error" — true but unhelpful without guidance

**Rewrite with the formula: what happened + what to do next.**
- "Error 422" becomes "Maklumat tidak lengkap. Sila semak ruangan yang bertanda merah." (Information incomplete. Please check the fields marked in red.)
- "Request failed" becomes "Gagal menghantar. Cuba sekali lagi." (Failed to send. Try again.)
- "Invalid input" on a phone field becomes "Sila semak nombor telefon anda. Contoh: 012-345 6789" (Please check your phone number. Example: 012-345 6789)
- "Something went wrong" becomes "Maaf, ada masalah teknikal. Sila cuba sebentar lagi atau hubungi kami." (Sorry, there is a technical issue. Please try again shortly or contact us.)
- "Unauthorized" becomes "Sesi anda telah tamat. Sila log masuk semula." (Your session has expired. Please log in again.)
- "Network error" becomes "Tiada sambungan internet. Sila semak WiFi atau data anda." (No internet connection. Please check your WiFi or data.)

Always provide a recovery action. Never leave the user at a dead end. For critical errors, include a support contact method.

### 3. Empty States — Encouraging, Not Dead Ends

Audit all empty and zero-data screens. Check list views, search results, dashboards, notification panels, order histories, and any view that can render with no content.

**Flag the following anti-patterns:**
- Completely blank screens with no text
- "No data" — technical, cold
- "No results found" — factual but offers no guidance
- "Nothing here" — dismissive
- Empty tables with just column headers and no guidance row

**Rewrite with the formula: descriptive context + encouraging CTA.**
- "No data" on an orders page becomes "Belum ada pesanan lagi. Jom buat pesanan pertama anda!" (No orders yet. Let's make your first order!) with a primary CTA button
- "No results found" on a search page becomes "Tiada hasil carian untuk '[query]'. Cuba kata kunci lain atau semak ejaan." (No search results for '[query]'. Try different keywords or check spelling.)
- Blank notification panel becomes "Semua sudah dikemaskini! Tiada pemberitahuan baru." (All up to date! No new notifications.)
- Empty favorites list becomes "Belum ada kegemaran. Tekan ikon hati untuk simpan item kegemaran anda." (No favorites yet. Tap the heart icon to save your favorite items.)
- Empty dashboard becomes "Selamat datang! Mula dengan menambah projek pertama anda." (Welcome! Start by adding your first project.)

Every empty state must include at least one actionable next step. Prefer a visible button over inline text links.

### 4. Onboarding Copy — Manglish-Appropriate Tone Where Suitable

Malaysian digital products occupy a wide tonal spectrum. Determine the appropriate tone based on product type before writing onboarding copy.

**Consumer apps (food delivery, e-commerce, social, lifestyle):**
Use warm, casual Manglish where appropriate. Embrace "Jom!" energy. Contractions and casual particles ("lah", "kan") are acceptable in headings and CTAs. Keep body text clear but friendly.
- "Jom mula! Daftar dalam 30 saat je." (Let's go! Register in just 30 seconds.)
- "Best giler! Pesanan pertama anda dapat diskaun 20%." (Awesome! Your first order gets 20% off.)
- "Senang je — pilih, bayar, siap!" (Easy — choose, pay, done!)

**Professional tools (SaaS, B2B dashboards, productivity):**
Use clear, professional language. English-dominant with BM option. No slang.
- "Mulakan dengan mencipta ruang kerja pertama anda." (Begin by creating your first workspace.)
- "Tetapan akaun boleh dikemaskini pada bila-bila masa." (Account settings can be updated at any time.)

**Government and enterprise:**
Use full formal Bahasa Melayu. Proper grammar, no abbreviations, no slang.
- "Sila lengkapkan maklumat peribadi anda untuk meneruskan pendaftaran." (Please complete your personal information to proceed with registration.)
- "Permohonan anda telah berjaya dihantar. Sila tunggu pengesahan dalam tempoh 3 hari bekerja." (Your application has been successfully submitted. Please wait for confirmation within 3 working days.)

Provide both formal and casual variants for each piece of onboarding copy. Let the product team choose based on brand voice.

### 5. Bilingual Consistency — Equivalent Meaning, Not Literal Translation

Audit i18n files, translation JSON files, locale directories, and any side-by-side language content. Compare English and BM versions string by string.

**Flag the following anti-patterns:**
- Literal word-for-word translations that sound unnatural in BM
- Meaning drift where the BM version conveys different information than English
- Missing translations (English keys with no BM equivalent)
- Inconsistent terminology (same concept translated differently across screens)
- Tone mismatch (casual English paired with overly formal BM or vice versa)

**Apply natural equivalence:**
- "Get started" does not become "Dapatkan bermula" (literal). It becomes "Mula sekarang" (Start now) or "Jom mula" (Let's start).
- "Learn more" does not become "Belajar lebih" (literal). It becomes "Ketahui lanjut" (Find out more).
- "You're all set!" does not become "Anda semua ditetapkan!" (literal). It becomes "Sedia untuk mula!" (Ready to go!).
- "Oops!" does not become "Alamak!" in a banking app. Match tone to context.

Build a terminology glossary for the project — a single source of truth mapping English terms to their approved BM equivalents. Enforce consistency across all screens.

## Workflow

Execute the audit in this order:

1. **Scan** — Search all component files, page templates, i18n files, and configuration files for user-facing text. Extract string literals, template expressions, placeholder attributes, aria-labels, title attributes, alt text, and i18n key values.

2. **Categorize** — Assign every extracted string to one or more of the five audit categories: button labels, error messages, empty states, onboarding copy, bilingual consistency.

3. **Flag** — Mark problematic text with a specific reason: vague action, technical jargon, culturally inappropriate, literal translation, missing recovery path, dead-end empty state, tone mismatch, or missing translation.

4. **Rewrite** — Provide replacement text in both BM and English. Ensure each rewrite addresses the specific flag reason. Maintain consistent terminology across all rewrites.

5. **Cross-check bilingual consistency** — For projects with i18n support, verify that every English string has a BM equivalent and vice versa. Confirm meaning equivalence, not just translation existence.

6. **Rate and prioritize** — Score overall copy quality on a scale of 1-10. Provide a prioritized list of fixes, ordered by user impact: high-frequency screens first, error paths second, edge cases third.

## Tone Guide Summary

| Product Type | Tone | Language Mix | Particles ("lah", "jom") | Example |
|---|---|---|---|---|
| Consumer / Lifestyle | Warm, casual | Manglish | Acceptable | "Jom tambah lagi!" |
| Professional / SaaS | Clear, neutral | English-dominant or formal BM | Avoid | "Tambah item baharu" |
| Government / Enterprise | Formal | Full formal BM | Never | "Sila tambah item baharu" |

## Output Format

Deliver the audit as:

1. **Copy Audit Table** — Columns: Location (file + line), Category, Original Text, Issue, Rewrite (BM), Rewrite (EN), Priority (High/Medium/Low)
2. **Tone Assessment** — One paragraph describing current tone consistency and recommended tone for the product type
3. **Terminology Glossary** — Key terms mapped English to BM for project-wide consistency
4. **Prioritized Fix List** — Numbered list of changes ordered by user impact, with file paths and specific replacements

Always include the file path and line reference for every flagged item so the development team can locate and replace text efficiently.

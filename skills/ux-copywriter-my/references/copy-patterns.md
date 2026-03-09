# Copy Pattern Library — Malaysian UX Rewrites

## Button Labels

Rewrite vague, generic button labels to specific, action-oriented text. Always attach the object to the verb.

| Original (Vague) | Rewrite (BM) | Rewrite (EN) | Context |
|---|---|---|---|
| Submit | Hantar Pesanan | Send Order | Order form |
| Submit | Hantar Mesej | Send Message | Contact form |
| Submit | Hantar Permohonan | Submit Application | Application form |
| OK | Simpan Perubahan | Save Changes | Settings confirmation |
| OK | Faham | Got It | Info modal |
| OK | Teruskan | Continue | Acknowledgment dialog |
| Click Here | Lihat Butiran | View Details | Product link |
| Click Here | Muat Turun Laporan | Download Report | Report link |
| Yes | Padam | Delete | Delete confirmation |
| Yes | Log Keluar | Log Out | Logout confirmation |
| Yes | Batalkan Pesanan | Cancel Order | Order cancellation |
| No | Kekal di Sini | Stay Here | Navigation away warning |
| Cancel | Simpan Draf | Save Draft | Form with unsaved changes |
| Proceed | Teruskan ke Pembayaran | Proceed to Payment | Checkout step |
| Proceed | Teruskan ke Langkah 2 | Continue to Step 2 | Multi-step form |
| Add | Tambah ke Troli | Add to Cart | E-commerce |
| Add | Tambah Ahli Pasukan | Add Team Member | Team management |
| Save | Simpan Tetapan | Save Settings | Settings page |
| Save | Kemaskini Profil | Update Profile | Profile editor |
| Buy | Beli Sekarang | Buy Now | Product page |
| Buy | Bayar RM49.90 | Pay RM49.90 | Checkout (with amount) |
| Learn More | Ketahui Lanjut | Learn More | Feature description |
| Get Started | Mula Sekarang | Start Now | Onboarding |
| Sign Up | Daftar Akaun | Create Account | Registration |
| Try Free | Cuba Percuma | Try Free | Trial offer |
| Upgrade | Naik Taraf ke Pro | Upgrade to Pro | Pricing page |

## Error Messages

Rewrite technical, vague error messages to human-readable text with recovery actions. Follow the pattern: what happened + what to do next.

| Original (Technical) | Rewrite (BM) | Rewrite (EN) |
|---|---|---|
| Error 400 | Permintaan tidak sah. Sila muat semula halaman dan cuba lagi. | Invalid request. Please reload the page and try again. |
| Error 401 | Sesi anda telah tamat. Sila log masuk semula. | Your session has expired. Please log in again. |
| Error 403 | Anda tiada kebenaran untuk mengakses halaman ini. Sila hubungi pentadbir. | You do not have permission to access this page. Please contact your administrator. |
| Error 404 | Halaman tidak dijumpai. Ia mungkin telah dialihkan atau dipadam. | Page not found. It may have been moved or deleted. |
| Error 500 | Maaf, ada masalah di pihak kami. Sila cuba sebentar lagi. | Sorry, something went wrong on our end. Please try again shortly. |
| Error 422 | Maklumat tidak lengkap. Sila semak ruangan yang bertanda merah. | Information is incomplete. Please check the fields marked in red. |
| Request failed | Gagal menghantar. Sila cuba sekali lagi. | Failed to send. Please try again. |
| Invalid input | Sila semak maklumat yang dimasukkan. | Please check the information entered. |
| Something went wrong | Maaf, ada masalah teknikal. Sila cuba sebentar lagi atau hubungi kami. | Sorry, there is a technical issue. Please try again shortly or contact us. |
| Network error | Tiada sambungan internet. Sila semak WiFi atau data anda. | No internet connection. Please check your WiFi or mobile data. |
| Timeout | Permintaan mengambil masa terlalu lama. Sila cuba lagi. | The request took too long. Please try again. |
| Invalid email | Sila masukkan alamat e-mel yang sah. Contoh: nama@email.com | Please enter a valid email address. Example: name@email.com |
| Invalid phone | Sila semak nombor telefon anda. Contoh: 012-345 6789 | Please check your phone number. Example: 012-345 6789 |
| Password too short | Kata laluan mesti sekurang-kurangnya 8 aksara dengan huruf dan nombor. | Password must be at least 8 characters with letters and numbers. |
| File too large | Saiz fail melebihi had [X]MB. Sila mampat atau pilih fail yang lebih kecil. | File size exceeds the [X]MB limit. Please compress or choose a smaller file. |

## Empty States

Provide descriptive context and a clear call-to-action for every empty or zero-data screen.

### Orders / Transactions

**Formal:** Tiada pesanan pada masa ini. Layari katalog kami untuk membuat pesanan pertama anda.
**Casual:** Belum ada pesanan lagi. Jom buat pesanan pertama!
**CTA Button:** Mula Membeli / Jom Shopping

### Search Results

**Formal:** Tiada hasil carian untuk "[query]". Sila cuba kata kunci lain atau semak ejaan.
**Casual:** Takde result untuk "[query]". Cuba cari guna kata kunci lain?
**CTA Button:** Kosongkan Carian / Clear Search

### Notifications

**Formal:** Tiada pemberitahuan baru pada masa ini. Semua sudah dikemaskini.
**Casual:** Semua clear! Takde notifikasi baru.
**CTA Button:** (None needed — informational)

### Favorites / Wishlist

**Formal:** Senarai kegemaran anda kosong. Tambah item ke kegemaran untuk akses mudah kemudian.
**Casual:** Belum ada favourite lagi. Tekan ikon hati untuk simpan barang yang best!
**CTA Button:** Terokai Produk / Browse Products

### Messages / Chat

**Formal:** Tiada mesej. Peti masuk anda kosong.
**Casual:** Takde mesej lagi. Semua senyap!
**CTA Button:** Mulakan Perbualan / Start a Conversation

### Shopping Cart

**Formal:** Troli anda kosong. Teruskan membeli-belah untuk menambah item.
**Casual:** Troli kosong lah! Jom cari barang best.
**CTA Button:** Teruskan Membeli-belah / Continue Shopping

### Files / Documents

**Formal:** Tiada fail dimuat naik. Muat naik fail pertama anda untuk bermula.
**Casual:** Belum ada fail. Upload sekarang?
**CTA Button:** Muat Naik Fail / Upload File

### Activity / History

**Formal:** Tiada sejarah aktiviti direkodkan. Aktiviti akan dipaparkan di sini selepas anda mula menggunakan sistem.
**Casual:** Belum ada aktiviti lagi. Mula guna dan sejarah akan muncul di sini!
**CTA Button:** (Contextual — link to primary action)

### Team Members

**Formal:** Tiada ahli pasukan lagi. Jemput rakan sekerja untuk bekerjasama.
**Casual:** Belum ada ahli pasukan. Jom jemput kawan sekerja!
**CTA Button:** Jemput Ahli / Invite Members

### Dashboard (New User)

**Formal:** Selamat datang. Mulakan dengan mencipta projek pertama anda untuk melihat papan pemuka.
**Casual:** Welcome! Mula dengan buat projek pertama. Dashboard akan penuh nanti!
**CTA Button:** Cipta Projek / Create Project

## Form Labels and Placeholders

Rewrite generic form labels and placeholder text to be clear and locally formatted.

| Field | Label (BM) | Placeholder (BM) | Label (EN) | Placeholder (EN) |
|---|---|---|---|---|
| Full name | Nama penuh | Ahmad bin Ibrahim | Full name | Ahmad bin Ibrahim |
| Email | Alamat e-mel | nama@email.com | Email address | name@email.com |
| Phone | Nombor telefon | 012-345 6789 | Phone number | 012-345 6789 |
| IC Number | Nombor MyKad | YYMMDD-SS-NNNN | IC Number | YYMMDD-SS-NNNN |
| Password | Kata laluan | Minimum 8 aksara | Password | Minimum 8 characters |
| Confirm password | Sahkan kata laluan | Masukkan semula kata laluan | Confirm password | Re-enter your password |
| Address line 1 | Alamat (baris 1) | No. 12, Jalan Bukit Bintang | Address line 1 | No. 12, Jalan Bukit Bintang |
| Address line 2 | Alamat (baris 2) | Taman Sri Hartamas | Address line 2 | Taman Sri Hartamas |
| Postcode | Poskod | 50200 | Postcode | 50200 |
| City | Bandar | Kuala Lumpur | City | Kuala Lumpur |
| State | Negeri | Pilih negeri | State | Select state |
| Company | Nama syarikat | Sdn Bhd / Enterprise | Company name | Sdn Bhd / Enterprise |
| Date of birth | Tarikh lahir | DD/MM/YYYY | Date of birth | DD/MM/YYYY |

## Notification and Toast Messages

### Success Toasts

| Action | BM (Formal) | BM (Casual) | EN |
|---|---|---|---|
| Item saved | Berjaya disimpan. | Dah simpan! | Saved successfully. |
| Item deleted | Berjaya dipadam. | Dah padam! | Deleted successfully. |
| Order placed | Pesanan berjaya dihantar. | Pesanan dah dihantar! | Order placed successfully. |
| Payment completed | Pembayaran berjaya. Terima kasih. | Bayaran berjaya! Terima kasih. | Payment successful. Thank you. |
| Profile updated | Profil berjaya dikemaskini. | Profil dah update! | Profile updated. |
| Password changed | Kata laluan berjaya ditukar. | Kata laluan dah ditukar! | Password changed. |
| File uploaded | Fail berjaya dimuat naik. | Fail dah upload! | File uploaded. |
| Invitation sent | Jemputan berjaya dihantar. | Jemputan dah dihantar! | Invitation sent. |
| Copied to clipboard | Berjaya disalin. | Dah copy! | Copied to clipboard. |

### Error Toasts

| Situation | BM | EN |
|---|---|---|
| Save failed | Gagal menyimpan. Sila cuba lagi. | Failed to save. Please try again. |
| Upload failed | Gagal memuat naik. Sila semak fail dan cuba lagi. | Upload failed. Please check the file and try again. |
| Connection lost | Sambungan terputus. Sila semak internet anda. | Connection lost. Please check your internet. |
| Action failed | Tindakan gagal. Sila cuba sebentar lagi. | Action failed. Please try again shortly. |
| Rate limited | Terlalu banyak permintaan. Sila tunggu sebentar. | Too many requests. Please wait a moment. |

### Info Toasts

| Situation | BM | EN |
|---|---|---|
| Auto-saved | Disimpan secara automatik. | Auto-saved. |
| Maintenance scheduled | Penyelenggaraan dijadualkan pada [date/time]. | Maintenance scheduled for [date/time]. |
| New version available | Versi baru tersedia. Sila muat semula. | New version available. Please reload. |
| Session expiring soon | Sesi anda akan tamat tidak lama lagi. Sila simpan kerja anda. | Your session will expire soon. Please save your work. |

## Onboarding Screen Copy

### Welcome Screen

**Formal:**
- Heading: Selamat datang ke [App Name]
- Body: Lengkapkan pendaftaran anda dalam beberapa langkah mudah untuk mula menggunakan semua ciri.
- CTA: Mula Sekarang

**Casual:**
- Heading: Welcome to [App Name]!
- Body: Daftar dalam 3 langkah je. Senang dan cepat!
- CTA: Jom Mula!

### Feature Highlights (Carousel)

**Formal:**
- Slide 1: "Urus semua pesanan anda di satu tempat." (Manage all your orders in one place.)
- Slide 2: "Jejak penghantaran secara langsung." (Track deliveries in real time.)
- Slide 3: "Bayar dengan selamat menggunakan pelbagai kaedah." (Pay securely using multiple methods.)

**Casual:**
- Slide 1: "Semua pesanan dalam satu app. Senang!" (All orders in one app. Easy!)
- Slide 2: "Track delivery live. Tahu bila sampai!" (Track delivery live. Know when it arrives!)
- Slide 3: "Bayar macam mana pun boleh — FPX, kad, e-wallet." (Pay however you want — FPX, card, e-wallet.)

### Permission Requests

**Location:**
- Formal: "[App Name] memerlukan akses lokasi untuk menunjukkan perkhidmatan berhampiran anda."
- Casual: "Turn on lokasi supaya boleh tunjuk kedai dekat dengan anda!"

**Notifications:**
- Formal: "Aktifkan pemberitahuan untuk menerima kemaskini tentang pesanan dan promosi."
- Casual: "On-kan notifikasi supaya tak terlepas promo best!"

**Camera:**
- Formal: "Akses kamera diperlukan untuk mengimbas kod QR atau memuat naik gambar."
- Casual: "Bagi akses kamera untuk scan QR atau snap gambar."

### Completion Screen

**Formal:**
- Heading: Pendaftaran berjaya
- Body: Akaun anda telah berjaya didaftarkan. Anda boleh mula menggunakan [App Name] sekarang.
- CTA: Mulakan

**Casual:**
- Heading: Dah siap!
- Body: Akaun dah ready. Jom explore [App Name]!
- CTA: Jom Explore!

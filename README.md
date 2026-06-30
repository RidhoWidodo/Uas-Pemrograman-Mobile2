# Ujian Akhir Semester Pemrograman Mobile2 Project HOPPENOTE

 - **Nama : Muhammad Ridho Hafiedz**
 - **Nim : 312410195**
 - **Kelas : I241B**
 - **Mata Kuliah : Pemrograman Mobile 2**
 - **Dosen Pengampu : Donny Maulana, S.Kom., M.M.S.I**

# *Deskripsi*
Aplikasi "Hopefully NoteApps" merupakan aplikasi pencatat (note-taking) berbasis mobile yang dirancang untuk membantu pengguna menyimpan, mengelola, dan mencari catatan secara praktis dalam satu platform. Aplikasi ini mengusung identitas visual dengan warna dominan oranye dan ungu, serta tagline "Don't let your inspiration fade away" yang menggambarkan fungsi utamanya sebagai wadah untuk menangkap ide dan informasi penting agar tidak hilang.

Secara fungsional, alur penggunaan aplikasi ini terbagi menjadi empat tahap utama. Pertama, splash screen sebagai tampilan pembuka yang memuat proses inisialisasi sistem, termasuk permintaan akses lokasi perangkat. Kedua, welcome screen yang menyajikan pilihan navigasi awal bagi pengguna baru maupun pengguna lama. Ketiga, halaman login sebagai gerbang autentikasi yang mewajibkan pengguna memasukkan e-mail dan kata sandi sebelum dapat mengakses fitur utama. Keempat, halaman utama (home) yang menjadi pusat aktivitas pengguna, dilengkapi dengan kolom pencarian untuk menelusuri catatan berdasarkan judul, daftar catatan yang tersimpan dalam bentuk kartu, serta tombol untuk menambahkan catatan baru.

Dari sisi desain antarmuka, aplikasi ini menerapkan prinsip kesederhanaan (simplicity) dengan tata letak yang bersih, penggunaan ruang kosong yang cukup, dan elemen interaktif yang mudah dikenali, sehingga mendukung kemudahan penggunaan (usability) bagi pengguna baru sekalipun.

***1. Splash Screen***

Layar pertama yang muncul saat aplikasi dibuka. Berisi logo aplikasi berbentuk dua blok oranye yang disusun menyerupai huruf, dengan nama "Hopefully" dan subjudul "NoteApps" di bawahnya. Tampilan masih kosong/loading dengan latar gradasi putih-abu. Di bagian bawah layar muncul teks kecil "Lokasi tidak ditemukan", yang mengindikasikan aplikasi mencoba mengakses lokasi perangkat namun gagal mendapatkannya saat proses loading berlangsung.

***2. Welcome Screen***

Setelah proses loading selesai, tampil halaman selamat datang dengan logo dan nama aplikasi yang sama di tengah layar. Di bagian bawah terdapat dua tombol pilihan aksi:
 - "Masuk" — untuk pengguna yang sudah memiliki akun
 - "Buat Akun" — untuk pengguna baru yang ingin mendaftar

***3. Halaman Login***

Setelah menekan tombol "Masuk", pengguna diarahkan ke form login berisi:
 - Judul "Welcome to, Hopefully NoteApps!" dengan deskripsi singkat fungsi aplikasi
 - Kolom input E-Mail
 - Kolom input Password
 - Link "Forget Password?" di pojok kanan untuk reset kata sandi
 - Tombol "Log In" untuk masuk ke akun
 - Link "Don't have an account? Sign Up" bagi yang belum punya akun

***4. Halaman Utama / Home dengan Kolom Pencarian***

Setelah berhasil login, pengguna masuk ke halaman utama yang menampilkan:
 - Header dengan ikon dan nama "Hopefully NoteApps" di kiri, serta tombol "pilih" di kanan  - atas (untuk mode seleksi catatan)
 - Judul sambutan "Welcome Hoppe Note" beserta tagline ajakan menulis catatan
 - Kolom pencarian dengan ikon kaca pembesar dan placeholder text "Cari judul catatan..."
 - berfungsi untuk mencari catatan berdasarkan judul
 - Daftar catatan yang sudah dibuat, ditampilkan dalam bentuk kartu (contoh: kartu berjudul "Biodata Mahasiswa")
 - Tombol mengambang "Add a new note" di bagian bawah untuk membuat catatan baru

# *Kesimpulan*
Berdasarkan hasil pengamatan terhadap alur tampilan aplikasi Hopefully NoteApps, dapat disimpulkan bahwa aplikasi ini telah menerapkan struktur navigasi yang runtut dan logis, dimulai dari proses pengenalan aplikasi (splash dan welcome screen), dilanjutkan dengan proses autentikasi pengguna (login), hingga akhirnya pengguna dapat mengakses fitur inti berupa pengelolaan dan pencarian catatan pada halaman utama.

Penerapan fitur kolom pencarian pada halaman utama menunjukkan bahwa aplikasi ini telah mempertimbangkan aspek efisiensi pengguna, terutama ketika jumlah catatan yang tersimpan semakin banyak. Selain itu, adanya indikator status seperti pesan "Lokasi tidak ditemukan" pada splash screen mengindikasikan bahwa aplikasi memiliki mekanisme penanganan error (error handling) sederhana, meskipun fitur lokasi tersebut belum diketahui secara pasti relevansinya dengan fungsi utama aplikasi sebagai note-taking app.

Secara keseluruhan, desain dan alur aplikasi Hopefully NoteApps sudah cukup representatif untuk sebuah aplikasi pencatat sederhana, dengan antarmuka yang intuitif dan proses penggunaan yang tidak membingungkan bagi pengguna baru.

# *Link Keseluruhan*
 - Link Figma https://www.figma.com/files/team/1559004825835209342/recents-and-sharing?fuid=1559004823940344306
 - Link Click Up https://app.clickup.com/90181772733/v/b/li/901811777213
 - Link Video https://drive.google.com/drive/folders/1d0agk6Wypa5pONi5tyYKhdyIXLySb1kb

# *Click UP*
<img width="958" height="509" alt="image" src="https://github.com/user-attachments/assets/cfc047e9-9486-4721-900c-35d59e7fd3a5" />
<img width="958" height="515" alt="image" src="https://github.com/user-attachments/assets/5084f3b3-7989-4322-8198-d3cf5b031653" />

# *Storyboard*
![Image](https://github.com/user-attachments/assets/b3c38788-5911-41c8-89ee-af2a103a616f)
![Image](https://github.com/user-attachments/assets/eba6169e-b42d-436f-9dd5-17aa4c216fb5)
![Image](https://github.com/user-attachments/assets/cce36979-3637-43d9-a0c6-ec983f338151)
![Image](https://github.com/user-attachments/assets/d9ec4687-bac9-4e28-8558-583a8098d39d)

# *Mockup*
![Image](https://github.com/user-attachments/assets/21d75956-d49f-4d28-a097-85ae8da505fb)

# *UI Desain*
![Image](https://github.com/user-attachments/assets/1582896b-7360-47e0-91e5-051e4eda24bc)
![Image](https://github.com/user-attachments/assets/8f9bc931-6b87-423e-8590-364f16f00a39)
![Image](https://github.com/user-attachments/assets/eb61bed1-4f31-4c30-ac2d-05d28c76fe01)
![Image](https://github.com/user-attachments/assets/89c126bf-77fc-413c-90f1-bcdc59672bc0)
![Image](https://github.com/user-attachments/assets/eeb15c8f-7baf-4382-8bf9-0b2591ab66a9)
![Image](https://github.com/user-attachments/assets/93847b43-54d5-4407-a32b-4dc279a89998)
![Image](https://github.com/user-attachments/assets/33824170-58c6-4f6a-b67b-c2b211143dc8)
![Image](https://github.com/user-attachments/assets/3567402b-ad11-41fa-b2a1-1b06695b0826)

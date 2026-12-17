# Jalur pembaruan PAY POINT

Repo ini hanya berisi berkas rilis PAY POINT untuk komputer toko: installer `.exe`, `.blockmap`
untuk pembaruan sebagian, serta `latest.yml` dan `latest.yml.sig` yang dibaca aplikasi.

- Jangan menyunting atau menghapus `latest.yml` dan `.sig`-nya. Keduanya ditandatangani, dan
  aplikasi menolak manifes yang isinya berubah walau satu huruf.
- Berkas di sini publik dan memang untuk diunduh. Data toko tidak pernah ikut ke repo ini.
- Yang menerbitkan rilis menjalankan `npm run rilis` dari repo aplikasi PAY POINT.

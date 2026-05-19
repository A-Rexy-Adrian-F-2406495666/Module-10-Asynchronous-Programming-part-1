## Experiment 1.2: Understanding how it works

![alt text](assets/images_1_2.png)

![alt text](assets/images_1_2_terminal.png)

Hasil eksekusi program akan menampilkan pesan "hey hey" terlebih dahulu, diikuti oleh "howdy!", jeda waktu (sekitar 2 detik), dan diakhiri dengan "done!". Hal ini terjadi karena pemanggilan `spawner.spawn(...)` tidak langsung menjalankan blok kode asinkron di dalamnya, melainkan hanya membungkus *future* menjadi sebuah *task* dan mengirimkannya ke dalam antrean (*ready_queue*). Oleh karena itu, program akan melanjutkan eksekusi ke baris kode sinkron di bawahnya terlebih dahulu, yaitu mencetak pesan "hey hey".

Blok kode asinkron baru mulai dijalankan ketika fungsi `executor.run()` dipanggil. Pada tahap ini, *executor* mengambil *task* dari antrean dan melakukan *polling* terhadap *future*. Saat *polling* pertama, program mencetak "howdy!", lalu eksekusi tertunda karena `TimerFuture` belum selesai. Setelah durasi timer habis, fungsi wake dipanggil untuk memasukkan kembali *task* ke antrean sehingga *executor* dapat melakukan *polling* kedua. Pada *polling* inilah eksekusi dilanjutkan hingga program mencetak pesan "done!" dan *future* selesai dijalankan.

## Experiment 1.3: Multiple Spawn and Removing Drop

### Output terminal

**Peran dan Korelasi Spawner, Executor, dan Drop**

**Spawner** berfungsi untuk membungkus *future* menjadi sebuah *task* baru dan memasukannya ke dalam antrean (*channel*). **Executor** kemudian mengambil *task* tersebut dari antrean dan memanggil fungsi *poll* untuk menjalankannya. Secara korelasi, Spawner berperan sebagai pengirim pekerjaan, Executor sebagai pemroses pekerjaan, dan fungsi **Drop** digunakan untuk menutup akses pengiriman pada Spawner asli. Sinyal dari *drop* ini sangat penting agar Executor tahu bahwa tidak ada lagi *task* baru yang akan datang dari luar antrean.

![alt text](assets/images_1_3.png)
![alt text](assets/images_1_3_terminal.png)


**Efek Multiple Spawn dan Menghapus `drop(spawner)`**

Ketika kita melakukan *multiple spawn*, beberapa *task* akan masuk ke antrean. Karena bersifat asinkron, Executor dapat berpindah-pindah dalam mem-*poll* *task* yang ada. Hasilnya, pesan awal (seperti "howdy!") dari semua *task* akan dicetak berurutan dengan cepat, lalu semuanya akan tertahan oleh *timer* secara bersamaan, dan akhirnya mencetak pesan selesai ("done!") hampir di waktu yang bersamaan pula.

Namun, jika `drop(spawner)` **dihapus**, program tidak akan otomatis berhenti setelah semua *task* selesai. Program akan *hang* (terus berjalan tanpa henti) di terminal karena *channel* komunikasi tidak pernah ditutup. Akibatnya, `executor.run()` akan terus menunggu di bagian `ready_queue.recv()` karena sistem mengira masih ada kemungkinan *task* baru yang akan dikirimkan oleh Spawner.

![alt text](assets/images_1_3_2.png)
![alt text](assets/images_1_3_terminal2.png)
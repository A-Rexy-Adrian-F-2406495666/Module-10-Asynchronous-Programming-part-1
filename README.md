## Experiment 1.2: Understanding how it works

![alt text](assets/images_1_2.png)

![alt text](assets/images_1_2_terminal.png)

Hasil eksekusi program akan menampilkan pesan "hey hey" terlebih dahulu, diikuti oleh "howdy!", jeda waktu (sekitar 2 detik), dan diakhiri dengan "done!". Hal ini terjadi karena pemanggilan `spawner.spawn(...)` tidak langsung menjalankan blok kode asinkron di dalamnya, melainkan hanya membungkus *future* menjadi sebuah *task* dan mengirimkannya ke dalam antrean (*ready_queue*). Oleh karena itu, program akan melanjutkan eksekusi ke baris kode sinkron di bawahnya terlebih dahulu, yaitu mencetak pesan "hey hey".

Blok kode asinkron baru mulai dijalankan ketika fungsi `executor.run()` dipanggil. Pada tahap ini, *executor* mengambil *task* dari antrean dan melakukan *polling* terhadap *future*. Saat *polling* pertama, program mencetak "howdy!", lalu eksekusi tertunda karena `TimerFuture` belum selesai. Setelah durasi timer habis, fungsi wake dipanggil untuk memasukkan kembali *task* ke antrean sehingga *executor* dapat melakukan *polling* kedua. Pada *polling* inilah eksekusi dilanjutkan hingga program mencetak pesan "done!" dan *future* selesai dijalankan.
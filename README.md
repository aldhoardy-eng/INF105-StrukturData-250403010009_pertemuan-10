# Modul Praktikum 10: Implementasi Binary Search Tree (BST) & Simulasi Rotasi AVL

## Identitas Mahasiswa
* **Nama:** Reginaldo Haryanto Ardi
* **NIM:** 250403010009
* **Mata Kuliah:** INF 105 Struktur Data

## Dokumentasi & Bukti Eksekusi

### 1. Hasil Eksekusi Program Utama
![Hasil Eksekusi Program 1](hasil_eksekusi_1.png.png)

### 2. Hasil Pengujian Otomatis (`unittest`)
![Hasil Eksekusi Program Test 2](hasil_unittest_2.png.png)

## Jawaban Pertanyaan Analisis

### Pertanyaan Analisis 1 (`inorder_traversal` selalu ascending)
Penelusuran In-Order mengikuti urutan **Left – Node – Right**. Pada BST, semua nilai di *subtree* kiri selalu lebih kecil daripada simpul saat ini, dan semua nilai di *subtree* kanan selalu lebih besar. Karena *subtree* kiri dikunjungi lebih dulu, lalu simpul induk, lalu *subtree* kanan secara rekursif, elemen yang dicatat selalu terurut naik (*ascending*) tanpa bergantung pada urutan penyisipan awal.

### Pertanyaan Analisis 2 (In-Order Predecessor pada penghapusan 2 anak)
**In-Order Predecessor** terletak pada simpul dengan nilai **terbesar di *subtree* kiri** dari simpul yang akan dihapus (atau simpul paling kanan pada *subtree* kiri). Mengganti nilai simpul yang dihapus dengan *In-Order Predecessor* (atau *In-Order Successor*) tetap menjaga validitas BST karena nilai tersebut lebih besar dari seluruh isi *subtree* kiri (yang tersisa) dan lebih kecil dari seluruh isi *subtree* kanan, sehingga aturan `kiri < induk < kanan` tetap terpenuhi.

### Pertanyaan Analisis 3 (Mengapa Red-Black Tree dipilih di `std::map` / `TreeMap` dibanding AVL Tree)
AVL Tree menjaga keseimbangan yang sangat ketat (*balance factor* di `{-1, 0, 1}`), sehingga tinggi pohon sangat rendah dan pencarian sedikit lebih cepat—tetapi penyisipan dan penghapusan bisa memicu lebih banyak rotasi. **Red-Black Tree** memiliki aturan keseimbangan yang sedikit lebih longgar (tinggi maksimal sekitar $2\log_2(n+1)$), sehingga memerlukan **lebih sedikit rotasi saat `insert` dan `delete`**. Untuk struktur *key-value* umum dengan operasi tulis/hapus yang sering, keseimbangan antara baca dan tulis pada Red-Black Tree lebih efisien secara keseluruhan.
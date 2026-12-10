# Modul Praktikum 10: Implementasi Binary Search Tree (BST) & Simulasi Rotasi AVL

## Identitas Mahasiswa
* **Nama:** Reginaldo Haryanto Ardi
* **NIM:** 250403010009
* **Mata Kuliah:** INF 105 Struktur Data

---

## Dokumentasi & Bukti Eksekusi

### 1. Hasil Eksekusi Program Utama
![Hasil Eksekusi Program 1](hasil_eksekusi_1.png.png)

### 2. Hasil Pengujian Otomatis (`unittest`)
![Hasil Eksekusi Program Test 2](hasil_unittest_2.png.png)

---

## Diagram Rotasi AVL

Rotasi AVL digunakan untuk menjaga keseimbangan tinggi pohon BST tanpa mengubah urutan penelusuran *In-Order* (`kiri < induk < kanan`). Pada diagram di bawah ini:
* **Sub-pohon Kiri** = cabang di sisi kiri yang tetap mengikuti arah rotasi.
* **Sub-pohon Tengah** = cabang perantara di antara simpul yang berotasi yang dipindahkan agar urutan BST tetap benar.
* **Sub-pohon Kanan** = cabang di sisi kanan yang tetap mengikuti arah rotasi.

### 1. Left Rotation (`left_rotate(x)`) — Saat Pohon Condong ke Kanan
```text
   Sebelum left_rotate(x)                  Sesudah left_rotate(x)

          [ x ]                                 [ y ]
         /     \                               /     \
 [Sub-pohon     [ y ]          ===>     [ x ]     [Sub-pohon
    Kiri]       /   \                   /   \         Kanan]
       [Sub-pohon [Sub-pohon   [Sub-pohon [Sub-pohon
         Tengah]    Kanan]       Kiri]     Tengah]

Simpul y naik menjadi induk baru pada bagian pohon tersebut.

Simpul x turun menjadi anak kiri dari y.

Sub-pohon Tengah (yang tadinya anak kiri y) berpindah menjadi anak kanan x agar sifat urutan BST tetap terjaga.


2. Right Rotation (right_rotate(y)) — Saat Pohon Condong ke Kiri

Sebelum right_rotate(y)                 Sesudah right_rotate(y)

            [ y ]                               [ x ]
           /     \                             /     \
         [ x ]   [Sub-pohon    ===>     [Sub-pohon   [ y ]
         /   \      Kanan]                 Kiri]     /   \
 [Sub-pohon [Sub-pohon                        [Sub-pohon [Sub-pohon
    Kiri]    Tengah]                             Tengah]    Kanan]


Simpul x naik menjadi induk baru pada bagian pohon tersebut.

Simpul y turun menjadi anak kanan dari x.

Sub-pohon Tengah (yang tadinya anak kanan x) berpindah menjadi anak kiri y agar sifat urutan BST tetap terjaga.

Simpul x naik menjadi induk baru pada bagian pohon tersebut.

Simpul y turun menjadi anak kanan dari x.

Sub-pohon Tengah (yang tadinya anak kanan x) berpindah menjadi anak kiri y agar sifat urutan BST tetap terjaga.

def right_rotate(y):
    x = y.left
    sub_tengah = x.right

    x.right = y
    y.left = sub_tengah

    # Perbarui tinggi node jika menggunakan atribut height
    return x


def left_rotate(x):
    y = x.right
    sub_tengah = y.left

    y.left = x
    x.right = sub_tengah

    # Perbarui tinggi node jika menggunakan atribut height
    return y

Jawaban Pertanyaan Analisis
Pertanyaan Analisis 1: Mengapa inorder_traversal Selalu Menghasilkan Urutan Ascending?
Aturan penelusuran In-Order selalu mengunjungi Sub-pohon Kiri -> Simpul Induk -> Sub-pohon Kanan. Karena pada Binary Search Tree seluruh nilai di sub-pohon kiri lebih kecil dari simpul induk dan seluruh nilai di sub-pohon kanan lebih besar dari simpul induk, urutan kunjungan tersebut secara alami membaca nilai dari yang terkecil hingga terbesar (ascending), meskipun data dimasukkan secara acak.

Pertanyaan Analisis 2: Mengapa In-Order Predecessor Digunakan Saat Menghapus Simpul dengan 2 Anak?
Saat simpul dengan 2 anak dihapus, kita butuh simpul pengganti agar struktur pohon tetap terhubung dan aturan BST tidak rusak. In-Order Predecessor adalah nilai terbesar yang berada di sub-pohon kiri simpul yang dihapus. Nilai ini tetap lebih kecil dari semua isi sub-pohon kanan sekaligus lebih besar atau sama dengan sisa nilai di sub-pohon kiri, sehingga urutan BST tetap valid setelah simpul pengganti dipindahkan.

Pertanyaan Analisis 3: Perbandingan Skewed BST vs Balanced BST / Rotasi AVLJika data masuk secara berurutan (misalnya 10, 20, 30, 40, ...), BST biasa akan menjadi skewed (condong ke satu sisi seperti linked list) dengan tinggi mendekati $N$, sehingga waktu pencarian atau penyisipan dapat memburuk menjadi $O(N)$. Sebaliknya, pada pohon yang seimbang melalui rotasi AVL, selisih tinggi anak kiri dan kanan dikendalikan sehingga tinggi pohon tetap mendekati $O(\log N)$ dan operasi tetap berjalan cepat.


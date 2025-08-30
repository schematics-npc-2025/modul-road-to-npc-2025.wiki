## Daftar Isi
- [Control Flow](#control-flow)
- [Percabangan](#percabangan)
    - [If](#percabangan-if)
    - [If-Else](#percabangan-if-else)
    - [If-Else if](#percabangan-if-else-if)
    - [Switch-Case](#percabangan-switch-case)
    - [Operator Kondisional ( ? : )](#operator-kondisional--)

***

# Control Flow
Control Flow adalah cara kita mengatur jalannya pernyataan, instruksi, dan pemanggilan fungsi  suatu program. Tanpa control flow, program kita hanya bergerak dari atas ke bawah saja (**sequential**). Control flow bahasa C++ ada 2, yaitu percabangan (**selection**) dan perulangan (**repetition**). Di Modul ini, kita akan memfokuskan pembahasan di percabangan terlebih dahulu.

[< Kembali ke Daftar Isi](#daftar-isi)

# Percabangan
Percabangan memungkinkan kita untuk menentukan kode manakah yang akan kita eksekusi berdasarkan suatu kondisi. Percabangan di bahasa C++ ada 4, yaitu `if`, `if-else`, `if-else if`, dan `switch`.

## Percabangan If

Sintaks yang digunakan dalam percabangan menggunakan `if` adalah sebagai berikut.

```cpp
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar

}
```

Cara kerja percabangan `if` yaitu memeriksa dan mengevaluasi suatu kondisi untuk menentukan apakah instruksi selanjutnya dalam _bracket_ akan dijalankan atau tidak oleh program.
- Jika kondisi tersebut bernilai **TRUE (1)**, kode yang di dalam bracket akan **dieksekusi**. 
- Sebaliknya jika kondisi tersebut bernilai **FALSE (0)**, kode yang di dalam bracket **tidak akan dieksekusi**.


Sebagai contoh, di dashboard mobil terdapat indikator bahan bakar yang akan **menyala jika bahan bakar yang tersisa kurang dari level tertentu (misal kurang dari 10 liter)** dengan kondisi “Apakah bahan bakar kurang dari 10 liter?”.

Pada kasus ini terdapat kondisi
- **Jika bahan bakar kurang dari 10 liter** maka nyalakan lampu indikator.

```cpp
#include <iostream>
using namespace std;
int main()
{
    int gasoline = 3;
    if (gasoline < 10) //jika bahan bakar kurang dari 10 liter
    {
        // Apa yang perlu dilakukan ketika kondisi terpenuhi?
        cout << "Lampu Indikator menyala!\n";
    }
}
```

Output

```
Lampu Indikator menyala!
```

## Percabangan If-Else

Sintaks yang digunakan dalam percabangan menggunakan `if-else` adalah sebagai berikut.

```cpp
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar

} else {

    // Kode yang akan dieksekusi jika kondisi tersebut salah

}
```

Cara kerja percabangan `if-else` yaitu memeriksa kondisi dalam `if`.
- Jika kondisi tersebut bernilai **TRUE (1)**, Program akan **menjalankan kode di dalam bracket `if`**.
- Sebaliknya jika kondisi tersebut bernilai **FALSE (0)**, kode di dalam bracket **`else`** lah **yang akan dijalankan**.

Sebagai contoh, kita ingin mencari tahu apakah seseorang absen dari kelas atau tidak. **Apabila ia tidak hadir, maka absensinya akan dicoret (bernilai X)**, dan **apabila hadir, maka absensinya akan di centang (bernilai V)**.

Sehingga dari kasus tersebut, didapat dua alternatif kondisi.
- **Apabila ia hadir, maka muncul V**
- **Apabila ia tidak hadir, maka muncul X**

```cpp
#include <iostream>
#define DATANG 1
using namespace std;

int main()
{
    int hadir = DATANG;
    if (hadir) // Jika orang tersebut hadir
    {
        cout << "V\n";
    } else {
        cout << "X\n";
    }
}
```

Output

```
V
```

## Percabangan If-Else if

Sintaks yang digunakan dalam percabangan menggunakan `if-else if` adalah sebagai berikut.

```cpp
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar

}else if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut salah

}
// Boleh menambahkan else{} apabila perlu
```

Cara kerja percabangan `if-else` yaitu memeriksa kondisi dalam `if`.
- Jika kondisi tersebut bernilai **TRUE (1)**, Program akan **menjalankan kode di dalam bracket `if`**.
- Apabila kondisi pertama tidak memenuhi, maka ia akan memerika kondisi didalam `else-if`, apabila bernilai **TRUE (1)**, maka ia akan **menjalankan perintah dalam bracket tersebut**, apabila tidak maka ia akan menjalankan sequence selanjutnya.
- Apabila kita menyediakan statement else diakhir, maka ketika **seluruh kondisi** `if` dan `else-if` tidak memenuhi atau **FALSE (0)**, maka secara otomatis ia akan **menjalankan perintah di dalam `else`** tersebut.

Sebagai contoh, kita ingin mengetahui nilai ujian seorang siswa. Jika **nilainya ≥ 80 maka kategorinya Sangat Baik (A)**, jika **nilainya ≥ 60 maka kategorinya Cukup (B)**, dan jika **nilainya < 60 maka kategorinya Kurang (C)**.

```cpp
#include <iostream>
using namespace std;

int main() {
    int nilai = 70;
    if (nilai >= 80) {
        cout << "Sangat Baik (A)" << endl;
    } 
    else if (nilai >= 60) {
        cout << "Cukup (B)" << endl;
    } 
    else {
        cout << "Kurang (C)" << endl;
    }

    return 0;
}
```
Ouput
```
Cukup (B)
```

## Percabangan Switch-Case

Selain penggunaan statement `if` untuk memilih diantara banyak alternatif, terdapat pula statement `switch` yang memiliki fungsi yang sama, untuk memilih diantara banyak alternatif berdasarkan sebuah kondisi. Kondisi pada statemen `switch` berisi ekspresi yang dapat menggunakan sebuah variable tunggal bertipe int atau char yang akan diperiksa nilainya di setiap blok case.

Sintaks untuk Switch-Case:

```cpp
switch(ekspresi) {

    case ekspresi-konstan:
        statement;
        break;

    case ekspresi-konstan:
        statement;
        break;
  
    /* Anda bisa memiliki jumlah case sebanyak mungkin */

    /* Anda harus mengakhiri blok kode Switch-Case dengan "default",
       yaitu bagian kode yang akan dieksekusi jika tidak ada case yang memenuhi */

    default: 
        statement;
}
```

Setiap blok, case harus ditambahkan statement **``break``**, karena apabila tidak maka ia akan tetap menjalankan blok case di bawahnya hingga bertemu `break` lain atau pada akhir blok switch.

Contoh

```cpp
#include <iostream>
using namespace std;

int main()
{
    char platNomor;
    cout << "Masukkan huruf awal plat nomor anda: ";
    cin >> platNomor;

    switch(platNomor)
    {
        case 'L':
            cout << "Surabaya";
            break;

        case 'B':
            cout << "Jakarta";
            break;

        case 'D':
            cout << "Bandung";
            break;

        case 'N':
            cout << "Malang/Lumajang";
            break;

        default:
            cout << "Karakter plat nomor tidak diketahui";
    } 
    return 0;
}
```

Dalam contoh di atas, **ekspresi** yang digunakan adalah **PlatNomor**, di mana **case-case** nya adalah, huruf plat nomor tersebut, L, B, D, N, dan sebagainya.

## Operator Kondisional (` ? : `)

Operator kondisional mempunyai bentuk sintaks sebagai berikut:

```
(ekspresi/kondisi) ? (ekspresi jika TRUE) : (ekspresi jika FALSE);
```

Operator kondisional adalah satu-satunya operator ternary dalam bahasa C++. Operator kondisional bertingkah seperti layaknya percabangan `if - else`. Ekspresi/kondisi yang akan dievaluasi diletakkan sebelum tanda tanya (`?`). Apabila menghasilkan **TRUE**, maka program akan mengeksekusi bagian di **kiri** tanda titik dua. Jika **FALSE**, akan mengeksekusi bagian di **kanan** tanda titik dua.

Contoh:

Kita ingin mengecek kelulusan siswa dari nilai ujian akhir yang didapat. Jika **lebih dari sama dengan 75 maka dia lulus**. Jika **kurang dari 75 maka dia tidak lulus**.
```cpp
#include <iostream>
using namespace std;

int main()
{
    int nilai;
    
    cin >> nilai;
    cout << (nilai >= 75 ? "Lulus\n" : "Tidak Lulus\n");

    return 0;
}
```

Program di atas ekuivalen dengan:

```cpp
#include <iostream>
using namespace std;

int main()
{
    int nilai;
    
    cin >> nilai;
    if (nilai >= 75) {
        cout << "Lulus\n";
    } else {
        cout << "Tidak Lulus\n";
    }
    return 0;
}
```

[< Kembali ke Daftar Isi](#daftar-isi)
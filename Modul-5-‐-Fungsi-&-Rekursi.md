## Daftar Isi
- [Fungsi](#fungsi)
    - [Pendefinisian Fungsi](#pendefinisian-fungsi)
    - [Prototipe Fungsi](#prototipe-fungsi)
    - [Parameter Fungsi](#parameter-fungsi)
    - [Nilai *return* Fungsi](#nilai-return-fungsi)
- [Fungsi Rekursif](#fungsi-rekursif)
    - [*Recursive Case* dan *Base Case*](#recursive-case-dan-base-case)

***

# Fungsi

## Pengenalan Fungsi
Fungsi adalah blok kode yang dirancang untuk menjalankan tugas tertentu. Fungsi bisa menerima data masukan (input) dan mengembalikannya sebagai hasil (output), namun tidak selalu.

Secara garis besar, ada dua jenis fungsi:

1. Fungsi Pustaka Standar (Standard Library Functions): Ini adalah fungsi bawaan yang sudah ada dalam bahasa pemrograman, seperti cout dan cin di C++. Anda bisa langsung menggunakannya tanpa perlu membuatnya sendiri.

2. Fungsi Buatan Pengguna (User-defined Functions): Ini adalah fungsi yang Anda buat sendiri untuk menyelesaikan tugas spesifik dalam program Anda.

## Tujuan Fungsi
Tujuan utama membuat fungsi adalah agar program menjadi lebih rapi dan mudah diatur. Dengan fungsi, Anda bisa menggunakan kembali sekelompok kode yang sama tanpa harus menuliskannya berulang kali. Ini tidak hanya menghemat waktu, tetapi juga membuat perbaikan kesalahan (bug) menjadi lebih mudah, karena Anda hanya perlu memperbaikinya di satu tempat, yaitu di dalam fungsi tersebut.

## Pendefinisian Fungsi
Sebelum fungsi dapat digunakan dan bisa dipanggil, perlu dilakukan pendefinisan terlebih dahulu. **Pendefinisian** ditujukan untuk mendefinisikan apa yang fungsi tersebut lakukan ketika fungsi tersebut dipanggil.

Berikut adalah sintaks untuk melakukan pendefinisan fungsi:

```
<return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...)
{
    statement;
    statement;
    ...
    ...
    ...
}
```

Berikut adalah contoh fungsi untuk mencetak string **"Aku Sebuah Fungsi."**:

```cpp
void cetak()
{
    cout << "Aku Sebuah Fungsi\n";
}
 
int main()
{
    cetak();
    return 0;
}
```

## Prototipe Fungsi
Selain menggunakan pendefisian langsung seperti cara sebelumnya, fungsi juga dapat dibuat dengan prototipe. **Prototipe fungsi** (atau biasa disebut *interface* fungsi) adalah deklarasi dari sebuah fungsi tanpa definisinya. Deklarasi sebuah fungsi berisi return type, nama fungsi, dan parameter yang terlibat.

Untuk menuliskan prototipe fungsi, sintaksnya sebagai berikut:

```
// Deklarasi
<return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...);
```

Contoh kode program menggunakan prototipe fungsi:

```cpp
// Prototipe Fungsi
void cetak();
 
int main()
{
    cetak();
    return 0;
}
 
// Definisi Fungsi cetak()
void cetak()
{
    cout << "Aku Sebuah Fungsi\n"
}
```

## Parameter Fungsi
**Parameter** pada fungsi bersifat layaknya input yang diberikan kepada sebuah fungsi. Jumlah parameter pada sebuah fungsi bisa dibuat sebanyak-banyaknya sesuai kebutuhan.

Penulisan parameter fungsi sama dengan pendefinisian variabel dan tiap parameter dipisahkan oleh operator `,`.

```
<tipe_data> <nama_parameter_1> , <tipe_data> <nama_parameter_2>, ...
```

Contoh:
```cpp
void cetak(string str)
{
    cout << str << "\n";
}
 
void jumlah(int a, int b)
{
    int hasil = a + b;
    cout << hasil << "\n";
}
```

## Pemanggilan Fungsi
Untuk menggunakan sebuah fungsi, Anda cukup menuliskan namanya, lalu diikuti dengan tanda kurung `()`.

- Jika fungsi tersebut membutuhkan informasi tambahan, Anda bisa memasukkan nilai, variabel, atau objek di dalam tanda kurung. Nilai-nilai ini disebut argumen.

- Jika ada lebih dari satu argumen, pisahkan masing-masing argumen dengan koma `,`.

- Pastikan tipe data argumen yang Anda masukkan sesuai dengan yang dibutuhkan oleh fungsi tersebut.

Contoh pemanggilan fungsi:

```cpp
int main()
{
    cetak();
    tambahkan(2,5);
    cetak("Halo, dunia");
}
```

## Nilai *return* Fungsi
Jika Anda ingin sebuah fungsi menghasilkan nilai, Anda harus menambahkan kata kunci `return` dan menentukan jenis data apa yang akan dikembalikan oleh fungsi tersebut. Sebuah fungsi yang mengembalikan nilai harus memiliki `return` dan nilai yang dikembalikan harus sesuai dengan jenis data yang telah ditentukan.

Ketika fungsi menemukan perintah `return`, fungsi akan langsung berhenti bekerja, lalu mengembalikan nilai yang ditentukan ke bagian kode yang memanggilnya.

Misal kita ingin mendapatkan hasil dari penjumlahan dua bilangan menggunakan fungsi bernama `jumlah()`.

```cpp
#include <iostream>
using namespace std;
 
int jumlah(int a, int b);
 
int main()
{
    int x = 2, y = 3, hasil;
    hasil = jumlah(x, y);
    cout << hasil << "\n";
    return 0;
}
 
int jumlah(int a, int b)
{
    int hasil = a;
    hasil += b;
    return hasil;
}
```

[< Kembali ke Daftar Isi](#daftar-isi)

# Fungsi Rekursif

## Pengenalan Rekursi
**Rekursi** merujuk kepada definisi suatu hal yang dilakukan secara berulang-ulang.

![image](https://miro.medium.com/max/719/1*y3-7Dh1DIsm5Ut9OZjmXTg.jpeg)

Gambar diatas juga merupakan salah satu representasi definisi dari rekursi. Di dalam dunia pemrograman istilah rekursi digunakan untuk menggambarkan fungsi yang bersifat rekursif.

**Fungsi yang bersifat rekursif** adalah fungsi yang memanggil dirinya sendiri didalam fungsi tersebut.
Perhatikan contoh program di bawah:

```cpp
#include <iostream>
using namespace std;
 
void rekursi(int n)
{
    cout << n << "\n";
    rekursi(n+1);       // memanggil dirinya sendiri
}
 
int main()
{
    rekursi(1);
    return 0;
}
```

Fungsi `rekursi()` merupakan fungsi yang bersifat rekusif karena didalamnya memanggil fungsi `rekursi()` itu sendiri.

## *Recursive Case* dan *Base Case*
Program sebelumnya akan terus mencetak tanpa henti karena fungsi tersebut tidak tahu kapan dirinya harus berhenti untuk memanggil dirinya sendiri. Karena dari itu kita perlu _**base case**_ pada sebuah fungsi rekursif.

- _**Base Case**_ adalah sebuah kasus atau kondisi yang kita berikan kepada sebuah fungsi rekursif untuk berhenti memanggil dirinya lagi atau disebut juga terminating condition.

- _**Recursive Case**_ adalah kasus dimana sebuah fungsi diharuskan untuk memanggil dirinya sendiri, dalam kata lain sebuah fungsi tersebut belum mencapai _base case_-nya.

Kita ambil contoh fungsi rekursif untuk memangkatkan suatu bilangan bulat. Didefinisikan perpangkatan sebuah bilangan **a** pangkat **m** sebagai **`power(a, m)`**, berarti dapat dituliskan:

<a href="https://www.codecogs.com/eqnedit.php?latex=power(a,&space;m)=a\times&space;a\times&space;a\times&space;\cdots&space;(m-kali)" target="_blank"><img src="https://latex.codecogs.com/svg.image?{\color{Cyan}power(a,m)=a*a*a*...*(m-kali)}" title="power(a, m)=a\times a\times a\times \cdots (m-kali)" /></a>

Atau dapat didefinisikan sebagai fungsi rekursif:

<a href="https://www.codecogs.com/eqnedit.php?latex=power(a,&space;m)=a\times&space;power(a,m-1)" target="_blank"><img src="https://latex.codecogs.com/svg.image?{\color{Cyan}power(a,m)=a*power(a,m-1)}" title="power(a, m)=a\times power(a,m-1)" /></a>

Dengan *base case*-nya adalah:

<a href="https://latex.codecogs.com/svg.image?&space;power(a,0)=1" target="_blank"><img src="https://latex.codecogs.com/svg.image?{\color{Cyan}power(a,0)=1}" title="power(a, 0)= 1" /></a>

Dapat diperhatikan bahwa *base case* dari fungsi `power(a, m)` adalah ketika `power(a, 0)` yang menghasilkan 1. Ketika sudah mencapai *base case*, maka tidak perlu melakukan pemanggilan fungsi itu lagi.

```cpp
#include <iostream>
using namespace std;
 
int power(int a, int m)
{
    if (m == 0) return 1;       // base case
    return (a * power(a, m-1)); // recursive case
}
 
int main()
{
    cout << power(2,3) << "\n";
    return 0;
}
```

[< Kembali ke Daftar Isi](#daftar-isi)
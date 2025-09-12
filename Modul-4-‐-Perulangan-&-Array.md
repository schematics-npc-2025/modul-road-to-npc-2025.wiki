## Daftar Isi
- [Perulangan](#perulangan)
    - [Perulangan While](#perulangan-while)
    - [Perulangan Do-While](#perulangan-do-while)
    - [Perulangan For](#perulangan-for)
    - [Perulangan Bersarang](#perulanganpercabangan-bersarang-nested)
- [Break dan Continue](#break-dan-continue)
- [Infinite Loop](#infinite-loop)
- [Array](#array)
    - [Pengenalan, Deklarasi, Inisialisasi Array](#pengenalan-array)
    - [Mengakses Array](#mengakses-array)
    - [Dimensi Array](#dimensi-array)
- [String](#string)
    - [Pengenalan dan Representasi String](#pengenalan-string)
    - [Fungsi-Fungsi String](#fungsi-fungsi-string)

***

# Perulangan

Perulangan atau _looping_ memungkinkan kita untuk mengeksekusi potongan kode berulang-ulang hingga mencapai suatu kondisi. Ada 3 jenis perulangan dalam bahasa C++, yaitu `while`, `do - while`, dan `for`.

## Perulangan While

Perulangan `while` adalah bentuk perulangan yang paling sederhana. Sintaksnya adalah sebagai berikut.

```cpp
//initial value misal, i = 0
while (<Ekspresi/Kondisi>) {
    // Potongan kode yang ingin dieksekusi
    .
    .
    .
    // increment/decrement misalnya, i++
}
```
Cara kerja perulangan `while` mirip dengan `if`. Jika pada **if** potongan kode akan dieksekusi **sekali saja** apabila ekspresi/kondisi bernilai **TRUE**, pada **while** potongan kode akan **terus dieksekusi** hingga ekspresi/kondisi menghasilkan **FALSE**.

Contoh

```cpp
#include <iostream>
using namespace std;

int main()
{
    int i = 0;
    while (i < 10)
    {
        cout << "Hello World! ke-" <<  i << "\n";
        i++;
    }
    return 0;
}
```

Sehingga pada contoh di atas:

- Pada awalnya, **variabel `i`** bernilai 0. 
- Sequence selanjutnya adalah `while`, dan i bernilai kurang dari 10 (**TRUE**), maka kode didalam `while` akan dijalankan, yakni print Hello world ke-i. 
- Setelah melakukan print hello world, **variabel `i`** akan di increment, dan kembali ke statement `while` untuk memeriksa apakah **`i`** masih kurang dari 10 setelah di-increment
- Karena setelah **`i`** di-increment nilainya masih 1 dan kurang dari 10, maka `while` akan dijalankan lagi hingga **`i`** bernilai 10 yang berarti tidak memenuhi kondisi `while`.

## Perulangan Do-While

Sintaks dari perulangan `do – while` adalah sebagai berikut.
```cpp
do {
    // Potongan kode yang dieksekusi.
    .
    .
    // increment/decrement
} while (<Ekspresi/Kondisi>)
```

Cara kerja dari perulangan `do – while` mirip dengan perulangan `while`. Hanya saja, pada perulangan `do – while`, potongan kode dijamin akan dieksekusi tepat satu kali sebelum mengevaluasi ekspresi/kondisi.

Contoh

```cpp
#include <iostream>
using namespace std;

int main()
{
    int num = 0;
    do
    {
        cout << "Num sekarang adalah " << num << "\n";
        cout << "Masukkan bilangan integer positif (-1 untuk keluar ): ";
        cin >> num;
    } while (num != -1);
    return 0;
}
```

## Perulangan For

Perulangan `for` merupakan perulangan paling rumit diantara perulangan lainnya. Sintaksnya adalah sebagai berikut.

```cpp
for (init_statement; kondisi/ekspresi; end_statement) {
    //  Potongan kode yang dieksekusi
    .
    .
}
```

Cara kerjanya adalah sebagai berikut:
- Bagian `init_statement` digunakan untuk inisialisasi variabel yang akan digunakan dalam perulangan. Bagian ini hanya dijalankan sekali saka pada saat awal perulangan.
- Selanjutnya `kondisi/ekspresi` akan dievaluasi. Jika menghasilkan **TRUE**, maka akan mengeksekusi potongan kode. Jika menghasilkan **FALSE**, maka perulangan berhenti.
- Setelah potongan kode selesai dieksekusi, akan mengeksekusi bagian `end_statement`. Biasanya bagian ini digunakan sebagai **increment/decrement**.
- Lalu akan **mengevaluasi ekspresi/kondisi lagi**, dan begitu seterusnya.

Contoh

```cpp
#include <iostream>
int main()
{
    int i;
    //    init;condition; increment
    for (i = 0; i < 10  ; i++) {
        cout << "Hello World!\n";
    }
}
```
1. Awalnya **`i`** bernilai 0
2. For statement akan memeriksa nilai **`i`** apakah kurang dari 10
3. Apabila **TRUE** maka jalankan kode dalam for block, yakni print hello world
4. Setelah command dalam block for selesai dijalankan, maka variabel **`i`** akan di-increment, dan diperiksa lagi.
5. Apabila **`i`** kurang dari 10, maka command dalam block dieksekusi, apabila tidak maka for loop akan berhenti

## Perulangan/Percabangan Bersarang (Nested)

Percabangan dan perulangan juga dapat dibuat secara bersarang (membuat percabangan/perulangan di dalam percabangan/perulangan), tentu saja menyesuaikan kebutuhan. Contoh berikut adalah perulangan `for` bersarang.
```cpp
int i, j;
for (i = 1; i <= 10; ++i) {
    // Statement yang ingin dijalankan pada level terluar

    for (j = 1; j <= 10; j++) {
        // Statement yang ingin dijalankan pada level terdalam

        // Percabangan di dalam perulangan
        if (i == 10) {
            // Lakukan sesuatu
        }
    }
    // Statement yang ingin dijalankan pada level terluar
}
```

[< Kembali ke Daftar Isi](#daftar-isi)

# Break dan Continue
Keyword `break` dan `continue` digunakan untuk mengendalikan (kontrol) alur pada perulangan. Berikut penjelasannya.

## Break
Perintah `break` digunakan untuk **menghentikan** perulangan (secara paksa). Apabila perintah `break` pada suatu perulangan dijalankan, maka perulangan tersebut akan **dihentikan (secara paksa) dari titik dimana perintah break muncul**.

Contoh

```cpp
#include <iostream>
using namespace std;

int main()
{
	int i;
	for (i = 1; i <= 6; i++) {
		cout << i << "\n";
		//   Jika i adalah 4, maka keluar dari perulangan
		if (i == 4) {
			break;
		}
	}
	return 0;
}
```

## Continue

Kebalikan dari perintah break, perintah `continue` digunakan untuk **melanjutkan perulangan**. Pada perulangan, apabila menemui perintah `continue`, maka perintah-perintah dibawah `continue` akan **diabaikan** dan **kembali akan mengevaluasi ekspresi/kondisi**. Sedangkan pada perulangan `for` akan langsung mengekekusi bagian end_statement kemudian mengevaluasi ekspresi/kondisi.

Contoh

```cpp
#include <iostream>
using namespace std;

int main()
{
	int i;
    for (i = 1; i <= 6; i++) {
	    // Jika i adalah 4, maka abaikan perintah printf()
        if (i == 4) {
            continue;
        }
       	cout << i << "\n";
    }
    return 0;
}
```

[< Kembali ke Daftar Isi](#daftar-isi)

# Infinite Loop

Infinite loop adalah kasus di mana perulangan tidak akan pernah berhenti. Hal ini terjadi karena perulangan tidak akan pernah menemui kondisi yang membuatnya berhenti. Contoh di bawah akan menghasilkan infinite loop.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int i;
    for (i = 1; i <= 100; i--) {
        // Perulangan tak akan pernah berhenti
    }
}
```

[< Kembali ke Daftar Isi](#daftar-isi)

# Array

## Pengenalan Array

Array merupakan jenis struktur data yang menampung elemen betipe data sama secara sekuensial dengan ukuran (kapasitas) yang tetap (_fixed-size_). Bayangkanlah sebuah array sebagai sekumpulan elemen sejenis yang disusun secara berurutan pada satu _identifier_ (nama).

## Deklarasi Array

Array juga sama seperti variabel, perlu dideklarasikan terlebih dahulu sebelum bisa digunakan. Deklarasi array sama seperti variabel, hanya saja saat pendeklarasiannya perlu dituliskan ukurannya.

```
tipe_data identifier_array[size];
```
Misalkan, potongan kode berikut mendeklarasikan array integer bernama arr dan berukuran 5.
```c
int arr[5];
```

## Inisialisasi Array

Kita juga bisa menginisialisasi elemen-elemen pada array setelah dideklarasikan. Sintaksnya adalah seperti berikut.

```
tipe_data identifier_array[size] = {elem1, elem2, elem3, ....}
```
Potongan kode berikut menginisialisasi array arr dengan beberapa nilai.
```c
int arr[5] = {2, 4, 8, 12, 16};
```

## Mengakses Array

Seperti yang telah dijelaskan sebelumnya, array disimpan secara sekuensial (pada blok memori secara berurutan). Lalu bagaimana kita mengakses tiap elemennya? Pengaksesan elemen pada array dilakukan dengan menuliskan _identifier_ array-nya lalu digabung dengan menggunakan operator subscript `[]` dengan menyertakan indeks didalamnya.

![akses_array](https://github.com/Algoritma-dan-Pemrograman-ITS/DasarPemrograman/blob/master/img/Array_access.png?raw=true)

Indeks pada array menggunakan _zero-based index_, yang artinya elemen pertama pada array ditunjukkan oleh indeks ke 0 (bukan ke 1) dan elemen terakhir ditunjukkan oleh indeks ke N-1 (misal N adalah panjang array).
Elemen-elemen pada array dapat diperlakukan sama seperti halnya variabel. Kita dapat melakukan assignment, operasi aritmatika, dan lain-lain.

Contoh:

```cpp
#include <iostream>
using namespace std;

int main () 
{

  int a[10]; //Deklarasi Array
  
  int b[5] = {1, 2, 3, 4, 5}; //Inisialisasi Array
  
  a[0] = 50;
  a[1] = 20;

  cout << a[0] << " " << a[1] << "\n";
  
  return 0;

}
```

Mengapa kita perlu array? Andaikan kita membutuhkan 1000 inputan data, kita tidak perlu membuat deklarasi variabel berjumlah 1000, misalkan variabel a1 hinga a1000. Namun, kita cukup menuliskan 1 identifier array berkapasitas 1000.

Contoh program tanpa array:
```cpp
#include <iostream>
using namespace std;

int main () {

  int a, b, c, d, e; //Deklarasi 5 variabel integer
  
  cin >> a >> b >> c >> d >> e;

  cout << "Bilangan pertama adalah " << a << "\n";
  cout << "Bilangan kedua adalah " << b << "\n";
  cout << "Bilangan ketiga adalah " << c << "\n";
  cout << "Bilangan keempat adalah " << d << "\n";
  cout << "Bilangan kelima adalah " << e << "\n";
  
  return 0;

}
```

Bayangkan kita tidak hanya memasukkan 5 data, melainkan 1000 data, bagaimana kita mendeklarasikan semuanya dalam variabel dan kemudian mencetaknya? Maka dari itulah array digunakan.

Contoh program menggunakan array:
```cpp
#include <iostream>
using namespace std;

int main () 
{
	int a[5], i; 
	for(i = 0; i < 5; i++) {
		cin >> a[i];
	}

	for(i = 0; i < 5; i++) {
		cout << "Bilangan ke-" << i+1 << " adalah " << a[i] << "\n";
	}

	return 0;

}
```
## Dimensi Array

### Array Satu Dimensi

Sebuah array dikatan berdimensi satu apabila tiap elemennya hanya menyimpan satu data/objek. Contoh-contoh pada penjelasan sebelumnya merupakan array satu dimensi.

Contoh array satu dimensi:

```cpp
int main()
{
	int arr[5];
	arr[0] = 4;
	arr[1] = 2;
	arr[2] = 3;
	return 0;
}
```

Jika diilustrasikan, maka array tersebut akan tampak seperti di bawah.

![array-satu-dimens](https://github.com/AlproITS/DP_modul-2/blob/master/img/1D_Array.png)

### Array Multidimensi

Sebuah array dikatakan multidimensional apabila tiap elemen array  menampung array lainnya. Apabila array satu dimensi hanya memiliki sebuah index, array multidimensi memiliki dua atau lebih index untuk mengakses elemen dalam array tersebut. 

Cara deklarasinya pun berbeda dari array satu dimensi. Kita memerlukan N buah kurung siku untuk membuat array dengan N-dimensi.

Berikut adalah contoh program dengan array dua dimensi:
```cpp
int main () 
{
	int matriks[5][6];
	matriks[2][3] = 100;
	matriks[1][4] = 200;
	return 0;
}
```

Apabila diilustrasikan, bentuk array dua dimensi layaknya baris dan kolom, seperti gambar di bawah.

![array-dua-dimensi](https://github.com/AlproITS/DP_modul-2/blob/master/img/2D_Array.png)

Selain bentuk dua dimensi, kita dapat membuat array hingga N-dimensi, sesuai kebutuhan.

[< Kembali ke Daftar Isi](#daftar-isi)

# String

## Pengenalan String

Secara umum, string merupakan kumpulan dari satu atau lebih karakter. Pada bahasa C++, string didefinisikan sebagai kumpulan karakter yang diakhiri oleh karakter null (`'\0'`). Intinya adalah, string merupakan sebuah `array` dari tipe data `char`

Misalkan string `"Dasar"`, pada bahasa C++ direpresentasikan sebagai kumpulan karakter `'D'`, `'a'`, `'s'`, `'a'`, `'r'`, dan `'\0'`.

## Representasi String

Contoh pendeklarasian string:
```cpp
#include <iostream>
using namespace std

int main () 
{  
	char str[] = "Halo"; 
	return 0;
}
```

Contoh di atas akan mendeklarasikan string bernama str dengan kapasitas 5 karakter, di mana `str[0] = 'H'`, `str[1] = 'a'`, `str[2] = 'l'`, `str[3] = 'o'`, dan `str[4] = '\0'`.
Perhatikan bahwa str[4] berisi karakter '\0' (null character), walaupun dalam literal string di atas tidak ada karakter tersebut. 

Dalam bahasa C++, karakter null digunakan untuk menandakan akhir dari sebuah string.

Contoh pendeklarasian string (2):
```cpp
#include <iostream>
using namespace std;

int main () {
  
  char array[10];
  
  return 0;
}
```
Contoh di atas akan mendeklarasikan string bernama array yang dapat menampung maksimal 10 karakter, termasuk null character.

Selain itu, kita dapat mendeklarasikan string sebagai tipe data `string` yang tersedia dalam library `<string>`

Contoh pendeklarasian string (3):
```cpp
#include <iostream>
#include <string>
using namespace std;

int main () {
  
  string arr = "ini adalah string";
  
  return 0;
}
```

Untuk menerima input string dari user, kita dapat menggunakan `cin`

Contoh source code penggunaan `cin` untuk membaca string:
```cpp
#include <iostream>
#include <string>
using namespace std;

int main () {
  
	string arr;
	while(1)
	{
		cin >> arr;
		cout << "-- " << arr << "\n";
	}
	return 0;

}
```

String yang dibaca dengan mengunakan `cin` akan secara otomatis memiliki null character di akhir.

Karena string pada dasarnya hanyalah sebuah array, kita dapat mengakses karakter individual sebuah string layaknya kita mengakses array seperti berikut:
```cpp
#include <iostream>
#include <string>
using namespace std;

int main () {
  
  string arr = "ini adalah string";
  cout << arr[0] << arr[1] << arr[2];

  return 0;
}
```


## Fungsi-Fungsi String

> Dalam bahasa pemrograman C++, terdapat library yang dibuat dengan tujuan memudahkan pengguna dalam mengolah string. Library tersebut tersimpan dalam `<string>`, oleh karena itu, untuk mengakses library ini, diperlukan tambahan preprocessor, yaitu:

```cpp
#include <string>
```
Berikut adalah beberapa fungsi dan penjelasannya.

### Fungsi `copy` 
Fungsi `copy` digunakan untuk melakukan copy dari sebuah string ke string lainnya. 
Contoh penggunaan dalam kode program: Contoh penggunaan dalam kode program:
```cpp
#include <iostream>
#include <string>
using namespace std;

int main () {
	string = "Halo";
	string b;
	
	// Copy string a ke string b
	b = a;

	cout << b << "\n";	
	return 0;
}
```

### Fungsi `Concatenation` 
Fungsi `concat` digunakan untuk melakukan penempelan sebuah string pada **akhir** string yang lain. 
Contoh penggunaan dalam kode program:

```cpp
#include <iostream>
#include <string>
using namespace std;

int main () {
	string a = "Halo";
	string b = " Kawan";
	string c;
	
	// Copy string a ke string b
	c = a;
	
	// Tempelkan string b ke akhir string c
	c += b;
	
	cout << c << "\n";
	
	return 0;

}
```

### Fungsi `comparison`
Fungsi `comparison` digunakan untuk melakukan **pembandingan** sebuah string dengan string yang lain.  

Berikut adalah contoh penggunaan fungsi ini dalam kode progam:
```cpp
#include <iostream>
#include <string>
using namespace std;

int main () {
	string a = "Halo";
	string b = "Hai";
	string c = "Halo";
	
	if(a == b) cout << "String a sama dengan b\n";
	else cout << "String a tidak sama dengan b\n";
	
	if(a == c) cout << "String a sama dengan c\n";
	else cout << "String a tidak sama dengan c\n";
	
	return 0;

}
```

### Fungsi `length`
Fungsi `length` digunakan untuk mengetahui **panjang** dari sebuah string.
```cpp
#include <iostream>
#include <string>
using namespace std;

int main () {
	string a = "Halo";
	
	cout << "Panjang string a adalah " << a.length() << "\n";
	
	return 0;

}
```

[< Kembali ke Daftar Isi](#daftar-isi)
## Daftar Isi

- [Pengantar Struktur Data](#pengantar-struktur-data)
- [Array](#array)
  - [Tipe Array](#tipe-array)
  - [Deklarasi dan Inisialisasi Array](#deklarasi-dan-inisialisasi-array)
  - [Mengakses Nilai pada Array](#mengakses-nilai-pada-array)
  - [Assign Nilai ke dalam Array](#assign-nilai-ke-dalam-array)
- [Vector](#vector)
  - [Deklarasi dan Inisialiasi _Vector_](#deklarasi-dan-inisialiasi-vector)
  - [Operasi pada _Vector_](#operasi-pada-vector)
  - [Aplikasi _Vector_](#aplikasi-vector)
- [Stack](#stack)
  - [Deklarasi dan Inisialiasi _Stack_](#deklarasi-dan-inisialiasi-stack)
  - [Operasi pada _Stack_](#operasi-pada-stack)
  - [Aplikasi _Stack_](#aplikasi-stack)
- [Queue](#queue)
  - [Deklarasi dan Inisialiasi _Queue_](#deklarasi-dan-inisialisasi-queue)
  - [Operasi pada _Queue_](#operasi-pada-queue)
- [Heap](#heap)
  - [Deklarasi dan Inisialiasi _Priority Queue_](#deklarasi-dan-inisialisasi)
  - [Operasi pada _Priority Queue_](#operasi-pada-priority-queue)
  - [Aplikasi _Priority Queue_](#aplikasi-priority-queue)
- [Set](#set)
  - [Deklarasi dan Inisialiasi _Set_](#deklarasi-dan-inisialisasi-set)
  - [Ciri Khas _Set_](#ciri-khas-set)
  - [Operasi dalam _Set_](#operasi-dalam-set)
- [Map](#map)
  - [Deklarasi dan Inisialiasi _Map_](#deklarasi-dan-inisialisasi-map)
  - [Operasi dalam _Map_](#operasi-dalam-map)
  - [Aplikasi _Map_](#aplikasi-map)

## Pengantar Struktur Data

Struktur data adalah cara untuk menyimpan dan mengatur data dalam memori komputer agar bisa diakses dan dimanipulasi dengan efisien. Bayangkan lemari arsip, rak buku, atau tumpukan piring; semuanya adalah cara untuk mengatur barang agar mudah ditemukan. Struktur data juga berfungsi demikian, tetapi untuk data digital.

Tujuan utamanya adalah untuk:

- Efisiensi: Mempercepat proses seperti mencari, menambah, atau menghapus data.

- Organisasi: Menyimpan data dengan cara yang logis dan terstruktur.

Struktur data memiliki banyak sekali jenis, mulai dari yang sederhana hingga yang sangat kompleks. Pada modul ini, dijelaskan beberapa contoh struktur data sederhana beserta konsepnya, antara lain _array_, _vector_, _stack_, _queue_, _heap_, _set_, dan _map_. Masing-masing struktur data akan dijelaskan lebih rinci pada sub bab berikut.

## Array

### Tipe Array

Secara garis besar, _array_ terbagi menjadi dua jenis yakni:

- Static Array

  Static Array merupakan array yang memorinya dialokasikan pada saat kompilasi dengan ukuran yang tetap, sehingga kita tidak dapat mengubah atau memperbarui ukuran _array_.

- _Dynamic Array_

  _Dynamic Array_ Array dinamis adalah jenis array yang ukurannya bisa berubah (bertambah atau berkurang) saat program berjalan. Keuntungannya tidak perlu menentukan ukuran array di awal, sehingga sangat berguna saat jumlah data yang akan disimpan tidak pasti.

### Deklarasi dan Inisialisasi Array

- Deklarasi Array

  Deklarasi array merupakan aktivitas untuk membuat dan menyiapkan (deklarasi) suatu variabel yang akan dibuat sebuah array. Berikut adalah salah satu contoh deklarasi array yang paling sederhana.

  ```cpp
  int arr[5];
  ```

  Pada contoh diatas, dilakukan inisialisasi array dengan nama `arr` dengan ukuran `5`, yang berarti array dapat diisi dengan 5 elemen.

- Insialisasi Array

  - Inisialisasi Array dengan Nilai

    ```cpp
    int arr[5] = {1, 2, 3, 4, 5}
    ```

  - Inisialisasi Array dengan Nilai tanpa Ukuran

    ```cpp
    int arr[] = {1, 2, 3, 4, 5}
    ```

  - Inisialisasi Array setelah deklarasi

    ```cpp
    int ARRAY_SIZE = 5;
    int arr[ARRAY_SIZE];
    for (int i = 0; i < ARRAY_SIZE; i++) {
        arr[i] = i;
    }
    ```

  - Inisialisasi Array Parsial

    ```cpp
    int arr[5] = {1, 2};
    ```

  - Inisialisasi Array dengan Seluruh Elemen bernilai 0

    Dengan menggunakan cara ini, seluruh elemen sebanyak ukuran _array_ akan diisi dengan nilai didalam kurung kurawal.

    ```cpp
    int arr[5] = {0};
    ```

  - Inisialisasi menggunakan _class_ `array` yang ada pada C++11

    ```cpp
    #include <iostream>
    #include <array>
    using namespace std;

    int main() {
      int ARRAY_SIZE = 4;
      array<int, ARRAY_SIZE> arr1;
      array<int, 5> arr2;
    }
    ```

### Mengakses Nilai pada Array

Ketika kita mempunyai sebuah array dan ingin mengakses data didalamnya, kita membutuhkan cara tertentu untuk mendapatkan nilainya. Pada array, dikenal istilah **_indeks_** yang merupakan semacam "identifier" untuk masing-masing elemen pada array. Indeks dimulai dari 0. Untuk mendapatkan nilai tertentu dari sebuah _array_ kita perlu mengetahui indeks dari elemen yang ingin diambil.

```cpp
int arr[4] = {10, 8, 7, 2}
```

Apabila kita memiliki _array_ seperti contoh diatas, berarti kaitan indeks - value dari array tersebut adalah:

  <center>

| Indeks | Value |
| :----: | :---: |
|   0    |  10   |
|   1    |   8   |
|   2    |   7   |
|   3    |   2   |

  </center>

Maka untuk mendapatkan nilai 7 pada _array_ diatas dapat dilakukan dengan cara:

```cpp
#include <iostream>
using namespace std;

int main() {
  int arr[4] = {10, 8, 7, 2};
  cout << arr[2];
}
```

### _Assign_ nilai ke dalam Array

Selain mendapatkan nilai di dalam _array_, kita juga dapat mengisi atau mengubah value pada indeks tertentu yang ada di dalam array.

```cpp
 #include <iostream>
 using namespace std;

 int main() {
   int arr[4] = {10, 8, 7, 2};
   cout << "Nilai elemen pada indeks ke 2 sebelum diubah:" << arr[2] << endl;
   arr[2] = 9;
   cout << "Nilai elemen pada indeks ke 2 setelah diubah:" << arr[2] << endl;
 }
```

Output:

```
Nilai elemen pada indeks ke 2 sebelum diubah: 7
Nilai elemen pada indeks ke 2 setelah diubah: 9
```

## Vector

_Vector_ adalah array fleksibel yang ukurannya bisa berubah secara otomatis. Berbeda dengan array biasa yang ukurannya sudah tetap dari awal, vector dapat membesar atau mengecil sesuai dengan jumlah data yang disimpan. Karena itu, vector sangat cocok dipakai saat kita membutuhkan array yang bisa menyesuaikan diri.

### Deklarasi dan Inisialiasi _Vector_

Untuk mendeklarasikan dan menginisialisasi vector di C++, kita dapat menggunakan kelas vector dari Standard Template Library (STL).

```cpp
#include <vector>
using namespace std;

int main()
{
   vector<tipe_data> vector_name // tipe_data bisa berupa int, char, string, dll
}
```

Selain itu, kita juga bisa menginisialisasi vector dengan ukuran tertentu atau daftar elemen yang kita inginkan.

```cpp
vector<int> vec1(5); // Vector dengan ukuran 5
vector<int> vec2 = {1, 2, 3, 4, 5}; // Vector diinisialisasi dengan daftar nilai integer {1, 2, 3, 4, 5}
```

### Operasi pada _Vector_

Selanjutnya yang tidak kalah penting adalah bagaimana mengoperasikan data yang disimpan kedalam _vector_. Terdapat beberapa fungsi yang berasosiasi dengan _vector_ untuk mengoperasikan data, antara lain:

- **_Push Back_**

   Fungsi push_back() digunakan untuk menambahkan elemen ke akhir vector. 

   ```cpp
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int> vec;  // [ ]
        vec.push_back(1); // [1]
        vec.push_back(2); // [1, 2]
    }
   ```

- **_Pop Back_**

   Fungsi pop_back() digunakan untuk menghapus elemen terakhir dari vector.

   ```cpp
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        vec.pop_back(); // [1]
    }
   ```

- **_Size_**

   Fungsi size() digunakan untuk mengembalikan jumlah elemen di dalam vector.

   ```cpp
    #include <iostream>
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        cout << "Jumlah Elemen : " << vec.size(); 
    }
   ```

   Output
   ```
   Jumlah Elemen : 2
   ```
- **_Empty_**

   Fungsi empty() digunakan untuk memeriksa apakah vector kosong (size = 0) atau tidak. Jika vector kosong maka fungsi akan mengembalikan nilai `true` dan `false` untuk kondisi sebaliknya.
  
  ```cpp
    #include <iostream>
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec;
        cout << vec.empty();
    }
  ```

  Output
  ```
  1
  ```

  Output berisi 1 karena vector vec kosong.

- **_Front_**

  Fungsi front() berguna untuk mendapatkan elemen paling depan dari vector.
  ```cpp
    #include <iostream>
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        cout << vec.front(); 
    }
  ```
  Output
  ```
  1
  ```
  Output berisi 1 karena data paling depan dari vector (indeks 0) bernilai 1.

- **_Back_**

  Fungsi back() berguna untuk mendapatkan elemen paling akhir dari vector.
  ```cpp
    #include <iostream>
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        cout << vec.back(); 
    }
  ```
  Output
  ```
  2
  ```
  Output berisi 2 karena data paling akhir dari vector (indeks terakhir) bernilai 2.

- **_Clear_**

  Fungsi clear() berguna untuk menghapus semua elemen di dalam vector. Pemanggilan fungsi vector ini akan mengakibatkan vector menjadi kosong.

  ```cpp
    #include <vector>
    using namespace std;

    int main()
    {
        vector<int>vec = {1, 2}; // [1, 2]
        vec.clear();  // [ ] Vector sekarang kosong
    }
  ```

### Aplikasi _Vector_

Vector sangat fleksibel dan dapat digunakan dalam berbagai aplikasi. Salagh satunya sebagai array dinamis yang bisa digunakan saat kita tidak mengetahui ukuran array yang dibutuhkan pada waktu kompilasi. Untuk informasi lebih lanjut mengenai vector pada C++, dapat dibaca [di sini](https://en.cppreference.com/w/cpp/container/vector).

## Stack

_Stack_ adalah struktur data yang menyimpan data sesuai dengan namanya yakni tumpukan. Informasi terbaru akan disimpan ke posisi paling atas tumpukan. Informasi atau data yang dapat diakses atau dihapus adalah data yang berada pada posisi paling atas tumpukan. Maka daripada itu, _stack_ memiliki konsep yang disebut dengan **_LIFO_** atau **_Last In First Out_**

<div align="center">

![image](https://github.com/user-attachments/assets/72415be2-ae6f-48fe-8b59-e7e6ecda4f8c)

<em>Ilustrasi Struktur Data Stack</em>

</div>

### Deklarasi dan Inisialiasi _Stack_

Untuk melakukan deklarasi dan inisialisasi _Stack_ di C++ cukup mudah dengan memanfaatkan _standard library_ yang ada.

```
  stack<data_types> stack_name
```

Setelah diinisialisasi, stack akan kosong sebelum dilakukan operasi untuk menambah dan menghapus data kedalam stack.

### Operasi pada _Stack_

Selain mengetahui konsep kerja dari _stack_ dan mengetahui cara inisialisasi _stack_, selanjutnya mengoperasikan data yang disimpan kedalam _stack_. Terdapat beberapa fungsi yang berasosiasi dengan _stack_ untuk mengoperasikan data, antara lain:

- _Push_

  _Push_ merupakan operasi yang digunakan untuk memasukkan atau menambahkan elemen baru ke posisi paling atas _stack_. _Push_ membutuhkan satu argumen yangmana merupakan elemen yang akan ditambahkan ke dalam _stack_ dan elemen yang ditambahkan harus memiliki tipe data yang sesuai dengan deklarasi _stack_.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s;	// []
    s.push(1);		// [1]
    s.push(2);		// [1, 2]
    s.push(3);		// [1, 2, 3]
  }
  ```

- _Pop_

  _Pop_ merupakan operasi yang digunakan untuk menghapus elemen baru dari posisi paling atas _stack_.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s;	// []
    s.push(1);		// [1]
    s.push(2);		// [1, 2]
    s.push(3);		// [1, 2, 3]
    s.pop();		// [1, 2]
    s.pop();		// [1]
    s.pop();		// []
  }
  ```

- _Top_

  _Top_ merupakan fungsi yang digunakan untuk mendapatkan elemen yang berada di posisi paling atas _stack_.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s;
    s.push(1);
    s.push(2);
    s.push(3);
    cout << s.top()
  }
  ```

  Output:

  ```
  3
  ```

  Output yang didapat adalah 3 karena 3 merupakan elemen terakhir yang ditambahkan sehingga berada di posisi paling atas _stack_. Kita tidak dapat menggunakan fungsi _top_ apabila kondisi _stack_ kosong, hal ini akan menyebabkan _runtime error_.

- _size_

  _Size_ merupakan fungsi yang digunakan untuk mendapatkan ukuran dari _stack_. Fungsi ini akan mengembalikan `int` yang merupakan jumlah elemen yang berada di dalam _stack_.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s;
    s.push(1);
    s.push(2);
    s.push(3);
    cout << s.size();
  }
  ```

  Output:

  ```
  3
  ```

- _empty_

  _empty_ adalah fungsi yang digunakan untuk mengecek apakah suatu _stack_ kosong atau tidak. Fungsi ini akan mengembalikan `boolean`, **true** jika _stack_ kosong atau tidak memiliki elemen, **false** jika sebaliknya.

  ```cpp
  #include <iostream>
  #include <stack>
  using namespace std;

  int main() {
    stack<int> s1, s2;
    s1.push(1);
    s1.push(2);
    cout << "isEmpty Stack 1 : " << s1.empty() << endl;
    cout << "isEmpty Stack 2 : " << s2.empty() << endl;
  }
  ```

  Output:

  ```
  isEmpty Stack 1 : 0
  isEmpty Stack 2 : 1
  ```

### Aplikasi _Stack_

- Fungsi rekursif

  Eksekusi fungsi rekursif dapat dilakukan menggunakan _stack_. Pemanggilan fungsi rekursif yang menambah kedalaman berarti melakukan _push_ pada _stack_ eksekusi fungsi. Fungsi yang akan dieksekusi adalah fungsi yang berada di posisi paling atas _stack_. Ketika fungsi paling atas selesai dieksekusi, dilakukan _pop_ dan eksekusi dilanjutkan ke fungsi yang ada di tumpukan paling atas selanjutnya. Fungsi akan benar-benar selesai jika _stack_ sudah kosong dan tidak ada lagi fungsi yang dieksekusi. Apabila terjadi pemanggilan fungsi rekursif yang terlalu dalam, hal ini dapat menimbulkan masalah yang kerap kali dikenal sebagai **_stack overflow_**.

- Notasi _postfix_

  _Stack_ dapat digunakan untuk kalkulator ekspresi matematika, khususnya dalam notasi _postfix_. Notasi _postfix_ adalah notasi penulisan ekspresi matematika dengan urutan _operand_, _operand_, _operator_. Notasi ini digunakan oleh komputer karena komputer tidak dapat membedakan operator dan tanda kurung dengan mudah, sehingga akan sulit untuk dilakukan prioritas perhitungan. Dengan notasi ini komputer akan sangat mudah memproses ekspresi dari kiri ke kanan, meski ekspresi dinyatakan tanpa tanda kurung.

  Sebagai contoh, berikut adalah notasi _postfix_:

  ```
  1 2 3 + - 4 x yang berarti (1 - (2 + 3)) x 4
  ```

  Mekanisme pembacaan ekspresi _postfix_ dengan menggunakan _stack_ dijelaskan pada langkah-langkah berikut:

  1. Jika ditemukan _operand_, _push_ ke dalam stack
  2. Jika ditemukan _operator_, _pop_ dua kali untuk mendapatkan dua _operand_ teratas kemudian kalkulasikan kedua _operand_ dengan _operator_, dan _push_ hasilnya ke dalam _stack_

  Pada contoh `1 2 3 + - 4 x`, didapatkan hasil pembacaan ekspresi sebagai berikut:

  | STACK     |    EKSPRESI     |          OPERASI          |  KALKULASI   |
  | :-------- | :-------------: | :-----------------------: | :----------: |
  | []        |  Initial State  |                           |              |
  | [1]       | [1] 2 3 + - 4 x |           PUSH            |
  | [1, 2]    | 1 [2] 3 + - 4 x |           PUSH            |
  | [1, 2, 3] | 1 2 [3] + - 4 x |           PUSH            |
  | [1, 2]    | 1 2 3 [+] - 4 x |            POP            |              |
  | [1]       | 1 2 3 [+] - 4 x |            POP            |  2 + 3 = 5   |
  | [1, 5]    | 1 2 3 [+] - 4 x | PUSH 5 (Hasil Kalkulasi)  |
  | [1]       | 1 2 3 + [-] 4 x |            POP            |
  | []        | 1 2 3 + [-] 4 x |            POP            |  1 - 5 = -4  |
  | [-4]      | 1 2 3 + [-] 4 x | PUSH -4 (Hasil Kalkulasi) |
  | [-4, 4]   | 1 2 3 + - [4] x |           PUSH            |
  | [-4]      | 1 2 3 + - 4 [x] |            POP            |
  | []        | 1 2 3 + - 4 [x] |            POP            | -4 x 4 = -16 |
  | [-16]     |   Final State   |  PUSH -16 (HASIL AKHIR)   |

## Queue

_Queue_ adalah struktu data yang menyimpan informasi atau data dalam bentuk antrean. Data yang baru dimasukkan akan berada di posisi paling belakang antrean. Data yang akan diproses adalah data yang berada di posisi paling depan antrean atau data yang paling lama (paling awal) masuk ke antrean. Oleh karena itu, _queue_ memiliki konsep **_FIFO_** atau _First In First Out_.

<div align=center>

![image](https://github.com/user-attachments/assets/d5d02009-ac3e-49db-943e-ab2e3b6a2d92)

<em>Ilustrasi Struktur Data Queue</em>
</div>

### Deklarasi dan Inisialisasi _Queue_

Deklarasi dan Inisialisasi _Queue_ dapat dengan mudah dilakukan pada C++ dengan memanfaatkan _Standard Template Library_ (_STL_).

```cpp
#include <queue>
using namespace std;

int main () {
  queue<DATA_TYPES> queue_name;
}
```

Setelah di deklarasi, _queue_ akan berisi elemen _default_ sesuai tipe data masing-masing, misalnya jika _queue_ berisi int maka nilai defaultnya adalah 0, jika _char_ maka defaultnya adalah string kosong. 

#### Operasi pada Queue

Terdapat beberapa fungsi yang dapat dimanfaatkan untuk melakukan operasi terhadap data yang ada di dalam _queue_. Beberapa operasi yang dapat dimanfaatkan antara lain: 

- _push_

  _Push_ merupakan fungsi yang digunakan untuk menambahkan elemen ke posisi paling belakang antrean. Fungsi ini membutuhkan satu argumen yakni elemen yang akan di _push_ ke dalam _queue_.

  ```cpp
  #include <queue>
  using namespace std;

  int main () {
    queue<int> q1;
    q1.push(13);
    q1.push(9);
    q1.push(6); 
  }
  ```

  Setelah dilakukan _push_ seperti kode diatas, maka kondisi _queue_ terkini menjadi

  ```
  q1: [13, 9, 6]
  ```

- _pop_

  _Pop_ adalah fungsi yang digunakan untuk menghapus elemen yang berada di posisi terdepan antrean.

  ```cpp
  #include <queue>
  using namespace std;

  int main () {
    queue<int> q1;
    q1.push(13);
    q1.push(9);
    q1.push(6);
    q1.pop();
    q1.pop();
  }
  ```

  Pada contoh kode diatas, kondisi awal dan akhir dari _queue_ adalah sebagai berikut: 

  ```
  Setelah push elemen 6:  [13, 9, 6]
  Setelah 2 kali pop:     [6]
  ```

- _empty_

  _Empty_ merupakan fungsi yang digunakan untuk mengecek apakah _queue_ kosong atau tidak. Fungsi ini akan mengembalikan boolean, _**true**_ jika _queue_ dalam kondisi kosong, dan _**false**_ jika sebaliknya.

  ```cpp
  #include <queue>
  using namespace std;

  int main () {
    queue<int> q1;
    q1.empty(); // true
    q1.push(2);
    q1.empty(); // false
  }
  ```
- _size_

  _Size_ merupakan fungsi untuk mendapatkan ukuran dari _queue_ atau jumlah elemen yang terdapat didalam _queue_. Fungsi ini mengembalikan integer yang menyatakan jumlah elemen.

  ```cpp
  #include <queue>
  using namespace std;

  int main () {
    queue<int> q1;
    q1.size(); // 0
    q1.push(2);
    q1.size(); // 1
  }
  ```

- _front_

  _Front_ merupakan fungsi yang digunakan untuk mendapatkan nilai dari elemen yang berada di posisi paling depan antrean.

  ```cpp
  #include <queue>
  using namespace std;

  int main () {
    queue<int> q1;
    q1.push(13);
    q1.push(9);
    q1.push(6);
    q1.front(); // 13
  }
  ```

  Output yang didapatkan adalah 13 karena angka 13 adalah elemen yang di _input_ pertama kedalam _queue_ sehingga berada di posisi terdepan.

- _back_

  _Back_ merupakan fungsi yang digunakan untuk mendapatkan nilai dari elemen yang berada di posisi paling belakang antrean.

  ```cpp
  #include <queue>
  using namespace std;

  int main () {
    queue<int> q1;
    q1.push(13);
    q1.push(9);
    q1.push(6);
    q1.back(); // 6
  }
  ```

  Output yang didapatkan adalah 6 karena angka 6 adalah elemen yang di _input_ terakhir kedalam _queue_ sehingga berada di posisi paling belakang.


## Heap

_Heap_ adalah struktur data berbentuk pohon biner yang memenuhi sifat heap, di mana elemen pada setiap nodenya memiliki nilai yang lebih besar atau lebih kecil daripada elemen-elemen node pada anak-anaknya, tergantung pada jenis heap yang digunakan. Heap digunakan secara umum dalam implementasi priority queue.

_Priority queue_ adalah struktur data yang mirip dengan queue biasa, namun dengan satu perbedaan utama: setiap elemen dalam priority queue memiliki prioritas yang menentukan urutan elemen tersebut saat dikeluarkan dari queue.

#### Deklarasi dan Inisialisasi

Untuk melakukan deklarasi _priority queue_, dalam C++ dapat dilakukan dengan mudah menggunakan _Standard Template Library_ (_STL_) queue. 

```cpp
#include <queue>
using namespace std;

int main()
{
    priority_queue<tipe_data> nama_pq;
}

```

Setelah melakukan deklarasi seperti diatas, secara default _priotiy queue_ berada dalam kondisi kosong. Untuk menambah atau menghapus data, kita bisa menggunakan operasi-operasi yang tersedia pada priority queue.

#### Operasi pada Priority Queue

Selanjutnya yang tidak kalah penting adalah bagaimana mengoperasikan data yang disimpan kedalam priority queue. Terdapat beberapa fungsi yang berasosiasi dengan priority queue untuk mengoperasikan data, antara lain:

- **_push_**

   Operasi push berguna untuk menambahkan elemen / data kedalam priority queue.

   ```cpp
    #include <queue>
    #include <iostream>
    using namespace std;

    int main()
    {
        priority_queue<int> pq;
        pq.push(10);
        pq.push(30);
        pq.push(20);
        pq.push(5);

        while (!pq.empty())
        {
            cout << pq.top() << " ";
            pq.pop();
        }
    }

   ```
   Output
   ```
   30 20 10 5 
   ```

   Secara default, priority_queue di C++ diimplementasikan sebagai max-heap. Ini berarti elemen terbesar akan selalu berada di posisi paling atas (root) dari heap. Untuk melakukan pengurutan secara terbalik dari kondisi defaultnya, kita bisa melakukan deklarasi prioirty queue seperti dibawah ini.

   ```cpp
    #include <queue>
    #include <iostream>
    using namespace std;

    int main()
    { 
        priority_queue<int, vector<int>, greater<int>> pq;
        pq.push(10);
        pq.push(30);
        pq.push(20);
        pq.push(5);

        while (!pq.empty())
        {
            cout << pq.top() << " ";
            pq.pop();
        }
    }

   ```

   Output
   ```
   5 10 20 30
   ```

- **_pop_**

   Operasi pop berguna untuk menghapus elemen dengan prioritas tertinggi dari priority queue.

   ```cpp
    #include <queue>
    #include <iostream>
    using namespace std;

    int main()
    { 
        priority_queue<int> pq;
        pq.push(10);
        pq.pop();
        cout << pq.size() << endl;
    }
   ```
   Output
   ```
   0
   ```

- **_top_**

   Operasi top memiliki fungsi untuk Mmngembalikan elemen dengan prioritas tertinggi tanpa menghapusnya.

   ```cpp
    #include <queue>
    #include <iostream>
    using namespace std;

    int main()
    { 
        priority_queue<int> pq;
        pq.push(10);
        pq.push(30);
        cout << pq.top() << endl;
    }
    ```
    Output
    ```
    30
    ```

- **_empty_**

  Operasi empty berguna untuk mengecek apakah priority queue kosong. Apabila priority queue kosong, maka fungsi empty() akan mengembalikan nilai True atau 1 dan mengembalikan nilai False atau 0 jika priority queue tidak kosong.

  ```cpp
    #include <queue>
    #include <iostream>
    using namespace std;

    int main()
    { 
        priority_queue<int> pq;
        pq.push(10);
        pq.push(30);
        cout << pq.empty() << endl;
        pq.pop();
        pq.pop();
        cout << pq.empty() << endl;
    }
  ```
  Output
  ```
  0
  1
  ```

- **_size_**

  Operasi size berguna untuk mengembalikan jumlah elemen / data yang ada di dalam priority queue.

  ```cpp
    #include <queue>
    #include <iostream>
    using namespace std;

    int main()
    { 
        priority_queue<int> pq;
        pq.push(10);
        pq.push(30);
        cout << pq.size() << endl;
    }
  ```
  Output
  ```
  2
  ```

#### Aplikasi _Priority Queue_

Priority Queue itu seperti antrean khusus. Beda dengan antrean biasa yang melayani yang datang duluan, Priority Queue selalu mendahulukan yang paling penting.

Dalam algoritma Dijkstra, Priority Queue digunakan untuk menyimpan semua titik (simpul) dari sebuah peta. Prioritasnya dihitung berdasarkan jarak terpendek dari titik awal. Jadi, Priority Queue ini akan selalu memberikan titik yang jalurnya paling pendek untuk diproses terlebih dahulu.

Dengan cara ini, algoritma Dijkstra bisa mencari dan menemukan jalur terpendek dengan sangat cepat dan efisien. Tanpa Priority Queue, prosesnya akan jauh lebih lambat karena harus memeriksa semua titik satu per satu.

## Set

_Set_ merupakan struktur data yang merupakan kontainer berjenis asosiatif dimana setiap elemen harus memiliki nilai yang **unik**. Nilai-nilai yang disimpan ke dalam _set_ diurutkan secara spesifik, baik dalam urutan naik (_ascending_) atau turun (_descending_). 

#### Deklarasi dan Inisialisasi _Set_

Untuk melakukan deklarasi _Set_, dalam C++ dapat dilakukan dengan mudah menggunakan _Standard Template Library_ (_STL_). 

```
set<DATA_TYPES> SET_NAMES;
```

Setelah melakukan deklarasi, secara default _Set_ berada dalam kondisi kosong. Untuk melakukan inisialisasi yang paling sederhana dapat dilakukan dengan cara berikut: 

```cpp
#include <iostream>
#include <set>
using namespace std;

int main(){
    set<int> angka;
    angka = {1, 2, 3, 4, 5};
}
```

atau secara langsung 

```cpp
#include <iostream>
#include <set>
using namespace std;

int main(){
    set<int> angka = {1, 2, 3, 4, 5};
}
```

#### Ciri Khas Set

_Set_ memiliki beberapa ciri khas yang membedakannya dengan struktur data lainnya, antara lain:

1. Penyimpanan elemen dalam _Set_ disusun secara terurut (_sorted_). Secara default urutan penyimpanan elemen dalam _Set_ disusun secara naik (_ascending_). Namun, kita dapat mengubah urutan penyimpanan elemen dalam _Set_ sehingga menjadi turun (_descending_) dengan menggunakan kode ini saat deklarasi _Set_:

    ```
    set <data_type, greater<data_type>> set_name;
    ```

2. Seluruh elemen yang disimpan ke dalam _set_ adalah **unik**. Hal ini membuat struktur data _set_ menghindari adanya elemen yang duplikat. Apabila terdapat elemen yang duplikat maka hanya akan disimpan satu saja elemen ke dalam _set_.

3. Elemen atau nilai yang disimpan ke dalam _set_ bersifat _**immutable**_, artinya ketika suatu nilai disimpan ke dalam _set_ maka nilai tersebut tidak dapat dimodifikasi, namun tetap dapat untuk dihapus.

4. Teknik pencarian dalam _set_ mengimplementasikan teknik **Binary Search Tree**

5. Elemen elemen yang disimpan ke dalam _set_ tidak **diindeks (_unindexed_)**.

#### Operasi dalam Set

Terdapat banyak sekali fungsi yang dapat dimanfaatkan untuk melakukan operasi terhadap data yang ada di dalam _set_. Beberapa operasi yang dapat dimanfaatkan antara lain: 

- _begin_ dan _end_

  _begin_ adalah fungsi yang digunakan untuk mengembalikan _iterator_ yang menunjuk ke elemen pertama dari _set_. Sedangkan _end_ mengembalikan _iterator_ yang menunjuk ke elemen terakhir dari _set_. Kedua fungsi ini kerap kali digunakan untuk menelusuri seluruh bagian dalam _set_ dan biasanya dipadukan dengan perulangan. 

  ```cpp
  #include <iostream>
  #include <set>
  using namespace std;

  int main(){
      set<int> angka = {1, 4, 2, 3, 5};
      for (auto it = angka.begin(); it != angka.end(); ++it)
          cout << ' ' << *it;
  }
  ```

  Output: 

  ```
  1 2 3 4 5
  ```

- _size_

  _Size_ adalah fungsi yang digunakan untuk mendapatkan ukuran atau jumlah elemen yang berada di dalam _set_. Fungsi ini akan mengembalikan integer yang menyatakan jumlah elemen.

  ```cpp
  #include <iostream>
  #include <set>
  using namespace std;

  int main(){
    set<int> angka = {1, 4, 2, 3, 5};
    cout << angka.size();
  }
  ```

  Output: 

  ```
  5
  ```
  Apabila terdapat elemen yang duplikat maka hanya akan terhitung satu. Misalnya dari contoh diatas isi _set_ nya adalah 1, 1, 2, 2, 4 maka _size_ dari _set_ tersebut adalah 3 yakni elemen 1, 2, dan 4.

- _max size_

  Fungsi _max size_ akan mengembalikan ukuran atau jumlah elemen maksimal yang dapat dimasukkan ke dalam _set_.

  ```cpp
  #include <iostream>
  #include <set>
  using namespace std;

  int main(){
    set<int> angka = {1, 4, 2, 3, 5};
    cout << "Maximum size dari set angka diatas adalah : " << angka.max_size();
  }
  ```

  Output:

  ```
  Maximum size dari set angka diatas adalah : 461168601842738790
  ```

- _empty_

  _Empty_ digunakan untuk mengecek apakah suatu _set_ kosong atau tidak. Fungsi ini mengembalikan boolena, _**true**_ jika _set_ kosong dan _**false**_ jika sebaliknya.

  ```cpp
  #include <iostream>
  #include <set>
  using namespace std;

  int main(){
    set<int> angka;
    cout << "Kondisi awal : " << angka.empty() << endl;
    angka = {1, 4, 2, 3, 5};
    cout << "Kondisi akhir : " << angka.empty();
  }
  ```

  Output: 
  ```
  Kondisi awal : 1
  Kondisi akhir : 0
  ```

- _insert_

  _insert_ digunakan untuk menambahkan elemen baru ke dalam _set_. Fungsi _insert_ dapat digunakan untuk menambahkan elemen baru secara langsung, atau menambahkan elemen ke posisi tertentu dengan mencantumkan posisi _iterator_. Berikut adalah _pseudocode_ atau penulisan sintaksis untuk fungsi _insert_.

  ```
  Insert Elemen Baru Secara Langsung ke dalam Set
  iterator set_name.insert(element)

  Untuk Insert Elemen Pada Range Tertentu
  void set_name.insert(iterator position1, iterator position2) 
  ```

  Sebagai contoh, berikut adalah implementasi kedua metode _insert_ secara sederhana:

  ```cpp
  #include <bits/stdc++.h>
  using namespace std;

  int main(){
      set<int> s1;
      s1.insert(1);
      s1.insert(4);
      s1.insert(2);
      s1.insert(5);
      s1.insert(3);

      cout << "Elemen pada Set 1: ";
      for (auto it = s1.begin(); it != s1.end(); it++)
          cout << *it << " ";

      set<int> s2;

      s2.insert(s1.find(3), s1.end());

      cout << "\nElemen pada Set 2: ";
      for (auto it = s2.begin(); it != s2.end(); it++)
          cout << *it << " ";

  }
  ```

  Output:
  ```
  Elemen pada Set 1: 1 2 3 4 5 
  Elemen pada Set 2: 3 4 5 
  ```

- _erase_

  Fungsi _erase_ digunakan untuk menghapus elemen dari sebuah set. Fungsi ini bisa dipakai dengan tiga cara:

  - Menghapus elemen berdasarkan posisinya.

  - Menghapus beberapa elemen sekaligus berdasarkan rentang posisinya.

  - Menghapus elemen berdasarkan nilainya. 

Berikut ini _pseudocode_ atau penulisan sintaksis dari fungsi _erase_.

  ```
  setname.erase(position)
  setname.erase(startingposition, endingposition)
  setname.erase(value)
  ```

  Sebagai contoh, berikut ini adalah implementasi dari beberapa metode untuk menghapus elemen dalam _set_.

  - Hapus berdasarkan posisi

    ```cpp
    #include <iostream>
    #include <set>

    using namespace std;

    int main(){
      set<int> angka{ 1, 2, 3, 4, 5 };
        set<int>::iterator it;

        it = angka.begin();

        it++;

        angka.erase(it);
        
        for (auto it = angka.begin();
            it != angka.end(); ++it)
            cout << ' ' << *it;
        
    }
    ```

    Output: 
    ```
    1 3 4 5
    ```

  - Hapus elemen pada rentang tertentu 

    ```cpp
    #include <iostream>
    #include <set>

    using namespace std;

    int main(){
      set<int> angka{ 1, 2, 3, 4, 5 };
      set<int>::iterator it1, it2;

      it1 = angka.begin();
      it2 = angka.end();

      it1++;
      it1++;

      angka.erase(it1, it2);
        
      for (auto it = angka.begin(); it != angka.end(); ++it)
        cout << ' ' << *it;
    }
    ```
    Output: 
    ```
    1 2
    ```
  
  - Menghapus Elemen berdasarkan Value 

    ```cpp
    #include <iostream>
    #include <set>
    #include <string>

    using namespace std;

    int main(){

      set<string> schematics{ "National", "Programming", "Contest", "2024" };
      schematics.erase("Programming");
      for (auto it = schematics.begin(); it != schematics.end(); ++it)
        cout << ' ' << *it;
        
    }
    ```

    Output: 
    ```
    2024 Contest National
    ```

- _find_ 

  _find_ merupakan fungsi untuk melakukan pencarian ke dalam _set_ yang mengembalikan iterator ke elemen dicari dalam _set_ jika ditemukan, jika tidak, mengembalikan iterator ke akhir. 

  ```cpp
  #include <iostream>
  #include <set>

  using namespace std;

  int main(){
    set<int> s1{ 1, 4, 5, 2, 3 };

      auto lower_bound = s1.find(2); 
      
      for(auto it = lower_bound; it != s1.end(); ++it){
        cout << " " << *it;
      }
      
  }
  ```

  Output: 
  ```
  2 3 4 5
  ```
  Output tersebut didapat karena pada batas bawah atau _lower bound_ kita mencoba menemukan posisi atau _iterator_ dari elemen 2. Elemen 2 berada pada posisi atau _iterator_ kedua dalam set. Sehingga pada perulangan, iterasi dimulai dari posisi kedua yakni elemen bernilai 2. 

- _clear_

  _Clear_ merupakan fungsi yang berfungsi untuk menghapus seluruh elemen pada _set_ (mengosongkan _set_).

  ```cpp
  #include <iostream>
  #include <set>

  using namespace std;

  int main(){
    set<int> s1{ 1, 4, 5, 2, 3 };
    s1.clear();
    cout << s1.empty();
  }
  ```

  Output:
  ```
  1
  ```

  Terlihat pada output muncul angka 1 atau _true_ yang merupakan hasil pengecekan menggunakan fungsi _empty_ setelah _set_ di _clear_.

## Map
_Map_ adalah struktur data asosiatif dalam C++ yang menyimpan elemen-elemen dalam pasangan _key-value_. Key (kunci) digunakan untuk mengidentifikasi elemen secara unik, sedangkan value (nilai) adalah data yang terkait dengan kunci tersebut. Map menyediakan cara yang efisien untuk mencari, menambahkan, dan menghapus elemen berdasarkan kunci.

<div align="center">

![image](https://github.com/user-attachments/assets/2362e099-0b75-4a16-bc67-974ad08e6669)

<em>Ilustrasi Struktur Data Map</em>
</div>

### Deklarasi dan Inisialisasi Map
Dalam C++, map dapat dideklarasikan dengan menggunakan Standard Template Library (STL) sebagai berikut:

```cpp
map<key_type, value_type> map_name;
```

- key_type adalah tipe data dari kunci (key).
- value_type adalah tipe data dari nilai (value).
- map_name adalah nama dari map yang dideklarasikan.

### Operasi dalam _Map_
Beberapa operasi yang umum dilakukan pada map termasuk:

- **_insert_**

    Insert digunakan untuk menambahkan elemen baru ke dalam map. Jika kunci yang dimasukkan sudah ada, nilai yang terkait dengan kunci tersebut akan diperbarui.

    ```cpp
    #include <iostream>
    #include <map>
    using namespace std;

    int main()
    {
        map<int, string> student;
        student.insert({1, "A"});
        student.insert({2, "B"});

        for (const auto &entry : student)
        {
            cout << entry.first << " : " << entry.second << endl;
        }

        // Menambahkan elemen dengan kunci yang sudah ada
        student[2] = "C";

        for (const auto &entry : student)
        {
            cout << entry.first << " : " << entry.second << endl;
        }
    }
    ```

    Output 

    ```cpp
    1 : A
    2 : C
    ```

-  **_erase_**

    Erase digunakan untuk menghapus elemen dari map berdasarkan kunci atau posisi iterator.

    ```cpp
    #include <iostream>
    #include <map>
    using namespace std;

    int main() {
        map<int, string> student = {{1, "A"}, {2, "B"}, {3, "C"}};

        student.erase(2);  // Hapus elemen dengan kunci 2

        for (const auto &entry : student) {
            cout << entry.first << " : " << entry.second << endl;
        }
    }
    ```

    Output

    ```
    1 : A
    3 : C
    ```

- **_find_**

    Find digunakan untuk mencari elemen dengan kunci tertentu dalam map. Jika ditemukan, fungsi ini mengembalikan iterator ke elemen yang sesuai; jika tidak, mengembalikan iterator ke end.

    ```cpp
    #include <iostream>
    #include <map>
    using namespace std;

    int main() {
        map<int, string> student = {{1, "A"}, {2, "B"}, {3, "C"}};

        auto it = student.find(2);
        if (it != student.end()) {
            cout << "Ditemukan: " << it->first << " : " << it->second << endl;
        } else {
            cout << "Tidak ditemukan" << endl;
        }
    }
    ```

    Output
    ```
    Ditemukan: 2 : B
    ```

- **_size_**

    Sesuai dengan namanya, size digunakan untuk mendapatkan jumlah elemen yang ada dalam map.

    ```cpp
    #include <iostream>
    #include <map>
    using namespace std;

    int main() {
        map<int, string> student = {{1, "A"}, {2, "B"}, {3, "C"}};
        cout << "Total Elemen: " << student.size() << endl;
    }
    ```

    Output

    ```cpp
    Total Elemen: 3
    ```

- **_empty_**

   Empty digunakan untuk memeriksa apakah map kosong atau tidak. Fungsi ini mengembalikan true (1) jika kosong dan false (0) jika tidak.

   ```cpp
    #include <iostream>
    #include <map>
    using namespace std;

    int main() {
        map<int, string> student;
        cout << "Kosong? " << student.empty() << endl;

        student[1] = "A";
        cout << "Kosong? " << student.empty() << endl;
    }
   ```

   Output
   ```
   Kosong? 1
   Kosong? 0
   ```

- **_clear_**

   Clear digunakan untuk menghapus semua elemen dalam map, sehingga map menjadi kosong.

   ```cpp
    #include <iostream>
    #include <map>
    using namespace std;

    int main() {
        map<int, string> student = {{1, "Alice"}, {2, "Bob"}, {3, "Charlie"}};
        student.clear();
        cout << "Kosong? " << student.empty() << endl;
    }
    ```

    Output
    ```
    Kosong? 1
    ```
### Aplikasi _Map_

Map di C++ sangat berguna untuk menyimpan data yang berpasangan, seperti kamus atau tabel. Contohnya, saat setiap nama hanya punya satu nomor telepon.

Ada beberapa pilihan:

- `multimap`: Untuk menyimpan data yang kuncinya boleh sama, misalnya satu nama punya lebih dari satu nomor telepon.

- `unordered_map`: Untuk pencarian data yang lebih cepat.

Pilihannya tergantung kebutuhan.
    
 

   
    
    
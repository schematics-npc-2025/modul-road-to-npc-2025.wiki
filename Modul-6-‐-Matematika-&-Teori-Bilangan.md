## Daftar Isi
- [Aritmatika Modular](#aritmatika-modular)
- [Bilangan Prima](#bilangan-prima)
    - [Definisi Bilangan Prima](#definisi-bilangan-prima)
    - [Uji Keprimaan](#uji-keprimaan-primality-testing)
    - [Generasi Bilangan Prima](#generasi-bilangan-prima)
        - [Iterasi](#iterasi)
        - [_Sieve of Eratosthenes_](#sieve-of-eratosthenes)
- [FPB](#FPB)
- [KPK](#KPK)

## Aritmatika Modular

Modulo (% atau _mod_) merupakan operator matematika untuk mendapatkan sisa bagi suatu bilangan terhadap suatu bilangan lainnya. Operasi a _mod_ m biasa dibaca "a modulo m" yang menghasilkan sisa bagi hasil a terhadap m. Sebagai contoh:

- 5 _mod_ 2 = 1
- 10 _mod_ 4 = 2
- 21 _mod_ 7 = 0

Sifat dasar dari operasi modulo:

- (a+b) mod m = ((a mod m)+(b mod m)) mod m
- (a-b) mod m = ((a mod m)-(b mod m)) mod m
- (axb) mod m = ((a mod m)x(b mod m)) mod m
- a<sup>b</sup> _mod_ m = (a _mod_ m)b _mod_ m
- (-a) _mod_ m = (-(a _mod_ m)+m) _mod_ m

## Bilangan Prima

### Definisi Bilangan Prima

Bilangan prima merupakan bilangan bulat **positif** yang tepat **memiliki dua faktor** (pembagi), yakni 1 dan dirinya sendiri. Contoh bilangan prima adalah 2, 3, 5, 7, dst.

Bilangan prima memiliki lawan yakni **bilangan komposit**. Berbalik dengan bilangan prima, bilangan komposit adalah bilangan yang memiliki lebih dari dua faktor. Contoh bilangan komposit adalah 4, 6, 24, 26, dst.

### Uji Keprimaan (_Primality Testing_)

Uji keprimaan adalah proses untuk menentukan apakah suatu bilangan bulat, misalnya _N_, merupakan bilangan prima. Cara yang paling dasar untuk melakukannya adalah dengan memeriksa apakah _N_ bisa dibagi habis oleh bilangan lain, selain 1 dan dirinya sendiri.Beberapa cara untuk melakukan uji keprimaan antara lain:

1. Melakukan iterasi dari 2 hingga _N_ - 1

   Dengan cara yang pertama ini, dilakukan iterasi dari 2 hinggan _N_ - 1 untuk mengetahui apakah ada angka selain 2 dan _N_ yang habis membagi _N_.

   ```cpp
   bool isPrimeNaive(int n){
       if(n <= 1){
           return false;
       }
       for(int i = 2; i < n; i++){
           if(n % i == 0){
               return false;
           }
       }
       return true;
   }
   ```

   Cara uji yang pertama ini memiliki kompleksitas _O(n)_

2. Memanfaatkan observasi sehingga mengecek dengan iterasi hingga $\sqrt{_N}$

   Terdapat cara yang lebih efektif ketimbang cara dengan kompleksitas _0(N)_ diatas, yakni dengan memanfaatkan observasi bahwa jika _N_ = a $\times$ b, dan a $\leq$ b, maka a $\leq$ $\sqrt{_N}$ dan b $\geq$ $\sqrt{_N}$. Dengan memanfaatkan observasi ini, hanya diperlukan pemeriksaan hingga $\sqrt{_N}$ sehingga kompleksitas waktunya adalah _O($`\sqrt{_N}`$)_.

   ```cpp
    bool isPrimeSqrt(int n){
        if(n <= 1){
            return false;
        }
        int i = 2;
        while(i*i <= n){
            if(n % i == 0){
                return false;
            }
            i++;
        }
        return true;
    }
   ```
   

### Generasi Bilangan Prima

Generasi Bilangan Prima adalah aktivitas untuk mendapatkan bilangan prima. Beberapa cara dapat dilakukan untuk mendapatkan (_generate_) bilangan prima yang tidak lebih daripada _N_, yakni dengan cara iterasi dan _Sieve of Eratosthenes_.

#### Iterasi

Generasi bilangan prima menggunakan iterasi merupakan cara yang paling sederhana untuk diterapkan. Pada dasarnya untuk melakukan generasi bilangan prima dengan cara ini diperlukan dua tahapan pentingan yakni iterasi itu sendiri dan uji keprimaan seperti yang telah dijelaskan sebelumnya. 

```cpp
#include <bits/stdc++.h>
using namespace std;

void simplePrimeGeneration(int n){
	for (int i = 2; i <= n; i++){
		if(isPrimeSqrt(i)){
			cout << i << " ";
		}
	}
}

int main(){
	simplePrimeGeneration(15);
}
```

 Output

   ```
    2 3 5 7 11 13
   ```
Pada contoh kode yang diberikan, digunakan fungsi `isPrimeSqrt` yang telah dibuat sebelumnya untuk keperluan uji keprimaan. Dilakukan iterasi pada setiap angka dari 2 hingga ke-_N_, dan apabila pada angka ke-_i_ memenuhi syarat sebagai bilangan prima, akan di-_printout_ sebagai hasil dari bilangan prima. Pada contoh yang diberikan, _N_ bernilai 15, yang artinya adalah mencari seluruh bilangan prima hingga _N_ (_include_). Dengan menggunakan cara iterasi, didapatkan kompleksitas program adalah _O(N $`\sqrt{N}`$)_.

#### Sieve Of Eratosthenes

Sieve of Eratosthenes merupakan salah satu algoritma pembangkitan bilangan prima yang lebih cepat dibandingkan menggunakan iterasi. **Ide utama dari algoritma ini adalah mengeliminasi bilangan-bilangan dari calon bilangan prima, yaitu bilangan komposit.**

Diketahui bilangan komposit _c_ dapat dinyatakan sebagai _c_ = _p_ $\times$ _q_ dengan _p_ merupakan bilangan prima. Bilangan komposit diperoleh dari kelipatan _q_ bilangan prima, dan bilangan ini akan dieliminasi.

Misal: Diketahui 13 adalah bilangan prima, maka 26, 39, 52, dst... akan dieliminasi dari calon bilangan prima.

Sehingga secara lengkap prosedur dari Algoritma _Sieve of Eratosthenes_ adalah sebagai berikut:

1. Seluruh bilangan bulat positif dari 2 hingga _N_ belum dieliminasi
2. Iterasi dari 2 hingga _N_

    a. Jika bilangan ini belum dieliminasi, artinya bilangan ini merupakan bilangan prima

    b. Lakukan iterasi untuk mengeliminasi kelipatan bilangan tersebut


Berikut ini merupakan contoh kode Algoritma _Sieve of Eratosthenes_
```cpp
#include <bits/stdc++.h>
using namespace std;

void SieveOfEratosthenes(int n){
	bool prime[n + 1];
	memset(prime, true, sizeof(prime));

	for (int p = 2; p * p <= n; p++) {
		if (prime[p] == true) {
			for (int i = p * p; i <= n; i += p)
				prime[i] = false;
		}
	}

	for (int p = 2; p <= n; p++)
		if (prime[p])
			cout << p << " ";
}

int main(){
	int n = 30;
	SieveOfEratosthenes(n);
	return 0;
}
```

 Output

   ```
    2 3 5 7 11 13 17 19 23 29 
   ```

Untuk kompleksitas waktu, perhitungan matematis membuktikan bahwa solusi bekerja dalam O(N $\log{ (\log{N}) } $).
              
## FPB
Faktor Persekutuan Terbesar (FPB) dari dua bilangan bulat adalah bilangan terbesar yang bisa membagi habis kedua bilangan tersebut tanpa sisa.
Sintaks yang digunakan dalam mencari FPB adalah sebagai berikut.
```
#include <bits/stdc++.h>

using namespace std;

long long fpb(long long int a, long long int b)
{
  if (b == 0)
    return a;
  return fpb(b, a % b);
}

int main()
{
    int a = 15, b = 20;
    cout << "FPB dari " << a << " dan " 
         << b << " adalah " << fpb(a, b);
    return 0;
}
```

Output
```
FPB dari 15 dan 20 adalah 5
```

## KPK
Kelipatan Persekutuan Terkecil (KPK) dari dua atau lebih bilangan adalah bilangan bulat  terkecil yang bisa habis dibagi oleh semua bilangan tersebut. Dengan kata lain, KPK adalah kelipatan paling kecil yang sama-sama dimiliki oleh semua bilangan yang ada.
Sintaks yang digunakan dalam mencari KPK adalah sebagai berikut.
```
#include <bits/stdc++.h>

using namespace std;

int kpk(int a, int b)
{
    int terbesar = max(a, b);
    int terkecil = min(a, b);
    for (int i = terbesar; ; i += terbesar) {
        if (i % terkecil  == 0)
            return i;
    }
}

int main()
{
    int a = 15, b = 20;
    cout << "KPK dari " << a << " dan " 
         << b << " adalah " << kpk(a, b);
    return 0;
}

```

Output
```
KPK dari 15 dan 20 adalah 60
```
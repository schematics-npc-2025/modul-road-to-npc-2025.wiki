## Daftar Isi

- [Daftar Isi](#daftar-isi)
- [Konsep Graf](#konsep-graf)
- [Jenis Graf](#jenis-graf)
  - [Undirected Graph (Tidak Berarah)](#undirected-graph-tidak-berarah)
  - [Directed Graph (Berarah)](#directed-graph-berarah)
  - [Unweighted Graph (Tidak Berbobot)](#unweighted-graph-tidak-berbobot)
  - [Weighted Graph (Berbobot)](#weighted-graph-berbobot)
  - [Tree](#tree)
- [Representasi Graf](#representasi-graf)
  - [Adjacency Matrix](#adjacency-matrix)
  - [Adjacency List](#adjacency-list)
  - [Edge List](#edge-list)
- [Traversal Graf](#traversal-graf)
  - [DFS (*Depth-First Search*)](#dfs-depth-first-search)
  - [BFS (*Breadth-First Search*)](#bfs-breadth-first-search)
- [Shortest Path](#shortest-path)
  - [Dijkstra](#dijkstra)
    - [Penjelasan](#penjelasan)
    - [Langkah-langkah](#langkah-langkah)
    - [Contoh](#contoh)
    - [Implementasi](#implementasi)
  - [Bellman-Ford](#bellman-ford)
    - [Penjelasan](#penjelasan-1)
    - [Langkah-langkah](#langkah-langkah-1)
    - [Implementasi](#implementasi-1)
  - [Floyd-Warshall](#floyd-warshall)
    - [Penjelasan](#penjelasan-2)
    - [Implementasi](#implementasi-2)

## Konsep Graf

Graf merupakan struktur data untuk merepresentasikan hubungan berpasangan antara objek-objek. Graf terdiri dari :
- **Node / Vertex :** objek yang merepresentasikan suatu konsep atau entitas.
- **Edge :** penghubung antar dua node.

Sebagai contoh, misalkan kita ingin membuat graf untuk merepresentasikan sejumlah kota yang terhubung oleh beberapa jalan. Kita dapat menganggap kota sebagai *node* dan jalan sebagai *edge*.

![contoh](https://github.com/user-attachments/assets/365ecd2a-6c8f-4117-aa99-6307b8a4649e)

Maksud dari gambar di atas adalah :
- Terdapat 5 kota, yaitu A, B, C, D, dan E.
- Terdapat 7 jalan, yaitu:
  1. Antara kota A dengan B
  2. Antara kota A dengan E
  3. Antara kota B dengan E
  4. Antara kota B dengan C
  5. Antara kota C dengan E
  6. Antara kota C dengan D
  7. Antara kota D dengan E

## Jenis Graf

### Undirected Graph (Tidak Berarah)

Setiap *edge* dapat ditelusuri dari 2 arah, misal *edge* **A - B** dapat ditelusuri dari **A** ke **B** dan **B** ke **A**.

### Directed Graph (Berarah)

Terdapat *edge* yang memiliki arah, misal *edge* **A** &rarr; **B** hanya dapat ditelusuri dari **A** ke **B**.

### Unweighted Graph (Tidak Berbobot)

Setiap *edge* tidak memiliki bobot dan hanya bermakna sebagai hubungan antar *node*.

### Weighted Graph (Berbobot)

Setiap *Edge* memiliki suatu nilai atau bobot, bisa berupa jarak, biaya, waktu tempuh, dan lain-lain.

### Tree

*Tree* merupakan bentuk khusus dari graf. Seluruh *node* pada *tree* saling terhubung (tidak ada *node* yang tidak dapat dikunjungi dari *node* lain) dan tidak terdapat ***cycle***. *Cycle* terjadi ketika terdapat sebuah *path* / jalur yang berawal dan berakhir pada *node* yang sama tanpa melewati *edge* yang sama.

![tree](https://github.com/user-attachments/assets/eb9c4753-ea66-4b5d-b3f3-035acc23e46e)

<img height="300" alt="cyclic" src="https://github.com/user-attachments/assets/224f73dc-6044-4f84-ab1a-eac658fdb702">

## Representasi Graf

Dalam pemrograman, terdapat 3 cara yang dapat digunakan untuk merepresentasikan sebuah graf, yaitu *adjacency matrix*, *adjacency list*, dan *edge list*.

### Adjacency Matrix

Kita akan menggunakan matriks berukuran **V** &times; **V** dengan **V** merupakan bayaknya *node*.

Pada graf tidak berbobot:
- Jika terdapat *edge* dari **A** ke **B**, maka ```matrix[A][B] = 1```
- Jika tidak ada, maka ```matrix[A][B] = 0```

<table align="center">
  <tr>
    <td>
      <table border="1">
        <tr>
          <th></th>
          <th>A</th>
          <th>B</th>
          <th>C</th>
          <th>D</th>
        </tr>
        <tr>
          <td>A</td>
          <td>0</td>
          <td>1</td>
          <td>1</td>
          <td>0</td>
        </tr>
        <tr>
          <td>B</td>
          <td>0</td>
          <td>0</td>
          <td>1</td>
          <td>0</td>
        </tr>
        <tr>
          <td>C</td>
          <td>0</td>
          <td>0</td>
          <td>0</td>
          <td>1</td>
        </tr>
        <tr>
          <td>D</td>
          <td>0</td>
          <td>0</td>
          <td>0</td>
          <td>0</td>
        </tr>
      </table>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/fc30b3f9-6463-40cd-bf1b-1bc7d64f4761" alt="matrix_unweighted">
    </td>
  </tr>
</table>

Pada graf berbobot:
- Jika terdapat *edge* dari **A** ke **B** dengan bobot **w**, maka ```matrix[A][B] = w```
- Jika tidak ada, maka ```matrix[A][B] = ∞```

<table align="center">
  <tr>
    <td>
      <table border="1">
        <tr>
          <th></th>
          <th>A</th>
          <th>B</th>
          <th>C</th>
          <th>D</th>
        </tr>
        <tr>
          <td>A</td>
          <td>∞</td>
          <td>3</td>
          <td>2</td>
          <td>∞</td>
        </tr>
        <tr>
          <td>B</td>
          <td>∞</td>
          <td>∞</td>
          <td>5</td>
          <td>∞</td>
        </tr>
        <tr>
          <td>C</td>
          <td>∞</td>
          <td>∞</td>
          <td>∞</td>
          <td>7</td>
        </tr>
        <tr>
          <td>D</td>
          <td>∞</td>
          <td>∞</td>
          <td>∞</td>
          <td>∞</td>
        </tr>
      </table>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/69b87ae7-6aa4-432a-bc3a-7b9211c8ad5d" alt="matrix_weighted">
    </td>
  </tr>
</table>

Pada graf tidak berarah, misalkan terdapat edge **A - B**, maka beri nilai pada ```matrix[A][B]``` dan ```matrix[B][A]```.

Contoh implementasi (graf berbobot dan berarah) :

```cpp
#include <iostream>
using namespace std;
const int INF = 100000000;

int main() {
    int adj_matrix[4][4];

    // Isi semua dengan INF
    for(int i = 0; i < 4; ++i) {
        for(int j = 0; j < 4; ++j) {
            adj_matrix[i][j] = INF;
        }
    }

    adj_matrix[0][1] = 3; // A -> B
    adj_matrix[0][2] = 2; // A -> C

    adj_matrix[1][2] = 5; // B -> C

    adj_matrix[2][3] = 7; // C -> D
}
```

Contoh implementasi (graf tidak berbobot dan tidak berarah) :

```cpp
#include <iostream>
using namespace std;

int main() {
    int adj_matrix[4][4];

    // Isi semua dengan 0
    for(int i = 0; i < 4; ++i) {
        for(int j = 0; j < 4; ++j) {
            adj_matrix[i][j] = 0;
        }
    }

    // A - B
    adj_matrix[0][1] = 1; // A -> B
    adj_matrix[1][0] = 1; // B -> A

    // A - C
    adj_matrix[0][2] = 1; // A -> C
    adj_matrix[2][0] = 1; // C -> A

    // B - C
    adj_matrix[1][2] = 1; // B -> C
    adj_matrix[2][1] = 1; // C -> B

    // C - D
    adj_matrix[2][3] = 1; // C -> D
    adj_matrix[3][2] = 1; // D -> C
}
```

Berikut adalah beberapa sifat dari *Adjacency Matrix* :
- Mudah untuk diimplementasikan.
- Kompleksitas waktu rendah, yaitu $O(1)$ untuk menambah, menghapus, dan mengakses *edge*.
- Membutuhkan memori besar, yaitu selalu $O(V^2)$, sehingga tidak bisa digunakan untuk graf dengan *node* yang banyak.

### Adjacency List

Untuk setiap *node*, akan disimpan list yang berisi *node-node* yang terhubung dengan *node* tersebut (tetangga). Untuk menyimpan list tetangga bisa menggunakan struktur data *dynamic array*.

Pada graf tidak berbobot, cukup simpan *node-node* tetangga :

<table align="center">
  <tr>
    <td>
      <table border="1">
        <tr>
          <th>Node</th>
          <th>Tetangga</th>
        </tr>
        <tr>
          <td>A</td>
          <td>[ B, C ]</td>
        </tr>
        <tr>
          <td>B</td>
          <td>[ C ]</td>
        </tr>
        <tr>
          <td>C</td>
          <td>[ D ]</td>
        </tr>
        <tr>
          <td>D</td>
          <td>[ ]</td>
        </tr>
      </table>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/fc30b3f9-6463-40cd-bf1b-1bc7d64f4761" alt="matrix_unweighted">
    </td>
  </tr>
</table>

Pada graf berbobot, simpan *node-node* tetangga beserta bobotnya :

<table align="center">
  <tr>
    <td>
      <table border="1">
        <tr>
          <th>Node</th>
          <th>Tetangga dan Bobot</th>
        </tr>
        <tr>
          <td>A</td>
          <td>[ (B, 3) , (C, 2) ]</td>
        </tr>
        <tr>
          <td>B</td>
          <td>[ (C, 5) ]</td>
        </tr>
        <tr>
          <td>C</td>
          <td>[ (D, 7) ]</td>
        </tr>
        <tr>
          <td>D</td>
          <td>[ ]</td>
        </tr>
      </table>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/69b87ae7-6aa4-432a-bc3a-7b9211c8ad5d" alt="matrix_weighted">
    </td>
  </tr>
</table>

Pada graf tidak berarah, misalkan terdapat edge **A - B**, tambahkan *node* **B** pada list tetangga **A**, serta tambahkan *node* **A** pada list tetangga **B**.

Contoh implementasi (graf berbobot dan berarah) :

```cpp
#include <iostream>
#include <vector>
#include <utility>
using namespace std;

int main() {
    vector<pair<int,int>> adj_list[4];

    adj_list[0].push_back(make_pair(1, 3)); // A -> B
    adj_list[0].push_back(make_pair(2, 2)); // A -> C

    adj_list[1].push_back(make_pair(2, 5)); // B -> C

    adj_list[2].push_back(make_pair(3, 7)); // C- > D
}
```

Contoh implementasi (graf tidak berbobot dan tidak berarah) :

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> adj_list[4];

    // A - B
    adj_list[0].push_back(1); // A -> B
    adj_list[1].push_back(0); // B -> A

    // A - C
    adj_list[0].push_back(2); // A -> C
    adj_list[2].push_back(0); // C -> A

    // B - C
    adj_list[1].push_back(2); // B -> C
    adj_list[2].push_back(1); // C -> B

    // C - D
    adj_list[2].push_back(3); // C- > D
    adj_list[3].push_back(2); // D- > C
}
```

Berikut adalah beberapa sifat dari *Adjacency List* :
- Apabila graf memiliki **E** *edge*, maka total memori yang dibutuhkan adalah $O(E)$.
- Kompleksitas waktu menambah *edge* adalah $O(1)$, serta menghapus dan mengakses adalah $O(K)$ dengan **K** adalah banyaknya tetangga dari *node* yang bersangkutan.

### Edge List

Pada *Edge List*, akan disimpan list semua *edge* yang ada dalam suatu graf. Penyimpanan bisa dilakukan dengan menggunakan *array* biasa maupun *dynamic array*. Pengimplementasian *edge* bisa menggunakan *struct* yang berisi *node-node* yang dihubungkan beserta bobotnya. Alternatif lain adalah menggunakan ```pair<pair<int,int>,int>```.

<table align="center">
  <tr>
    <td>
      <table border="1">
        <tr>
          <th>No</th>
          <th>Edge</th>
        </tr>
        <tr>
          <td>0</td>
          <td>( A, B, 3 )</td>
        </tr>
        <tr>
          <td>1</td>
          <td>( A, C, 2 )</td>
        </tr>
        <tr>
          <td>2</td>
          <td>( B, C, 5 )</td>
        </tr>
        <tr>
          <td>3</td>
          <td>( C, D, 7 )</td>
        </tr>
      </table>
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/c45a0ab9-64b0-4a59-a160-201b037b48ef" alt="edge_list">
    </td>
  </tr>
</table>

Contoh implementasi (struct):

```cpp
#include <iostream>
#include <vector>
using namespace std;

struct edge {
    int node_1, node_2;
    int weight;
};

int main() {
    vector<edge> edge_list;

    edge_list.push_back({0, 1, 3}); // A - B
    edge_list.push_back({0, 2, 5}); // A - C
    edge_list.push_back({1, 2, 2}); // B - C
    edge_list.push_back({2, 3, 7}); // C - D
}
```

Contoh implementasi (pair):

```cpp
#include <iostream>
#include <vector>
#include <utility>
using namespace std;

int main(){
    vector<pair<pair<int,int>,int>> edge_list;

    edge_list.push_back({{0, 1}, 3}); // A - B
    edge_list.push_back({{0, 2}, 5}); // A - C
    edge_list.push_back({{0, 2}, 5}); // B - C
    edge_list.push_back({{2, 3}, 7}); // C - D
}
```

## Traversal Graf
Traversal graf menggunakan DFS (Depth-First Search) dan BFS (Breadth-First Search) adalah dua metode yang umum digunakan untuk menjelajahi atau menelusuri node dan edge dalam graf. Berikut adalah penjelasan lengkap tentang masing-masing metode:

### DFS (*Depth-First Search*)
DFS adalah algoritma traversal yang menjelajahi graf dengan cara menelusuri satu jalur hingga ke simpul terdalam sebelum mundur dan mengeksplorasi jalur lainnya.

```cpp
void dfs(vector<long> &result, long start){
    vector<bool> visited(vertex, false);
    stack<long> st;

    st.push(start);
    visited[start] = true;
    result.push_back(start);

    while(!st.empty()){
        long temp = st.top();
        st.pop();

        if(!visited[temp]){
            result.push_back(temp);
            visited[temp] = true;
        }

        for(auto it:adjList[temp]){
            if (!visited[it.first])
                st.push(it.first);
        }
    }
}
```
DFS menggunakan struktur data stack, yang dapat diimplementasikan secara eksplisit dengan stack. Dengan menggunakan DFS, setiap node pada graf akan dikunjungi dengan urutan sebagai berikut.

<img height="300" alt="cyclic" src="https://github.com/user-attachments/assets/02efdbaf-8539-415d-9f55-7125cc442e2e">


```
0 3 1 4 2
```

Apabila dimulai dari node 0.

### BFS (*Breadth-First Search*)
BFS adalah algoritma traversal yang menjelajahi graf dengan cara menelusuri semua tetangga dari node saat ini sebelum bergerak lebih jauh. 

```cpp
void bfs(vector<long> &result, long start){
    vector<bool> visited(vertex, false);
    queue<long> q;

    q.push(start);
    visited[start] = true;
    result.push_back(start);

    while(!q.empty()){
        long temp = q.front();
        q.pop();

        for(auto it:adjList[temp]){
            if (!visited[it.first]){
                q.push(it.first);
                visited[it.first] = true;
                result.push_back(it.first);
            }
        }
    }
}
```
BFS menggunakan struktur data queue, yang memungkinkan traversal level-by-level. Dengan menggunakan BFS, setiap node pada graf akan dikunjungi dengan urutan sebagai berikut.

<img height="300" alt="cyclic" src="https://github.com/user-attachments/assets/02efdbaf-8539-415d-9f55-7125cc442e2e">

```
0 1 2 3 4 
```
Apabila dimulai dari node 0.

## Shortest Path

*Shortest Path* adalah sebuah permasalahan untuk mencari *path* terdekat (memiliki total *weight* minimal) antara 2 *vertex* dalam satu graf. Terdapat beberapa algoritma untuk menyelesaikan permasalahan tersebut. Di bawah ini adalah tabel yang berisi beberapa algoritma yang digunakan untuk menyelesaikan permasalahan *Single Source Shortest Path* :

| Algoritma       | Kompleksitas Waktu  |
| ---             | ---                 |
| BFS             | $O(E + V)$          |
| Dijkstra        | $O((E + V)\log{V})$ |
| Bellman-Ford    | $O(VE)$             |
| Floyd-Warshall  | $O(V^3)$            |

Pada *unweighted graph*, permasalahan *shortest path* dapat dilakukan menggunakan BFS (*Breadth-First Search*) biasa.

Pada *weighted graph*, menggunakan BFS saja tidak akan mendapatkan hasil yang optimal, sehingga perlu menggunakan algoritma seperti Dijkstra, Bellman-Ford, dan Floyd-Warshall.

### Dijkstra

#### Penjelasan

![dijkstra_contoh](https://github.com/user-attachments/assets/aae932ce-9e22-43b6-81fb-c9ba4e09d21f)

Perhatikan gambar di atas, kita akan mencoba mencari *shortest path* dari *vertex* **2** ke **3**.

Jika menggunakan BFS biasa maka solusinya adalah 7, karena nilai tersebut adalah jarak terdekat yang didapatkan dari **2** ke **3**. Sedangkan, total *weight* minimum yang bisa didapatkan adalah 5, yaitu dengan *path* **2** &rarr; **1** &rarr; **3**.

Ide dari Dijkstra adalah kita melakukan "BFS", tetapi selalu proses yang total *weight*-nya terkecil, bukan yang "terdekat". Karena bisa jadi pada langkah-langkah selanjutnya dari BFS, kita bisa mendapatkan yang total *weight*-nya lebih kecil.

Jika pada BFS kita menggunakan *queue*, maka pada kasus ini kita akan menggunakan *priority queue*. Dengan begitu, setiap kali kita push, maka yang berada paling atas adalah yang *weight*-nya paling kecil.

#### Langkah-langkah

1. Set jarak pada *source* menjadi 0, serta jarak pada semua *vertex* lainnya menjadi infinity (dapat digantikan dengan nilai yang sangat besar atau nilai yang tidak akan terpakai).
2. Push vertex source ke *min-priority queue* dengan format (distance, vertex), supaya isi *priority queue* diurutkan dari kecil ke besar berdasarkan distance kemudian vertex.
3. Pop vertex dengan distance yang paling minimum dari *priority queue*.
4. Update distance dari vertex yang terhubung ke vertex yang telah di-pop (vertex dari hasil langkah ke-3) dengan syarat "distance vertex saat ini + edge weight < next vertex distance", lalu push vertex tersebut.
5. Apabila hasil setelah pop vertex tersebut sudah *visited*, maka lakukan *continue*.
6. Lakukan langkah ke-3 sampai ke-5 hingga *priority queue* kosong.

#### Contoh

**Iterasi 0 :**

<table align="center">
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/06841df7-a9b1-4bdd-91d7-7d839f6403cd" alt="15">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/7a6fb8c4-07aa-4814-83ef-e5d355357a31" alt="14">
    </td>
  </tr>
</table>

**Iterasi 1 :**

<table align="center">
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/ffac6f73-e296-4ea8-a47c-61d6826aa854" alt="17">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/7ecea65b-e6b5-41db-ad2d-f2ed2d910206" alt="16">
    </td>
  </tr>
</table>

**Iterasi 2 :**

<table align="center">
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/740000e6-4b36-4d46-b3a3-eafceba7d40d" alt="19">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/d33e070c-37a6-4418-9956-9f37cb953edc" alt="18">
    </td>
  </tr>
</table>

**Iterasi 3 :**

<table align="center">
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/78b90020-27be-4650-9ae8-7b578034986f" alt="21">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/9a50b8d5-1546-4b96-8c84-2e479d1dff33" alt="20">
    </td>
  </tr>
</table>

**Iterasi 4 :**

<table align="center">
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/0a77f092-72ae-4ab5-b9b7-8f528dd9181a" alt="23">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/5de6d1ba-852e-4e19-83f2-040da23a1122" alt="22">
    </td>
  </tr>
</table>

**Hasil :**

<table align="center">
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/83235a0c-6451-4ee7-9193-f5ec9481fb09" alt="25">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/b24fbd06-c3a0-473a-bb67-5a586b517835" alt="24">
    </td>
  </tr>
</table>

#### Implementasi

```cpp
void dijkstra(vector<int> &dist, int source) {
    vector<bool> visited(V, false); // V: banyak vertex
    priority_queue<pair<int,int>,
                   vector<pair<int,int>>,
                   greater<pair<int,int>>> pq;
    
    fill(dist.begin(), dist.end(), INF); // set semua nilai distance menjadi infinite

    pq.push(make_pair(0, source));
    dist[source] = 0;

    while(!pq.empty()) {
        auto temp = pq.top();
        pq.pop();

        if(visited[temp.second])
            continue;
        visited[temp.second] = true;

        for(auto neighbor: adj_list[temp.second]) {
            int next_vertex = neighbor.second;
            int weight = neighbor.first;

            if(temp.first + weight < dist[next_vertex]) {
                dist[next_vertex] = temp.first + weight;
                pq.push(make_pair(dist[next_vertex], next_vertex));
            }
        }
    }
}
```

### Bellman-Ford

#### Penjelasan

Bellman-Ford digunakan untuk mencari *shortest path* dari *single source vertex* ke semua *vertex* lainnya pada *weighted graph*. Tidak seperti Dijkstra, Bellman-Ford bisa digunakan untuk graf yang memiliki edge dengan *weight* negatif.

Alasan mengapa Dijkstra tidak bisa meng-*handle* edge negatif adalah karena Dijkstra menggunakan konsep ***greedy***, tidak seperti Bellman-Ford. Mari kita lihat contoh di bawah ini :

![bellman_ford_contoh_1](https://github.com/user-attachments/assets/dff68e5c-79e1-4ef7-a550-80210dae7945)

Jika menggunakan Dijsktra, maka akan didapatkan *shortest distance* dari **S** ke **A** adalah 3 pada iterasi pertama, karena *vertex* **A** sudah *visited* dan tidak perlu diupdate. Sedangkan, *shortest distance* dari **S** ke **A** seharusnya bernilai 2, yaitu didapatkan dari path **S** &rarr; **B** &rarr; **A**.

Mari kita lihat contoh lain untuk memahami teori dari Bellman-Ford :

![bellman_ford_contoh_2](https://github.com/user-attachments/assets/e3020b69-c3e7-4814-bcb8-543a76c1821d)

Banyaknya *vertex* pada graf di atas adalah 5. Untuk mendapatkan *shortest path* dari **S** ke **D**, maka kita membutuhkan 4 *edge*. Apabila kita mendapatkan lebih dari 4 *edge*, artinya terdapat *cycle* dalam *path* kita, sehingga tidak bisa disebut *shortest path*. Berdasarkan observasi tersebut, Bellman-Ford mengatakan bahwa pada sebuah graf dengan **V** *vertex*, terdapat paling banyak **V-1** edge pada sebuah *shortest path*.

#### Langkah-langkah

1. Set jarak pada *source* menjadi 0, serta jarak pada semua *vertex* lainnya menjadi infinity (dapat digantikan dengan nilai yang sangat besar atau nilai yang tidak akan terpakai).
2. Telusuri semua *edge*, kemudian update *distance* dari setiap *vertex* yang terhubung.
3. Lakukan langkah ke-2 hingga **V-1** kali, atau ketika tidak ada *distance* yang terupdate pada suatu iterasi.

#### Implementasi

```cpp
void bellman_ford(vector<int> &dist, int source) {
    fill(dist.begin(), dist.end(), INF);
    dist[source] = 0;

    for(int i = 1; i < V; ++i) { // loop sebanyak V-1 kali
        bool updated = false;

        for(int j = 0; j < E; ++j) {
            int u = edge_list[j].first.first;
            int v = edge_list[j].first.second;
            int weight = edge_list[j].second;

            if(dist[u] != INF && dist[u] + weight < dist[v]) {
                dist[v] = dist[u] + weight;
                updated = true;
            }
        }
        if(!updated) break;
    }
}
```

### Floyd-Warshall

#### Penjelasan

Floyd-Warshall berfungsi untuk menghitung *shortest path* untuk **semua** pasangan vertex pada suatu graf, kemudian hasilnya disimpan pada suatu matrix.

Ide dari algoritma ini adalah kita mencoba semua vertex sebagai perantara untuk menghitung *shortest path* antar 2 vertex.

Kompleksitas waktu dari Floyd-Warshall adalah $O(V^3)$, sehingga tidak bisa digunakan pada soal-soal dengan batasan besar. Namun, pada soal-soal batasan kecil (misal : $V \leq 500$), algoritma ini bisa berguna karena implementasinya yang simpel.

#### Implementasi

```cpp
void floyd_warshall(vector<vector<int>> &dist) {
    dist = adj_matrix; // salin isi adjacency matrix ke matrix hasil, pastikan bahwa nilai default adjacency matrix adalah INF

    for(int k = 0; k < V; ++k) { // perantara
        for(int i = 0; i < V; ++i) { // source
            for(int j = 0; j < V; ++j) { // tujuan
                if(dist[i][k] != INF && dist[k][j] != INF && dist[i][k] + dist[k][j] < dist[i][j])
                    dist[i][j] = dist[i][k] + dist[k][j];
            }
        }
    }
}
```

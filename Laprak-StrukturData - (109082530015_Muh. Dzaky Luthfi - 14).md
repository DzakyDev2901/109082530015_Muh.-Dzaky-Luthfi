# <h1 align="center">Laporan Praktikum Modul 14 GRAPH</h1>
<p align="center">Muh. Dzaky Luthfi - 109082530015</p>

## Dasar Teori
# GRAPH

## 14.1 Pengertian Graph

**Graph** adalah himpunan tidak kosong dari **node (vertex)** dan **garis penghubung (edge)**. Contoh: Tempat Kost dan Common Lab adalah node, sedangkan jalan yang menghubungkan keduanya adalah edge.

## 14.2 Jenis-Jenis Graph

### 14.2.1 Graph Berarah (Directed Graph)

Graph dimana tiap node memiliki edge yang **memiliki arah**. Jika A terhubung ke B, belum tentu B terhubung ke A. Representasi menggunakan **multilist**:
- **Node induk** berisi informasi node.
- **Node anak** berisi address dari induk.

### 14.2.2 Graph Tidak Berarah (Undirected Graph)

Graph dimana edge menghubungkan node **tanpa arah**. Jika A–B terhubung, otomatis B–A juga terhubung. Node A dikatakan **bertetangga** dengan B jika dihubungkan langsung oleh edge.

## Representasi Graph

- **Array 2 Dimensi (Adjacency Matrix):** matrik n×n, nilai `1` = bertetangga, `0` = tidak.
- **Multi Linked List:** list induk (node) dan list anak (edge/tetangga). Dipilih karena sifat list yang dinamis.

## Topological Sort

Mengubah urutan **partial** menjadi urutan **linear**. Langkah:
1. Pilih elemen tanpa predecessor.
2. Hapus dari himpunan, masukkan ke list.
3. Ulangi sampai himpunan kosong.

**Solusi I (Multilist Leader–Trailer):** list horizontal (Leader) menyimpan jumlah predecessor, list vertikal (Trailer) menyimpan successor.

**Solusi II (List Linear Sederhana):** elemen `<Precc, Succ>`, proses input lalu output sampai list habis.

## Penelusuran Graph

- **BFS (Breadth First Search):** kunjungi root (depth 0), lalu depth 1, 2, dst. Menggunakan **Queue**.
- **DFS (Depth First Search):** kunjungi root, lalu rekursif ke subtree. Menggunakan **Stack/rekursif**.

## Konsep Penting

- **Ketetanggaan:** keterhubungan langsung antar node.
- **Visited:** penanda node sudah dikunjungi atau belum.
- **Beban/nilai edge:** misalnya panjang atau biaya transportasi.

## Guided 1

### 1. graph.h

```C++
#ifndef GRAPH_H
#define GRAPH_H
#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode
{
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge
{
    adrNode Node;
    adrEdge Next;
};

struct Graph
{
    adrNode First;    
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph data);
adrEdge AlokasiEdge(adrNode nodeTujuan);
void InsertNode(Graph &G, infoGraph data);
adrNode FindNode(Graph G, infoGraph data);
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2);
void DisconnectNode(adrNode Node1, adrNode Node2);
void DeleteNode(Graph &G, infoGraph X);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintBFS(Graph G, infoGraph StartInfo);
void PrintDFS(Graph G, infoGraph StartInfo);

#endif
```
File header graph.h ini digunakan untuk mendefinisikan struktur data (struct) serta mendeklarasikan seluruh prototipe fungsi dan prosedur pada ADT Graph berbasis Multi Linked List (representasi pointer/multilist)—meliputi tipe data infoGraph (char), tipe pointer adrNode dan adrEdge, struktur ElmNode sebagai node induk yang menyimpan informasi node (info), status kunjungan (visited), daftar edge (firstEdge), dan pointer ke node berikutnya (Next), struktur ElmEdge sebagai node anak yang menyimpan pointer ke node tujuan (Node) dan pointer ke edge berikutnya (Next), serta struktur Graph yang menyimpan alamat node pertama (First)—diikuti deklarasi prototipe fungsi dan prosedur untuk pembuatan graph (CreateGraph), manajemen memori (AlokasiNode dan AlokasiEdge), operasi insert node (InsertNode), pencarian node (FindNode), penghubungan dan pemutusan antar node (ConnectNode dan DisconnectNode), penghapusan node (DeleteNode), pencetakan isi graph (PrintInfoGraph), pengaturan ulang status kunjungan (ResetVisited), serta penelusuran graph dengan metode Breadth First Search (PrintBFS) dan Depth First Search (PrintDFS)—sekaligus dilengkapi include guard (#ifndef GRAPH_H dan #define GRAPH_H) untuk mencegah terjadinya duplikasi deklarasi saat file dipanggil berulang kali dalam proses kompilasi, serta header <iostream> dengan using namespace std; untuk mendukung operasi input/output.


### 2. graph.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue> //library queue untuk BFS
#include <stack> //library stack untuk DFS

using namespace std;

// prosedur untuk mengeset first dari graph sebagai NULL
void CreateGraph(Graph &G)
{
    G.First = NULL;
}

// alokasi Node baru
adrNode AlokasiNode(infoGraph data)
{
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = data;
    nodeBaru->visited = 0; // isinya 0/1
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;
    return nodeBaru;
}

// alokasi Edge baru
adrEdge AlokasiEdge(adrNode nodeTujuan)
{
    adrEdge edgeBaru = new ElmEdge;
    edgeBaru->Node = nodeTujuan;
    edgeBaru->Next = NULL;
    return edgeBaru;
}

// Menambahkan Node ke dalam Graph
void InsertNode(Graph &G, infoGraph data)
{
    adrNode nodeBaru = AlokasiNode(data);
    if (G.First == NULL)
    {
        G.First = nodeBaru;
    }
    else
    {
        // konsepnya insert last
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != NULL)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeBaru;
    }
}

// function untuk mencari alamat Node berdasarkan infonya
adrNode FindNode(Graph G, infoGraph data)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        if (nodeBantu->info == data)
        {
            return nodeBantu;
        }
        nodeBantu = nodeBantu->Next;
    }
    return NULL;
}

// prosedur untuk menghubungkan dua Node (Undirected Graph)
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2)
{
    adrNode node1 = FindNode(G, info1);
    adrNode node2 = FindNode(G, info2);

    if (node1 != NULL && node2 != NULL)
    {
        // Hubungkan node1 ke node2
        adrEdge Edge1 = AlokasiEdge(node2);
        Edge1->Next = node1->firstEdge; // Insert First pada list edge
        node1->firstEdge = Edge1;

        // Hubungkan node2 ke node1 (Karena Undirected/Bolak-balik)
        adrEdge Edge2 = AlokasiEdge(node1);
        Edge2->Next = node2->firstEdge;
        node2->firstEdge = Edge2;
    }
    else
    {
        cout << "Node tidak ditemukan!" << endl;
    }
}

// prosedur untuk memutuskan hubungan dua node
void DisconnectNode(adrNode node1, adrNode node2)
{
    if (node1 != NULL && node2 != NULL)
    {
        adrEdge edgeBantu = node1->firstEdge;
        adrEdge PrevE = NULL;

        // Cari edge yang mengarah ke node2 di dalam list milik node1
        while (edgeBantu != NULL && edgeBantu->Node != node2)
        {
            PrevE = edgeBantu;
            edgeBantu = edgeBantu->Next;
        }

        if (edgeBantu != NULL)
        { // jika Edge ditemukan
            if (PrevE == NULL)
            {
                // Hapus edge pertama
                node1->firstEdge = edgeBantu->Next;
            }
            else
            {
                // Hapus edge di tengah/akhir
                PrevE->Next = edgeBantu->Next;
            }
            delete edgeBantu;
        }
    }
}

// prosedur untuk menghapus Node X beserta semua edge yang berhubungan dengannya
void DeleteNode(Graph &G, infoGraph X)
{
    // 1. Cari Node yang akan dihapus (nodeHapus)
    adrNode nodeHapus = FindNode(G, X);
    if (nodeHapus == NULL)
    {
        cout << "Node tidak ditemukan." << endl;
        return;
    }

    // 2. Hapus semua Edge yang MENGARAH ke nodeHapus (Incoming Edges)
    // cek setiap node di graph, apakah punya edge ke nodeHapus
    adrNode nodeLainnya = G.First;
    while (nodeLainnya != NULL)
    {
        DisconnectNode(nodeLainnya, nodeHapus); // putus hubungan nodeLainnya ke nodeHapus
        nodeLainnya = nodeLainnya->Next;
    }

    // 3. Hapus semua Edge yang KELUAR dari nodeHapus (Outgoing Edges)
    // Deallokasi list edge milik nodeHapus
    adrEdge edgeBantu = nodeHapus->firstEdge;
    while (edgeBantu != NULL)
    {
        adrEdge tempE = edgeBantu;
        edgeBantu = edgeBantu->Next;
        delete tempE;
    }
    nodeHapus->firstEdge = NULL;

    // 4. Hapus nodeHapus dari List Utama Graph
    if (G.First == nodeHapus)
    {
        // jika nodeHapus di awal
        G.First = nodeHapus->Next;
    }
    else
    {
        // jika nodeHapus di tengah/akhir
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != nodeHapus)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeHapus->Next;
    }

    // 5. delete nodeHapus
    delete nodeHapus;
}

// Menampilkan isi Graph (Adjacency List)
void PrintInfoGraph(Graph G)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        cout << "Node " << nodeBantu->info << " terhubung ke: ";
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            cout << edgeBantu->Node->info << " "; // Akses info dari node tujuan
            edgeBantu = edgeBantu->Next;
        }
        cout << endl;
        nodeBantu = nodeBantu->Next;
    }
}

// Reset status visited sebelum traversal
void ResetVisited(Graph &G)
{
    adrNode nodeReset = G.First;
    while (nodeReset != NULL)
    {
        nodeReset->visited = 0;
        nodeReset = nodeReset->Next;
    }
}

// traversal Breadth First Search / BFS (Menggunakan Queue)
void PrintBFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    queue<adrNode> Qyu;

    // Enqueue start
    Qyu.push(StartNode);
    StartNode->visited = 1;

    cout << "BFS Traversal: ";
    while (!Qyu.empty())
    {
        adrNode nodeBantu = Qyu.front();
        Qyu.pop();
        cout << nodeBantu->info << " - ";

        // Cek semua tetangga atau edge nya
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            if (edgeBantu->Node->visited == 0)
            {
                edgeBantu->Node->visited = 1;
                Qyu.push(edgeBantu->Node);
            }
            edgeBantu = edgeBantu->Next;
        }
    }
    cout << endl;
}

// Traversal Depth First Search / DFS (Menggunakan Stack)
void PrintDFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    stack<adrNode> Stak;

    Stak.push(StartNode);

    cout << "DFS Traversal: ";
    while (!Stak.empty())
    {
        adrNode nodeBantu = Stak.top();
        Stak.pop();

        if (nodeBantu->visited == 0)
        {
            nodeBantu->visited = 1;
            cout << nodeBantu->info << " - ";

            // masukkan tetangga ke stack
            adrEdge edgeBantu = nodeBantu->firstEdge;
            while (edgeBantu != NULL)
            {
                if (edgeBantu->Node->visited == 0)
                {
                    Stak.push(edgeBantu->Node);
                }
                edgeBantu = edgeBantu->Next;
            }
        }
    }
    cout << endl;
}
```
File implementasi graph.cpp ini berisi realisasi dari seluruh prototipe fungsi dan prosedur yang telah dideklarasikan pada graph.h untuk ADT Graph berbasis Multi Linked List (multilist), yang mencakup prosedur CreateGraph untuk menginisialisasi graph kosong dengan mengatur G.First = NULL, fungsi AlokasiNode untuk membuat node baru dengan mengisi info, status visited = 0, firstEdge = NULL, dan Next = NULL, fungsi AlokasiEdge untuk membuat edge baru yang menunjuk ke nodeTujuan dengan Next = NULL, prosedur InsertNode untuk menambahkan node baru ke akhir list graph menggunakan konsep insert last, fungsi FindNode untuk mencari alamat node berdasarkan nilai info dengan menelusuri list dari G.First, prosedur ConnectNode untuk menghubungkan dua node secara dua arah (undirected) dengan menyisipkan edge baru di awal list edge masing-masing node menggunakan insert first, prosedur DisconnectNode untuk memutus hubungan dua node dengan menghapus edge yang menunjuk ke node tujuan dari list edge node sumber, prosedur DeleteNode untuk menghapus node X beserta seluruh edge yang mengarah ke dan keluar dari node tersebut lalu mencabutnya dari list utama graph, prosedur PrintInfoGraph untuk menampilkan seluruh node beserta tetangganya dalam bentuk adjacency list, prosedur ResetVisited untuk mengembalikan status visited semua node menjadi 0 sebelum penelusuran, prosedur PrintBFS untuk melakukan penelusuran Breadth First Search menggunakan queue yang mengunjungi node per level, dan prosedur PrintDFS untuk melakukan penelusuran Depth First Search menggunakan stack yang mengunjungi node sedalam mungkin terlebih dahulu—serta dilengkapi include "graph.h", <iostream>, <queue>, <stack>, dan using namespace std; untuk mendukung operasi input/output dan struktur data antrian/tumpukan.

### 3. Main.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

int main()
{
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');

    // Hubungkan antar node
    ConnectNode(G, 'A', 'B');
    ConnectNode(G, 'A', 'D');
    ConnectNode(G, 'B', 'C');
    ConnectNode(G, 'D', 'C');
    ConnectNode(G, 'B', 'E');
    ConnectNode(G, 'C', 'E');
    ConnectNode(G, 'C', 'F');
    ConnectNode(G, 'E', 'F');

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ==" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    cout << endl;

    cout << "=== HAPUS NODE E ===" << endl;
    DeleteNode(G, 'E');
    if (FindNode(G, 'E') == NULL)
    {
        cout << "Node E berhasil terhapus" << endl;
    }
    else
    {
        cout << "Node E tidak berhasil terhapus" << endl;
    }
    cout << endl;

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ===" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    return 0;
}

```
File program utama main.cpp ini berfungsi sebagai driver atau pengujian dari ADT Graph yang telah diimplementasikan pada graph.h dan graph.cpp, dengan alur program yang meliputi deklarasi variabel Graph G dan pemanggilan CreateGraph(G) untuk menginisialisasi graph kosong, kemudian memasukkan enam node yaitu A, B, C, D, E, dan F menggunakan prosedur InsertNode, dilanjutkan dengan menghubungkan antar node menggunakan prosedur ConnectNode sesuai graf yang diuji yaitu A–B, A–D, B–C, D–C, B–E, C–E, C–F, dan E–F (karena graph tidak berarah, setiap pemanggilan ConnectNode otomatis membentuk koneksi dua arah), lalu menampilkan representasi adjacency list graph menggunakan PrintInfoGraph(G), menampilkan hasil penelusuran graph dengan metode Breadth First Search menggunakan PrintBFS(G, 'A') dan Depth First Search menggunakan PrintDFS(G, 'A') yang dimulai dari node A, selanjutnya melakukan pengujian penghapusan node E menggunakan DeleteNode(G, 'E') lalu memverifikasi apakah node E benar-benar terhapus dengan mengecek hasil FindNode(G, 'E') (jika NULL maka berhasil terhapus, jika tidak maka gagal), dan terakhir menampilkan kembali representasi adjacency list serta hasil traversal BFS dan DFS setelah penghapusan node untuk melihat perubahan struktur graph—serta dilengkapi include "graph.h", <iostream>, <queue>, <stack>, dan using namespace std; untuk mendukung operasi input/output dan struktur data antrian/tumpukan.

## Unguided 

## 14.3 Latihan

## Soal 1
Buatlah ADT Graph tidak berarah file “graph.h”:
Type infoGraph: char
Type adrNode : pointer to ElmNode
Type adrEdge : pointer to ElmNode
Type ElmNode <
info : infoGraph
visited : integer
firstEdge : adrEdge
Next : adrNode
>
Type ElmEdge <
Node : adrNode
Next : adrEdge
>
Type Graph <
first : adrNode
>
procedure CreateGraph (input/output G : Graph)
procedure InsertNode (input/output G : Graph, 
 input X : infotype)
procedure ConnectNode (input/output N1, N2 : adrNode)
procedure PrintInfoGraph (input G : Graph)
Program 4 Graph.h
Buatlah implementasi ADT Graph pada file “graph.cpp” dan cobalah hasil implementasi ADT 
pada file “main.cpp”.

## Soal 2
Buatlah prosedur untuk menampilkanhasil penelusuran DFS.
prosedur PrintDFS (Graph G, adrNode N);

## Soal 3
Buatlah prosedur untuk menampilkanhasil penelusuran DFS.
prosedur PrintBFS (Graph G, adrNode N);


```C++
// graph.h
#ifndef GRAPH_H_INCLUDE
#define GRAPH_H_INCLUDE

#include <iostream>
using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int Visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode First;
};

// Soal 1
adrNode AllocateNode(infoGraph X);
adrEdge AllocateEdge(adrNode N);

// Soal 1
void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
void DeleteNode(Graph &G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void DisconnectNode(adrNode N1, adrNode N2);

// Soal 1
adrNode FindNode(Graph G, infoGraph X);
adrEdge FindEdge(adrNode N, adrNode NFind);

// Soal 1
void PrintInfoGraph(Graph G);

// Soal 2
void PrintDFS(Graph G, adrNode N);

// Soal 3
void PrintBFS(Graph G, adrNode N);

// Soal 1
void ResetVisited(Graph G);

#endif
```

```C++
// graph.cpp
#include "graph.h"
#include <queue>
#include <stack>

// Soal 1
adrNode AllocateNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->Visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

// Soal 1
adrEdge AllocateEdge(adrNode N) {
    adrEdge P = new ElmEdge;
    P->Node = N;
    P->Next = NULL;
    return P;
}

// Soal 1
void CreateGraph(Graph &G) {
    G.First = NULL;
}

// Soal 1
adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.First;
    while (P != NULL && P->info != X) {
        P = P->Next;
    }
    return P;
}

// Soal 1
adrEdge FindEdge(adrNode N, adrNode NFind) {
    adrEdge E = N->firstEdge;
    while (E != NULL && E->Node != NFind) {
        E = E->Next;
    }
    return E;
}

// Soal 1
void InsertNode(Graph &G, infoGraph X) {
    if (FindNode(G, X) != NULL) return;

    adrNode P = AllocateNode(X);

    if (G.First == NULL) {
        G.First = P;
    } else {
        adrNode Q = G.First;
        while (Q->Next != NULL) Q = Q->Next;
        Q->Next = P;
    }
}

// Soal 1
void DeleteNode(Graph &G, infoGraph X) {
    adrNode P = G.First, Prev = NULL;
    while (P != NULL && P->info != X) {
        Prev = P;
        P = P->Next;
    }
    if (P == NULL) return;

    adrNode Q = G.First;
    while (Q != NULL) {
        if (Q != P) {
            DisconnectNode(Q, P);
        }
        Q = Q->Next;
    }

    adrEdge E = P->firstEdge;
    while (E != NULL) {
        adrEdge T = E;
        E = E->Next;
        delete T;
    }

    if (Prev == NULL) G.First = P->Next;
    else Prev->Next = P->Next;

    delete P;
}

// Soal 1
void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 == NULL || N2 == NULL) return;

    if (FindEdge(N1, N2) == NULL) {
        adrEdge E = AllocateEdge(N2);
        E->Next = N1->firstEdge;
        N1->firstEdge = E;
    }

    if (FindEdge(N2, N1) == NULL) {
        adrEdge E = AllocateEdge(N1);
        E->Next = N2->firstEdge;
        N2->firstEdge = E;
    }
}

// Soal 1
void DisconnectNode(adrNode N1, adrNode N2) {
    if (N1 == NULL || N2 == NULL) return;

    adrEdge E = N1->firstEdge, Prev = NULL;
    while (E != NULL && E->Node != N2) {
        Prev = E;
        E = E->Next;
    }
    if (E != NULL) {
        if (Prev == NULL) N1->firstEdge = E->Next;
        else Prev->Next = E->Next;
        delete E;
    }

    E = N2->firstEdge; Prev = NULL;
    while (E != NULL && E->Node != N1) {
        Prev = E;
        E = E->Next;
    }
    if (E != NULL) {
        if (Prev == NULL) N2->firstEdge = E->Next;
        else Prev->Next = E->Next;
        delete E;
    }
}

// Soal 1
void PrintInfoGraph(Graph G) {
    adrNode P = G.First;
    cout << "=== Isi Graph (Adjacency List) ===" << endl;

    while (P != NULL) {
        cout << P->info << " :";

        adrEdge E = P->firstEdge;
        while (E != NULL) {
            cout << " -> " << E->Node->info;
            E = E->Next;
        }
        cout << endl;

        P = P->Next;
    }
}

// Soal 1
void ResetVisited(Graph G) {
    adrNode P = G.First;
    while (P != NULL) {
        P->Visited = 0;
        P = P->Next;
    }
}

// Soal 2
static void DFS_Rec(adrNode N) {
    if (N == NULL) return;

    N->Visited = 1;
    cout << N->info << " ";

    adrEdge E = N->firstEdge;
    while (E != NULL) {
        if (E->Node->Visited == 0) {
            DFS_Rec(E->Node);
        }
        E = E->Next;
    }
}

// Soal 2
void PrintDFS(Graph G, adrNode N) {
    ResetVisited(G);
    cout << "DFS  : ";
    DFS_Rec(N);
    cout << endl;
}

// Soal 3
void PrintBFS(Graph G, adrNode N) {
    ResetVisited(G);
    queue<adrNode> Q;
    cout << "BFS  : ";

    Q.push(N);
    N->Visited = 1;

    while (!Q.empty()) {
        adrNode X = Q.front();
        Q.pop();
        cout << X->info << " ";

        adrEdge E = X->firstEdge;
        while (E != NULL) {
            if (E->Node->Visited == 0) {
                E->Node->Visited = 1;
                Q.push(E->Node);
            }
            E = E->Next;
        }
    }
    cout << endl;
}
```

```C++
// main.cpp
#include "graph.h"

int main() {
    // Soal 1
    Graph G;
    CreateGraph(G);

    char nodes[] = {'A','B','C','D','E','F','G','H'};
    for (char c : nodes) InsertNode(G, c);

    ConnectNode(FindNode(G,'A'), FindNode(G,'B'));
    ConnectNode(FindNode(G,'A'), FindNode(G,'C'));

    ConnectNode(FindNode(G,'B'), FindNode(G,'D'));
    ConnectNode(FindNode(G,'B'), FindNode(G,'E'));

    ConnectNode(FindNode(G,'C'), FindNode(G,'F'));
    ConnectNode(FindNode(G,'C'), FindNode(G,'G'));

    ConnectNode(FindNode(G,'D'), FindNode(G,'H'));
    ConnectNode(FindNode(G,'E'), FindNode(G,'H'));
    ConnectNode(FindNode(G,'F'), FindNode(G,'H'));
    ConnectNode(FindNode(G,'G'), FindNode(G,'H'));

    PrintInfoGraph(G);
    cout << endl;

    // Soal 2
    adrNode start = FindNode(G, 'A');
    PrintDFS(G, start);

    // Soal 3
    PrintBFS(G, start);

    return 0;
}
```

Program unguided ini mengimplementasikan ADT **Graph tidak berarah berbasis Multi Linked List** melalui tiga file: `graph.h`, `graph.cpp`, dan `main.cpp`. Pada `graph.h` didefinisikan struktur `ElmNode` (node induk: `info`, `Visited`, `firstEdge`, `Next`), `ElmEdge` (node anak: `Node`, `Next`), dan `Graph` (`First`), beserta prototipe seluruh operasi graph. File `graph.cpp` berisi implementasi operasi dasar: alokasi (`AllocateNode`, `AllocateEdge`), inisialisasi (`CreateGraph`), pencarian node dan edge (`FindNode`, `FindEdge`), insert node (`InsertNode`) yang menolak data ganda, penghubungan dua arah dan pemutusan (`ConnectNode`, `DisconnectNode`), penghapusan node beserta seluruh edge-nya (`DeleteNode`), penampilan adjacency list (`PrintInfoGraph`), reset status kunjungan (`ResetVisited`), serta penelusuran DFS secara rekursif (`PrintDFS` dengan fungsi bantu `DFS_Rec`) dan BFS menggunakan queue (`PrintBFS`). Selanjutnya `main.cpp` membuat graph dengan node `A`–`H`, menghubungkan node sesuai ilustrasi graph pada soal (A–B, A–C, B–D, B–E, C–F, C–G, serta D, E, F, G masing-masing ke H), menampilkan adjacency list, lalu menjalankan penelusuran DFS dan BFS yang dimulai dari node `A`.

### Output Unguided  :

##### Output 1
![Output-14-1.jpeg](Output-14-1.jpeg)


## Kesimpulan

Berdasarkan praktikum Modul 14 mengenai Graph, dapat disimpulkan bahwa graph merupakan struktur data yang tersusun dari himpunan node (vertex) dan edge yang menghubungkan node-node tersebut, sehingga sangat cocok untuk memodelkan relasi antar objek seperti hubungan antar kota, jaringan, atau keterurutan pekerjaan. Graph dibedakan menjadi graph berarah, di mana keterhubungan A ke B belum tentu berlaku sebaliknya, dan graph tidak berarah, di mana keterhubungan antar node selalu berlaku dua arah. Secara representasi, graph dapat disimpan sebagai matriks ketetanggaan berupa array dua dimensi atau sebagai multi linked list. Pada praktikum ini dipilih multi linked list karena sifat list yang dinamis, sehingga jumlah node dan edge dapat bertambah atau berkurang tanpa batas ukuran yang tetap di awal, dan memori yang dipakai hanya sebesar kebutuhan edge yang benar-benar ada.

Pada sisi implementasi, ADT Graph dibangun dari tiga struktur utama, yaitu `ElmNode` sebagai node induk yang menyimpan `info`, status `visited`, dan `firstEdge`, `ElmEdge` sebagai node anak yang menunjuk ke node tujuan, serta `Graph` yang menyimpan alamat node pertama. Pada graph tidak berarah, `ConnectNode` harus membuat edge di kedua arah, yaitu dari N1 ke N2 dan dari N2 ke N1, sedangkan `DeleteNode` harus lebih dulu memutus semua edge yang mengarah ke node tersebut dan membebaskan edge yang keluar darinya sebelum node dilepas dari list utama dan di-`delete`, supaya tidak ada pointer menggantung maupun kebocoran memori. Pada Unguided, pemisahan program ke dalam `graph.h`, `graph.cpp`, dan `main.cpp` dengan include guard membuat kode lebih modular, dan penambahan `FindEdge` serta pengecekan data ganda pada `InsertNode` membuat graph tidak menyimpan node atau edge yang sama dua kali.

Untuk penelusuran graph, praktikum ini mengimplementasikan Breadth First Search (BFS) dan Depth First Search (DFS). BFS memakai queue sehingga node dikunjungi level demi level mulai dari node awal, sedangkan DFS memakai stack pada Guided atau rekursi pada Unguided sehingga penelusuran masuk sedalam mungkin sebelum kembali ke cabang lain. Keduanya membutuhkan penanda `visited` yang di-reset terlebih dahulu dengan `ResetVisited` agar setiap node hanya dikunjungi sekali dan penelusuran tidak berputar tanpa henti pada graph yang memiliki siklus. Urutan kunjungan yang dihasilkan juga bergantung pada urutan edge di dalam adjacency list. Karena `ConnectNode` menyisipkan edge di awal list (insert first), urutan hasil program dapat berbeda dari urutan pada ilustrasi modul, tetapi tetap merupakan penelusuran BFS atau DFS yang valid.

Selain itu, praktikum ini juga memperkenalkan topological sort sebagai pengubah urutan partial menjadi urutan linear pada graph berarah, dengan prinsip memilih node tanpa predecessor secara berulang. Dengan demikian, tujuan praktikum untuk memahami konsep graph dan mengimplementasikannya menggunakan pointer telah tercapai, dan ADT yang dibuat dapat menjadi dasar untuk pengembangan algoritma graph lanjutan seperti pencarian lintasan terpendek.

## Referensi

[1] Modul Praktikum Struktur Data. (2024). *Modul 14: GRAPH*. Program Studi Informatika, Fakultas Informatika, Universitas Telkom. (File: Modul_14_STUKDAT.pdf).

[2] Triase. (2020). *Diktat Edisi Revisi: STRUKTUR DATA*. Medan: Universitas Islam Negeri Sumatera Utara Medan.

[3] Indahyati, Uce., & Rahmawati Yunianita. (2020). *Buku Ajar Algoritma dan Pemrograman dalam Bahasa C++*. Sidoarjo: Umsida Press. Diakses pada 10 Maret 2024 melalui https://doi.org/10.21070/2020/978-623-6833-67-4.

[4] Malik, D. S. (2018). *C++ Programming: From Problem Analysis to Program Design* (8th ed.). Boston: Cengage Learning.

[5] Karumanchi, N. (2016). *Data Structures and Algorithms Made Easy: Data Structures and Algorithmic Puzzles* (5th ed.). CareerMonk Publications.

[6] Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). *Introduction to Algorithms* (4th ed.). Cambridge, MA: MIT Press.
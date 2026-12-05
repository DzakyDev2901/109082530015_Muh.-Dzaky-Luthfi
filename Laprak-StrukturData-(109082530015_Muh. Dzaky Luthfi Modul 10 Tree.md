# <h1 align="center">Laporan Praktikum Modul 10 TREE (Bagian Pertama)</h1>
<p align="center">Muh. Dzaky Luthfi - 109082530015</p>

## Dasar Teori
# TREE (Bagian Pertama)

## 10.1 Pengertian Rekursif

Secara harfiah, **rekursif** adalah suatu proses pengulangan sesuatu dengan cara kesamaan-diri atau suatu proses yang memanggil dirinya sendiri[cite: 1]. Subprogram rekursif adalah subprogram yang terus memanggil dirinya sendiri selama kondisi pemanggilan dipenuhi[cite: 1]. Prinsip ini berkaitan erat dengan induksi matematika[cite: 1].

Penggunaan subprogram memberikan tiga manfaat utama:
1. **Readability:** Mempermudah pembacaan alur program.
2. **Modularity:** Memecah program besar menjadi modul-modul kecil sesuai fungsinya untuk mempermudah pengecekan, *testing*, dan lokalisasi kesalahan.
3. **Reusability:** Subprogram dapat digunakan berulang kali tanpa harus menulis ulang perintah yang sama[cite: 1].

---

## 10.2 Kriteria Rekursif

Agar tidak terjadi pemanggilan tanpa henti (*infinite loop*), subprogram rekursif wajib memiliki dua elemen utama:
1. **Kondisi Khusus (*Special Condition* / *Base Case*):** Kondisi yang menyebabkan pemanggilan dirinya berhenti.
2. **Pemanggilan Diri Sendiri (*Recursive Case*):** Proses memanggil subprogram itu sendiri dengan parameter yang telah diperbarui apabila kondisi khusus belum terpenuhi[cite: 2].

---

## 10.3 Kekurangan Rekursif

Meskipun membuat penulisan algoritma lebih singkat dan logika program lebih jelas, rekursif memiliki kekurangan secara algoritmis:
1. Memerlukan alokasi memori lebih besar untuk menyimpan *activation record* dan variabel lokal setiap kali pemanggilan terjadi.
2. Membutuhkan waktu eksekusi tambahan untuk menangani proses masuk dan keluarnya *activation record* tersebut[cite: 2].

---

## 10.4 Pengertian Tree

Berbeda dengan list, stack, dan queue yang merupakan struktur data linier, **Tree** adalah struktur data **non-linier** (*non-linear data structure*) yang digambarkan sebagai graf tak berarah terhubung dan tidak mengandung sirkuit[cite: 3].

Karakteristik utama dari suatu Tree $T$ adalah:
1. Jika $T$ kosong, maka disebut *empty tree*.
2. Hanya terdapat tepat satu simpul (*node*) tanpa pendahulu yang disebut akar (**root**).
3. Semua simpul lainnya hanya memiliki tepat satu simpul pendahulu (**parent**)[cite: 3].

Beberapa terminologi dasar pada Tree meliputi:
* **Parent dan Child:** Simpul pendahulu disebut orangtua (*parent*), sedangkan simpul di bawahnya disebut anak (*child*).
* **Lintasan (*Path*):** Urutan simpul yang menghubungkan satu simpul ke simpul lainnya.
* **Saudara Kandung (*Sibling*):** Simpul-simpul yang memiliki *parent* yang sama.
* **Derajat (*Degree*):** Jumlah anak yang dimiliki oleh suatu simpul. Derajat maksimum dari semua simpul menjadi derajat pohon tersebut.
* **Daun (*Leaf*):** Simpul yang berderajat nol atau tidak memiliki anak.
* **Simpul Dalam (*Internal Nodes*):** Simpul yang memiliki minimal satu anak.
* **Tinggi (*Height*) / Kedalaman (*Depth*):** Jumlah maksimum simpul yang terdapat pada cabang terpanjang di dalam tree[cite: 4].

---

## 10.5 Jenis-Jenis Tree

1. **Ordered Tree:** Pohon yang urutan anak-anaknya dianggap penting[cite: 5].
2. **Binary Tree:** Pohon di mana setiap simpul hanya boleh memiliki maksimal 2 anak (*left child* dan *right child*) tanpa pengecualian[cite: 5]. Jenis-jenis turunannya antara lain:
   * **Complete Binary Tree:** Binary tree yang setiap levelnya terisi penuh, kecuali kemungkinan pada level terakhir.
   * **Extended Binary Tree (2-Tree):** Binary tree di mana setiap simpulnya memiliki tepat 0 anak (*external node*) atau 2 anak (*internal node*).
   * **Binary Search Tree (BST):** Binary tree terurut dengan aturan semua nilai pada *left child* lebih kecil dari *parent*-nya, dan semua nilai pada *right child* lebih besar dari *parent*-nya.
   * **AVL Tree:** Binary Search Tree yang selisih tinggi antara subtree kiri dan subtree kanannya maksimal 1.
   * **Heap Tree:** Complete binary tree yang terbagi menjadi *Minimum Heap* (nilai *parent* selalu lebih kecil dari kedua anaknya) dan *Maximum Heap* (nilai *parent* selalu lebih besar dari kedua anaknya)[cite: 5, 6].

---

## 10.6 Operasi-Operasi dalam Binary Search Tree (BST)

Pada praktikum ini, fokus utama adalah operasi dasar pada **Binary Search Tree (BST)**:

* **Insert:** Membandingkan nilai baru dengan *root*. Jika lebih kecil, disisipkan ke *Left Subtree*; jika lebih besar, disisipkan ke *Right Subtree*[cite: 6].
* **Update:** Mengubah nilai suatu simpul. Jika posisi baru melanggar aturan BST, dilakukan proses regenerasi agar struktur BST tetap valid[cite: 7].
* **Search:** Menelusuri tree mulai dari *root*. Pointer bergerak ke anak kiri jika nilai yang dicari lebih kecil, atau ke anak kanan jika lebih besar, hingga nilai ditemukan atau pointer bernilai `NULL`[cite: 7].
* **Delete:** Penghapusan dibagi menjadi tiga kasus:
  1. Jika simpul adalah *leaf*, simpul langsung dihapus tanpa modifikasi struktur.
  2. Jika simpul memiliki 1 anak, anak tersebut langsung menggantikan posisi *parent*-nya.
  3. Jika simpul memiliki 2 anak, posisinya digantikan oleh nilai terbesar dari *Left Subtree* atau nilai terkecil dari *Right Subtree*[cite: 8].
* **Most-Left & Most-Right:** *Most-left node* adalah simpul paling kiri (nilai terkecil dalam BST), sedangkan *most-right node* adalah simpul paling kanan (nilai terbesar dalam BST)[cite: 8, 9].

---

## 10.7 Traversal pada Binary Tree

Traversal adalah proses mengunjungi seluruh simpul dalam Binary Tree secara rekursif dengan tiga urutan utama:
1. **Pre-order ($R, T_1, T_2$):** Kunjungi *Root*, telusuri *Left Subtree* secara pre-order, lalu telusuri *Right Subtree* secara pre-order.
2. **In-order ($T_1, R, T_2$):** Telusuri *Left Subtree* secara in-order, kunjungi *Root*, lalu telusuri *Right Subtree* secara in-order.
3. **Post-order ($T_1, T_2, R$):** Telusuri *Left Subtree* secara post-order, telusuri *Right Subtree* secara post-order, lalu kunjungi *Root*[cite: 10].


## Guided 1

### 1. rekursif.h

```C++
#ifndef REKURSIF_H
#define REKURSIF_H


//Deklarasi fungsi rekursif pangkat 2.
int pangkat_2(int x);

#endif

```
File header rekursif.h ini digunakan untuk mendeklarasikan prototipe fungsi rekursif pangkat_2(int x) yang menghitung nilai $2^x$, sekaligus dilengkapi include guard (#ifndef dan #define) untuk mencegah terjadinya duplikasi deklarasi saat file dipanggil berulang kali dalam proses kompilasi.


### 2. rekursif.cpp

```C++
#include "rekursif.h"

//implementasi fungsi rekursif pangkat 2
int pangkat_2(int x) {

    //kondisi khusus (base case)
    if (x== 0) {
        return 1;
    }
    //pemanggilan fungsi itu sendiri (recursive case)
    else {
        return 2 * pangkat_2(x-1);
    }
}

```
File implementasi (rekursif.cpp) ini berisi definisi fungsi pangkat_2(int x) untuk menghitung $2^x$ secara rekursif dengan cara mengalikan angka 2 dengan hasil pemanggilan dirinya sendiri pada pangkat yang dikurangi satu (2 * pangkat_2(x - 1)), hingga mencapai kondisi berhenti (base case) saat x == 0 yang mengembalikan nilai 1. 

### 3. Main.cpp

```C++
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
    int x;

    cout << "Menghitung pangkat 2 secara rekursif" << endl;
    cout << "Masukkan nilai x : ";
    cin >> x;

    if (x < 0) {
        cout << "Nilai x harus lebih besar atau sama dengan 0 " << endl;
    } else {
        cout << "2" << x << "=" << pangkat_2(x) << endl;
    }


    return 0;
}

```
File program utama (main.cpp) ini berfungsi untuk menerima input bilangan bulat x dari pengguna, memvalidasi agar nilai x tidak negatif (x >= 0), lalu memanggil fungsi rekursif pangkat_2(x) dari header "rekursif.h" untuk menghitung dan menampilkan hasil perpangkatan $2^x$ ke layar.

## Guided 2

### 1. bst.h

```C++
#ifndef BST_H
#define BST_H
#define Nil NULL
#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{
    int angka;
    node left, right;
};

typedef node BinTree;

bool isEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif

```
File header BST.h ini mendefinisikan struktur data Binary Search Tree (struct BST berisi data angka serta pointer left dan right), tipe pointer node dan BinTree, serta mendeklarasikan seluruh fungsi dan prosedur primitif untuk manajemen memori (alokasi, dealokasi), penambahan dan pencarian data (insertNode, searchByData), traversal (preOrder, inOrder, postOrder), penghapusan (deleteNode, deleteTree), hingga pencarian simpul ekstrem dan ukuran pohon (mostLeft, mostRight, size, height).

### 2. bst.cpp

```C++
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}

```
File implementasi bst.cpp ini mengimplementasikan seluruh operasi primitif Binary Search Tree menggunakan pendekatan rekursif dan iteratif, meliputi inisialisasi serta manajemen memori (createTree, alokasi, dealokasi), penyisipan node sesuai aturan BST (insertNode), pencarian detail relasi node berupa parent, sibling, dan child (searchByData), penelusuran tree (preOrder, inOrder, postOrder), penghapusan node untuk kasus leaf, satu child, maupun dua child menggunakan successor (deleteNode), pencarian nilai ekstrem (mostLeft, mostRight), hingga penghapusan total dan pengukuran struktur pohon (deleteTree, size, height).

### 3. Main.cpp

```C++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}

```
File program utama (main.cpp) ini menyediakan antarmuka menu interaktif berbasis konsol menggunakan perulangan do-while dan percabangan switch-case untuk menguji seluruh operasi Binary Search Tree dari header "bst.h", meliputi penambahan (insertNode), penghapusan (deleteNode), pencarian (searchByData), traversal (preOrder, inOrder, postOrder), pemeriksaan ukuran dan tinggi pohon (size, height), pencarian nilai ekstrem (mostRight, mostLeft), hingga pengosongan seluruh pohon (deleteTree) yang disertai pengecekan kondisi tree kosong (isEmpty).

## Unguided 

### 1.Buatlah ADT Binary Search Tree menggunakan Linked list sebagai berikut di dalam file
“bstree.h”:
Buatlah implementasi ADT Binary Search Tree pada file “bstree.cpp” dan cobalah hasil 
implementasi ADT pada file “main.cpp"
### 2. Buatlah fungsi untuk menghitung jumlah node dengan fungsi berikut.
➢ fungsi hitungJumlahNode( root:address ) : integer
/* fungsi mengembalikan integer banyak node yang ada di dalam BST*/
➢ fungsi hitungTotalInfo( root:address, start:integer ) : integer
/* fungsi mengembalikan jumlah (total) info dari node-node yang ada di dalam BST*/
➢ fungsi hitungKedalaman( root:address, start:integer ) : integer.

### 3. Print tree secara pre-order dan post-order.

```C++
// bstree.h
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};


address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root); 


int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start = 0);
int hitungKedalaman(address root, int start);


int hitungNode(address root);
int hitungTotal(address root);


void printPreorder(address root);
void printPostorder(address root);

#endif
```
```C++
// bstree.cpp
#include "bstree.h"

// ==========================================
// LATIHAN 1
// ==========================================

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
        
    }
}

address findNode(infotype x, address root) {
    if (root == Nil) {
        return Nil;
    } else if (x == root->info) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}

// ==========================================
// LATIHAN 2
// ==========================================

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    }
    return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    }
    return root->info + hitungTotalInfo(root->left, 0) + hitungTotalInfo(root->right, 0) + start;
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    }
    int kedalamanKiri = hitungKedalaman(root->left, start + 1);
    int kedalamanKanan = hitungKedalaman(root->right, start + 1);

    if (kedalamanKiri > kedalamanKanan) {
        return kedalamanKiri;
    } else {
        return kedalamanKanan;
    }
}


int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotal(address root) {
    return hitungTotalInfo(root, 0);
}

// ==========================================
// LATIHAN 3
// ==========================================

void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << " - ";
    }
}
```
```C++
// main.cpp
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello World!" << endl;
    
    // ==========================================
    // PENGUJIAN LATIHAN 1 & 2 (Gambar 10-16)
    // ==========================================
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);

    InOrder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah Node : " << hitungNode(root) << endl;
    cout << "total : " << hitungTotal(root) << endl;

    // ==========================================
    // PENGUJIAN LATIHAN 3 (Gambar 10-18)
    // ==========================================
    cout << "\n--- Latihan 3 (Ilustrasi Tree Gambar 10-18) ---" << endl;
    address rootLat3 = Nil;
    
    insertNode(rootLat3, 6);
    insertNode(rootLat3, 4);
    insertNode(rootLat3, 7);
    insertNode(rootLat3, 2);
    insertNode(rootLat3, 5);
    insertNode(rootLat3, 1);
    insertNode(rootLat3, 3);

    cout << "Pre-order  : ";
    printPreorder(rootLat3);
    cout << endl;

    cout << "In-order   : ";
    printInorder(rootLat3);
    cout << endl;

    cout << "Post-order : ";
    printPostorder(rootLat3);
    cout << endl;

    return 0;
}
```
### Output Unguided 1 :

##### Output 1
![Output-10-1.jpg](Output-10-1.jpg)
##### Output 2
![Output-10-2.jpg](Output-10-2.jpg)


Program ini mengimplementasikan struktur data Binary Search Tree (BST) secara modular melalui tiga file utama untuk menyelesaikan Latihan 1 hingga 3 pada Modul 10:   
Modul 10 STUKDAT.pdf

bstree.h: File header yang mendefinisikan struktur Node (info, left, right), pointer address, serta deklarasi prototipe fungsi dasar dan wrapper untuk menyamakan penamaan fungsi dengan modul.   
Modul 10 STUKDAT.pdf

bstree.cpp: File implementasi rekursif yang mencakup manajemen memori (alokasi), penyisipan serta pencarian data terurut (insertNode, findNode), perhitungan properti pohon (hitungJumlahNode, hitungTotalInfo, hitungKedalaman), dan penelusuran simpul secara In-order, Pre-order, serta Post-order.   
Modul 10 STUKDAT.pdf

main.cpp: Program utama (driver) yang menguji seluruh fungsi melalui dua skenario: memasukkan data contoh untuk menampilkan hasil In-order, kedalaman (5), jumlah node (7), dan total nilai (28), serta membangun pohon khusus berakar 6 guna mencetak urutan Pre-order, In-order, dan Post-order sesuai ilustrasi modul.   
Modul 10 STUKDAT.pdf
+ 1.


## Kesimpulan

Berdasarkan praktikum Modul 10 mengenai fungsi rekursif dan struktur data *Tree* (*Binary Search Tree*), dapat disimpulkan beberapa hal sebagai berikut:

1. **Konsep dan Implementasi Rekursif:** Fungsi rekursif bekerja dengan cara memanggil dirinya sendiri untuk menyelesaikan masalah yang memiliki pola berulang. Agar tidak terjadi pemanggilan tanpa henti (*infinite loop*), fungsi rekursif wajib memiliki **kondisi berhenti (*base case*)** dan **pemanggilan diri sendiri (*recursive case*)** dengan parameter yang mendekati kondisi berhenti, seperti pada perhitungan perpangkatan $2^x$ maupun penelusuran simpul pada pohon.

2. **Struktur Data Tree dan Binary Search Tree (BST):** Berbeda dengan struktur data linier, *Tree* adalah struktur data non-linier yang tersusun secara hierarkis mulai dari satu akar (*root*) hingga daun (*leaf*). Pada **Binary Search Tree (BST)**, setiap simpul maksimal memiliki dua anak dengan aturan terurut: nilai pada *left child* selalu lebih kecil dari *parent*-nya, sedangkan nilai pada *right child* selalu lebih besar dari *parent*-nya.

3. **Operasi Dasar dan Traversal pada BST:** Penggunaan pendekatan rekursif membuat operasi pada BST seperti penyisipan data (`insertNode`), pencarian (`findNode`/`searchByData`), penghapusan simpul (`deleteNode`), serta perhitungan properti pohon (jumlah simpul, total nilai *info*, dan kedalaman maksimal) menjadi jauh lebih ringkas dan mudah dipahami. Selain itu, metode penelusuran (*traversal*) terbagi menjadi tiga urutan utama, yaitu **Pre-order** (*Root – Left – Right*), **In-order** (*Left – Root – Right* yang menghasilkan data terurut menaik pada BST), dan **Post-order** (*Left – Right – Root*).

4. **Efisiensi dan Modularitas Program:** Pemisahan program ke dalam file header (`*.h`), implementasi (`*.cpp`), dan program utama (`main.cpp`) meningkatkan keterbacaan serta memudahkan pengujian setiap fungsi. Meskipun rekursif menyederhanakan penulisan algoritma pada struktur data bercabang seperti *Tree*, penggunaannya tetap perlu memperhatikan batas kedalaman pemanggilan karena setiap pemanggilan fungsi memakan alokasi memori *activation record* tambahan.

## Referensi

[1] Triase. (2020). *Diktat Edisi Revisi: STRUKTUR DATA*. Medan: Universitas Islam Negeri Sumatera Utara Medan.

[2] Indahyati, Uce., & Rahmawati Yunianita. (2020). *Buku Ajar Algoritma dan Pemrograman dalam Bahasa C++*. Sidoarjo: Umsida Press. Diakses pada 10 Maret 2024 melalui https://doi.org/10.21070/2020/978-623-6833-67-4.

[3] Malik, D. S. (2018). *C++ Programming: From Problem Analysis to Program Design* (8th ed.). Boston: Cengage Learning.

[4] Karumanchi, N. (2016). *Data Structures and Algorithms Made Easy: Data Structures and Algorithmic Puzzles* (5th ed.). CareerMonk Publications.

[5] Modul Praktikum Struktur Data. (2024). *Modul 10: TREE (Bagian Pertama)*[cite: 1]. Program Studi Informatika, Fakultas Informatika, Universitas Telkom[cite: 6].

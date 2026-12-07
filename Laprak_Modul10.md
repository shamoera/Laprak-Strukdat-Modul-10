# <h1 align="center">Laporan Praktikum Modul 10 - Binary Search Tree</h1>
<p align="center">Shafira Shifa Azahra - 109082500125</p>


## Dasar Teori
Tree adalah struktur data non-linear yang menyimpan data secara hierarkis, seperti pohon yang dibalik. Berbeda dengan array, linked list, stack, dan queue yang datanya berurutan lurus, pada tree satu elemen dapat memiliki lebih dari satu elemen turunan. Binary Tree adalah tree yang setiap node-nya paling banyak memiliki dua anak, yaitu anak kiri (left) dan anak kanan (right). Binary Search Tree (BST) adalah binary tree yang tersusun dengan aturan tertentu sehingga pencarian data menjadi cepat.

### A. Rekursif<br/>
Rekursif adalah teknik pemrograman di mana sebuah fungsi memanggil dirinya sendiri untuk menyelesaikan masalah yang lebih kecil, sampai mencapai kondisi berhenti. Fungsi rekursif harus punya dua bagian.
#### 1. Base Case
Base case adalah kondisi berhenti yang mengembalikan nilai secara langsung tanpa memanggil dirinya lagi. Tanpa base case, fungsi akan memanggil dirinya terus-menerus sampai memori habis.
#### 2. Recursive Case
Recursive case adalah bagian di mana fungsi memanggil dirinya sendiri dengan masukan yang lebih kecil, sehingga lama-kelamaan mendekati base case. Rekursif sangat cocok untuk tree karena setiap anak dari sebuah node adalah tree yang lebih kecil.

### B. Konsep Dasar Tree dan Binary Search Tree<br/>
#### 1. Istilah pada Tree
Root adalah node paling atas yang tidak punya parent. Parent adalah node yang berada tepat di atas sebuah node, sedangkan child adalah node yang berada tepat di bawahnya. Sibling adalah node yang punya parent yang sama. Leaf adalah node yang tidak punya anak. Height atau kedalaman adalah jumlah level dari root sampai leaf terdalam.
#### 2. Aturan Binary Search Tree
Pada BST, semua nilai di subtree kiri sebuah node lebih kecil dari nilai node tersebut, dan semua nilai di subtree kanan lebih besar. Karena aturan ini, pencarian dapat membuang separuh tree di setiap langkah. Nilai yang sama (duplikat) tidak dimasukkan lagi ke dalam tree.
#### 3. Insert dan Search
Insert dilakukan dengan membandingkan nilai baru dengan node saat ini. Jika lebih kecil maka turun ke kiri, jika lebih besar maka turun ke kanan, sampai bertemu posisi kosong untuk node baru. Search bekerja dengan cara yang sama, tetapi berhenti ketika nilainya ketemu atau ketika sudah sampai ujung tree.
#### 4. Traversal
Traversal adalah cara mengunjungi semua node pada tree. Pre-order mengunjungi node saat ini dulu, lalu anak kiri, lalu anak kanan. In-order mengunjungi anak kiri, node saat ini, lalu anak kanan, dan pada BST hasilnya selalu terurut naik. Post-order mengunjungi anak kiri, anak kanan, baru node saat ini.
#### 5. Delete Node
Penghapusan node pada BST dibagi menjadi empat kasus. Jika node adalah leaf, node langsung dihapus. Jika node hanya punya anak kanan atau hanya punya anak kiri, node digantikan oleh anaknya itu. Jika node punya dua anak, nilainya diganti dengan successor (node paling kiri dari subtree kanan), lalu successor tersebut dihapus.
#### 6. Menghitung Jumlah Node, Total Info, dan Kedalaman
Ketiga operasi ini dikerjakan secara rekursif. Jumlah node adalah 1 ditambah jumlah node anak kiri dan anak kanan. Total info adalah penjumlahan seluruh nilai info pada tree. Kedalaman adalah nilai terbesar antara kedalaman anak kiri dan anak kanan, ditambah satu untuk setiap level yang dilewati.

## Guided 

### 1. Rekursif (Pangkat 2)


**rekursif.h**

```C++
#ifndef REKURSIF_H
#define REKURSIF_H

int pangkat_2(int x);

#endif
```

**rekursif.cpp**

```C++
#include "rekursif.h"

int pangkat_2(int x) {
    if (x == 0) {
        return 1;
    } else {
        return 2 * pangkat_2(x - 1);
    }
}
```

**main.cpp**

```C++
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
    int x;

    cout << "Menghitung pangkat 2 secara rekursif" << endl;
    cout << "Masukkan nilai x: ";
    cin >> x;

    if (x < 0) {
        cout << "Nilai x harus lebih besar atau sama dengan 0." << endl;
    } else {
        cout << "2^" << x << " = " << pangkat_2(x) << endl;
    }
    
    return 0;
}
```

Pada program ini, fungsi pangkat_2 digunakan untuk menghitung 2 pangkat x dengan cara rekursif. Jika nilai x = 0, hasilnya adalah 1. Jika x lebih dari 0, program akan mengalikan 2 dengan hasil perhitungan pangkat_2(x - 1). Proses ini terus berulang sampai nilai x mencapai 0. Contohnya, jika x = 5, maka hasilnya adalah 2 × 2 × 2 × 2 × 2 = 32. Pada fungsi main, pengguna diminta memasukkan nilai x. Jika nilai x kurang dari 0, program akan menampilkan pesan bahwa x harus lebih besar atau sama dengan 0.

### 2. Binary Search Tree (Menu)


**bst.h**

```C++
#ifndef BST_H
#define BST_H
#define Nil NULL

using namespace std;

typedef struct BST *node;

struct BST {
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

**bst.cpp**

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

**main.cpp**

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
Pada program ini, BST dibuat menggunakan linked list, yaitu setiap node menyimpan angka dan memiliki pointer ke kiri (left) dan kanan (right). Fungsi insertNode digunakan untuk menambahkan data ke dalam tree sesuai aturan BST, yaitu angka yang lebih kecil diletakkan di kiri dan angka yang lebih besar di kanan.

Fungsi searchByData digunakan untuk mencari angka sekaligus menampilkan parent (induk), sibling (saudara), dan child (anak) dari node yang ditemukan. Kemudian, ada tiga fungsi untuk menampilkan isi tree, yaitu preOrder, inOrder, dan postOrder, dengan urutan kunjungan yang berbeda.

Fungsi deleteNode digunakan untuk menghapus node dengan memperhatikan empat kondisi, termasuk jika node memiliki dua anak. Selain itu, terdapat fungsi size untuk menghitung jumlah node, height untuk menghitung tinggi tree, mostLeft untuk mencari node paling kiri, dan mostRight untuk mencari node paling kanan. Fungsi deleteTree digunakan untuk menghapus seluruh isi tree.

Pada bagian main, semua fungsi tersebut dapat dijalankan melalui menu pilihan angka 0 sampai 11.

## Unguided 

### 1. Buatlah ADT Binary Search Tree menggunakan Linked list


**bstree.h**

```C++
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

#endif
```

**bstree.cpp**

```C++
#include "bstree.h"

address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
    // x sama dengan info : duplikat, diabaikan
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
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
```

**main.cpp**

```C++
// Nomor 1 - ADT Binary Search Tree
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    printInorder(root);
    cout << endl;
    return 0;
}
```

### Output Unguided 1 :

##### Output 1
![Screenshot Output Unguided 1_1](https://github.com/shamoera/Laprak-Strukdat-Modul-10/blob/main/soal1.png)

Pada program ini, ADT Binary Search Tree dibuat menggunakan node yang memiliki tiga bagian, yaitu info, left, dan right. Fungsi alokasi digunakan untuk membuat node baru dengan nilai anak kiri dan kanan masih kosong (Nil). Fungsi insertNode digunakan untuk memasukkan data ke dalam tree. Jika nilainya lebih kecil, data dimasukkan ke kiri, sedangkan jika lebih besar dimasukkan ke kanan. Jika ada nilai yang sama, data tidak akan dimasukkan lagi.

Fungsi findNode digunakan untuk mencari data dan mengembalikan alamat node jika ditemukan. Sementara itu, printInorder digunakan untuk menampilkan data dengan urutan kiri, node, lalu kanan. Pada fungsi main, program memasukkan angka 1, 2, 6, 4, 5, 3, 6, dan 7. Karena angka 6 sudah pernah dimasukkan, angka 6 yang kedua diabaikan. Hasil akhirnya adalah 1 - 2 - 3 - 4 - 5 - 6 - 7, yang menunjukkan bahwa data berhasil ditampilkan secara berurutan dari terkecil ke terbesar.

### 2. Buatlah fungsi untuk menghitung jumlah node, total info, dan kedalaman


**bstree.h**

```C++
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

// Soal 2
int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);

#endif
```

**bstree.cpp**

```C++
#include "bstree.h"

address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
    // x sama dengan info : duplikat, diabaikan
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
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

// ===== Soal 2 =====
int hitungJumlahNode(address root) {
    if (root == Nil) return 0;
    return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) return start;
    start += root->info;
    start = hitungTotalInfo(root->left, start);
    start = hitungTotalInfo(root->right, start);
    return start;
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) return start;
    int kiri  = hitungKedalaman(root->left,  start + 1);
    int kanan = hitungKedalaman(root->right, start + 1);
    return (kiri > kanan) ? kiri : kanan;
}
```

**main.cpp**

```C++
// Nomor 2 - hitungJumlahNode, hitungTotalInfo, hitungKedalaman
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello World" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    printInorder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungJumlahNode(root) << endl;
    cout << "total : " << hitungTotalInfo(root, 0) << endl;
    return 0;
}
```

### Output Unguided 2 :

##### Output 1
![Screenshot Output Unguided 2_1](https://github.com/shamoera/Laprak-Strukdat-Modul-10/blob/main/soal2.png)

Pada nomor 2 ditambahkan tiga fungsi rekursif. Fungsi hitungJumlahNode digunakan untuk menghitung banyaknya node dalam tree. Jika tree kosong, hasilnya 0. Jika ada node, jumlahnya dihitung dari node tersebut ditambah jumlah node di bagian kiri dan kanan. Fungsi hitungTotalInfo digunakan untuk menjumlahkan semua nilai yang ada di dalam tree dengan menggunakan variabel start sebagai penampung hasil penjumlahan. Sementara itu, fungsi hitungKedalaman digunakan untuk menghitung kedalaman tree dengan menghitung setiap tingkat hingga menemukan jalur yang paling panjang. Hasil output menunjukkan jumlah node sebanyak 7, total nilai 28 (1+2+3+4+5+6+7), dan kedalaman tree 5. Angka 6 yang dimasukkan dua kali hanya dihitung satu kali karena BST tidak menerima data duplikat. Jalur terpanjangnya adalah 1, 2, 6, 4, dan 3.

### 3. Print tree secara pre-order dan post-order


**bstree.h**

```C++
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);

// Soal 3
void printPreorder(address root);
void printPostorder(address root);

#endif
```

**bstree.cpp**

```C++
#include "bstree.h"

address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else if (x < root->info) {
        insertNode(root->left, x);
    } else if (x > root->info) {
        insertNode(root->right, x);
    }
    // x sama dengan info : duplikat, diabaikan
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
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

// ===== Soal 3 =====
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

**main.cpp**

```C++
// Nomor 3 - Print pre-order dan post-order
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    // Tree pada Gambar 10-18
    address root = Nil;
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 7);
    insertNode(root, 2);
    insertNode(root, 5);
    insertNode(root, 1);
    insertNode(root, 3);

    cout << "Pre-order  : ";
    printPreorder(root);
    cout << endl;

    cout << "Post-order : ";
    printPostorder(root);
    cout << endl;
    return 0;
}
```

### Output Unguided 3 :

##### Output 1
![Screenshot Output Unguided 3_1](https://github.com/shamoera/Laprak-Strukdat-Modul-10/blob/main/soal3.png)

Pada nomor 3, tree dibuat dengan memasukkan angka secara berurutan, yaitu 6, 4, 7, 2, 5, 1, dan 3. Angka 6 menjadi root (akar), angka 4 dan 7 menjadi anaknya, kemudian angka lainnya ditempatkan sesuai aturan BST. Fungsi printPreorder digunakan untuk menampilkan node terlebih dahulu, kemudian anak kiri dan anak kanan. Hasilnya adalah 6 - 4 - 2 - 1 - 3 - 5 - 7 -. Sedangkan fungsi printPostorder menampilkan anak kiri dan kanan terlebih dahulu, kemudian node terakhir. Hasilnya adalah 1 - 3 - 2 - 5 - 4 - 7 - 6 -. Pada urutan Postorder, root yaitu angka 6 selalu ditampilkan paling akhir.

## Kesimpulan
Binary Search Tree (BST) adalah struktur data berbentuk pohon yang menyimpan data dengan aturan nilai lebih kecil berada di sebelah kiri dan nilai lebih besar berada di sebelah kanan. Dengan aturan ini, pencarian data menjadi lebih mudah dan cepat. Sebagian besar fungsi BST, seperti menambah data, mencari data, menampilkan isi tree, menghitung jumlah node, total nilai, dan kedalaman, dapat dibuat menggunakan rekursi karena setiap bagian tree memiliki bentuk yang sama. Traversal Inorder digunakan untuk menampilkan data secara berurutan dari terkecil ke terbesar. Preorder menampilkan root terlebih dahulu, sedangkan Postorder menampilkan root paling akhir. Untuk menghapus node, ada beberapa kondisi yang harus diperhatikan, terutama jika node memiliki dua anak, yaitu dengan menggunakan successor sebagai penggantinya.

## Referensi
[1] Triase. (2020). Diktat Edisi Revisi : STRUKTUR DATA. Medan: UNIVERSTAS ISLAM NEGERI SUMATERA UTARA MEDAN. 
<br>[2] Informatics Laboratory, Fakultas Informatika. Modul 10 Tree (Bagian Pertama). Dalam Modul Praktikum STRUKTUR DATA. Bandung: Telkom University.

Selamat datang di magang-sapuangin wiki!
# Pointer dalam C++
## Apa itu pointer?
Dalam pemrograman, setiap variabel, fungsi, struct, ataupun object lain memiliki tata letaknya masing-masing pada memori. Kita dapat mengakses lokasi memori tersebut dengan menggunakan perintah pointer. Mungkin sekarang kita masih bertanya-tanya seperti "Apa sih gunanya pointer? kan itu hanya lokasi memori, apakah berpengaruh pada program kita?". Nah, kali ini saya akan menjelaskannya secara bertahap
### Penginisialisasian variabel pointer
```C++
int* Ptr1;
int *num;
```
Kedua cara diatas adalah cara yang benar.
### Assingment variabel pointer
```C++
int *num; //variabel pointer
int var = 20;
num = &var;  //benar
int *ptr = &var; //benar
printf("%d\n", *ptr);
printf("%d\n", *num);
printf("\n");
//Mengubah nilai variabel dengan pointer
*ptr = 30;
printf("%d\n", *ptr);
printf("%d\n", var);
printf("%d\n", *num);
```
**Output**
```C++
20
20

30
30
30
```
Inisialisasi ini adalah benar.
Dari hasil output ini mungkin kita akan sedikit paham mengenai apa sebenarnya fungsi dari pointer. Yaps, dengan pointer kita dapat mengubah suatu nilai variabel dengan mengakses letak suatu variabel pada memori
**Untuk menampilkan letak memori variabel var diatas***
```C++
printf("%d", ptr);
```

```C++
printf("%d", ptr);
```
**Output **
(bisa berubah-ubah di setiap eksekusi)
```C++

-1927428468
```
### Double pointer
Kita juga bisa mengakses lokasi suatu variabel pointer dengan pointer lainnya
```C++
int var = 20;
int *ptr = &var;
int **dbPtr = &ptr;
printf("%d\n", **dbPtr); // menampilkan nilai variabel var
printf("%d\n", *ptr);
printf("\n");
printf("%d\n", dbPtr); //menampilkan lokasi variabel ptr
printf("%d\n", ptr);
```
**Output**
```C++
20
20

31432736 
31432748
```
Dapat dipahami bahwa dblPtr dan ptr sama-sama akan menampilkan lokasi var
### Pointer pada Array
Secara umum, lokasi memori pada setiap nilai dalam suatu array akan berbeda dan berdekatan, berikut adalah beberapa cara untuk mengakses nilai dan lokasi suatu array
```C++
int arr[3]={1,2,3};
for(int i=0;i<3;i++){
printf("array ke %d = %d terletak pada : %d\n",i,arr[i], &arr[i]); //menampilkan lokasi setiap array
}
for(int i=0;i<3;i++){
printf("array ke %d = %d terletak pada : %d\n",i,arr[i], &arr[i]);    //menampilkan nilai array dan lokasinya 
}
```
**Output**
```C++
array ke 0 = 1 terletak pada : -1128738260
array ke 1 = 2 terletak pada : -1128738256
array ke 2 = 3 terletak pada : -1128738252

 nilai 1 terletak pada : -1128738260 
 nilai 2 terletak pada : -1128738256 
 nilai 3 terletak pada : -1128738252
```
Kita dapat melakukan kedua cara tersebut
### Pointer dan Fungsi
Pada suatu fungsi kita dapat mengakses nilai suatu variabel menggunakan pointer
Perhatikan program berikut :
```C++
#include <cstdio>

void ubahNilai(int *a, int *b)
{
    *a = *a + 5;
    *b = *b + 3;
}


int main()
{
    int num1 = 6;
    int num2 = 10;
    ubahNilai(&num1, &num2);  //pass address 
    printf("%d %d\n", num1, num2);
    return 0;
}
```
**Output**
```C++
11 13
```
Fungsi **ubahNilai** dapat mengakses alamat dari **num1** dan **num2** dan dapat mengubah nilai variabel tersebut dengan mengakses alamat variabel
```C++
#include <cstdio>

void ubahNilai(int a, int b)
{
    a = a + 5;
    b = b + 3;
}


int main()
{
    int num1 = 6;
    int num2 = 10;
    ubahNilai(num1, num2);
    printf("%d %d\n", num1, num2);
    return 0;
}

```
**Output**
```C++
6 10
```
Fungsi **ubahNilai** tidak dapat mengubah nilai dari **num1** dan **num2** dikarenakan variabel ini tidak berada di lingkungan fungsi **ubaNilai**. Hal ini memang dapat dilakukan alternatif dengan menjadikan **num1 ** dan **num2** menjadi variabel global, namun hal ini sangat tidak dianjurkan dilakukan pada program yang memiliki banyak fungsi, karena nilai variabel ini akan mudah berubah sebab setip fungsi bisa mengaksesnya. Dari sini dapat dilihat bahwa pointer sangat berguna dalam pemrograman

## Latihan Soal
Setelah ini kita bisa membuat beberapa fungsi sederhana seperti :
1. Program swap nilai
2. Program membalikkan nilai array
3. Program mengurutkan nilai array uang bertipe integer dari yang terkecil ke yang terbesar
4. Program mengurutkan nilai array uang bertipe integer dari yang terbesar ke yang terkecil

Apabila stuck mapir saja ke https://github.com/hifzhil/magang-iris.git

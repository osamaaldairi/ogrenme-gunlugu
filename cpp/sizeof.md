# C++ sizeof Operatörü

## Nerede karşılaştım?

C++ çalışırken W3Schools üzerindeki bellek yönetimi konusuna bakıyordum. Değişkenlerin ve dizilerin bellekte tam olarak ne kadar yer kapladığını merak ettiğim için `sizeof` operatörünü inceledim.

## Ne öğrendim?

`sizeof`, bir veri tipinin ya da değişkenin bellekte kaç bayt yer kapladığını döndürüyor. Çoğu modern sistemde `char` 1 bayt, `int` ve `float` 4 bayt, `double` ise 8 bayt oluyor (derleyiciye göre değişebilir). Bir dizinin toplam boyutunu ilk elemanının boyutuna bölersek dizide kaç eleman olduğunu da kolayca bulabiliyoruz.

## Örnek

```cpp
#include <iostream>
using namespace std;

int main() {
    int sayi = 10;
    double ondalik = 3.14;
    char harf = 'A';
    int dizi[5] = {1, 2, 3, 4, 5};

    cout << "int: " << sizeof(sayi) << " bayt" << endl;
    cout << "double: " << sizeof(ondalik) << " bayt" << endl;
    cout << "char: " << sizeof(harf) << " bayt" << endl;
    cout << "dizi toplam: " << sizeof(dizi) << " bayt" << endl;
    cout << "eleman sayisi: " << sizeof(dizi) / sizeof(dizi[0]) << endl;
    return 0;
}
```

64-bit Windows sistemde çıktı şu şekilde olur:

```text
int: 4 bayt
double: 8 bayt
char: 1 bayt
dizi toplam: 20 bayt
eleman sayisi: 5
```

## Kaynak

[W3Schools - C++ Memory Management](https://www.w3schools.com/cpp/cpp_memory_management.asp)

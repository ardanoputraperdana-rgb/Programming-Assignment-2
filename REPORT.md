# Laporan Programming Assignment 1: Basic C++

## 1. Penjelasan Logika Program
Pada tugas ini, terdapat tiga fungsi utama yang dimodifikasi untuk menghitung umur dan mencari hari lahir:

* **`yearsOld`**: Menghitung umur dalam tahun dengan mencari selisih tahun saat ini dan tahun lahir. Jika pada tahun berjalan ternyata bulan dan tanggal saat ini belum melewati tanggal lahir, maka total umur dikurangi 1.
* **`monthsOld`**: Menghitung umur dalam bulan dengan cara mengalikan selisih tahun dengan 12, lalu ditambahkan dengan selisih bulan. Jika tanggal di bulan saat ini belum mencapai tanggal lahir, total bulan dikurangi 1.
* **`dayOfDate`**: Menggunakan fungsi bawaan `mktime()` dari library `<ctime>` untuk memanipulasi *struct* waktu sehingga nilai `tm_wday` terisi secara otomatis. Nilai `tm_wday` (0-6) kemudian dipetakan ke dalam *array* *string* yang berisi daftar nama hari (dimulai dari Minggu).

## 2. Snippet Kode Modifikasi
Berikut adalah implementasi dari ketiga fungsi tersebut di dalam file `main.cpp`:

```cpp
  int yearsOld(tm* inputTgl, tm* currentTgl)
{
    int age = currentTgl->tm_year - inputTgl->tm_year;

    if (currentTgl->tm_mon < inputTgl->tm_mon || 
       (currentTgl->tm_mon == inputTgl->tm_mon && currentTgl->tm_mday < inputTgl->tm_mday)) 
    {
        age = age - 1; 
    }

    return age;
}
int monthsOld(tm* inputTgl, tm* currentTgl)
{
    int totalMonths = (currentTgl->tm_year - inputTgl->tm_year) * 12 + (currentTgl->tm_mon - inputTgl->tm_mon);
    if (currentTgl->tm_mday < inputTgl->tm_mday) 
    {
        totalMonths = totalMonths - 1;
    }

    return totalMonths;
}
string dayOfDate(tm* inputTgl)
{
    mktime(inputTgl);
    string namaHari[] = {"Minggu", "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu"};
    return namaHari[inputTgl->tm_wday];
}
```
## 3. Hasil Eksekusi Program
Berikut adalah hasil eksekusi program pada terminal:
![Screenshot Hasil Program](Screenshot.png)
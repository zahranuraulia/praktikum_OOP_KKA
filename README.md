# README.md
## Analisis Praktikum OOP (Praktikum 1–6)

**Mata Pelajaran:** Koding dan Kecerdasan Artificial  
**Fase / Kelas:** Fase F – Kelas XI RPL  
**Konsentrasi:** Rekayasa Perangkat Lunak  

---
 
## Praktikum 1 – Class & Object
### Analisis
Pada praktikum ini dibuat class `Hero` sebagai blueprint yang memiliki attribute
dan method. Object `hero1` dan `hero2` merupakan hasil instansiasi dari class tersebut.

Ketika nilai `hero1.hp` diubah setelah object dibuat, perubahan tersebut langsung
berpengaruh pada object karena attribute bersifat **public**.

### Kesimpulan
Class adalah cetakan, sedangkan object adalah wujud nyata yang dapat diubah nilainya.

---

## Praktikum 2 – Interaksi Antar Object
### Analisis
Method `serang()` menerima parameter `lawan` berupa **object**, bukan sekadar
string nama. Hal ini memungkinkan object memanggil method milik object lain
(`diserang()`).

### Kesimpulan
Interaksi antar object membuat program lebih realistis dan mencerminkan dunia nyata.

---

## Praktikum 3 – Inheritance & super()
### Analisis
Class `Mage` mewarisi attribute dan method dari class `Hero`.
Jika `super().__init__()` dihapus, maka attribute `name`, `hp`, dan `attack_power`
tidak terbentuk.

Error yang muncul:
AttributeError: 'Mage' object has no attribute 'name'


### Kesimpulan
Fungsi `super()` berperan menghubungkan constructor class anak dengan class induk.

---

## Praktikum 4 – Encapsulation
### Analisis
Attribute `__hp` dibuat private untuk mencegah perubahan langsung dari luar class.
Getter dan Setter digunakan untuk menjaga nilai HP tetap valid.

Python masih mengizinkan akses `_Hero__hp` (Name Mangling), namun hal ini tidak
disarankan karena melanggar prinsip pemrograman yang baik.

### Kesimpulan
Encapsulation melindungi data agar tetap aman dan terkontrol.

---

## Praktikum 5 – Abstraction & Interface
### Analisis
Class abstrak `GameUnit` tidak bisa diinstansiasi.
Setiap class turunan wajib mengimplementasikan semua abstract method.

Jika method tidak dibuat, akan muncul error:
Can't instantiate abstract class ...


### Kesimpulan
Abstraction berfungsi sebagai kontrak agar semua class memiliki perilaku standar.

---

## Praktikum 6 – Polymorphism
### Analisis
Method `serang()` dipanggil dengan cara yang sama pada berbagai object,
namun menghasilkan perilaku berbeda sesuai class masing-masing.

Penambahan class baru tidak memerlukan perubahan pada kode looping,
selama nama method tetap sama.

### Kesimpulan
Polymorphism membuat program fleksibel, scalable, dan mudah dikembangkan.

---

## Kesimpulan Akhir
Dari Praktikum 1–6 dapat disimpulkan bahwa OOP:
- Membuat program lebih terstruktur
- Menjaga keamanan data
- Memudahkan pengembangan fitur baru
- Cocok untuk sistem skala besar seperti game dan AI

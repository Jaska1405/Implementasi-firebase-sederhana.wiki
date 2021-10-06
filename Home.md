# **Technical Design Document**

![](RackMultipart20211006-4-1ukaww2_html_16f89748a8082b37.png)

# **[Incremental Game]**

**Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **12-09-2021** | 0.1 | Jaka | Initial Document |
| **03-10-2021** | 0.2 | Jaka | Penambahan Fitur : Load from local dan load from cloud (Firebase) |
|
 |
 |
 |
 |

**Table of Content**

[Template Version history](about:blank)[1](about:blank)

[Content version history](about:blank)[2](about:blank)

[Table of Content](about:blank)[3](about:blank)

[1Introduction](about:blank)[4](about:blank)

[2Technical Overview](about:blank)[4](about:blank)

[2.1Target System Requirements](about:blank)[4](about:blank)

[2.2Tools Used](about:blank)[4](about:blank)

[2.3Engines &amp; Middleware](about:blank)[5](about:blank)

[2.4File Format](about:blank)[5](about:blank)

[2.5Technical Code](about:blank)[5](about:blank)

[3Technical Feature](about:blank)[5](about:blank)

[3.1Feature A](about:blank)[5](about:blank)

[3.2Feature B](about:blank)[6](about:blank)

[4Technical Design](about:blank)[6](about:blank)

[4.1System Architecture](about:blank)[6](about:blank)

[4.2Class Diagram](about:blank)[7](about:blank)

[4.3Database Diagram](about:blank)[8](about:blank)

[5Administrative Data](about:blank)[8](about:blank)

[5.1Other](about:blank)[8](about:blank)

[6Reusable Codes](about:blank)[8](about:blank)

[7Other Notes](about:blank)[9](about:blank)

￼

1. **Introduction**

Incremental Game adalah sebuah permainan collect gold dengan melakukan clicker atau tap-tap pada layar untuk memainkan gamenya. Gameplaynya sangat mudah dan sederhana , karena game nya bersifat casual maka game ini sangat cocok untuk membuang waktu.

  1. _ **Purpose &amp; Objective** _

_Incremental game_ merupakan game casual yang dapat dilakukan disela sela kegiatan pemainnya. Game ini menargetkan pemain agar selalu melakukan tap-tap ataupun click untuk mendapatkan gold sebanyak-banyaknya. Hal itu dilakukan untuk mengupgrade dan membuka achievement pada game.

  1. _ **Project Scope** _

Pada game ini akan diimplementasikan fitur-fitur berikut :

- Tapping untuk menambah gold
- Mengupgrade Kemampuan pemain dan membuka achievement
- Membuat penyimpanan cloud dan local untuk pemain.

1. **Technical Overview**
  1. _ **Target System Requirements** _

**Platform/OS** : Android 4.1 API level 16

**RAM** : 512MB

  1. _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Unity | **Ver 2018.3.3f1** |
| **Prog** | Microsoft visual studio (C#) | **2017** |
| **Prog** | SDK | **-** |
| **Prog** | Firebase | **-** |

  2. _ **Engines &amp; Middleware** _

Game ini akan dibuat dengan menggunakan Unity 2D game engine. Database game ini menggunakan Firebase.

  1. _ **File Format** _

|
 | **ion** | **Description** |
| --- | --- | --- |
| **Assets** | .png | Image used in game |
| **Code Scripts** | .cs | Game scipts |

  1. _ **Technical Code** _
    1. **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform** | Android |
| **Programming Language** | C# |

1. **Technical Feature**
  1. _ **Tapping for Collect** _

Player dapat melakukan taping atau clicker pada layar untuk mendapatkan gold . Banyaknya gold didapatkan berdasarkan level upgrade dan achievement yang sudah dilakukan.

    1. **Implementasi – Tap Area**

Membuat game object dengan nama Tap Area yang digunakan untuk tempat tapping akan dilakukan untuk mendapatkan gold , jadi tidak semua layar ketika di tapping akan menghasilkan gold.

    1. **Selected Implementation**

Dengan adanya Tap Area maka player akan dapat melakukan tapping dimana saja asalkan masih dalam cakupan Tap Area tersebut.

  1. _ **Unlock Resource** _

Pada saat gold yang dimiliki player sudah cukup banyak , maka player dapat melakukan upgrade kemampuan dan membuka achievement untuk meningkatkan permainan gameplay.

    1. **Implementasi – Active or Deadactive object**

Resource unlock cost merupakan game object , ketika player meng-activekan resource tersebut maka resource unlock cost tersebut akan terbuka.

    1. **Selected Implementation**

Fitur Resource unlock akan diimplementasikan menggunakan Active or Deadactive object agar dalam pengembangan gamenya dapat lebih mudah.

  1. _ **Save Data From Local** _

Load Data Pada Storage Local

    1. **Implementasi – PlayerPrefs**

Data diload menggunakan playerPrefs dalam bentuk JSON , maka kita perlu melakukan konversi kedalam class UserProgressData . Jika tidak menemukan datanya maka perlu membuat data baru .

    1. **Selected Implementation**

Meng-Implementasikan menggunakan playerPrefs karena sudah didukung langsung oleh tools unity.

  1. _ **Save Data From Cloud** _

Load Data Pada Storage Cloud (Firebase)

    1. **Implementasi – Firebase**

Kita harus mendapatkan cloud storagenya terlebih dahulu , lalu kita mengambil datanya dalam bentuk JSON dan kita akan melakukan konversi data JSON tadi ke dalam class UserProggressData. Jika berhasil maka load scene permainannya.

    1. **Selected Implementasi**

Meng-Implementasikan menggunakan firebase karena tidak ada solusi lainnya

1. **Technical Design**
  1. _ **Class Diagram** _

![](RackMultipart20211006-4-1ukaww2_html_b8776a9906b65629.jpg)

  1. _ **Activity Diagram** _

![](RackMultipart20211006-4-1ukaww2_html_703774a06aa21e85.jpg)

1. **Administrative Data**
  1. _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Google Firebase account | Jaskamanurung2001@gmail.com | Akun Gmail |
| Username | JASKA (contoh) | Username Firebase |
| Password | 12345678 (contoh) | Password Firebase |

1. **Reusable Codes**

- cs , Digunakan  untuk mengatur resource button, image, deskripsi, upgrade cost, dan unlock cost.
- cs , Digunakan untuk mengatur resource parent gold info , gold icon , resource prefab , dan resource config
- TapText,cs , Digunakan untuk menampilkan teks ketika pemain meng-tap pada icon coin , sebagai tanda pemain mendapatkan gold
- cs , Digunakan untuk memunculkan Achievement .
- cs , Digunakan untuk menganalisa pemain sedang online atau offline

1. **Other Notes**

Modul ini digunakan untuk meng-Implementasikan Tugas Ch-9 Game Programming PT Agate
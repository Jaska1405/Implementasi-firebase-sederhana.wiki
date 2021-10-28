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


# **Table Of Content**
**1. Introduction**

**2. Tecnical Overview**

1. ***Target System Requitment***

2. ***Tools Used***

3. ***Enggine & Middleware***

4. ***File Format***

5. ***Tecnical Code***

**3. Tecnical Future**

1. ***Tapping for collect***

2. ***Unlock resource***

3. ***Save data from local***

4. ***Save data from cloud***

**4. Tecnical Design**

1. ***Class Diagram***

2. ***Activity Diagram***

**5. Administrative Data**

1. ***Other***

**6. Reusable Code**

**7. Other Note**

# 1. **Introduction**

Incremental Game adalah sebuah permainan collect gold dengan melakukan clicker atau tap-tap pada layar untuk memainkan gamenya. Gameplaynya sangat mudah dan sederhana , karena game nya bersifat casual maka game ini sangat cocok untuk membuang waktu.

  1.1 _ **Purpose &amp; Objective** _

_Incremental game_ merupakan game casual yang dapat dilakukan disela sela kegiatan pemainnya. Game ini menargetkan pemain agar selalu melakukan tap-tap ataupun click untuk mendapatkan gold sebanyak-banyaknya. Hal itu dilakukan untuk mengupgrade dan membuka achievement pada game.

  1.2 _ **Project Scope** _

Pada game ini akan diimplementasikan fitur-fitur berikut :

- Tapping untuk menambah gold
- Mengupgrade Kemampuan pemain dan membuka achievement
- Membuat penyimpanan cloud dan local untuk pemain.

# 2. **Technical Overview**
 ## 2.1 _ **Target System Requirements** _

**Platform/OS** : Android 4.1 API level 16

**RAM** : 512MB

 ## 2.2 _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Unity | **Ver 2018.3.3f1** |
| **Prog** | Microsoft visual studio (C#) | **2017** |
| **Prog** | SDK | **-** |
| **Prog** | Firebase | **-** |

 ## 2.3 _ **Engines &amp; Middleware** _

Game ini akan dibuat dengan menggunakan Unity 2D game engine. Database game ini menggunakan Firebase.

 ## 2.4 _ **File Format** _

|  |  |  |
| --- | --- | --- |
| **Assets** | .png | Image used in game |
| **Code Scripts** | .cs | Game scipts |

 ## 2.5 _ **Technical Code** _

     Technical specification

| **Type** | **Description** |
| --- | --- |
| **Platform** | Android |
| **Programming Language** | C# |

# 3. **Technical Feature**
 ## 3.1 _ **Tapping for Collect** _

Player dapat melakukan taping atau clicker pada layar untuk mendapatkan gold . Banyaknya gold didapatkan berdasarkan level upgrade dan achievement yang sudah dilakukan.

     **Implementasi – Tap Area**

Membuat game object dengan nama Tap Area yang digunakan untuk tempat tapping akan dilakukan untuk mendapatkan gold , jadi tidak semua layar ketika di tapping akan menghasilkan gold.

     **Selected Implementation**

Dengan adanya Tap Area maka player akan dapat melakukan tapping dimana saja asalkan masih dalam cakupan Tap Area tersebut.

 ## 3.2 _ **Unlock Resource** _

Pada saat gold yang dimiliki player sudah cukup banyak , maka player dapat melakukan upgrade kemampuan dan membuka achievement untuk meningkatkan permainan gameplay.

     **Implementasi – Active or Deadactive object**

Resource unlock cost merupakan game object , ketika player meng-activekan resource tersebut maka resource unlock cost tersebut akan terbuka.

     **Selected Implementation**

Fitur Resource unlock akan diimplementasikan menggunakan Active or Deadactive object agar dalam pengembangan gamenya dapat lebih mudah.

 ## 3.3 _ **Save Data From Local** _

Load Data Pada Storage Local

     **Implementasi – PlayerPrefs**

Data diload menggunakan playerPrefs dalam bentuk JSON , maka kita perlu melakukan konversi kedalam class UserProgressData . Jika tidak menemukan datanya maka perlu membuat data baru .

     **Selected Implementation**

Meng-Implementasikan menggunakan playerPrefs karena sudah didukung langsung oleh tools unity.

 ## 3.4 _ **Save Data From Cloud** _

Load Data Pada Storage Cloud (Firebase)

     **Implementasi – Firebase**

Kita harus mendapatkan cloud storagenya terlebih dahulu , lalu kita mengambil datanya dalam bentuk JSON dan kita akan melakukan konversi data JSON tadi ke dalam class UserProggressData. Jika berhasil maka load scene permainannya.

     **Selected Implementasi**

Meng-Implementasikan menggunakan firebase karena tidak ada solusi lainnya

# 4. **Technical Design**
 ## 4.1 _ **Class Diagram** _
![](https://github.com/Jaska1405/Implementasi-firebase-sederhana/blob/0dbb5cf6620e9cece6b5bd0f0d29356e901c3d0c/Class%20Diagram.jpg)

 ## 4.2 _ **Activity Diagram** _

![](https://github.com/Jaska1405/Implementasi-firebase-sederhana/blob/0dbb5cf6620e9cece6b5bd0f0d29356e901c3d0c/Activity%20Diagram.jpg)

# 5. **Administrative Data**
 ## 5.1 _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Google Firebase account | Jaskamanurung2001@gmail.com | Akun Gmail |
| Username | JASKA (contoh) | Username Firebase |
| Password | 12345678 (contoh) | Password Firebase |

# 6. **Reusable Codes**

- GameManager.cs , Digunakan  untuk mengatur resource button, image, deskripsi, upgrade cost, dan unlock cost.
- ResourceController.cs , Digunakan untuk mengatur resource parent gold info , gold icon , resource prefab , dan resource config
- TapText.cs , Digunakan untuk menampilkan teks ketika pemain meng-tap pada icon coin , sebagai tanda pemain mendapatkan gold
- AchievementController.cs , Digunakan untuk memunculkan Achievement .
- AnalysisManager.cs , Digunakan untuk menganalisa pemain sedang online atau offline

# 7. **Other Notes**

Modul ini digunakan untuk meng-Implementasikan Tugas Ch-9 Game Programming PT Agate
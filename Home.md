# Technical Design Document | [Incremental Game]

## Content version history
|Time|Ver|Author|Changes|
|-----|-----|-----|-----|
|12-09-2021|0.0|Muslimah|Initial Document|
|20-09-2021|0.1|Imus|Save Local For the Game|
|30-09-2021|0.0|Muslimah|Save Firebash|

## 1. Introduction
Incremental game  merupakan sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Di sini player akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.

### 1.1 Purpose & Objective
Incremental game bertujuan untuk mengupgrade setiap resource yang ada menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player. Target utama dalam game ini adalah untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya.

### 1.2 Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
* sistem Auto Collect Resource pada Incremental Game.
* fungsi Tap Tap untuk collect resource beserta angka output yang ditampilkan.
* fitur Unlock dan Upgrade Resource
* Achievement
* Local save game
* Cloud save game


## 2. Technical Overview

### 2.1 Target System Requirements
**Platform/OS**: Android 4.1 API level 16
**RAM**: 512MB

### 2.2 Tools Used
|Users            |Tool                          |Use                         |
|----------------|-------------------------------|-----------------------------|
|prog|Java SDK            |jdk_v1.8.0_291 and jre_v1.8.0_291-b10            |
|prog          |Android SDK            |Android API Level 30            |
|prog          |Unity|2018.3.3f1|
|prog          |Firebase SDK|Firebase Unity SDK|

### 2.3 Engines & Middleware
Game ini dibuat menggunakan Unity 2D game engine. UI yang digunakan yaitu fitur UI canvas dan fitur save cloud menggunakan firebase yang diakses dengan library firebase Unity SDK.

### 2.4 File Format
|File type            |Extension                          |Description                         |
|----------------|-------------------------------|-----------------------------|
|Assets          |.png            |Image used in game|
|Scripts          |Android SDK         |Android API Level 30|

### 2.5 Technical Code
#### 2.5.1 Technical Specification
|Type            |Description                          
|----------------|-------------------------------
|Platform           |Android Mobile            
|Programming language          |C# 

## 3. Tecnical Feature
### 3.1 Fitur Unlck Resource
Fitur "click" Resource dapat di-unlock sesuai dengan harga unlock-nya.
#### 3.1.1 Solution 1 - Active/Deactive Game Object
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.
#### 3.1.3 Selected Implementation
Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya.

### 3.2 Fitur Upgrade Level Resource
#### 3.2.1 Solution 1 - Private Property
Tingkat level disimpan di dalam property pada kelas masing-masing resource dengan access private. Setiap button "Upgrade" diklik maka level dinaikkan satu.
#### 3.2.3 Selected Implementation
Private property, level tidak dapat diubah oleh kelas lain.

## 4. Technical Design
### 4.1 Class Diagram
![Class Diagram](https://github.com/muslimah00/Chapter8-Implementasi-Firebase-Sederhana-Muslimah439/blob/main/image%20wiki/class%20diagram.png)
### 4.2 Activity Diagram
![Activity Diagram](https://github.com/muslimah00/Chapter8-Implementasi-Firebase-Sederhana-Muslimah439/blob/main/image%20wiki/activity%20diagramm.png)
## 5. Administrative Data
### 5.1 Server
|Item|Value|
|----|----|
|Host IP| |
|Domain name| |
### 5.2 Database
|Item|Value|
|----|----|
|Host IP||
|Domain name| |
### 5.3 Other
|Item|Value|
|----|----|
|Project Name|DILo - Incremental Game|
|Package name|com.dilo.incrementalgame |

## 6. Reusable Codes
### 6.1 Modul A
#### 6.1.1 Description
#### 6.1.2 How to Use

## 7. Other Notes
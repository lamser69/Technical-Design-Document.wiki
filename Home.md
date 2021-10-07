## Technical Design Document
 ## [Incremental Game]





















 
Content version history
| Time        | Ver         | Author      | Changes     |
| ----------- | ----------- | ----------- | ----------- |
| 09-09-2021  | 0.0         |   Lamser    | initial document |
| 30-09-2021  | 0.1         |   Lamser    |      Penambahan fitur : save/load in local and save/load in cloud with firebase   |


Table of Content
Template Version history1
Content version history2

Table of Content3

1Introduction4

2Technical Overview4

2.1Target System Requirements4

2.2Tools Used4

2.3Engines & Middleware5

2.4File Format5

2.5Technical Code5

3Technical Feature5

3.1Feature A5

3.2Feature B6

3.3Feature C7

4Technical Design6

4.1System Architecture6

4.2Class Diagram7

4.3Database Diagram8

5Administrative Data8

5.1Server8

5.2Database8

5.3Other8

6Reusable Codes8

6.1FB Module8

6.2Blablabla Module9

7Other Notes9

## 1	Introduction

Incremental Game adalah sebuah game casual dimana player harus mentap-tap atau juga menclick 
Untuk mendapatkan sebuah coin dan meng upgradenya menjadi banyak.

1.1	Purpose & Objective

Incremental Game ini ditargetkan untuk Player casual terutama orang yang ingin mengisi waktu luang di sela-sela aktifitas berat para Player walaupun sedikit untuk menghibur diri.
Target utama dari game ini adalah mendapatkan coin sebanyak banyaknya. Pemain hanya mentap-taping pada layar dengan tap area yang telah disediakan untuk mengupgrade resource coin yang lebih banyak lagi, juga mendapat coin dalam keadaan idle,dan akan mendapat beberapa achievement.


1.2	Project Scope







## 2	Technical Overview

 2.1	Target System Requirements

Platform/OS: Android 4.1 API level 16
RAM: 512MB

2.2	Tools Used


| user | tool  | use    |
| ----------- | ----------- | ----------- |
| Prog | unity | Ver 2018.3.3f1 |


2.3	Engines & Middleware

Incremental Game akan dibuat menggunakan Unity2D game engine

2.4	File Format

Assets      =	.png	= Image used in game

Code script =	.cs	= Game Script


2.5	Technical Code

2.5.1	Technical specification

Type	Description

Platform  : 	Android Mobile

Programming language  :	C#




## 3	Technical Feature

3.1	Unlock Resources

Player dapat mengupgrade penghasilan dari goldnya 

3.1.1	Implementation 1 – make resource level and total gold we got  



3.1.2	Selected Implementation

Solusi yang dipilih dan alasannya

3.2	Tap To Collect Gold

Player dapat men-tap icon coin pada layar untuk mendapatkan gold. Jumlah gold yang didapatkan ketika men-tap adalah total output dari resource yang sudah di unlock. 

3.2.1	Implementation 1 – make tap area

Membuat sebuah game object yaitu tap area yang melingkupi seluruh area agar player dapat mentap untuk mendapatkan gold

3.2.2	Selected Implementation
Dengan menggunakan tap area yang melingkupi seluruh area player dapat men-tap seluruh daerah dimana saja agar pemain lebih flexible dalam mendapatkan coin (tidak harus men-tap gambar coin saja).


3.3	Auto Collect Coins

3.3.1	Implementation 1 – make tap area

3.3.2	Selected Implementation



## 4	Technical Design

4.1	Class Diagram
![pg-chp9](https://user-images.githubusercontent.com/90310238/136366882-18775ee6-f8f2-41bf-bd94-56a00b46ab6a.PNG)



4.2 Activity Diagram

![Untitled Diagram drawio](https://user-images.githubusercontent.com/90310238/136254100-2eda9d58-0e34-4ec4-89ec-2048f6ca7e93.png)


## 5. Administrative Data

5.1 Server

| item | value  | Note |
| ----------- | ----------- | ----------- |
| Host IP |   |    |
| Domain Name |   |   |
| Username |   |   |
| PAssword |   |   |

5.2 Database
| item | value  | Note |
| ----------- | ----------- | ----------- |
| Host IP |   |    |
| Domain Name |   |   |
| server username |   |   |
| Server Password |   |   |
| DB Username |   |   |
| DB Password |   |   |


5.3 Other


| item | value  | Note |
| ----------- | ----------- | ----------- |
| Google store account |   |    |
| Apple developer id |   |   |
| Username |   |   |
| PAssword |   |   |


## 6 Reusable Codes

6.1 Modul A

6.1.1 Description


6.1.2 How to Use


## 7 Other Notes








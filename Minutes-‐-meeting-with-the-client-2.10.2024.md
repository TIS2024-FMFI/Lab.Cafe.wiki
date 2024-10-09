**Date of meeting**: 2.10.2024

**Participants**: Vladimir Vaculík, Adam Forgáč, Lukáš Mihál, Lucia Benovicsová, Michal Vančo

## Planned agenda:
- Tour of the premises
- Description of the current situation
- Description of how printers control works
- Description of how the door opens
- Used programming languages
- Plan for the future (requirements)
- Side info

### Tour of the premises
- objekt sa skladá z dvoch častí - dieľňa a kaviareň
- pre obe časti je aspoň jedna požiadavka na splnenie

### Description of the current situation
- je vytvorený prototyp systému
- všetko je riadené členskou kartou
- vstup do dieľne je riadený členskou kartou a modulom na dverách
- pre využívanie 3D tlačiarne je požadované priloženie členskej karty
- každý člen sa môže preukázať kartou v kaviarni pre zľavu

### Description of how printers control works
- existuje centrálny počítač, na ktorom beží skript kontrolujúci chod tlačiarní
- je vytvorená online sieť, cez ktorú sú tlačiarne prepojené cez modul pri tlačiarni
- po začatí tlače je limit 5 min na priloženie členskej karty k modulu
- ak karta nie je priložená, tlač sa zastaví

### Description of how the door opens
- k modulu na dverách sa priloží členská karta
- modul pošle endpoint request (s číslom karty) na centrálny server
- server skontroluje prístupové práva z karty pomocou databázy
- request pri horšom spojení trvá približne 3 až 4s
- po odpovedi modul signalizuje formou 3 LED svetiel prístup (povolený, zamietnutý a chyba)

### Used programming languages
- súčasný systém využíva v moduloch jazyk Python a na backende PHP
- modul pri tlačiarni pracuje s verziou Octopy
- údaje o povoleniach a členoch sú uložené v databáze

### Plan for the future (requirements)
- je potrebné optimalizovať a upraviť súčasné kódy
- existujúcim skriptom chýba komplexnejšia logika, preto ju treba implementovať
- proces otvárania dverí je potrebné extrémne optimalizovať a znížiť dobu kontroly
- v kaviarni by to chcelo vytvoriť automatickú kontrolu karty pre zľavu napr. modulom na prikladanie

### Side info
- bude nám zaslaný GitHub repozitár so súčasným stavom systému aj hardvéru
- na komunikáciu môžeme využívať interný chat "Slab"
- zatiaľ sa nebude riešiť rozhranie na rezerváciu času strojov

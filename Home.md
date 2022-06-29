## SimpleScan: 3D scanner za biljke i ostale predmete
### Što je SimpleScan?
SimpleScan je uređaj namjenjen za 3D skeniranje i rekonstrukciju biljaka i raznih drugih objekata. 

Dizajniran je tako da se predmet stavi u kučište uređaja te kamera koju pokreću motori okruži objekt i uslika predmet iz svih kuteva, zatim se pomoću programa za fotogrametriju izradi 3D model skeniranog predmeta.


![](https://i.imgur.com/ZIMaQO1.png)

### Kako radi SimpleScan?
Skener se sastoji od okvira s otvorom u koji robot unosi biljku te spušta zastor kako bi
pozadina sa svih strana bila jednaka i kako bi skeniranje bilo preciznije (bez ometanja vanjske
svjetlosti). Pokretanjem launch file-a na računalu spojenom na motore, pokreću se 2 motora.
Jedan služi za podizanje kamere na 3 razine s kojih fotografira biljku, a drugi, ovisno o zadanom
broju fotografija, okreće kameru u krug oko biljke kako bi što bolje obuhvatila biljku u cijelosti.
Kamera uslikane fotografije simultano šalje na računalo i sprema ih u mapu iz koje se kasnije
uzimaju i obrađuju u 3D model. 





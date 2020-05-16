# Opis plikow zrodlowych:
* nonkdl.py - oblicza pozycje koncowki robota bez uzycia KDL
* kdl.py - oblicz pozycje koncowki robota z uzyciem KDL
* restrictions.json - ograniczenia poruszania sie stawow
* nonkdl.launch, kdl.launch, kdl-nonkdl.launch - pliki odpalajace programy odpowiednio nonkdl.py, kdl.py oraz oba na raz

# Odpalenie programu
Przygotowujemy 2 terminali wpisujac polecenie:  

`$ cd ~/catkin_ws/`  

`$ source ./devel/setup.bash`  

Nastepnie w jednym odpalamy:  

`$ roslaunch lab_3 display-dynamic.launch`  

W drugim  

`$ roslaunch lab_3 kdl-nonkdl.launch`

# Testy:
Schemat blokowy:
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/rosgraph.png)
Zmieniajac polozenie koncowki moglismy zaobserwowac, jak programy wypisywali 'Incorrect joint position' oraz mozna bylo zobaczyc, ze juz nie nadazaja za koncowka. To jest widoczne na wykresach:
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/kdlnkdl2.png)
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/kdlnkdl1.png)  
Przebiegi testow:  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/good.png) 
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/bad1.png) 
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/bad2.png) 

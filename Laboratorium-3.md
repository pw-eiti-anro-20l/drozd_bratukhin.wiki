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
Na tym schemacie widac, ze wszystkie wiadomosci sa publikowane na osobnych tematach
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/rosgraph.png)
Zmieniajac polozenie koncowki moglismy zaobserwowac, jak programy wypisywali 'Incorrect joint position' oraz mozna bylo zobaczyc, ze juz nie nadazaja za koncowka. To jest widoczne na wykresach:  
Z legendy odczytujemy jaki kolor odpowiada jakiemu tematu, potem mozemy zobaczyc, jak zmiana polozenia jakiegos ze stawow wplywa na zmiane polozenia krzywych, generowanych przec wezly KDL oraz NON_KDL. Tak ze mozemy zobaczyc, jak po przekroczeniu pewnej wartosci polozenia stawoa, ich wykres nadal rosnie, natomiast wykres symulujacy polozenie staje sie linia prosta, co mowi o spelnieniu ograniczen w poruszaniu sie
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/kdlnkdl2.png)
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/kdlnkdl1.png)  
Przebiegi testow:  
Na tym zdjeciu widac, jak strzalki zgadzaja sie z polozeniem koncowki
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/good.png)   
Tutaj przeunelismy koncowke i wyszlismy z ograniczenia, co spowodowalo to, ze strzalki przestali nadazac za koncowka i w consoli bylo wypisywane "Incorrect joint position"
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/bad1.png)   
Tutaj jest podobna do poprzedniej sytuacja, tylko ze przekroczone zostaly ograniczenia innego stawu
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_3/assets/bad2.png) 

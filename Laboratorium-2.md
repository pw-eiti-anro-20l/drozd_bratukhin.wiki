### Opis plikow zrodlowych:
* dhparams.json - parametry dh
* convert_dh.py - kowertor parametrow dh. Tworzy dwa pliki: urdf.yaml i sizeparams.yaml.
* urdf.yaml - dh parametry w formie dogodnej do uzycia 
* sizeparams.yaml - serwer parametrow rozmiarow robota
* dynamicmodel.urdf - model dynamiczny, w ktorym stway sa ruchome
* staticmodel.urdf - model statyczny(nieruchome stawy)
* displaystatic.launch i displaydynamic.launch - uruchamiaja program
### Urochomienie programu:
* $ cd ~/catkin_ws/
* $ source ./devel/setup.bash
* $ roscd lab_2/src
* $ python convert_dh.py
* $ roslaunch lab_2 display_static.launch (albo display_dynamic.launch)
##### ros_graph dla modelu statycznego
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_2/assets/static.png)
##### ros_graph dla model dynamicznego
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_2/assets/dynamic.png)
# Opis plików źródłowych:  
* display-dynamic.launch - odpowiada za odtworzenie programu RVIZ oraz włączenia węzłów robot-state-publisher i joint-state-publisher. Odtwarza również GUI za pomocą którego możemy sterować położeniami stawów

* convertdh.py - przelicza parametry DH podane w pliku _dhparams.json_ na notację, wygodną dla URDF

* dynamicmodel.urdf.xacro - model robota w notacji URDF. Model dynamiczny różni się od statycznego typami stawów, które w przypadku modelu nieruchomego są 'fixed'.
# Odpalenie programu:  
Przygotować terminal poleceniami:  
`$ cd ~/catkin_ws`   
`$ source ./devel/setup.bash`  

Następnie odpalić  
`$ roslaunch lab2-poprawa display-dynamic.launch`  
# Przebiegi testów:  
Na zrzutach poniżej widać postać robota, jak on się porusza.  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab2-poprawa/assets/test1.png)  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab2-poprawa/assets/test2.png)  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab2-poprawa/assets/test3.png)  
Wszystkie stawy mają ograniczenia zadane w pliku URDF. Schemat komunikacyjny wygląda następująco:  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab2-poprawa/assets/graph.png)  
Widać, że joint state publisher publikuje położenie na robot-state-publisher.  
 Sprawdzono również działanie modelu za pomocą narzędzia rqt_plot. Przebieg wykresu jest następujący:  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab2-poprawa/assets/plot.png)  
Z tego wykresu jest dokładnie widać, że położenia, które zadajemy poprzez joint-state-publisher-gui jest dokładnie osiągane
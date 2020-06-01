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
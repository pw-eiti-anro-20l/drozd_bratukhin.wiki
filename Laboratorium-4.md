# Opis plików źródłowych:  
## Pliki uruchamiające: 
* display.launch - uruchamia rviz oraz ustawia pierwotną pozycję robota
* jint.launch i oint.launch - tworzą węzły odpowiednio jint oraz oint
## Serwisy:  
* Jint.srv - serwis, przyjmujący zadane położenia stawów, typ interpolacji oraz czas interpolacji
* Oint.srv - serwis, przyjmujący kwaternion oraz typ i czas interpolacji
## Programy interpolujące:
* jint.py - przyjmuję parametry z serwisu i interpoluje położenie robota, publikując to na temacie JoinState, z którego położenie odczytuje robot_state_publisher
* oint.py - przyjmuje kwaternion i generuje położenie układu w przestrzeni operacyjnej. Wysyła do RVIZ wiadomość typu PoseStamped z obliczonymi poprzez interpolacje położeniem i orientacją  

# Odpalenie programu
Przygotowujemy 3 terminali wpisujac polecenie:  

`$ cd ~/catkin_ws/`  

`$ source ./devel/setup.bash`  

Nastepnie w pierwszym odpalamy:  

`$ roslaunch lab_4 display.launch`  

W drugim:  

`$ roslaunch lab_4 jint(albo oint).launch`  

W trzecim sprawdzamy, czy serwisy się odpaliły:  

`$ rosservice list`  

Jeśli znajdujemy wśród opcji **/jint_control_srv** albo **.oint_control_srv** to uruchamiamy je przykładowym poleceniem:  

`$ rosservice call /jint_control_srv -- 'linear(polynomial)' -0.1 -0.2 -0.7 5.0` - dla jint  
`$ rosservice call /oint_control_srv -- 'linear(polynomial)' 1.0 0.0 0.0 0.0 0.0 1.0 0.5 5.0` - dla oint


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

Jeśli znajdujemy wśród opcji **/jint_control_srv** albo **/oint_control_srv** to uruchamiamy je przykładowym poleceniem:  

`$ rosservice call /jint_control_srv -- 'linear(polynomial)' -0.1 -0.2 -0.7 5.0` - dla jint  
`$ rosservice call /oint_control_srv -- 'linear(polynomial)' 1.0 0.0 0.0 0.0 0.0 1.0 0.5 5.0` - dla oint

# Przebiegi testów:  
## Schematy struktury:  
* jint:  

![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/jintgraph.png)
* oint:   

![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/ointgraph.png)
## Oint:   

Po wprowadzeniu przykładowego kwaterniona do serwisu program narysował trajektorię poruszania się. Wygląda ona następująco:   

![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/ointtest.png)  

![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/oint.png)  

Widać, że układ poprawnie porusza się w przestrzeni operacyjnej i również poprawnie obraca się, przyjmując zadaną orientację.

## Jint:  
Robot poprawnie przyjmował zadane położenie stawów, dochodząc do niego płynnie i w zadanym czasie. Przykłady:  

![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/jinttest1.png)  

![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/jinttest2.png)   
 
Na wykresach, zgenerowanych poprzez rqt_plot można zobaczyć różnicę w działaniu interpolacji liniowej i interpolacją krzywymi sklejanymi:  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/liniowa.png)  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/polynomial.png)  
Na pierwszym wykresie widać, że zadane położenie stawu jest osiągane ze stałą prędkością, natomiast na drugim położenie stawu najpierw ma dodatnie przyśpieszenie, ale po przejściu punktu środkowego - ujemne  

Na wykresach dla węzła _oint_ widać, że interpolacja działa poprawnie. Układ osiąga pożądane wartości.  
Dla parametrów `'linear' 0.7 0.4 1.5 0.2 0.9 0.4 1.0` otrzymaliśmy:  
  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/(0.7%2C-0.3%2C1.5%2C0.2%2C0.9%2C0.4%2C1.0)lin.png)  
Dla parametrów `'polynomial' -0.7 1.3 0.5 0.2 0.9 0.4 1.0` otrzymano:  
![](https://github.com/pw-eiti-anro-20l/drozd_bratukhin/blob/master/lab_4/assets/(-0.7%2C1.3%2C-0.5%2C0.2%2C0.9%2C0.4%2C1.0)pol.png)


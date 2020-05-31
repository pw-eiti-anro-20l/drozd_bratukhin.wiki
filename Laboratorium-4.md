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

# Uruchomienie:


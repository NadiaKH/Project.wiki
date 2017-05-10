Задача: 
Синтезатор лазерного скана по точке и окружению. Дана 2d карта с препятствиями в некотором формате и точка на этой карте. Необходимо смоделировать поведение лазерного скана.

Описание решения: 
На вход дают Occupancy Grid Message и точку в глобальных координатах. По входным данным строится карта 
и по карте строится массив расстояний. Из точки в которой находится сканер проводятся лучи под разными углами. Для каждого 
луча программа находит первую непустую клетку которую пересечёт луч на своём пути, вычисляет до неё расстояние и записывает в массив расстояний. 

[[https://github.com/NadiaKH/Project/blob/master/strct.png]]

Запускать программу нужно так: ./main occupancy_grid_message x y output_file

Тест:
./main occupancy_grid_msg_3.txt 0.2 0.2 laser_scan_msg.txt

Что записано в occupancy_grid_msg_3.txt

[[https://github.com/NadiaKH/Project/blob/master/og.png]]


Дальше там записана эта карта:



[[https://github.com/NadiaKH/Project/blob/master/test1.gif|alt=test_map_image]]


Входной файл occupancy_grid_msg_3.txt лежит здесь:
https://github.com/NadiaKH/Project/blob/master/occupancy_grid_msg_3.txt

Получившийся файл с Laser scan message лежит здесь:
https://github.com/NadiaKH/Project/blob/master/laser_scan_msg.txt


Вывод на экран при отладке:
(X на карте - положение сканера)

[[https://github.com/NadiaKH/Project/blob/master/scr.png]]

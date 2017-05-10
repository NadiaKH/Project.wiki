Задача: Синтезатор лазерного скана по точке и окружению. Дана 2d карта с препятствиями в некотором формате и точка на этой карте. Необходимо смоделировать поведение лазерного скана.

Описание решения: На вход дают Occupancy Grid Message и точку в глобальных координатах. По входным данным строится карта 
и по карте строится массив расстояний. Из точки в которой находится сканер проводятся лучи под разными углами. Для каждого 
луча программа находит первую непустую клетку которую пересечёт луч на своём пути, вычисляет до неё расстояние и записывает в массив расстояний. 

Запускать программу нужно так: ./main occupancy_grid_message x y output_file

Тест:
./main occupancy_grid_msg_3.txt 0.2 0.2 laser_scan_msg.txt
Что записано в occupancy_grid_msg_3.txt
Header
seq: 0
sec: 1494303113
nsec: 0
frame_id: 0

MapMetaData
sec: 1494303113
nsec: 0
resolution: 0.05
width: 32
height: 32
point_x: -13.8
point_y: -12.2
point_z: 0
orient_x: 0
orient_y: 0
orient_z: 0
orient_w: 0

Дальше там записана эта карта:



[[https://github.com/NadiaKH/Project/blob/master/test1.gif|alt=test_map_image]]
 
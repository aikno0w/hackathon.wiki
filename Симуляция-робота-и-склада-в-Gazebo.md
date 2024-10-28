# Симуляция робота и склада в Gazebo

## Установка ROS2 с зависимостями

Следуйте инструкциям, чтобы установить ROS2 с необходимыми зависимостями, как указано в [install.txt](https://github.com/robosharing/warehouse_bot/blob/main/install.txt).

#### Создание рабочего пространства:

```bash
mkdir -p ware_ws/src && cd $_
git clone https://github.com/robosharing/warehouse_bot.git . -b develop-rmf
cd Livox-SDK2 && rm -rf build && mkdir build && cd build
cmake .. && make -j && sudo make install
cd ~/ware_ws/src/livox_ros_driver2 && source /opt/ros/humble/setup.sh
./build.sh humble  # игнорируем предупреждения
cd ~/ware_ws && colcon build  # до исчезновения предупреждений
source /opt/ros/humble/setup.bash && source install/local_setup.bash
rosdep update && rosdep install --from-paths src --ignore-src -r -y
```

#### Настройка окружения

```bash
cd ~/ware_ws/
source /opt/ros/humble/setup.bash && source install/local_setup.bash
rosdep update && rosdep install --from-paths src --ignore-src -r -y
echo 'export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:/usr/local/lib/cmake/CycloneDDS' >> ~/.bashrc
echo 'export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:~/ware_ws/src/multi_robots_rmf_nav2/models' >> ~/.bashrc
```
#### Установка и настройка rmf_web:

```bash
curl -fsSL https://get.pnpm.io/install.sh | bash -
pnpm env use --global 20
pip3 install pipenv
sudo apt install python3-venv

cd ware_ws/src/rmf-web
pnpm install
```

##### Перезагрузка компьютера после выполнения вышеуказанных команд

#### Если CMake все еще не находит CycloneDDS, попробуйте явно указать путь в переменной CycloneDDS_DIR:

```bash
export CycloneDDS_DIR=/usr/local/lib/cmake/CycloneDDS
source ~/.bashrc
```



## Запуск робота в мире склада:

```bash
ros2 launch warehouse_bot launch_sim.launch.py
```

#### Управление через клавиатуру:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

#### Навигация:

```bash
ros2 launch warehouse_bot nav2.launch.py use_sim_time:=true
ros2 launch warehouse_bot launch_sim.launch.py
ros2 launch warehouse_bot localization_launch.py
```

## ЗАПУСК С ДОКЕРА

### билд докера:

```bash
mkdir -p ware_ws/src && cd $_
git clone https://github.com/robosharing/warehouse_bot.git 
docker build -t ware_sim .
```


### запуск докера
```bash
xhost +local:docker
docker run -it \
    --env="DISPLAY" \
    --env="QT_X11_NO_MITSHM=1" \
    --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
    --env="XAUTHORITY=$XAUTH" \
    --net=host \
    ware_sim /bin/bash
```

### внутри не забываем 
```bash
source /opt/ros/humble/setup.bash
source /ware_ws/install/local_setup.bash
```

### запускам теми же командами например
```bash
запуск роботов

docker run -it \
    --env="DISPLAY" \
    --env="QT_X11_NO_MITSHM=1" \
    --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
    --net=host \
    ware_sim /bin/bash -c -c "source /opt/ros/humble/setup.bash && source /ware_ws/install/local_setup.bash && export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/ware_ws/src/multi_robots_rmf_nav2/models && export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:/usr/local/lib/cmake/CycloneDDS && ros2 launch multi_robots_rmf_nav2 sim.launch.py"
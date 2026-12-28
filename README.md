# sllidar_ros2

AMR 上 Slamtec RPLIDAR S2E 光達的 ROS 2 驅動。本 repo fork 自 [Slamtec/sllidar_ros2](https://github.com/Slamtec/sllidar_ros2) 1.0.1，修改內容見 [CHANGELOG.md](CHANGELOG.md)。

原廠的 README 保留在 [README_upstream.md](README_upstream.md)，支援的光達型號與各型號的啟動方式請見該文件。

## 前提

本 repo 適用環境為 ROS 2 Humble。

## 在 container 裡使用

如果你在 Docker container 裡編譯和執行本 repo，各步驟的執行位置如下：

| 步驟 | 在哪裡執行 |
|---|---|
| 取得原始碼 | 主機。clone 到會掛載進 container 的 workspace，例如 `~/amr_dev/ros2_ws/src` |
| 安裝相依套件 | container 裡。image 已經裝好相依套件時可以略過 |
| 編譯、執行 | container 裡 |

需要另一個終端機時，從主機進入同一個 container：

```bash
docker exec -it -u $(id -u) <container_name> bash
```

把 `<container_name>` 換成你的 container 名稱（`docker ps` 可以查到）。加上 `-u $(id -u)` 是用你自己的使用者進入，避免編出來的檔案屬於 root。

進入後，先 source ROS 2 和 workspace 才能使用 `ros2` 指令；image 已經設定好自動 source 時可以略過：

```bash
source /opt/ros/humble/setup.bash
source /path/to/ros2_ws/install/setup.bash
```

`/path/to/ros2_ws` 請換成 workspace 在 container 裡的實際路徑。

下面用到的 YAML 設定檔要放在 container 看得到的位置，也就是掛載進 container 的資料夾裡。例如掛載的是 `~/amr_dev` 時，可以放在 `~/amr_dev/config/`。

## 取得原始碼

```bash
mkdir -p ~/amr_dev/ros2_ws/src
cd ~/amr_dev/ros2_ws/src
git clone -b main https://github.com/adata-ai/sllidar_ros2.git
```

## 安裝相依套件（選做）

環境裡已經裝好相依套件時（例如 container 的 image 已經裝好）可以略過。否則用 rosdep 安裝：

```bash
cd ~/amr_dev/ros2_ws
rosdep install --from-paths src --ignore-src -r -y
```

## 編譯

```bash
cd ~/amr_dev/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --packages-select sllidar_ros2
source install/setup.bash
```

## 執行

S2E 走乙太網路 UDP，電腦必須和光達在同一個網段。啟動驅動前，先確認每顆光達都 ping 得到：

```bash
ping -c 3 <lidar_ip>
```

把 `<lidar_ip>` 換成光達的 IP，例如 `10.32.60.11`。

### 單顆光達

```bash
ros2 launch sllidar_ros2 sllidar_s2e_launch.py udp_ip:=<lidar_ip> frame_id:=laser
```

掃描資料發布在 `/scan`。

### 用 YAML 啟動兩顆光達

`amr_lidar.launch.py` 會替 YAML 檔裡列出的每一顆光達，各啟動一個有角度過濾的驅動節點（`sllidar_node_filter`）。過濾只保留 `angle_min_degrees` 到 `angle_max_degrees` 之間的角度；設 `angle_filter_inverted: true` 則反過來，去掉這段範圍。

把下面的內容存成 `lidar.yaml`，填入你的光達 IP：

```yaml
lidar_configs:
  - node_name: "front_lidar"
    topic_name: "front_scan_ori"
    frame_id: "front_laser"
    udp_ip: "<front_lidar_ip>"
    udp_port: 8089
    angle_min_degrees: -130.0
    angle_max_degrees: 130.0
    angle_filter_inverted: false
    inverted: false
    scan_mode: "Sensitivity"

  - node_name: "rear_lidar"
    topic_name: "rear_scan_ori"
    frame_id: "rear_laser"
    udp_ip: "<rear_lidar_ip>"
    udp_port: 8089
    angle_min_degrees: -130.0
    angle_max_degrees: 130.0
    angle_filter_inverted: false
    inverted: false
    scan_mode: "Standard"
```

本 repo 的 `config/example_two_lidar.yaml` 是更完整的範例，但其中的 `angle_compensate` 實際上沒有作用：`amr_lidar.launch.py` 不會把它傳給節點，節點一律以預設值 `false` 運作。所以上面的範例沒有這個欄位。

啟動兩顆光達。一定要指定 `lidar_config_file`，因為 launch 檔的預設路徑在你的機器上不存在：

```bash
ros2 launch sllidar_ros2 amr_lidar.launch.py lidar_config_file:=/path/to/lidar.yaml
```

`/path/to/lidar.yaml` 請換成你存放 `lidar.yaml` 的實際路徑，例如 `~/amr_dev/config/lidar.yaml`。

節點執行中也可以調整過濾角度：

```bash
ros2 param set /front_lidar angle_min_degrees -90.0
ros2 param set /front_lidar angle_max_degrees 90.0
```

### 確認 topic

| Topic | Frame | 內容 |
|---|---|---|
| `/front_scan_ori` | `front_laser` | 前光達掃描 |
| `/rear_scan_ori` | `rear_laser` | 後光達掃描 |

```bash
ros2 topic hz /front_scan_ori
```

沒有機器人描述（URDF）時，兩個 frame 之間沒有 TF。要在 RViz 看單顆光達，把 **Fixed Frame** 設成它的 frame（例如 `front_laser`），再加一個 **LaserScan** 顯示，選它的 topic。

### 預期結果

（待補：兩顆光達都啟動後的 launch 輸出。）

（待補：RViz 截圖，含兩顆光達的掃描。）

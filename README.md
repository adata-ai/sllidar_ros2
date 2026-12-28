# sllidar_ros2

AMR 上 Slamtec RPLIDAR S2E LiDAR 的 ROS 2 驅動。本 repo fork 自 [Slamtec/sllidar_ros2](https://github.com/Slamtec/sllidar_ros2) 1.0.1，修改內容見 [CHANGELOG.md](CHANGELOG.md)。

原廠的 README 保留在 [README_upstream.md](README_upstream.md)，支援的 LiDAR 型號與各型號的啟動方式請見該文件。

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
docker exec -it <container_name> bash
```

把 `<container_name>` 換成你的 container 名稱（`docker ps` 可以查到）。container 用 root 執行時，編譯產生的 `build/`、`install/`、`log/` 在主機上會屬於 root，要用 `sudo` 才能刪。

進入後，先 source ROS 2 和 workspace 才能使用 `ros2` 指令；image 已經設定好自動 source 時可以略過：

```bash
source /opt/ros/humble/setup.bash
source /path/to/ros2_ws/install/setup.bash
```

`/path/to/ros2_ws` 請換成 workspace 在 container 裡的實際路徑。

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
colcon build --symlink-install --packages-select sllidar_ros2
source install/setup.bash
```

## 執行

S2E 走乙太網路 UDP，電腦必須和 LiDAR 在同一個網段。啟動驅動前，先確認每顆 LiDAR 都 ping 得到：

```bash
ping -c 3 <lidar_ip>
```

把 `<lidar_ip>` 換成 LiDAR 的 IP，例如 `10.32.60.11`。

### 單顆 LiDAR

```bash
ros2 launch sllidar_ros2 sllidar_s2e_launch.py udp_ip:=<lidar_ip> frame_id:=laser
```

掃描資料發布在 `/scan`。

### 用 YAML 啟動兩顆 LiDAR

`amr_lidar.launch.py` 會替 YAML 檔裡列出的每一顆 LiDAR，各啟動一個有角度過濾的驅動節點（`sllidar_node_filter`）。過濾只保留 `angle_min_degrees` 到 `angle_max_degrees` 之間的角度；設 `angle_filter_inverted: true` 則反過來，去掉這段範圍。

設定檔是本 repo 的 `config/lidar.yaml`，內容如下。IP 和你的 LiDAR 不同時，直接修改這個檔案：

```yaml
lidar_configs:
  - node_name: "front_lidar"
    topic_name: "front_scan_ori"
    frame_id: "front_laser"
    udp_ip: "10.32.60.11"
    udp_port: 8089
    angle_min_degrees: -130.0
    angle_max_degrees: 130.0
    angle_filter_inverted: false
    inverted: false
    scan_mode: "Sensitivity"

  - node_name: "rear_lidar"
    topic_name: "rear_scan_ori"
    frame_id: "rear_laser"
    udp_ip: "10.32.60.12"
    udp_port: 8089
    angle_min_degrees: -130.0
    angle_max_degrees: 130.0
    angle_filter_inverted: false
    inverted: false
    scan_mode: "Standard"
```

同一個資料夾的 `example_two_lidar.yaml` 是原有的範例，其中的 `angle_compensate` 實際上沒有作用：`amr_lidar.launch.py` 不會把它傳給節點，節點一律以預設值 `false` 運作。所以 `lidar.yaml` 沒有這個欄位。

啟動兩顆 LiDAR。一定要指定 `lidar_config_file`，因為 launch 檔的預設路徑在你的機器上不存在：

```bash
ros2 launch sllidar_ros2 amr_lidar.launch.py \
    lidar_config_file:=$HOME/amr_dev/ros2_ws/src/sllidar_ros2/config/lidar.yaml
```

repo 放在別的位置時，請改成實際路徑。這裡不能用 `~`，接在 `:=` 後面的 `~` 不會展開成家目錄。改完 `lidar.yaml` 重新 launch 就生效，不用重新編譯。

節點執行中也可以調整過濾角度：

```bash
ros2 param set /front_lidar angle_min_degrees -90.0
ros2 param set /front_lidar angle_max_degrees 90.0
```

### 確認 topic

| Topic | Frame | 內容 |
|---|---|---|
| `/front_scan_ori` | `front_laser` | 前 LiDAR 掃描 |
| `/rear_scan_ori` | `rear_laser` | 後 LiDAR 掃描 |

```bash
ros2 topic hz /front_scan_ori
```

沒有機器人描述（URDF）時，兩個 frame 之間沒有 TF。要在 RViz 看單顆 LiDAR，把 **Fixed Frame** 設成它的 frame（例如 `front_laser`），按 **Add**，在 **By display type** 選 **LaserScan**，再把它的 **Topic** 選成該 LiDAR 的 topic（例如 `/front_scan_ori`）。

### 預期結果

兩顆 LiDAR 都會印出 `SLLidar health status : OK.`（節錄，省略時間）：

> **輸出範例（不用輸入）**
>
> ```text
> [front_lidar]: User angle range set to [-130.00, 130.00] deg. Internal range: [230.00, 130.00] deg. Inverted: false
> [front_lidar]: SLLidar running on ROS2 package SLLidar.ROS2 SDK Version:1.0.1, SLLIDAR SDK Version:2.1.0
> [front_lidar]: SLLidar S/N: <serial_number>
> [front_lidar]: Firmware Ver: 1.02
> [front_lidar]: Hardware Rev: 18
> [front_lidar]: SLLidar health status : 0
> [front_lidar]: SLLidar health status : OK.
> [rear_lidar]: SLLidar S/N: <serial_number>
> [rear_lidar]: SLLidar health status : 0
> [rear_lidar]: SLLidar health status : OK.
> [front_lidar]: scan_stamp mid: revolution began 113.5 ms ago, lasts 105.0 ms (3388 samples), stamp at 49% of it
> ```

`/front_scan_ori` 和 `/rear_scan_ori` 都約 10 Hz。

RViz 的顯示如下，LaserScan 的 **Size (m)** 設成 `0.05`，點會比較清楚；右側 **Views** 的 **Type** 選 **TopDownOrtho**，從正上方往下看。左上的 `No tf data` 警告是因為沒有 URDF，不影響顯示。

前 LiDAR（Fixed Frame：`front_laser`）：

![前 LiDAR 的掃描](rviz_front_lidar.png)

後 LiDAR（Fixed Frame：`rear_laser`）：

![後 LiDAR 的掃描](rviz_rear_lidar.png)

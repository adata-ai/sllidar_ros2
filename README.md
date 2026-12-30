# sllidar_ros2

AMR 上 Slamtec RPLIDAR S2E LiDAR 的 ROS 2 驅動。本 repo fork 自 [Slamtec/sllidar_ros2](https://github.com/Slamtec/sllidar_ros2) 1.0.1，修改內容見 [CHANGELOG.md](CHANGELOG.md)。

原廠的 README 保留在 [README_upstream.md](README_upstream.md)，支援的 LiDAR 型號與各型號的啟動方式請見該文件。

## 已驗證環境

| 項目 | 版本 |
|---|---|
| 主機 | 研華 MIC-732（arm64） |
| BSP | JetPack 6.2（L4T 36.4.3，kernel `5.15.148-tegra`） |
| container 系統 | Ubuntu 22.04 |
| container ROS 2 | Humble |
| LiDAR | Slamtec RPLIDAR S2E ×2，乙太網路 UDP |

以上是我們實際編譯、執行並確認過 topic 的環境，驗證日期為 2026-12-29。文件內容以這個環境的實測結果為準；其他硬體、BSP、ROS 2 版本或參數組合沒有驗證過，使用前請自行測試。

## 執行環境

以下指令都在 **container 裡**執行。container 的建立和進入方式見 [amr_dev_docker](https://github.com/adata-ai/amr_dev_docker) 的 README（本文件稱為 `docker` repo），進入後會自動 source ROS 2 和 workspace。clone 時請把資料夾改名成 `docker`：

```bash
git clone -b main https://github.com/adata-ai/amr_dev_docker.git ~/amr_dev/docker
```

已經照 `docker` repo 的 README 做到編譯完成時，直接從[執行](#執行)開始。標示「（選做）」的步驟預設收起來，符合說明的情況時才需要展開。

## 取得原始碼

`~/amr_dev` 是本專案的目錄名稱，由下面的第一個指令建立，裡面的 `ros2_ws` 是 ROS 2 workspace。本文件的原始碼、編譯、設定檔和 container 掛載路徑都以這個目錄為基準；要用別的名稱或位置時，這些路徑都要一起改。

```bash
mkdir -p ~/amr_dev/ros2_ws/src
cd ~/amr_dev/ros2_ws/src
git clone -b main https://github.com/adata-ai/sllidar_ros2.git
```

## 安裝相依套件

`docker` repo 的 image 已經裝好相依套件，**不用再做**。編譯時出現缺少套件的錯誤才需要。

<details>
<summary>（選做）展開安裝步驟</summary>

用 rosdep 安裝，需要連網：

```bash
cd ~/amr_dev/ros2_ws
sudo apt-get update
rosdep update
rosdep install --from-paths src/sllidar_ros2 --ignore-src -r -y
```

</details>

## 編譯

```bash
cd ~/amr_dev/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --symlink-install
source install/setup.bash
```

這會編譯 workspace 裡的所有套件。最後的 `Summary` 沒有 `failed` 或 `aborted` 就是成功；出現 `packages had stderr output` 是編譯警告，不影響使用。

## 執行

S2E 走乙太網路 UDP，電腦必須和 LiDAR 在同一個網段。啟動驅動前，先確認每顆 LiDAR 都 ping 得到：

```bash
ping -c 3 10.32.60.11   # front
ping -c 3 10.32.60.12   # rear
```

### 啟動兩顆 LiDAR

`amr_lidar.launch.py` 會依照 [config/lidar.yaml](config/lidar.yaml) 啟動前、後兩顆 LiDAR。檔案裡的 IP 和掃描角度（±130°）都是 AMR 出廠時的固定設定，**請不要修改這個檔案**。

```bash
ros2 launch sllidar_ros2 amr_lidar.launch.py
```

要用自己的設定時，把 [config/example_two_lidar.yaml](config/example_two_lidar.yaml) 複製成新檔案再修改，啟動時用 `lidar_config_file` 指定它：

```bash
ros2 launch sllidar_ros2 amr_lidar.launch.py \
    lidar_config_file:=$HOME/amr_dev/my_lidar.yaml
```

這裡不能用 `~`，接在 `:=` 後面的 `~` 不會展開成家目錄。

### 啟動後的輸出

**啟動的終端機**裡，兩顆 LiDAR 都會印出 `SLLidar health status : OK.`（節錄，省略時間）：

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

### 確認 topic

兩顆都出現 `OK.` 之後，驅動保持執行，**開另一個終端機**確認：

| Topic | Frame | 內容 |
|---|---|---|
| `/front_scan_ori` | `front_laser` | 前 LiDAR 掃描 |
| `/rear_scan_ori` | `rear_laser` | 後 LiDAR 掃描 |

```bash
ros2 topic hz /front_scan_ori
```

`/front_scan_ori` 和 `/rear_scan_ori` 都約 10 Hz。

### 用 RViz 查看

開另一個終端機，啟動 RViz：

```bash
rviz2
```

要同時看兩顆 LiDAR 和車體，先啟動 [amr_description](https://github.com/adata-ai/amr_description)，再把 **Fixed Frame** 設成 `base_link`。

沒有機器人描述（URDF）時，兩個 frame 之間沒有 TF。要在 RViz 看單顆 LiDAR，把 **Fixed Frame** 設成它的 frame（例如 `front_laser`），按 **Add**，在 **By display type** 選 **LaserScan**，再把它的 **Topic** 選成該 LiDAR 的 topic（例如 `/front_scan_ori`）。

RViz 的顯示如下，LaserScan 的 **Size (m)** 設成 `0.05`，點會比較清楚；右側 **Views** 的 **Type** 選 **TopDownOrtho**，從正上方往下看。左上的 `No tf data` 警告是因為沒有 URDF，不影響顯示。

前 LiDAR（Fixed Frame：`front_laser`）：

![前 LiDAR 的掃描](rviz_front_lidar.png)

後 LiDAR（Fixed Frame：`rear_laser`）：

![後 LiDAR 的掃描](rviz_rear_lidar.png)

## 疑難排解

| 症狀 | 處理方式 |
|---|---|
| 節點一直結束又重啟 | LiDAR 連不上。先 `ping` 它的 IP，確認 LiDAR 有上電、網路線有接好。連得上之後會自動恢復，不用重新 launch |
| `ping` 不到 LiDAR | 用 `ip -br addr` 確認電腦有和 LiDAR 同網段的 IP，例如 `10.32.60.10` |
| 找不到 yaml（`No such file or directory`） | 接在 `:=` 後面的路徑不能用 `~`，要寫成 `$HOME`，並確認檔案存在 |
| RViz 開了，但沒有點 | **Fixed Frame** 還是 `map`，要改成 `front_laser` 或 `rear_laser` |

## 已知限制

- 只驗證過 RPLIDAR S2E，以及 `config/lidar.yaml` 的設定值。其他型號請參考原廠說明 [README_upstream.md](README_upstream.md)。
- 啟動時連不上 LiDAR，節點會結束，並每隔 2 秒自動重啟，直到連上為止。

## 授權

BSD 授權，條款見 [LICENSE](LICENSE)。

本軟體依授權條款以「現狀」提供，不附帶任何擔保。用在實際的機器人上之前，請自行評估並測試安全性。

# Hour 3：感測與資料流 — Camera、Video Pipeline 與 AI 的關係
（課程時間：60 分鐘）

---

## 一、本小時課程目標（Learning Objectives）

完成本小時課程後，學生應能：

- 理解 AIoT 系統中「影像資料」的完整生命週期
- 看懂 Camera → Video Pipeline → AI → UI 的資料流
- 能指出 **每一段資料流對應的原始碼檔案**
- 理解哪些檔案是「手寫」、哪些是「自動生成」
- 了解 ONNX 模型在系統中的角色，以及其生成方式

---

## 二、為什麼「資料流」是 AIoT 的核心？

在 AIoT 系統中：

- AI 不是主角，**資料流才是**
- Camera、AI、UI、Storage 都只是資料流上的節點

如果資料流設計錯誤，會導致：

- AI 很慢
- UI 卡頓
- 系統不穩定

因此本小時只專注一件事：  
**影像資料從哪來？怎麼走？走到哪？**

---

## 三、整體影像資料流總覽（高層）

```
Camera Sensor
   ↓
ISP / Driver
   ↓
Frame Buffer
   ↓
app_video_stream
   ↓
┌───────────────┬────────────────┐
│               │                │
▼               ▼                ▼
AI Detect     UI Display       Storage
```

> 重點：**只有一份影像資料，多個消費者（AI / UI / Storage）**

---

## 四、Camera 與底層影像來源（概念層）

### 4.1 Camera 是什麼？

在本專案中，Camera 本身：

- 不是直接被 UI 或 AI 操作
- 而是被包在 Video Pipeline 裡

Camera 相關底層來源通常來自：

- BSP（Board Support Package）
- Camera Driver（由 Espressif 提供）

> 本課程不深入 Camera driver 細節，  
> **重點放在「應用層如何正確使用影像資料」**。

---

## 五、Video Pipeline 核心模組：app_video_stream

### 5.1 檔案位置與角色

**檔案位置：**
- `app/Video/app_video_stream.c`
- `app/Video/app_video_stream.h`

**角色定位：**
- 影像資料的「中樞」
- 統一管理影像流向

> 所有影像資料，必須先經過這個模組

---

### 5.2 為什麼不能讓 AI / UI 各自抓 Camera？

錯誤設計（不要這樣）：

```
Camera → AI
Camera → UI
Camera → Storage
```

正確設計（本專案）：

```
Camera → app_video_stream → 多個模組
```

**好處：**
- 避免重複讀取
- 避免資源衝突
- 容易控制效能

---

### 5.3 Video Stream 初始化（程式碼導讀）

來源檔案：`app_video_stream.c`

```c
esp_err_t app_video_stream_init(i2c_master_bus_handle_t i2c_handle);
```

**說明：**
- 初始化 Camera pipeline
- 建立 frame buffer
- 準備給 AI 與 UI 使用

這個函式在 `app_main()` 最後被呼叫，代表：

> **所有服務就緒後，才開始流影像**

---

## 六、影像資料如何送進 AI？

### 6.1 AI 模組入口：app_ai_detect

**檔案位置：**
- `app/AI/app_ai_detect.c`
- `app/AI/app_ai_detect.h`

**角色：**
- 負責把 frame 轉成 AI 可用格式
- 呼叫 COCO / Face / Pedestrian 模型

---

### 6.2 AI 使用的影像資料格式

AI 並不直接吃 Camera raw data，而是：

```c
dl::image::img_t img;
img.data   = frame_buffer;
img.width  = WIDTH;
img.height = HEIGHT;
img.pix_type = PIX_TYPE;
```

> 這個結構是 **esp-dl 定義的標準影像格式**

---

### 6.3 為什麼要 Preprocess？

Preprocess 會做：

- Resize（640 → 320）
- Normalize（0–255 → 0–1）
- Color format 調整

在本專案中，由 esp-dl 的 `ImagePreprocessor` 處理。

---

## 七、COCO AI 與模型檔案的來源

### 7.1 COCO Detect 模組位置

**檔案：**
- `components/coco_detect/coco_detect.cpp`
- `components/coco_detect/coco_detect.hpp`

**角色：**
- 封裝 YOLO11n 模型
- 提供 `run(img)` API 給 app 使用

---

### 7.2 模型檔案（espdl）是什麼？

系統實際使用的模型檔案，例如：

- `coco_detect_yolo11n_s8_v1.espdl`

這些檔案 **不是手寫的**，而是自動生成。

---

## 八、ONNX 模型的角色與生成方式

### 8.1 為什麼需要 ONNX？

ONNX 是：

- 模型交換格式
- 用於「訓練框架 → 嵌入式部署」之間

ONNX **不能直接在 MCU 上跑**。

---

### 8.2 本專案的 ONNX 檔案

**檔案：**
- `yolo11n.onnx`
- `yolo11n_320.onnx`

差異在於輸入解析度（640 vs 320）。

---

### 8.3 ONNX 生成工具

**工具：**
- PyTorch
- YOLOv11
- export_onnx.py（手寫腳本）

**檔案：**
- `export_onnx.py`

---

### 8.4 ONNX 生成指令（範例）

```bash
python export_onnx.py   --weights yolo11n.pt   --imgsz 640   --output yolo11n.onnx
```

或

```bash
python export_onnx.py   --weights yolo11n.pt   --imgsz 320   --output yolo11n_320.onnx
```

---

## 九、ONNX → espdl 的轉換（概念說明）

### 9.1 為什麼需要 espdl？

- ONNX 太大
- Float32
- 不適合 MCU

espdl 會：

- 量化（INT8）
- Layer fusion
- 記憶體佈局最佳化

---

### 9.2 espdl 生成工具（概念）

- Espressif esp-dl toolchain
- pack_espdl_models.py

這一步通常在 build 階段完成。

---

## 十、資料流回到 UI 與 Storage

### 10.1 AI 結果怎麼用？

AI 輸出：

- class
- confidence
- bounding box

這些結果會被：

- UI 疊圖顯示
- Storage 決定是否存檔
- Control 決定行為

---

## 十一、課堂練習（10 分鐘）

請學生回答：

1. 為什麼 Video Stream 是系統中樞？
2. 如果 AI 跑太慢，可能是哪一段資料流出問題？
3. 為什麼 ONNX 不直接拿來跑？

---

## 十二、本小時重點整理

- 資料流是 AIoT 的核心
- Camera → Video Stream → AI / UI / Storage
- AI 只是資料流中的一段
- ONNX 是中繼格式，espdl 才是部署格式

---

## 十三、Next Hour 預告

**Hour 4：Edge AI 實戰 — COCO / YOLO / esp-dl 與效能分析**

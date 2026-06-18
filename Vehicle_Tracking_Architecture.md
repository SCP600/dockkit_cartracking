# 車輛追蹤與跟拍系統架構 (DockKit + Edge AI)

這份文件詳細梳理了如何透過 iOS APP 結合邊緣運算 (Edge AI) 與 Apple DockKit，打造自動車輛追蹤與跟拍的系統架構。

> [!TIP]
> **如何匯出為 PDF：**
> 您可以直接在 VS Code、Typora 或瀏覽器中打開此 Markdown 文件，右鍵選擇「列印」並儲存為 PDF，即可獲得排版精美的 PDF 檔案。

---

## 1. 系統整體硬體架構

整個系統主要由兩個實體硬體組成，無需依賴外部網路伺服器即可運作。

```mermaid
graph LR
    A[拍攝目標: 車輛] -.-> |實體光學影像| B((iPhone 相機鏡頭))
    B --> C[iPhone 內部運算 (iOS APP)]
    C --> |藍牙/NFC (DockKit Protocol)| D[電動跟拍雲台/底座]
    D -.-> |物理馬達轉動| B
```

---

## 2. iOS APP 內部軟體模組架構

您的 iOS APP 必須負責串接「相機」、「AI 模型」與「硬體雲台」三大核心。

```mermaid
classDiagram
    class iOS_APP {
        +AVCaptureSession: 影像擷取
        +Vision Framework: 影像處理與推論
        +Core ML: 車輛辨識模型
        +DockKit: 雲台硬體控制
    }

    class 相機模組 {
        -擷取 1080p/4K 影像
        -輸出每秒 30 幀的 CMSampleBuffer
    }

    class AI辨識模組 {
        -神經網路引擎 (NPU) 加速
        -輸出車輛的 Bounding Box
    }

    class 雲台控制模組 {
        -關閉系統預設追蹤
        -打包 Observation 觀察物件
        -打包 CameraInfo 相機資訊
        -發送 Track() 指令
    }

    iOS_APP *-- 相機模組
    iOS_APP *-- AI辨識模組
    iOS_APP *-- 雲台控制模組
```

---

## 3. 邊緣運算 (Edge AI) 處理流程

在「邊緣運算」架構下，影片資料不會上傳至雲端，這保證了極低的延遲與高度隱私，是即時跟拍的關鍵。

```mermaid
sequenceDiagram
    participant 相機 as iPhone 相機 (AVFoundation)
    participant Vision as 影像處理 (Vision)
    participant NPU as AI 加速晶片 (Core ML)
    participant Dock as 雲台控制器 (DockKit)
    participant 硬體 as 實體雲台馬達

    loop 每秒執行 30 次 (30 FPS)
        相機->>Vision: 1. 輸出當前影像幀 (CMSampleBuffer)
        Vision->>NPU: 2. 裁切/縮放後，交給 NPU 進行推論
        Note over NPU: 執行自訂的車輛辨識模型 (.mlpackage)
        NPU-->>Vision: 3. 回傳辨識結果 (包含信心度與座標)
        Vision-->>Dock: 4. 提取最大車輛的 Bounding Box (0.0~1.0)
        Dock->>Dock: 5. 封裝為 DockAccessory.Observation
        Dock->>硬體: 6. 呼叫 .track() 傳送追蹤向量與相機參數
        硬體-->>相機: 7. 馬達即時轉動，確保車輛在畫面正中央
    end
```

---

## 4. 核心開發實作清單

若要完成這個專案，您的工程師團隊需要完成以下任務：

### A. 模型準備與轉換
- [ ] 使用 `coremltools` 將現有的車輛追蹤模型 (如 YOLOv8 等) 轉換為蘋果的 Core ML 格式 (`.mlpackage`)。
- [ ] 測試模型在 iOS 上的執行效能 (建議能在 iPhone 上達到 > 30 FPS)。

### B. iOS 介面與相機開發
- [ ] 在 `Info.plist` 中加入相機使用權限宣告 (`NSCameraUsageDescription`)。
- [ ] 使用 `AVFoundation` 開啟相機並綁定 `AVCaptureVideoDataOutput` 獲取影像串流。

### C. 整合 AI 與推論
- [ ] 將 Core ML 模型匯入 Xcode。
- [ ] 使用 `VNCoreMLRequest` 結合相機的影像流，即時獲得車輛的 `VNRecognizedObjectObservation` (邊界框資料)。

### D. 串接 DockKit
- [ ] 確保具有 Apple 開發者帳號，並啟用 DockKit 權限。
- [ ] 透過 `DockAccessoryManager` 監聽與連接雲台設備。
- [ ] 在連線後，呼叫 `setSystemTrackingEnabled(false)` 接管控制權。
- [ ] 在每一幀拿到 AI 推論結果後，建構 `Observation` 與 `CameraInformation`，並頻繁呼叫 `accessory.track(...)` 來驅動馬達。

---

> [!IMPORTANT]  
> **系統效能考量**：
> 整個架構的瓶頸通常在於「AI 模型的運算速度」。模型如果太大，會導致處理時間大於 33 毫秒 (即低於 30 FPS)，這會造成雲台轉動時出現卡頓。因此，在邊緣運算中，**模型的輕量化與 NPU 最佳化**是最重要的課題。

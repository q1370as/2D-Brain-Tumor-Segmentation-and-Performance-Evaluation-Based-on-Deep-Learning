# 2D Brain Tumor Segmentation and Performance Evaluation Based on Deep Learning

## 一、專案介紹（Project Overview）

本專案以深度學習技術進行腦部 MRI 影像腫瘤分割，使用 BraTS2020 資料集，透過不同模型架構比較其分割效能，並進行模型評估、門檻值最佳化及錯誤分析。

本研究主要使用 FLAIR 與 T1ce 兩種 MRI 影像模態，建立單模態及雙模態模型，分析不同輸入影像與模型架構對腦腫瘤分割結果的影響。

## 二、研究目的（Objectives）

1. 建立腦部 MRI 影像前處理與資料載入流程。
2. 實作不同深度學習模型進行腦腫瘤分割。
3. 比較單模態與雙模態 MRI 影像的模型表現。
4. 使用 Dice、IoU、Precision、Recall 評估模型效能。
5. 進行 Threshold Tuning，尋找較適合的預測門檻值。
6. 透過收斂曲線、錯誤案例及遮蔽敏感度分析模型表現。

## 三、使用資料集（Dataset）

**BraTS2020 - Brain Tumor Segmentation Dataset**

本專案使用 BraTS2020 腦部 MRI 影像資料集，主要使用以下兩種影像模態：

- FLAIR：Fluid Attenuated Inversion Recovery
- T1ce：T1-weighted Contrast Enhanced

資料集包含 MRI 影像及對應的腫瘤標註資料。

資料來源：

[Kaggle - BraTS2020 Dataset](https://www.kaggle.com/datasets/awsaf49/brats20-dataset-training-validation)

注意：本 Repository 不包含原始醫療影像資料，使用者需自行取得資料集並完成設定。

## 四、使用模型（Models）

本專案實作以下五種模型進行比較：

| 模型 | 輸入影像 |
|---|---|
| SimpleBaselineNet | FLAIR + T1ce |
| U-Net | FLAIR + T1ce |
| U-Net | FLAIR |
| U-Net | T1ce |
| DualModalCNN | FLAIR + T1ce |

透過不同模型架構及輸入模態的比較，分析各模型在腦腫瘤影像分割任務上的表現。

## 五、資料前處理與實驗流程（Methodology）

1. 資料下載與載入。
2. MRI 影像正規化（Z-score Normalization）。
3. 影像尺寸調整至 128 × 128。
4. 以病患為單位進行資料切分：
   - Training Set：70%
   - Validation Set：15%
   - Testing Set：15%
5. 建立模型並進行訓練。
6. 使用 BCE + Dice Loss 作為複合損失函數。
7. 進行模型效能比較及 Threshold Tuning。
8. 執行錯誤分析與模型可解釋性分析。
9. 整合 Gradio 互動式展示系統。

## 六、模型評估指標（Evaluation Metrics）

本專案使用以下指標評估模型效能：

- **Dice Score**：衡量預測分割區域與真實標註區域的重疊程度。
- **IoU (Intersection over Union)**：衡量預測區域與真實區域的交集比例。
- **Precision**：衡量模型預測為腫瘤的區域中，正確預測的比例。
- **Recall**：衡量實際腫瘤區域中，被模型成功辨識的比例。

## 七、額外分析功能（Additional Analysis）

本專案除了模型訓練與效能比較外，也包含：

- 模型收斂曲線分析（Convergence Curves）。
- Threshold Tuning（預測門檻最佳化）。
- 測試集獨立評估。
- 混淆矩陣分析（Confusion Matrix）。
- 最差分割案例分析（Worst-case Analysis）。
- 遮蔽敏感度分析（Occlusion Sensitivity）。
- Gradio 互動式腦腫瘤分割展示。

## 八、專案檔案（Project Structure）

```text
2D-Brain-Tumor-Segmentation-and-Performance-Evaluation-Based-on-Deep-Learning/
│
├── 115_1醫療影像V7.ipynb
│   └── 完整模型訓練、評估及互動展示程式
│
├── README.md
│   └── 專案說明文件
│
└── .gitignore
    └── Git 忽略檔案設定
```

## 九、使用工具與套件（Technology Stack）

- Python
- PyTorch
- MONAI
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- NiBabel
- Gradio
- Kaggle API

## 十、執行方式（How to Run）

建議使用 Google Colab 執行本專案。

1. 下載或 Clone 本 Repository。
2. 開啟 `115_1醫療影像V7.ipynb`。
3. 準備 BraTS2020 資料集。
4. 設定 Kaggle API Token，或依 Notebook 提示輸入 Token。
5. 確認執行環境及必要套件。
6. 依照 Notebook Cell 順序執行。
7. 完成模型訓練、效能評估及互動式展示。

注意：模型權重需透過訓練程序產生，若尚未完成訓練，請先執行對應的模型訓練區塊。

## 十一、研究聲明（Disclaimer）

本專案為學術研究及深度學習實驗用途，旨在探討不同模型於腦部 MRI 影像分割任務上的效能。

模型輸出僅供研究與技術展示，不應作為醫療診斷或臨床決策的唯一依據。

原始資料集的使用應遵循其官方授權與相關規範。

# 有做肌力訓練的跑者跑得比較快嗎？

## About Me（關於我）

大家好！我是一名對資料分析與跑步充滿興趣的大一學生。在這次的第一份 Python 資料故事期末專題中，我希望結合自己對運動訓練的好奇心與基礎程式設計，看看真實的馬拉松數據能告訴我們什麼。

## My Question（我的問題）

有在日常訓練中加入肌力訓練（或交叉訓練）的跑者，馬拉松的完賽時間會比沒有做的跑者更快嗎？

## My Dataset（我的資料集）

* **資料來源：** Kaggle - *Marathon time Predictions* (`MarathonData.csv`)

  * 網址：https://www.kaggle.com/datasets/girardi69/marathon-time-predictions

* **資料內容：** 這是一份小型的馬拉松跑者紀錄資料集，包含每位跑者的每週跑量（`km4week`）、賽前 4 週平均速度（`sp4week`）、交叉訓練紀錄（`CrossTraining`）以及馬拉松完賽時間（`MarathonTime`）。

## Python Tools（使用的 Python 工具）

* **Google Colab**：用來撰寫並執行 Python 程式碼

* **pandas**：用來讀取 CSV 檔案、清理缺失值、過濾異常值並計算分組平均值

* **matplotlib**：用來繪製長條圖與散佈圖

## Results（分析結果）

![Average Marathon Time by Cross Training](images/figure1.png)
![Speed vs. Marathon Time (Outliers Removed)](images/figure2.png)

**結果解讀：** 在這份資料集中，有紀錄交叉訓練的跑者，其平均馬拉松完賽時間並沒有比未紀錄的跑者更短。此外，在移除 `sp4week` 超過 10,000 的極端異常值後，散佈圖顯示賽前 4 週平均速度與完賽時間呈現明顯的負相關（速度越快、完賽時間越短），而兩組跑者的分布高度重疊。由於 `CrossTraining` 欄位並不嚴格限定於肌力／重訓，且缺失值（`NaN`）也可能是未紀錄而非完全沒做訓練，因此這個結果呈現的是分組比較，並不能直接證明「只靠肌力訓練」就能讓跑者跑得更快。

## Project Demo
* 展示影片（因檔案較大未直接放進儲存庫）：[點此觀看 project_demo.mp4](https://drive.google.com/file/d/10o31ZmoEmnFlcW8aYAu9yAw1Hlg7wHnh/view?usp=sharing&t=5.783)

## Code I Can Explain（我能解釋的程式碼）

1. **讀取資料集：**

```python
df = pd.read_csv('MarathonData.csv')
```

這行程式碼會讀取 CSV 檔案，並將表格資料存成一個名為 `df` 的 pandas DataFrame，方便我用 Python 進行檢視與分析。

2. **分組並計算平均值：**

```python
summary = clean_df.groupby('CrossTraining_Group')[['MarathonTime', 'sp4week']].mean()
```

這行程式碼會將跑者分成「Cross Training（有交叉訓練）」與「No Cross Training（無交叉訓練）」兩組，並分別計算兩組的平均馬拉松完賽時間與平均速度。

3. **過濾極端異常值：**

```python
clean_speed = clean_df[clean_df['sp4week'] < 50]
```

這行程式碼會篩選並保留平均速度合理的資料，移除 `sp4week` 超過 10,000 的極端異常值，讓散佈圖能清楚呈現真實的速度分布範圍。

## How I Used GenAI（我如何使用生成式 AI）

我在這次專題中使用 AI 助手來協助我尋找合適的 Kaggle 資料集、排解 `CrossTraining` 欄位的資料清理問題、發現並過濾 `sp4week` 的極端異常值，以及用 Markdown 格式整理 `README.md`。透過這個過程，我學到了在對數據下結論之前，先透過視覺化圖表檢查異常值的重要性。

## What I Learned（我的學習與反思）

透過這次的期末專題，我學會如何將一個簡單的生活／運動問題轉化為完整的資料分析流程，在 Google Colab 中使用 Python 進行探索。我實際練習了用 `pandas` 清理資料與計算平均值、用 `matplotlib` 繪製圖表，並使用 Markdown 在 GitHub 上呈現一份結構清楚的專案主頁。

## Notebook（程式筆記本）

* [View My Colab/Jupyter Notebook](notebook/project.ipynb)

## Project Demo Video（專案展示影片）

* [Watch My Project Demonstration Video](video/project_demo.mp4)

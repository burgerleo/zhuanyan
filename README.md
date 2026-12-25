# 轉眼

把孩子的照片做成成長影片的 iPhone App。

挑同一個人的照片，App 把每張照片的雙眼對齊在同一個位置，再一張一張快速切換，看著他從嬰兒一路長大。

這個 repo 放的是 App 的**支援頁**與**隱私權政策**。App 本身的原始碼沒有公開。

- 支援頁：https://burgerleo.github.io/zhuanyan/
- 隱私權政策：https://burgerleo.github.io/zhuanyan/privacy.html

## 功能

- 從相簿自動找出同一個人的照片，合照與太相近的照片會先篩掉
- 雙眼自動對齊，臉固定在畫面同一個位置
- 可調整播放速度，可加上年齡標示
- 輸出直式影片（最高 1080×1920），存回相簿

## 隱私

- 所有處理都在手機上完成，照片不會上傳
- 不需要帳號，沒有廣告，沒有追蹤
- App 內沒有任何連網的程式

## 技術

| 項目 | 內容 |
|---|---|
| 平台 | iPhone，iOS 17 以上 |
| 語言 | Swift |
| 介面 | SwiftUI |
| 臉部偵測與眼睛定位 | Apple Vision |
| 認人 | SFace 模型，以 Core ML 在裝置上執行 |
| 影片輸出 | AVFoundation、Core Image |
| 相簿 | PhotoKit |
| 購買 | StoreKit 2（一次付費解鎖，沒有訂閱） |
| 第三方套件 | 無 |

## 授權與致謝

- 臉部辨識模型 [SFace](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface)（OpenCV Zoo），Apache License 2.0

## 聯絡

請從[支援頁](https://burgerleo.github.io/zhuanyan/)的聯絡表單找我們。

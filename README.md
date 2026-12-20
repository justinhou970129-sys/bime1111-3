FoodPanda Kiosk（期末專題）

延續作業的 FoodPanda 訂餐軟體。HW5 只能「瀏覽餐廳」，期末加上「選完餐廳之後」：看菜單、用點餐碼點餐、購物車、優惠券、結帳叫號、手機 QR 菜單、訂單 CSV 持久化、銷售與尖峰時段分析、常點回購以及商家後台管理。

課程限制：只能用 C++ 標準函式庫（gtest 只能在測試裡用），不能呼叫作業系統 API、不能執行外部程式、不能連網。違反就是零分，所以每次交件前都要跑 make check。

建置與執行

在專案資料夾執行（程式會讀 data/restaurants.csv、data/menus/ 與 data/coupons.csv）：

make            # 用 g++ 建置，產生 ./main
./main          # 開始（預設自動讀取與寫入 data/orders.csv 與 data/draft_cart.csv）
./main --demo-data  # 產生 10 筆涵蓋 5 大餐期的範例訂單並啟動（方便 Demo 展示 stats / fav）
./main --no-persist # 關閉 CSV 讀寫（純記憶體模式）
make check      # 檢查有沒有違反課程規範
make test       # 建置並執行 gtest 單元測試（需要先安裝 gtest，目前 114/114 通過）
make CXX=clang++ BUILD=build-clang   # 換 clang++ 建置


也可以用 CMake（3.16 以上）：

cmake -S . -B build
cmake --build build
./build/main


WSL Ubuntu 要安裝 CMake 和 gtest：sudo apt install cmake libgtest-dev。

Windows 使用者請先在 PowerShell 或 cmd 執行 chcp 65001，再執行 ./main.exe，讓中文與框線以 UTF-8 正確顯示。--no-color 關閉 ANSI 色彩，--no-clear 關閉清畫面。若用管線擷取純文字輸出，請同時使用這兩個選項。建議終端機寬度至少 80 欄；手機菜單的 QR 碼頁面最高約 45 行，請把視窗拉到至少 45 行高，否則 QR 碼上半部會被捲走而無法掃描。指令不分大小寫（例如 QR、PAY），只有 # 後面的備註會保留原本的大小寫。

操作方式

所有輸入都是「打一行字再按 Enter」，因為不能用作業系統 API 讀取單一按鍵。

餐廳頁

輸入餐廳編號（例如 107 或 open 107）開啟菜單。用 n 和 p 翻頁。

fee 30 設定最高外送費，rating 4.5 設定最低星等，clear 清除篩選條件。

星等可輸入 0 至 5，四捨五入至小數點後一位。原本大於 5 的整數寫法仍可用，例如 rating 45 等於 4.5 顆星。

用 sort id、sort fee 或 sort rating 排序。

show 8 將每頁顯示數量設為 8（可設 1 至 8），餐廳、菜單和訂單歷史頁都會套用此設定。

resume 恢復上次未結帳的草稿購物車（若期間有品項被後台設為售完，會自動跳過並提示）。

history 開啟訂單歷史；last 直接將最近一筆訂單裝進購物車；fav 開啟 Top 5 常點最愛清單。

stats（或 stats 107）開啟銷售統計與 5 大餐期尖峰熱度長條圖。

admin 開啟商家後台管理模式（預設 PIN：1234）。

菜單頁

點餐碼：A1x2 B1 #no cilantro, extra soup C2*3

代碼是字母加數字，大小寫都可以；x 或 * 後面接數量 1–99；

# 後面是前一道菜的備註，一直到下一個代碼為止。

coupons 查看可用優惠券（定義於 data/coupons.csv，內建 PANDA50、SAVE10、FREESHIP、NTU20）。

coupon PANDA50 套用折扣碼（支援滿額折現、打折與免運）；coupon clear 移除已套用的優惠券。

u 復原上一筆，n 和 p 翻菜單頁，b 回餐廳列表。

reset cart 一次清空整個購物車，留在原頁，可以重新點餐。菜單頁和轉盤頁都能使用，清空前的品項無法用 u 恢復。

qr 顯示手機菜單的 QR 碼，掃描後可離線閱讀菜單。按 Enter 或輸入 b 回菜單，購物車會保留。使用 --no-color 時請在深色背景上顯示 QR 碼。

combo 300 for 2 依預算替一群人各配一份餐（套餐推薦，for 2 可省略、最多 6 人）：每人每個分類最多一道、不選售完的，優先讓每個人都湊齊最多分類，再挑「原價總值」最高的組合，最後才比誰比較便宜。餐廳有套餐優惠時（data/deals/<餐廳編號>.csv，例如 107 的 S1 滷肉飯套餐 = A1+B1+C2 只要 $70，原價 $80），推薦會自動判斷用套餐還是單點比較划算，並顯示省了多少。可加 veg（只要素食）或 mild（不要辣），例如 combo 300 for 2 veg mild。推薦後照顯示的代碼輸入即可加入購物車，套餐也像一般餐點一樣用代碼點（如 S1x2）。

lang en 切換菜單語言（zh、en、ja、ko、de、es、th、vi、id），購物車會保留；也可以用 ./main --lang en 啟動。翻譯在 data/menus_i18n/，沒有翻譯的菜維持原名。

pay 結帳後會將訂單寫入 data/orders.csv、清除草稿購物車，並顯示商品明細、外送費、優惠券折抵與實付金額。收據上也會顯示取餐號碼（訂單編號）、前面還有幾單與預估等待時間（每單基本 5 分鐘、每份餐點加 2 分鐘）。

餐點轉盤

在餐廳頁輸入 spin 開啟轉盤。轉盤會從所有餐廳中挑選未售完的餐點。

budget 100 只保留價格不超過 100 元的餐點；veg 只保留菜單標記 veg 的餐點；all 清除條件。

輸入 start 會更新 3×3 九宮格並停在抽中的餐點；輸入代碼與數量（如 A1x2）加入購物車，輸入 pay 結帳；b 回餐廳頁。

訂單歷史、常點回購與銷售分析

history：輸入訂單編號（例如 101A01）查看明細；在明細頁輸入 reorder（或在首頁輸入 reorder 101A01）即可將歷史訂單重新裝入購物車。

grand total：在歷史頁查看含外送費的消費總額與各分類佔比。

fav：顯示依歷史銷量排序的 Top 5 常點餐點，輸入 1～5 立即跳轉該餐廳並加入購物車，或輸入 last 重複上一筆訂單。

stats / stats ID：顯示總單數、總銷量、總營收、平均客單價、優惠券使用與總折抵、熱銷品項長條圖、餐廳營收排行，以及 5 大餐期（早／午／下午茶／晚／宵夜）尖峰熱度圖；輸入 all 顯示全部餐廳、輸入 export 匯出排行至 data/sales_report.csv。

商家後台管理（admin）

在餐廳頁輸入 admin，輸入預設 PIN 碼 1234 解鎖。

輸入 open 101（或餐廳 ID）選擇店家後：

price A1 60 修改餐點價格

soldout B1 切換售完／可供應狀態

修改會以原子性寫檔（.tmp + rename）直接存回 data/menus/<ID>.csv

輸入 lock 上鎖並返回餐廳頁。

店主亦可直接在餐廳頁用 update 102 25 49 更新外送費與星等（星等用 0 至 50 的整數）。

輸入 help 或 ? 可查看完整指令。用 q 離開（若購物車仍有餐點會自動存為草稿）。

程式結構

include/                    lib/Core/
  DeliveryApp.h               DeliveryApp.cpp          App：各頁面管理、結帳與儲存整合
  Kiosk.h                     Kiosk.cpp                指令迴圈
  Restaurant/                 Restaurant/              HW4/HW5：篩選、排序、更新
  Panel/                      Panel/                   HW5：Composite 畫面元件
    Component/ Restaurant/      Component/ Restaurant/
    Menu/                       Menu/                  菜單、購物車、優惠券與收據
    History/                    History/               訂單歷史與分類消費統計
    Stats/                      Stats/                 銷售排行與尖峰時段長條圖
    Admin/                      Admin/                 商家後台管理頁面
    Favorites/                  Favorites/             常點最愛與一鍵回購頁面
  Menu/                       Menu/                    菜單資料、CSV 讀寫、套餐與多語言
  Order/                      Order/                   購物車、點餐碼、廚房叫號、優惠券、CSV 持久化與分析
  Qr/                         Qr/                      QR 編碼與終端機繪製
  Util/                       Util/                    中文字寬、CSV 工具
tools/cli/main.cpp          程式進入點（支援 --demo-data / --no-persist / --lang 等參數）
tools/check_rules.sh        課程規範檢查（make check）
data/                       餐廳、菜單、套餐、多語言翻譯、優惠券與執行期 CSV
tests/                      gtest 單元測試（27 suites / 114 tests）


和 HW5 相比的改動

延續 HW5 的 Composite 結構，以 80 欄 Unicode 框線和 ANSI 色彩呈現。畫面用終端機欄寬對齊中英文。

RestaurantData 加了 findById()，可由餐廳編號開啟菜單。

標頭檔的 #pragma once 改成標準的 include guard，避免被當成編譯器擴充功能。

完成所有原定規劃功能（訂單日誌 CSV 持久化與草稿恢復、多語言菜單、套餐推薦、廚房叫號、優惠券折扣、尖峰時段熱度圖、常點回購、商家後台管理）。
# 外部資料索引（新·成吉思汗4 公開資料）

> 給 claude.ai 一般聊天視窗用：使用者要查**人物**或**地圖**資料時，照下表用網頁讀取打開對應網址再回答，不要憑記憶。
> 能力值判斷一律看潛力欄（統潛、武潛、智潛、政潛、文潛，D640）。

## 人物（1189 劇本人物總表 v3，依國家拆檔）
查人時：先開「姓名索引」找到該人所在檔案，再開那個檔案。知道國家就直接開該國檔。

| 檔案 | 內容 | 網址 |
|---|---|---|
| 人物_依血緣.csv | 國家欄＝依血緣 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E4%BE%9D%E8%A1%80%E7%B7%A3.csv |
| 人物_克烈.csv | 國家欄＝克烈 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E5%85%8B%E7%83%88.csv |
| 人物_在野.csv | 國家欄＝在野 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E5%9C%A8%E9%87%8E.csv |
| 人物_塔塔兒.csv | 國家欄＝塔塔兒 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E5%A1%94%E5%A1%94%E5%85%92.csv |
| 人物_宋.csv | 國家欄＝宋 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E5%AE%8B.csv |
| 人物_日本擴張版.csv | 日本擴張版名冊 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E6%97%A5%E6%9C%AC%E6%93%B4%E5%BC%B5%E7%89%88.csv |
| 人物_札答剌.csv | 國家欄＝札答剌 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E6%9C%AD%E7%AD%94%E5%89%8C.csv |
| 人物_汪古.csv | 國家欄＝汪古 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E6%B1%AA%E5%8F%A4.csv |
| 人物_草原西域擴張版.csv | 國家欄＝草原西域擴張版 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E8%8D%89%E5%8E%9F%E8%A5%BF%E5%9F%9F%E6%93%B4%E5%BC%B5%E7%89%88.csv |
| 人物_蔑兒乞.csv | 國家欄＝蔑兒乞 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E8%94%91%E5%85%92%E4%B9%9E.csv |
| 人物_西夏.csv | 國家欄＝西夏 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E8%A5%BF%E5%A4%8F.csv |
| 人物_金.csv | 國家欄＝金 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E9%87%91.csv |
| 人物_鐵木真.csv | 國家欄＝鐵木真 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E9%90%B5%E6%9C%A8%E7%9C%9F.csv |
| 人物_高麗擴張版.csv | 高麗擴張版名冊 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E4%BA%BA%E7%89%A9_%E9%AB%98%E9%BA%97%E6%93%B4%E5%BC%B5%E7%89%88.csv |
| 姓名索引.csv | 依姓名查所在檔案 | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/people/%E5%A7%93%E5%90%8D%E7%B4%A2%E5%BC%95.csv |

## 地圖（36 公里全圖＝大地圖正本；測試版東亞九國 v1.8、日本、高麗）

- **大地圖正本＝`36/world_36.json`**（D2943，2026-11-24 起；36 公里四角格 13,927 格，JSON：cells 地形、lat／lon 真實經緯度、attr 屬性、rivers／ridges／canyons／jiehao 邊資料、cities／city_area 城、passes 關口、ports 港、fords 渡口、`格寬`與`z` 放大區實際格寬）；說明見 `36/README.md`。`測試版_東亞九國_v1.8.csv` 等六角版是舊制、只供對照。

- **正式測試版地圖＝`測試版_東亞九國_v1.8.csv`**（2026-10-27 下午起唯一正式版；v1.7＋東北外緣（黑龍江下游、濱海，K3c）＋西域外緣（沙州以西：高昌、北庭、伊州、羅布泊，D962）；矩形欄 147–231、列 30–134；格號＝世界母圖全域格號 (世界欄, 世界列)）。
- 外緣格是荒野、外族地（高昌回鶻，不是可玩國），人口見 `格人口_東北外緣_v1.8.csv`、`格人口_西域外緣_v1.8.csv`（未編戶，推估 ⚠）；已併入 `格人口_測試版.csv`。
- 近海海格的「水深」自 v1.8 起用近岸帶判定（離岸 ≤ 20 公里的海點水深中位數，ETOPO5；D966）；船級：輕舟、江船只走近海淺海，海船以上照水深。
- `測試版_東亞九國_v1.7.csv` 是 v1.8 的底圖（日本、高麗在這裡改，再由併圖程式產生 v1.8）；其餘 `測試版_東亞六國／七國／八國_*.csv`、`v1.7輪廓*` 是舊版或草案，只供對照；舊測試版格號 (col,row) ＝ 全域格號 −(153, 48)，對照表 `world/格號對照_測試版v1.6_母圖.csv`。
- `格人口_測試版.csv` 是全域格號（世界欄,世界列），含日本、高麗、東北外緣、西域外緣；`格人口_日本_v1.7.csv` 等是各區原始檔（同為全域格號）。

| 檔案 | 網址 |
|---|---|
| 地圖守恆基準_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9C%B0%E5%9C%96%E5%AE%88%E6%81%86%E5%9F%BA%E6%BA%96_v1.tsv |
| 地格外掛必讀欄_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9C%B0%E6%A0%BC%E5%A4%96%E6%8E%9B%E5%BF%85%E8%AE%80%E6%AC%84_v1.tsv |
| 擴張版_日本放大區_v1地形草案.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%93%B4%E5%BC%B5%E7%89%88_%E6%97%A5%E6%9C%AC%E6%94%BE%E5%A4%A7%E5%8D%80_v1%E5%9C%B0%E5%BD%A2%E8%8D%89%E6%A1%88.csv |
| 普查_物產格總表_2026-10-24.md | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%99%AE%E6%9F%A5_%E7%89%A9%E7%94%A2%E6%A0%BC%E7%B8%BD%E8%A1%A8_2026-10-24.md |
| 格人口_日本_v1.7.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%A0%BC%E4%BA%BA%E5%8F%A3_%E6%97%A5%E6%9C%AC_v1.7.csv |
| 格人口_東北外緣_v1.8.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%A0%BC%E4%BA%BA%E5%8F%A3_%E6%9D%B1%E5%8C%97%E5%A4%96%E7%B7%A3_v1.8.csv |
| 格人口_測試版.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%A0%BC%E4%BA%BA%E5%8F%A3_%E6%B8%AC%E8%A9%A6%E7%89%88.csv |
| 格人口_西域外緣_v1.8.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%A0%BC%E4%BA%BA%E5%8F%A3_%E8%A5%BF%E5%9F%9F%E5%A4%96%E7%B7%A3_v1.8.csv |
| 格人口_高麗_v1.7.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%A0%BC%E4%BA%BA%E5%8F%A3_%E9%AB%98%E9%BA%97_v1.7.csv |
| 河流屬性表.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B2%B3%E6%B5%81%E5%B1%AC%E6%80%A7%E8%A1%A8.csv |
| 河流流向_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B2%B3%E6%B5%81%E6%B5%81%E5%90%91_v1.tsv |
| 測試版_東亞七國_草案.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E4%B8%83%E5%9C%8B_%E8%8D%89%E6%A1%88.csv |
| 測試版_東亞九國_v1.7.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E4%B9%9D%E5%9C%8B_v1.7.csv |
| 測試版_東亞九國_v1.7輪廓草案.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E4%B9%9D%E5%9C%8B_v1.7%E8%BC%AA%E5%BB%93%E8%8D%89%E6%A1%88.csv |
| 測試版_東亞九國_v1.8.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E4%B9%9D%E5%9C%8B_v1.8.csv |
| 測試版_東亞八國_v1.4河流草案.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E5%85%AB%E5%9C%8B_v1.4%E6%B2%B3%E6%B5%81%E8%8D%89%E6%A1%88.csv |
| 測試版_東亞八國_v1.5地形草案.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E5%85%AB%E5%9C%8B_v1.5%E5%9C%B0%E5%BD%A2%E8%8D%89%E6%A1%88.csv |
| 測試版_東亞八國_v1.6關口草案.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E5%85%AB%E5%9C%8B_v1.6%E9%97%9C%E5%8F%A3%E8%8D%89%E6%A1%88.csv |
| 測試版_東亞八國_草案.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E5%85%AB%E5%9C%8B_%E8%8D%89%E6%A1%88.csv |
| 測試版_東亞六國.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E5%85%AD%E5%9C%8B.csv |
| 物產格_D1419刪除留檔.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E7%89%A9%E7%94%A2%E6%A0%BC_D1419%E5%88%AA%E9%99%A4%E7%95%99%E6%AA%94.csv |
| 總表_關口_2026-10-24.md | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E7%B8%BD%E8%A1%A8_%E9%97%9C%E5%8F%A3_2026-10-24.md |
| 關聯_地格.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E9%97%9C%E8%81%AF_%E5%9C%B0%E6%A0%BC.tsv |
| 關聯_外族地.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E9%97%9C%E8%81%AF_%E5%A4%96%E6%97%8F%E5%9C%B0.tsv |
| 關聯_島鏈.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E9%97%9C%E8%81%AF_%E5%B3%B6%E9%8F%88.tsv |
| 關聯_水域歸屬.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E9%97%9C%E8%81%AF_%E6%B0%B4%E5%9F%9F%E6%AD%B8%E5%B1%AC.tsv |
| 關聯_道路過關.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E9%97%9C%E8%81%AF_%E9%81%93%E8%B7%AF%E9%81%8E%E9%97%9C.tsv |
| 關聯_遺址於都斤.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E9%97%9C%E8%81%AF_%E9%81%BA%E5%9D%80%E6%96%BC%E9%83%BD%E6%96%A4.tsv |
| 關聯_關格經濟.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E9%97%9C%E8%81%AF_%E9%97%9C%E6%A0%BC%E7%B6%93%E6%BF%9F.tsv |
| 36/F4_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/F4_v1.tsv |
| 36/README.md | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/README.md |
| 36/T1208_轄區改回史實_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/T1208_%E8%BD%84%E5%8D%80%E6%94%B9%E5%9B%9E%E5%8F%B2%E5%AF%A6_v1.tsv |
| 36/check36_例外.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/check36_%E4%BE%8B%E5%A4%96.tsv |
| 36/h36人工核_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/h36%E4%BA%BA%E5%B7%A5%E6%A0%B8_v1.tsv |
| 36/h36物產人工核_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/h36%E7%89%A9%E7%94%A2%E4%BA%BA%E5%B7%A5%E6%A0%B8_v1.tsv |
| 36/h36補堡_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/h36%E8%A3%9C%E5%A0%A1_v1.tsv |
| 36/h36補欄_map4_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/h36%E8%A3%9C%E6%AC%84_map4_v1.tsv |
| 36/world_36.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/world_36.json |
| 36/主城治所_T1820_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E4%B8%BB%E5%9F%8E%E6%B2%BB%E6%89%80_T1820_v1.tsv |
| 36/主糧修正_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E4%B8%BB%E7%B3%A7%E4%BF%AE%E6%AD%A3_v1.tsv |
| 36/主糧兩表_例外_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E4%B8%BB%E7%B3%A7%E5%85%A9%E8%A1%A8_%E4%BE%8B%E5%A4%96_v1.tsv |
| 36/修正紀錄_v1.1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E4%BF%AE%E6%AD%A3%E7%B4%80%E9%8C%84_v1.1.tsv |
| 36/北延區快照_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%8C%97%E5%BB%B6%E5%8D%80%E5%BF%AB%E7%85%A7_v1.json |
| 36/北延重切_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%8C%97%E5%BB%B6%E9%87%8D%E5%88%87_v1.tsv |
| 36/台灣區快照_1.7_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%8F%B0%E7%81%A3%E5%8D%80%E5%BF%AB%E7%85%A7_1.7_v1.json |
| 36/台灣重切_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%8F%B0%E7%81%A3%E9%87%8D%E5%88%87_v1.tsv |
| 36/史實港清單_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%8F%B2%E5%AF%A6%E6%B8%AF%E6%B8%85%E5%96%AE_v1.tsv |
| 36/史實港清單_v2.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%8F%B2%E5%AF%A6%E6%B8%AF%E6%B8%85%E5%96%AE_v2.tsv |
| 36/圖層修正_v1.1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%9C%96%E5%B1%A4%E4%BF%AE%E6%AD%A3_v1.1.tsv |
| 36/宜放牧_史實牧地_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%AE%9C%E6%94%BE%E7%89%A7_%E5%8F%B2%E5%AF%A6%E7%89%A7%E5%9C%B0_v1.tsv |
| 36/小島高程補值_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%B0%8F%E5%B3%B6%E9%AB%98%E7%A8%8B%E8%A3%9C%E5%80%BC_v1.tsv |
| 36/山脊缺口_53關_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%B1%B1%E8%84%8A%E7%BC%BA%E5%8F%A3_53%E9%97%9C_v1.tsv |
| 36/州治表_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%B7%9E%E6%B2%BB%E8%A1%A8_v1.tsv |
| 36/座標修正_圖層_v1.1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E5%BA%A7%E6%A8%99%E4%BF%AE%E6%AD%A3_%E5%9C%96%E5%B1%A4_v1.1.tsv |
| 36/擬改_T1991_斡難河中下游_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_T1991_%E6%96%A1%E9%9B%A3%E6%B2%B3%E4%B8%AD%E4%B8%8B%E6%B8%B8_v1.tsv |
| 36/擬改_T3116_取消未入轄區國籍_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_T3116_%E5%8F%96%E6%B6%88%E6%9C%AA%E5%85%A5%E8%BD%84%E5%8D%80%E5%9C%8B%E7%B1%8D_v1.tsv |
| 36/擬改_國籍補齊_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%9C%8B%E7%B1%8D%E8%A3%9C%E9%BD%8A_v1.tsv |
| 36/擬改_地格乾濕_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%9C%B0%E6%A0%BC%E4%B9%BE%E6%BF%95_v1.tsv |
| 36/擬改_地格未編戶小田_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%9C%B0%E6%A0%BC%E6%9C%AA%E7%B7%A8%E6%88%B6%E5%B0%8F%E7%94%B0_v1.tsv |
| 36/擬改_地格水源_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%9C%B0%E6%A0%BC%E6%B0%B4%E6%BA%90_v1.tsv |
| 36/擬改_地格水源欄_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%9C%B0%E6%A0%BC%E6%B0%B4%E6%BA%90%E6%AC%84_v1.tsv |
| 36/擬改_地格河港格上的田_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%9C%B0%E6%A0%BC%E6%B2%B3%E6%B8%AF%E6%A0%BC%E4%B8%8A%E7%9A%84%E7%94%B0_v1.tsv |
| 36/擬改_地格渠田搬遷_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%9C%B0%E6%A0%BC%E6%B8%A0%E7%94%B0%E6%90%AC%E9%81%B7_v1.tsv |
| 36/擬改_地格湖鹹淡_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%9C%B0%E6%A0%BC%E6%B9%96%E9%B9%B9%E6%B7%A1_v1.tsv |
| 36/擬改_地格漏畫的河_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%9C%B0%E6%A0%BC%E6%BC%8F%E7%95%AB%E7%9A%84%E6%B2%B3_v1.tsv |
| 36/擬改_必要建築_T2331_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%BF%85%E8%A6%81%E5%BB%BA%E7%AF%89_T2331_v1.tsv |
| 36/擬改_必要建築_T2331_v2.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%BF%85%E8%A6%81%E5%BB%BA%E7%AF%89_T2331_v2.tsv |
| 36/擬改_必要建築_T2331_v3.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E5%BF%85%E8%A6%81%E5%BB%BA%E7%AF%89_T2331_v3.tsv |
| 36/擬改_新城_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E6%96%B0%E5%9F%8E_v1.tsv |
| 36/擬改_新城_v2.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E6%96%B0%E5%9F%8E_v2.tsv |
| 36/擬改_新城_v3.2.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E6%96%B0%E5%9F%8E_v3.2.tsv |
| 36/擬改_新城_v3.3.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E6%96%B0%E5%9F%8E_v3.3.tsv |
| 36/擬改_新城_v3.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E6%96%B0%E5%9F%8E_v3.tsv |
| 36/擬改_歸附核心格_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E6%AD%B8%E9%99%84%E6%A0%B8%E5%BF%83%E6%A0%BC_v1.tsv |
| 36/擬改_水域歸屬_v3.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E6%B0%B4%E5%9F%9F%E6%AD%B8%E5%B1%AC_v3.tsv |
| 36/擬改_蒙古領地重劃_v3.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E8%92%99%E5%8F%A4%E9%A0%98%E5%9C%B0%E9%87%8D%E5%8A%83_v3.tsv |
| 36/擬改_轄區整形_可拿建築_v3.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E8%BD%84%E5%8D%80%E6%95%B4%E5%BD%A2_%E5%8F%AF%E6%8B%BF%E5%BB%BA%E7%AF%89_v3.tsv |
| 36/擬改_高昌立國_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%93%AC%E6%94%B9_%E9%AB%98%E6%98%8C%E7%AB%8B%E5%9C%8B_v1.tsv |
| 36/新城預留_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%96%B0%E5%9F%8E%E9%A0%90%E7%95%99_h36_v1.tsv |
| 36/新舊格號對照_臨時_36到六角_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%96%B0%E8%88%8A%E6%A0%BC%E8%99%9F%E5%B0%8D%E7%85%A7_%E8%87%A8%E6%99%82_36%E5%88%B0%E5%85%AD%E8%A7%92_v1.tsv |
| 36/新舊格號對照_臨時_六角到36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%96%B0%E8%88%8A%E6%A0%BC%E8%99%9F%E5%B0%8D%E7%85%A7_%E8%87%A8%E6%99%82_%E5%85%AD%E8%A7%92%E5%88%B036_v1.tsv |
| 36/日本令制國_真實經緯_v1.1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%97%A5%E6%9C%AC%E4%BB%A4%E5%88%B6%E5%9C%8B_%E7%9C%9F%E5%AF%A6%E7%B6%93%E7%B7%AF_v1.1.tsv |
| 36/日本區快照_1.5_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%97%A5%E6%9C%AC%E5%8D%80%E5%BF%AB%E7%85%A7_1.5_v1.json |
| 36/日本重切_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%97%A5%E6%9C%AC%E9%87%8D%E5%88%87_v1.tsv |
| 36/日本重切_斷崖對照.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%97%A5%E6%9C%AC%E9%87%8D%E5%88%87_%E6%96%B7%E5%B4%96%E5%B0%8D%E7%85%A7.json |
| 36/朝鮮東北區快照_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%9C%9D%E9%AE%AE%E6%9D%B1%E5%8C%97%E5%8D%80%E5%BF%AB%E7%85%A7_v1.json |
| 36/朝鮮東北重切_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%9C%9D%E9%AE%AE%E6%9D%B1%E5%8C%97%E9%87%8D%E5%88%87_v1.tsv |
| 36/江格候選_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%B1%9F%E6%A0%BC%E5%80%99%E9%81%B8_v1.tsv |
| 36/江格升格_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%B1%9F%E6%A0%BC%E5%8D%87%E6%A0%BC_v1.tsv |
| 36/河段通航_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%B2%B3%E6%AE%B5%E9%80%9A%E8%88%AA_v1.tsv |
| 36/河灣刪除_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%B2%B3%E7%81%A3%E5%88%AA%E9%99%A4_v1.tsv |
| 36/海岸修正_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E6%B5%B7%E5%B2%B8%E4%BF%AE%E6%AD%A3_v1.tsv |
| 36/灣格_v1.0舊標_對應現行_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC_v1.0%E8%88%8A%E6%A8%99_%E5%B0%8D%E6%87%89%E7%8F%BE%E8%A1%8C_v1.tsv |
| 36/灣格人判_v1.1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E4%BA%BA%E5%88%A4_v1.1.tsv |
| 36/灣格人判_v2.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E4%BA%BA%E5%88%A4_v2.tsv |
| 36/灣格候選基準_v1.1wip.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E5%80%99%E9%81%B8%E5%9F%BA%E6%BA%96_v1.1wip.tsv |
| 36/灣格刪灣_T1206_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E5%88%AA%E7%81%A3_T1206_v1.tsv |
| 36/灣格改動_v1.1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E6%94%B9%E5%8B%95_v1.1.tsv |
| 36/灣格改動_v2.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E6%94%B9%E5%8B%95_v2.tsv |
| 36/灣格改動_v2b.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E6%94%B9%E5%8B%95_v2b.tsv |
| 36/灣格改動_v3_河灣通航.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E6%94%B9%E5%8B%95_v3_%E6%B2%B3%E7%81%A3%E9%80%9A%E8%88%AA.tsv |
| 36/灣格改動_v4.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E6%94%B9%E5%8B%95_v4.tsv |
| 36/灣格改動_v5_淺山補灣.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E6%94%B9%E5%8B%95_v5_%E6%B7%BA%E5%B1%B1%E8%A3%9C%E7%81%A3.tsv |
| 36/灣格港名_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E6%B8%AF%E5%90%8D_v1.tsv |
| 36/灣格補灣_v3.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E8%A3%9C%E7%81%A3_v3.tsv |
| 36/灣格預留_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%81%A3%E6%A0%BC%E9%A0%90%E7%95%99_v1.tsv |
| 36/物產拿掉_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%89%A9%E7%94%A2%E6%8B%BF%E6%8E%89_h36_v1.tsv |
| 36/特產補圖_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%89%B9%E7%94%A2%E8%A3%9C%E5%9C%96_v1.tsv |
| 36/草原人口目標_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E8%8D%89%E5%8E%9F%E4%BA%BA%E5%8F%A3%E7%9B%AE%E6%A8%99_h36_v1.tsv |
| 36/補點_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E8%A3%9C%E9%BB%9E_h36_v1.tsv |
| 36/西擴_舊新格對照_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E8%A5%BF%E6%93%B4_%E8%88%8A%E6%96%B0%E6%A0%BC%E5%B0%8D%E7%85%A7_v1.tsv |
| 36/軍備補歸_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E8%BB%8D%E5%82%99%E8%A3%9C%E6%AD%B8_h36_v1.tsv |
| 36/道路幹線_v2.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E9%81%93%E8%B7%AF%E5%B9%B9%E7%B7%9A_v2.tsv |
| 36/道路渡口_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E9%81%93%E8%B7%AF%E6%B8%A1%E5%8F%A3_v1.tsv |
| 36/開局不給礦場_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E9%96%8B%E5%B1%80%E4%B8%8D%E7%B5%A6%E7%A4%A6%E5%A0%B4_h36_v1.tsv |
| 36/關口防線歸屬_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E9%97%9C%E5%8F%A3%E9%98%B2%E7%B7%9A%E6%AD%B8%E5%B1%AC_v1.tsv |
| 36/面量組表_h36_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E9%9D%A2%E9%87%8F%E7%B5%84%E8%A1%A8_h36_v1.json |
| 36/美術/作物曆_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%BE%8E%E8%A1%93/%E4%BD%9C%E7%89%A9%E6%9B%86_v1.tsv |
| 36/美術/兵種外觀_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%BE%8E%E8%A1%93/%E5%85%B5%E7%A8%AE%E5%A4%96%E8%A7%80_v1.tsv |
| 36/美術/大地圖單位_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%BE%8E%E8%A1%93/%E5%A4%A7%E5%9C%B0%E5%9C%96%E5%96%AE%E4%BD%8D_v1.tsv |
| 36/美術/尺度參考_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%BE%8E%E8%A1%93/%E5%B0%BA%E5%BA%A6%E5%8F%83%E8%80%83_v1.tsv |
| 36/美術/水岸要素_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%BE%8E%E8%A1%93/%E6%B0%B4%E5%B2%B8%E8%A6%81%E7%B4%A0_v1.tsv |
| 36/美術/牧畜種類_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%BE%8E%E8%A1%93/%E7%89%A7%E7%95%9C%E7%A8%AE%E9%A1%9E_v1.tsv |
| 36/美術/臨時物件_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/36/%E7%BE%8E%E8%A1%93/%E8%87%A8%E6%99%82%E7%89%A9%E4%BB%B6_v1.tsv |
| cities/城市_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/cities/%E5%9F%8E%E5%B8%82_v1.7.json |
| cities/城市_v2.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/cities/%E5%9F%8E%E5%B8%82_v2.json |
| expand/坡度校準_ETOPO20_東北.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E5%9D%A1%E5%BA%A6%E6%A0%A1%E6%BA%96_ETOPO20_%E6%9D%B1%E5%8C%97.json |
| expand/坡度校準_ETOPO5_東北.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E5%9D%A1%E5%BA%A6%E6%A0%A1%E6%BA%96_ETOPO5_%E6%9D%B1%E5%8C%97.json |
| expand/坡度校準_ETOPO5_西域.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E5%9D%A1%E5%BA%A6%E6%A0%A1%E6%BA%96_ETOPO5_%E8%A5%BF%E5%9F%9F.json |
| expand/東北外緣_v1.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E6%9D%B1%E5%8C%97%E5%A4%96%E7%B7%A3_v1.csv |
| expand/東北外緣_v1_取樣.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E6%9D%B1%E5%8C%97%E5%A4%96%E7%B7%A3_v1_%E5%8F%96%E6%A8%A3.npz |
| expand/東北外緣_v1_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E6%9D%B1%E5%8C%97%E5%A4%96%E7%B7%A3_v1_%E7%B4%80%E9%8C%84.json |
| expand/東北外緣_v1_說明.md | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E6%9D%B1%E5%8C%97%E5%A4%96%E7%B7%A3_v1_%E8%AA%AA%E6%98%8E.md |
| expand/範圍_東北外緣_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E7%AF%84%E5%9C%8D_%E6%9D%B1%E5%8C%97%E5%A4%96%E7%B7%A3_v1.json |
| expand/範圍_西域外緣_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E7%AF%84%E5%9C%8D_%E8%A5%BF%E5%9F%9F%E5%A4%96%E7%B7%A3_v1.json |
| expand/西域外緣_v1.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E8%A5%BF%E5%9F%9F%E5%A4%96%E7%B7%A3_v1.csv |
| expand/西域外緣_v1_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E8%A5%BF%E5%9F%9F%E5%A4%96%E7%B7%A3_v1_%E7%B4%80%E9%8C%84.json |
| expand/西域外緣_v1_說明.md | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E8%A5%BF%E5%9F%9F%E5%A4%96%E7%B7%A3_v1_%E8%AA%AA%E6%98%8E.md |
| expand/西緣沙州_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/expand/%E8%A5%BF%E7%B7%A3%E6%B2%99%E5%B7%9E_v1.json |
| goryeo/山城_高麗_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/goryeo/%E5%B1%B1%E5%9F%8E_%E9%AB%98%E9%BA%97_v1.7.json |
| goryeo/建城候選_高麗_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/goryeo/%E5%BB%BA%E5%9F%8E%E5%80%99%E9%81%B8_%E9%AB%98%E9%BA%97_v1.7.json |
| goryeo/港口_高麗_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/goryeo/%E6%B8%AF%E5%8F%A3_%E9%AB%98%E9%BA%97_v1.7.json |
| goryeo/航路與險地_高麗_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/goryeo/%E8%88%AA%E8%B7%AF%E8%88%87%E9%9A%AA%E5%9C%B0_%E9%AB%98%E9%BA%97_v1.7.json |
| goryeo/道路_高麗_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/goryeo/%E9%81%93%E8%B7%AF_%E9%AB%98%E9%BA%97_v1.7.json |
| guan/封路_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/guan/%E5%B0%81%E8%B7%AF_v1.json |
| guan/無主城堡_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/guan/%E7%84%A1%E4%B8%BB%E5%9F%8E%E5%A0%A1_v1.json |
| guan/西夏城堡_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/guan/%E8%A5%BF%E5%A4%8F%E5%9F%8E%E5%A0%A1_v1.json |
| guan/關口_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/guan/%E9%97%9C%E5%8F%A3_v1.json |
| guan/關口_日本_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/guan/%E9%97%9C%E5%8F%A3_%E6%97%A5%E6%9C%AC_v1.json |
| h36/README.md | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/README.md |
| h36/check_h36_例外.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/check_h36_%E4%BE%8B%E5%A4%96.tsv |
| h36/map4_轄區變動.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/map4_%E8%BD%84%E5%8D%80%E8%AE%8A%E5%8B%95.tsv |
| h36/map4_逐筆_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/map4_%E9%80%90%E7%AD%86_v1.tsv |
| h36/world_h36.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/world_h36.json |
| h36/world_h36_補點前.json.gz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/world_h36_%E8%A3%9C%E9%BB%9E%E5%89%8D.json.gz |
| h36/z區屬核准_h36_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/z%E5%8D%80%E5%B1%AC%E6%A0%B8%E5%87%86_h36_v1.json |
| h36/主城佔格_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E4%B8%BB%E5%9F%8E%E4%BD%94%E6%A0%BC_v1.tsv |
| h36/主城佔格_搬建築_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E4%B8%BB%E5%9F%8E%E4%BD%94%E6%A0%BC_%E6%90%AC%E5%BB%BA%E7%AF%89_v1.tsv |
| h36/主城佔格_草案_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E4%B8%BB%E5%9F%8E%E4%BD%94%E6%A0%BC_%E8%8D%89%E6%A1%88_v1.tsv |
| h36/主城外圈八面_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E4%B8%BB%E5%9F%8E%E5%A4%96%E5%9C%88%E5%85%AB%E9%9D%A2_v1.tsv |
| h36/四格主城外圍調整_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%9B%9B%E6%A0%BC%E4%B8%BB%E5%9F%8E%E5%A4%96%E5%9C%8D%E8%AA%BF%E6%95%B4_v1.tsv |
| h36/四格主城外圍調整_逐格帳_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%9B%9B%E6%A0%BC%E4%B8%BB%E5%9F%8E%E5%A4%96%E5%9C%8D%E8%AA%BF%E6%95%B4_%E9%80%90%E6%A0%BC%E5%B8%B3_v1.tsv |
| h36/國籍異動_W0_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%9C%8B%E7%B1%8D%E7%95%B0%E5%8B%95_W0_h36_v1.tsv |
| h36/地圖更正_三處_來源表列_草案_v1.txt | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%9C%B0%E5%9C%96%E6%9B%B4%E6%AD%A3_%E4%B8%89%E8%99%95_%E4%BE%86%E6%BA%90%E8%A1%A8%E5%88%97_%E8%8D%89%E6%A1%88_v1.txt |
| h36/地圖更正_三處_草案_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%9C%B0%E5%9C%96%E6%9B%B4%E6%AD%A3_%E4%B8%89%E8%99%95_%E8%8D%89%E6%A1%88_v1.tsv |
| h36/地圖更正_三處_逐格帳_草案_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%9C%B0%E5%9C%96%E6%9B%B4%E6%AD%A3_%E4%B8%89%E8%99%95_%E9%80%90%E6%A0%BC%E5%B8%B3_%E8%8D%89%E6%A1%88_v1.tsv |
| h36/城市異動_給美術.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%9F%8E%E5%B8%82%E7%95%B0%E5%8B%95_%E7%B5%A6%E7%BE%8E%E8%A1%93.tsv |
| h36/城邊水系核對_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%9F%8E%E9%82%8A%E6%B0%B4%E7%B3%BB%E6%A0%B8%E5%B0%8D_v1.tsv |
| h36/對照_h36到36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%B0%8D%E7%85%A7_h36%E5%88%B036_v1.tsv |
| h36/山脊低地改字_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%B1%B1%E8%84%8A%E4%BD%8E%E5%9C%B0%E6%94%B9%E5%AD%97_v1.tsv |
| h36/山脊低地格判定_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%B1%B1%E8%84%8A%E4%BD%8E%E5%9C%B0%E6%A0%BC%E5%88%A4%E5%AE%9A_v1.tsv |
| h36/山脊改格_前後比較_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%B1%B1%E8%84%8A%E6%94%B9%E6%A0%BC_%E5%89%8D%E5%BE%8C%E6%AF%94%E8%BC%83_v1.tsv |
| h36/山脊格_擬_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%B1%B1%E8%84%8A%E6%A0%BC_%E6%93%AC_v1.tsv |
| h36/山脊疑漏_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%B1%B1%E8%84%8A%E7%96%91%E6%BC%8F_v1.tsv |
| h36/山脊缺口_53關_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%B1%B1%E8%84%8A%E7%BC%BA%E5%8F%A3_53%E9%97%9C_h36_v1.tsv |
| h36/山脊補接_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%B1%B1%E8%84%8A%E8%A3%9C%E6%8E%A5_v1.tsv |
| h36/山脊過路_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E5%B1%B1%E8%84%8A%E9%81%8E%E8%B7%AF_v1.tsv |
| h36/挪格紀錄_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%8C%AA%E6%A0%BC%E7%B4%80%E9%8C%84_v1.tsv |
| h36/擬改_第4關兩港_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%93%AC%E6%94%B9_%E7%AC%AC4%E9%97%9C%E5%85%A9%E6%B8%AF_v1.tsv |
| h36/擬改_關港壓寨_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%93%AC%E6%94%B9_%E9%97%9C%E6%B8%AF%E5%A3%93%E5%AF%A8_v1.tsv |
| h36/新城擺法候選_h36_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%96%B0%E5%9F%8E%E6%93%BA%E6%B3%95%E5%80%99%E9%81%B8_h36_v1.json |
| h36/水域歸屬_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%B0%B4%E5%9F%9F%E6%AD%B8%E5%B1%AC_h36_v1.tsv |
| h36/河T枝清理紀錄_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%B2%B3T%E6%9E%9D%E6%B8%85%E7%90%86%E7%B4%80%E9%8C%84_v1.tsv |
| h36/河段通航_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%B2%B3%E6%AE%B5%E9%80%9A%E8%88%AA_v1.tsv |
| h36/河流屬性_h36補_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%B2%B3%E6%B5%81%E5%B1%AC%E6%80%A7_h36%E8%A3%9C_v1.tsv |
| h36/海路固定表_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%B5%B7%E8%B7%AF%E5%9B%BA%E5%AE%9A%E8%A1%A8_h36_v1.tsv |
| h36/深山特產格_清單_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E6%B7%B1%E5%B1%B1%E7%89%B9%E7%94%A2%E6%A0%BC_%E6%B8%85%E5%96%AE_v1.tsv |
| h36/真實地形對照_格_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E7%9C%9F%E5%AF%A6%E5%9C%B0%E5%BD%A2%E5%B0%8D%E7%85%A7_%E6%A0%BC_v1.tsv |
| h36/真實地形對照_關_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E7%9C%9F%E5%AF%A6%E5%9C%B0%E5%BD%A2%E5%B0%8D%E7%85%A7_%E9%97%9C_v1.tsv |
| h36/開局_W0_h36_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%96%8B%E5%B1%80_W0_h36_v1.json |
| h36/開局建築_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%96%8B%E5%B1%80%E5%BB%BA%E7%AF%89_h36_v1.tsv |
| h36/開局建築_美術_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%96%8B%E5%B1%80%E5%BB%BA%E7%AF%89_%E7%BE%8E%E8%A1%93_h36_v1.tsv |
| h36/開局轄區_W0_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%96%8B%E5%B1%80%E8%BD%84%E5%8D%80_W0_h36_v1.tsv |
| h36/開局退地_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%96%8B%E5%B1%80%E9%80%80%E5%9C%B0_h36_v1.tsv |
| h36/開局關港壓寨_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%96%8B%E5%B1%80%E9%97%9C%E6%B8%AF%E5%A3%93%E5%AF%A8_h36_v1.tsv |
| h36/關_標示用_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C_%E6%A8%99%E7%A4%BA%E7%94%A8_v1.tsv |
| h36/關兩側補山_搬人田_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E5%85%A9%E5%81%B4%E8%A3%9C%E5%B1%B1_%E6%90%AC%E4%BA%BA%E7%94%B0_v1.tsv |
| h36/關兩側補山_逐座_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E5%85%A9%E5%81%B4%E8%A3%9C%E5%B1%B1_%E9%80%90%E5%BA%A7_v1.tsv |
| h36/關兩側體檢_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E5%85%A9%E5%81%B4%E9%AB%94%E6%AA%A2_v1.tsv |
| h36/關六面_山脊懸崖_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E5%85%AD%E9%9D%A2_%E5%B1%B1%E8%84%8A%E6%87%B8%E5%B4%96_v1.tsv |
| h36/關口懸崖邊_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E5%8F%A3%E6%87%B8%E5%B4%96%E9%82%8A_v1.tsv |
| h36/關口路進出側_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E5%8F%A3%E8%B7%AF%E9%80%B2%E5%87%BA%E5%81%B4_v1.tsv |
| h36/關口開口逐座_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E5%8F%A3%E9%96%8B%E5%8F%A3%E9%80%90%E5%BA%A7_v1.tsv |
| h36/關外岔路_待套_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E5%A4%96%E5%B2%94%E8%B7%AF_%E5%BE%85%E5%A5%97_v1.tsv |
| h36/關外懸崖邊_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E5%A4%96%E6%87%B8%E5%B4%96%E9%82%8A_v1.tsv |
| h36/關繞路_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E7%B9%9E%E8%B7%AF_v1.tsv |
| h36/關與山脊變更_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E8%88%87%E5%B1%B1%E8%84%8A%E8%AE%8A%E6%9B%B4_v1.tsv |
| h36/關與山脊變更_還原_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E8%88%87%E5%B1%B1%E8%84%8A%E8%AE%8A%E6%9B%B4_%E9%82%84%E5%8E%9F_v1.json |
| h36/關貼主城_放行_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E8%B2%BC%E4%B8%BB%E5%9F%8E_%E6%94%BE%E8%A1%8C_v1.tsv |
| h36/關那格改淺山_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%97%9C%E9%82%A3%E6%A0%BC%E6%94%B9%E6%B7%BA%E5%B1%B1_v1.tsv |
| h36/險峻格_太行_草案_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%9A%AA%E5%B3%BB%E6%A0%BC_%E5%A4%AA%E8%A1%8C_%E8%8D%89%E6%A1%88_v1.tsv |
| h36/險峻格_川蜀_草案_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%9A%AA%E5%B3%BB%E6%A0%BC_%E5%B7%9D%E8%9C%80_%E8%8D%89%E6%A1%88_v1.tsv |
| h36/險峻格_建築搬遷_草案_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%9A%AA%E5%B3%BB%E6%A0%BC_%E5%BB%BA%E7%AF%89%E6%90%AC%E9%81%B7_%E8%8D%89%E6%A1%88_v1.tsv |
| h36/險峻格_漁場搬遷_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%9A%AA%E5%B3%BB%E6%A0%BC_%E6%BC%81%E5%A0%B4%E6%90%AC%E9%81%B7_v1.tsv |
| h36/高原人工核_h36_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E9%AB%98%E5%8E%9F%E4%BA%BA%E5%B7%A5%E6%A0%B8_h36_v1.tsv |
| h36/試產_興元靜江/套正本_資料改列.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E5%A5%97%E6%AD%A3%E6%9C%AC_%E8%B3%87%E6%96%99%E6%94%B9%E5%88%97.tsv |
| h36/試產_興元靜江/套正本步驟.md | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E5%A5%97%E6%AD%A3%E6%9C%AC%E6%AD%A5%E9%A9%9F.md |
| h36/試產_興元靜江/工具改動.diff | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E5%B7%A5%E5%85%B7%E6%94%B9%E5%8B%95.diff |
| h36/試產_興元靜江/換主人格_全.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E6%8F%9B%E4%B8%BB%E4%BA%BA%E6%A0%BC_%E5%85%A8.tsv |
| h36/試產_興元靜江/換主人格_定心-38,15.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E6%8F%9B%E4%B8%BB%E4%BA%BA%E6%A0%BC_%E5%AE%9A%E5%BF%83-38%2C15.tsv |
| h36/試產_興元靜江/擬改_新城_v3.3.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E6%93%AC%E6%94%B9_%E6%96%B0%E5%9F%8E_v3.3.tsv |
| h36/試產_興元靜江/新城擺法候選_兩城.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E6%96%B0%E5%9F%8E%E6%93%BA%E6%B3%95%E5%80%99%E9%81%B8_%E5%85%A9%E5%9F%8E.json |
| h36/試產_興元靜江/每城_前後.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E6%AF%8F%E5%9F%8E_%E5%89%8D%E5%BE%8C.tsv |
| h36/試產_興元靜江/每城_前後_定心-38,15.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E6%AF%8F%E5%9F%8E_%E5%89%8D%E5%BE%8C_%E5%AE%9A%E5%BF%83-38%2C15.tsv |
| h36/試產_興元靜江/關歸屬_定心-38,15.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E9%97%9C%E6%AD%B8%E5%B1%AC_%E5%AE%9A%E5%BF%83-38%2C15.tsv |
| h36/試產_興元靜江/關歸屬_試產.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E9%97%9C%E6%AD%B8%E5%B1%AC_%E8%A9%A6%E7%94%A2.tsv |
| h36/試產_興元靜江/險峻格_漁場搬遷_v1.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/h36/%E8%A9%A6%E7%94%A2_%E8%88%88%E5%85%83%E9%9D%9C%E6%B1%9F/%E9%9A%AA%E5%B3%BB%E6%A0%BC_%E6%BC%81%E5%A0%B4%E6%90%AC%E9%81%B7_v1.tsv |
| japan/v2_輪廓_格寬20.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/v2_%E8%BC%AA%E5%BB%93_%E6%A0%BC%E5%AF%AC20.npz |
| japan/v2_輪廓_格寬25.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/v2_%E8%BC%AA%E5%BB%93_%E6%A0%BC%E5%AF%AC25.npz |
| japan/v2_輪廓_格寬30.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/v2_%E8%BC%AA%E5%BB%93_%E6%A0%BC%E5%AF%AC30.npz |
| japan/v2_輪廓_比較.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/v2_%E8%BC%AA%E5%BB%93_%E6%AF%94%E8%BC%83.json |
| japan/商路提案_日本_v1.7.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E5%95%86%E8%B7%AF%E6%8F%90%E6%A1%88_%E6%97%A5%E6%9C%AC_v1.7.csv |
| japan/坡度校準_ETOPO5.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E5%9D%A1%E5%BA%A6%E6%A0%A1%E6%BA%96_ETOPO5.json |
| japan/河道_日本放大區_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E6%B2%B3%E9%81%93_%E6%97%A5%E6%9C%AC%E6%94%BE%E5%A4%A7%E5%8D%80_v1.json |
| japan/港口_日本_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E6%B8%AF%E5%8F%A3_%E6%97%A5%E6%9C%AC_v1.7.json |
| japan/覆蓋_查無.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E8%A6%86%E8%93%8B_%E6%9F%A5%E7%84%A1.json |
| japan/覆蓋_查無_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E8%A6%86%E8%93%8B_%E6%9F%A5%E7%84%A1_v1.7.json |
| japan/輪廓_v1.4.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E8%BC%AA%E5%BB%93_v1.4.npz |
| japan/輪廓方案_乙之一含淡路格.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E8%BC%AA%E5%BB%93%E6%96%B9%E6%A1%88_%E4%B9%99%E4%B9%8B%E4%B8%80%E5%90%AB%E6%B7%A1%E8%B7%AF%E6%A0%BC.npz |
| japan/輪廓方案_乙之二無淡路格.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E8%BC%AA%E5%BB%93%E6%96%B9%E6%A1%88_%E4%B9%99%E4%B9%8B%E4%BA%8C%E7%84%A1%E6%B7%A1%E8%B7%AF%E6%A0%BC.npz |
| japan/道路_日本_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/japan/%E9%81%93%E8%B7%AF_%E6%97%A5%E6%9C%AC_v1.7.json |
| jiehao/測試版_東亞八國_界壕草案.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/jiehao/%E6%B8%AC%E8%A9%A6%E7%89%88_%E6%9D%B1%E4%BA%9E%E5%85%AB%E5%9C%8B_%E7%95%8C%E5%A3%95%E8%8D%89%E6%A1%88.csv |
| jiehao/金界壕草案示意圖.png | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/jiehao/%E9%87%91%E7%95%8C%E5%A3%95%E8%8D%89%E6%A1%88%E7%A4%BA%E6%84%8F%E5%9C%96.png |
| ridge/山脊_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/ridge/%E5%B1%B1%E8%84%8A_v1.json |
| ridge/山脊_日本_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/ridge/%E5%B1%B1%E8%84%8A_%E6%97%A5%E6%9C%AC_v1.json |
| ridge/山脊_高麗_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/ridge/%E5%B1%B1%E8%84%8A_%E9%AB%98%E9%BA%97_v1.json |
| world/D942_水域拆欄_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/D942_%E6%B0%B4%E5%9F%9F%E6%8B%86%E6%AC%84_%E7%B4%80%E9%8C%84.json |
| world/v1.7第三階段_檢查.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/v1.7%E7%AC%AC%E4%B8%89%E9%9A%8E%E6%AE%B5_%E6%AA%A2%E6%9F%A5.json |
| world/v1.7輪廓_C3.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/v1.7%E8%BC%AA%E5%BB%93_C3.csv |
| world/v1.7輪廓_C4.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/v1.7%E8%BC%AA%E5%BB%93_C4.csv |
| world/v1.7輪廓_剛體A.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/v1.7%E8%BC%AA%E5%BB%93_%E5%89%9B%E9%AB%94A.csv |
| world/v1.7輪廓_剛體B.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/v1.7%E8%BC%AA%E5%BB%93_%E5%89%9B%E9%AB%94B.csv |
| world/v1.7輪廓_剛體C.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/v1.7%E8%BC%AA%E5%BB%93_%E5%89%9B%E9%AB%94C.csv |
| world/v1.7輪廓_剛體C2.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/v1.7%E8%BC%AA%E5%BB%93_%E5%89%9B%E9%AB%94C2.csv |
| world/v1.8併圖_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/v1.8%E4%BD%B5%E5%9C%96_%E7%B4%80%E9%8C%84.json |
| world/v1.8第三階段_檢查.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/v1.8%E7%AC%AC%E4%B8%89%E9%9A%8E%E6%AE%B5_%E6%AA%A2%E6%9F%A5.json |
| world/世界母圖_v1.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E4%B8%96%E7%95%8C%E6%AF%8D%E5%9C%96_v1.csv |
| world/宜放牧_D1492_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E5%AE%9C%E6%94%BE%E7%89%A7_D1492_%E7%B4%80%E9%8C%84.json |
| world/日本_v1.7第三階段_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC_v1.7%E7%AC%AC%E4%B8%89%E9%9A%8E%E6%AE%B5_%E7%B4%80%E9%8C%84.json |
| world/日本_v1.7第二階段_檢查.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC_v1.7%E7%AC%AC%E4%BA%8C%E9%9A%8E%E6%AE%B5_%E6%AA%A2%E6%9F%A5.json |
| world/日本_v1.7第二階段_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC_v1.7%E7%AC%AC%E4%BA%8C%E9%9A%8E%E6%AE%B5_%E7%B4%80%E9%8C%84.json |
| world/日本_v1.8第二階段_檢查.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC_v1.8%E7%AC%AC%E4%BA%8C%E9%9A%8E%E6%AE%B5_%E6%AA%A2%E6%9F%A5.json |
| world/日本取樣_v9.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E5%8F%96%E6%A8%A3_v9.npz |
| world/日本海岸線_v9平面.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E6%B5%B7%E5%B2%B8%E7%B7%9A_v9%E5%B9%B3%E9%9D%A2.npz |
| world/日本輪廓_v1.7C3_四國重找紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7C3_%E5%9B%9B%E5%9C%8B%E9%87%8D%E6%89%BE%E7%B4%80%E9%8C%84.json |
| world/日本輪廓_v1.7C3_島對間隙表.md | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7C3_%E5%B3%B6%E5%B0%8D%E9%96%93%E9%9A%99%E8%A1%A8.md |
| world/日本輪廓_v1.7C3_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7C3_%E7%B4%80%E9%8C%84.json |
| world/日本輪廓_v1.7C4_島對間隙表.md | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7C4_%E5%B3%B6%E5%B0%8D%E9%96%93%E9%9A%99%E8%A1%A8.md |
| world/日本輪廓_v1.7C4_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7C4_%E7%B4%80%E9%8C%84.json |
| world/日本輪廓_v1.7C4_近遠海.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7C4_%E8%BF%91%E9%81%A0%E6%B5%B7.json |
| world/日本輪廓_v1.7_檢查.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7_%E6%AA%A2%E6%9F%A5.json |
| world/日本輪廓_v1.7_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7_%E7%B4%80%E9%8C%84.json |
| world/日本輪廓_v1.7剛體C2_半島補格紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7%E5%89%9B%E9%AB%94C2_%E5%8D%8A%E5%B3%B6%E8%A3%9C%E6%A0%BC%E7%B4%80%E9%8C%84.json |
| world/日本輪廓_v1.7剛體_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%97%A5%E6%9C%AC%E8%BC%AA%E5%BB%93_v1.7%E5%89%9B%E9%AB%94_%E7%B4%80%E9%8C%84.json |
| world/格號對照_測試版v1.6_母圖.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%A0%BC%E8%99%9F%E5%B0%8D%E7%85%A7_%E6%B8%AC%E8%A9%A6%E7%89%88v1.6_%E6%AF%8D%E5%9C%96.csv |
| world/水深_ETOPO5_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%B0%B4%E6%B7%B1_ETOPO5_v1.7.json |
| world/水深近岸帶_ETOPO5_v1.8.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E6%B0%B4%E6%B7%B1%E8%BF%91%E5%B2%B8%E5%B8%B6_ETOPO5_v1.8.json |
| world/範圍_測試版v1.6.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E7%AF%84%E5%9C%8D_%E6%B8%AC%E8%A9%A6%E7%89%88v1.6.json |
| world/範圍_測試版v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E7%AF%84%E5%9C%8D_%E6%B8%AC%E8%A9%A6%E7%89%88v1.7.json |
| world/範圍_測試版v1.8.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E7%AF%84%E5%9C%8D_%E6%B8%AC%E8%A9%A6%E7%89%88v1.8.json |
| world/覆蓋_查無_v1.7全圖.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E8%A6%86%E8%93%8B_%E6%9F%A5%E7%84%A1_v1.7%E5%85%A8%E5%9C%96.json |
| world/覆蓋_查無_v1.8全圖.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E8%A6%86%E8%93%8B_%E6%9F%A5%E7%84%A1_v1.8%E5%85%A8%E5%9C%96.json |
| world/高麗_v1.7_紀錄.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E9%AB%98%E9%BA%97_v1.7_%E7%B4%80%E9%8C%84.json |
| world/高麗取樣_v9.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E9%AB%98%E9%BA%97%E5%8F%96%E6%A8%A3_v9.npz |
| world/高麗海岸線_v9平面.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world/%E9%AB%98%E9%BA%97%E6%B5%B7%E5%B2%B8%E7%B7%9A_v9%E5%B9%B3%E9%9D%A2.npz |
| world_src/boundary.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/boundary.json |
| world_src/boundary_v4.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/boundary_v4.json |
| world_src/boundary_v5.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/boundary_v5.json |
| world_src/dem_west_basemap4.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/dem_west_basemap4.npz |
| world_src/etopo1_west73_80.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/etopo1_west73_80.npz |
| world_src/etopo20.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/etopo20.npz |
| world_src/hexgrid_v4.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/hexgrid_v4.npz |
| world_src/hexgrid_v9.npz | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/hexgrid_v9.npz |
| world_src/ne_10m_geography_regions_polys.geojson | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/ne_10m_geography_regions_polys.geojson |
| world_src/ne_50m_lakes.geojson | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/ne_50m_lakes.geojson |
| world_src/ne_50m_land.geojson | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/ne_50m_land.geojson |
| world_src/ne_50m_rivers_lake_centerlines.geojson | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/world_src/ne_50m_rivers_lake_centerlines.geojson |
| wuchan/物產上圖_v1.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/wuchan/%E7%89%A9%E7%94%A2%E4%B8%8A%E5%9C%96_v1.json |
| wuchan/物產上圖_日本_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/wuchan/%E7%89%A9%E7%94%A2%E4%B8%8A%E5%9C%96_%E6%97%A5%E6%9C%AC_v1.7.json |
| wuchan/物產上圖_高麗_v1.7.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/wuchan/%E7%89%A9%E7%94%A2%E4%B8%8A%E5%9C%96_%E9%AB%98%E9%BA%97_v1.7.json |
| 四角候選_T1010/候選A_修整_四角格.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8A_%E4%BF%AE%E6%95%B4_%E5%9B%9B%E8%A7%92%E6%A0%BC.csv |
| 四角候選_T1010/候選A_修整_摘要.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8A_%E4%BF%AE%E6%95%B4_%E6%91%98%E8%A6%81.json |
| 四角候選_T1010/候選A_修整_角點.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8A_%E4%BF%AE%E6%95%B4_%E8%A7%92%E9%BB%9E.csv |
| 四角候選_T1010/候選A_六角對四角.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8A_%E5%85%AD%E8%A7%92%E5%B0%8D%E5%9B%9B%E8%A7%92.csv |
| 四角候選_T1010/候選A_四角格.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8A_%E5%9B%9B%E8%A7%92%E6%A0%BC.csv |
| 四角候選_T1010/候選A_摘要.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8A_%E6%91%98%E8%A6%81.json |
| 四角候選_T1010/候選B_六角對四角.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8B_%E5%85%AD%E8%A7%92%E5%B0%8D%E5%9B%9B%E8%A7%92.csv |
| 四角候選_T1010/候選B_四角格.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8B_%E5%9B%9B%E8%A7%92%E6%A0%BC.csv |
| 四角候選_T1010/候選B_摘要.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8B_%E6%91%98%E8%A6%81.json |
| 四角候選_T1010/候選C_六角對四角.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8C_%E5%85%AD%E8%A7%92%E5%B0%8D%E5%9B%9B%E8%A7%92.csv |
| 四角候選_T1010/候選C_四角格.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8C_%E5%9B%9B%E8%A7%92%E6%A0%BC.csv |
| 四角候選_T1010/候選C_摘要.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8C_%E6%91%98%E8%A6%81.json |
| 四角候選_T1010/候選D_六角對四角.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8D_%E5%85%AD%E8%A7%92%E5%B0%8D%E5%9B%9B%E8%A7%92.csv |
| 四角候選_T1010/候選D_四角格.csv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8D_%E5%9B%9B%E8%A7%92%E6%A0%BC.csv |
| 四角候選_T1010/候選D_摘要.json | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E5%80%99%E9%81%B8D_%E6%91%98%E8%A6%81.json |
| 四角候選_T1010/掃描_原點軸向80組.tsv | https://raw.githubusercontent.com/maybe-su/xcj4-public/main/map/%E5%9B%9B%E8%A7%92%E5%80%99%E9%81%B8_T1010/%E6%8E%83%E6%8F%8F_%E5%8E%9F%E9%BB%9E%E8%BB%B8%E5%90%9180%E7%B5%84.tsv |

## 說明
- 本庫是私人主庫 maybe-su/xcj4 的公開子集，只放人物與地圖；設計文件、劇本、模擬程式不在這裡。
- 檔案由工作視窗以 tools/sync_public.py 同步；以主庫為準。

# 奧地利《企業重組稅制法》翻譯與研究專案
*Austrian Umgründungssteuergesetz (UmgrStG) Translation & Research Project*

---

## 專案簡介
本專案致力於整理、翻譯並研究奧地利《企業重組稅制法》(Umgründungssteuergesetz, UmgrStG)。  
此法律規範企業於 **合併、分割、改制、注入、實物分離、聯合** 等重組情境下的稅務處理方式，為奧地利稅法體系中專門處理企業組織變動的核心法規。

專案使用 **MkDocs + Docker** 建構可持續維護的法律翻譯與研究平台，並提供中德對照、關鍵詞索引、以及相關國際法比較。

---

## 研究動機
1. **比較法視角**  
   - 奧地利 UmgrStG 作為德語區典型的企業重組稅法，與德國《Umwandlungssteuergesetz》、歐盟合併指令、以及中華民國《企業併購法》具高度比較價值。  
   - 研究重組稅制如何在「中立 vs 優惠」的政策取向間取得平衡。  

2. **國際稅務框架下的挑戰**  
   - BEPS 2.0、OECD Pillar Two (GloBE) 規範下，重組產生的遞延稅負是否納入有效稅率計算，仍存在理論與實務爭議。  
   - 奧地利制度如何處理遞延課稅、損失承繼、跨境重組等問題，對中華民國與亞洲國家稅改具有參考意義。  

3. **法學與實務需求**  
   - 學術層面：提供中文研究者一個可靠的 UmgrStG 翻譯版本。  
   - 實務層面：作為跨境投資、國際稅務諮詢的法律資料來源。  

---

## 專案目標
- **完整翻譯** UmgrStG 條文至繁體中文，並建立對照索引。  
- **建立文件結構**：依章節 (合併、改制、資產注入等) 分檔管理，方便查閱與比較。  
- **提供研究導引**：附加關鍵詞 (德文/中文)、歷史沿革、與其他稅法的關聯。  
- **技術支持**：透過 MkDocs + Docker 部署網站，支援全文檢索與導航。  

---

## 專案結構
```plaintext
Austrian-UmgrStG-zh/
│── docs/
│   ├── index.md                 # 首頁總覽
│   ├── legal/umgrstg/           # 法律翻譯分章
│   │   ├── _index.md
│   │   ├── part1-general.md
│   │   ├── part2-1-verschmelzung.md
│   │   ├── part2-2-umwandlung.md
│   │   ├── part2-3-einbringung.md
│   │   ├── part2-4-realteilung.md
│   │   ├── part2-5-zusammenschluss.md
│   │   ├── part2-6-spaltung.md
│   │   ├── part3-supplement.md
│   │   ├── part4-amendments.md
│   │   └── part5-conclusion.md
│   └── references/
│       ├── related-tax-laws.md
│       └── bibliography.md
│── mkdocs.yml                   # MkDocs 設定檔
│── docker-compose.yml           # Docker 啟動環境
│── requirements.txt             # Python 套件需求 (若需)
└── README.md                    # 本文件
```

---

## 使用方式

### 本地開發
```bash
docker compose up
# 預設 http://localhost:8000
```

### 生成靜態網站
```bash
mkdocs build
```

### 清理快取
```bash
docker compose down -v
```

---

## 法律關鍵詞對照 (示例)

| 德文            | 中文翻譯 | 備註             |
|-----------------|----------|------------------|
| Verschmelzung   | 合併     | 企業合併         |
| Umwandlung      | 改制     | 公司形態轉換     |
| Einbringung     | 資產注入 | 特定資產注入法人 |
| Realteilung     | 實物分離 | 公司資產分攤     |
| Zusammenschluss | 聯合     | 合作型重組       |
| Spaltung        | 分割     | 股份公司分拆     |

---

## 未來研究方向
- UmgrStG 與中華民國《企業併購法》的制度比較。  
- 遞延課稅機制在 Pillar Two GloBE 有效稅率計算下的定位。  
- 重組稅制中的 **稅捐負擔能力原則 (Leistungsfähigkeitsprinzip)** 與優惠界線。  
- 跨境重組與歐盟合併指令的協調問題。  

---

## 參考文獻
- Doralt, *Steuerrecht* (Manz, 2024)  
- Doralt/Ruppe, *Grundriss des österreichischen Steuerrechts I–II* (2019)  
- Unger/Vock, *Casebook Steuerrecht* (Facultas, 2018)  
- Fröhlich/Unger, *Steuerrecht graphisch dargestellt* (LexisNexis, 2019)  
- OECD, *Pillar Two Global Anti-Base Erosion Model Rules* (2021)  
- EU Merger Directive (2009/133/EC)  

---

## 授權
本專案以 **CC BY-SA 4.0** 釋出，譯文與研究成果可自由使用，但需保留來源並以相同方式分享。
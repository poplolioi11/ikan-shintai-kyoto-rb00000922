# 方法 · Methods

本版依館方 IIIF 順序編號，涵蓋 2 冊、153 幅。每幅記來源畫布、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。日期、小字命令、任用原因和頁下人名群按可辨原欄記載。弧線及重文符以原面觀察與欄位說明，疑讀用定位及缺字符號保留。淡色背透字未列入正面。草書中的專名與微字仍有未定讀法。

使用本機古籍 OCR 提供候選文字，再逐幅回到原圖核對。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 153 canvases were inspected against the source images with AI assistance. Local OCR suggestions were consulted. Dates, small appointment notes and grouped names retain their visible source columns; grouping curves and repetition signs are described where visible. Faint reverse-side show-through is excluded. Some cursive personal names, office titles and small writing remain uncertain. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000922) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000922/manifest.json)

# 《辨斥醫斷》（田中榮信，天明三年刊，千葉大學附屬圖書館亥鼻分館，國書 300054556） / Benseki idan — A Defence of Idan in Japanese Medical Debate, 1783

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25422548)

本版由 AI 參照原圖補校 1 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《辨斥醫斷》是江戶時代醫家田中榮信以吉益東洞門人身分撰寫的辯論書。凡例說明他為何回應對《醫斷》的批評，正文以問答展開，徵引古書辨析醫理。千葉大學藏天明三年（1783）刊本保留圈點、訓讀小字、序跋與書肆刊記，可用於追索師門傳承、醫學論爭與江戶出版。

全冊 58 幅均有圖源定位，提供含小字的逐欄本和移除行間訓點的漢文閱讀本，含 TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。未經人工全文校訂。

Benseki idan is a defence of Idan by Tanaka Eishin, who identifies himself as a pupil of Yoshimasu Tōdō. The preliminary remarks explain his response to critics. Questions and replies draw on earlier writings about medicine. The 1783 edition held at Chiba University preserves reading marks, prefaces, closing texts and bookseller information for the study of medical debate and publishing in Edo Japan.

The dataset maps all 58 frames to the scans, with a marked transcription and a separate reading edition in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. No full human collation.

**v0.2.1** · [本版 GitHub](https://github.com/poplolioi11/chiba-300054556-benseki-idan/releases/tag/v0.2.1) · [系列 DOI](https://doi.org/10.5281/zenodo.25421921) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054556) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054556/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054556-benseki-idan)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 4 幅左面起序，至第 7 幅右面末。第 7 幅左面起凡例。第 8 幅左面見卷題、撰校者與正文。
- 第 53 幅右面收正文末，第 53 幅左面至第 55 幅另有題記。第 55 幅左面印框下有「無印者」「為偽刻」，第 56 幅右面有天明三年刊記。
- 圈點、夾註和返點可能挨在一起。篇前篇後的行草、刻印與後添墨跡請對照館藏影像。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略訓點，雙行小註合讀，原有疑讀照留。○ 代表書中圈點，、代表短頓點。均照原書，不另加現代句讀。 共 901 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。閱讀本去除訓讀符號，原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The preface starts at 004 L and the editorial remarks at 007 L. The main text begins at 008 L. See 053–056 for the closing texts, seal frame and imprint. R and L mark faces. Columns are numbered from right to left. For the complete marked text, consult columns.txt or book.json. The reading text and PDF omit bracketed glosses. Marks 〖 〗 indicate uncertain readings and □ marks illegible text. The edition uses Unicode kanbun marks. Small text is enclosed in 〔 〕 with ｜ between parallel parts.

- 原刻的句圈在連讀本亦保留。The reading edition retains circle marks in the original. No modern punctuation has been added.
- [眉註索引](marginalia.tsv) 收第 16、21、25、46 幅的右側天頭框眉，位置和小字行數經 AI 逐幅估計。x、y 為左上角像素，w、h 為寬及高，依 view_width、view_height 與原圖尺寸的比例換算。文字與其他頁面資訊同列於 frame_note。
- The marginalia index links four boxed notes above the main text to the scans. Use the indicated image dimensions to scale the estimated pixel coordinates.
- [small-text.tsv](small-text.tsv) 列 6182 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 73 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 69 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份 AI 讀稿分別留存，逐幅核圖檢查異讀、小字、圈點、行草及透印，附訂正、保留與待核紀錄。逐欄本依右至左欄序，保留可辨訓讀符號。連讀本略訓，未新增現代標點。人名、行草與密集訓點請並看原圖。</p><p>Two separate AI readings were checked against each frame, including small print, reading marks, cursive script and show-through. The continuous text omits reading glosses. Check names and small or cursive characters against the scans.</p>

## Notes

<p>「辨斥医断」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 館藏號 30226。出版年採館目及第 56 幅刊記，序跋紀年另見原文。題名另作「弁斥医断」。此為歷史文獻。</p><p>Source DOI 10.20730/300054556, shelfmark 30226. The year refers to the imprint at frame 056. Dates in the introductory and closing texts are retained separately. No source images are distributed. Historical material only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《辨斥醫斷》（田中榮信，天明三年刊，千葉大學附屬圖書館亥鼻分館，國書 300054556） / Benseki idan — A Defence of Idan in Japanese Medical Debate, 1783*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300054556-benseki-idan/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054556-benseki-idan/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).

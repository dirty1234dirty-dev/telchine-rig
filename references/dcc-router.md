# DCC 任務路由

## 什麼時候讀

接到 3D 製作需求，卻不確定該用 Blender、Maya 還是 ZBrush，或不知道某個階段需要什麼輸入、輸出與檢查時讀。選錯工具不會立刻出錯，通常要到 retopo、綁定或匯出才爆。

## 讀完能產出什麼

- 一張階段的工具選擇與理由。
- 每階段的必要輸入、交付輸出與專家檢查點。
- 一條可交接的製作順序。

## 1. 工具性格

| DCC | 強項 | 弱項 | 常見角色 |
|---|---|---|---|
| Blender | 建模、幾何節點、EEVEE／Cycles、腳本自動化、免費 | 大型團隊流程與某些產業標準外掛仍需整合 | 獨立製作、程序化、快速迭代 |
| Maya | 綁定、動畫、XGen、Arnold、大型場景與團隊流程 | 建模手感與授權成本 | 動畫與遊戲工作室的主力 |
| ZBrush | 高密度雕刻、硬表面細節、 polypaint、列印前處理 | 動畫、精確尺寸與工程建模 | 雕刻與細節階段 |

同一個資產可以跨三個 DCC：ZBrush 雕、Blender 或 Maya retopo 與 UV、Maya 綁定動畫、Blender 或 Maya 打燈。跨軟體時，檔案格式與尺度要先講好。

## 2. 階段矩陣

| 階段 | 首選 | 次選 | 必要輸入 | 交付輸出 | 專家檢查 |
|---|---|---|---|---|---|
| Blockout | Blender | Maya、ZBrush | 簡報、正交參考、尺度 | 比例代理、構圖截圖 | 輪廓、比例、鏡頭關係 |
| Modeling | Blender／Maya | ZBrush | Blockout、參考、面數預算 | 乾淨中模、命名 | 輪廓、拓撲、面數 |
| Sculpting | ZBrush | Blender | 基礎網格、解剖與設計參考 | 高模、層、截圖 | 大形、平面、次級細節、對稱 |
| Hard surface | Blender／Maya | ZBrush | 設計圖、尺度、倒角寬度 | 硬表面模型、切割乾淨 | 高光連續、平面、倒角 |
| Retopo | Blender／Maya | ZBrush | 高模、變形需求、面數預算 | 低模、UV 接縫規劃 | 環線、極點、變形、面數 |
| UV／Bake | Blender／Maya | ZBrush | 低模、高模、材質需求 | UV、法線／AO／曲率圖 | 重疊、texel、接縫、法線空間 |
| Texturing／Lookdev | Blender／Maya | ZBrush | UV、材質參考、色彩管理 | 材質、貼圖組、渲染測試 | PBR 數值、反應、色彩空間 |
| Rigging | Maya | Blender | 模型、骨架規格、變形範圍 | 骨架、控制、權重 | 控制命名、極端姿勢、變形 |
| Groom | Maya（XGen） | Blender、ZBrush | 頭皮／衣物、風格參考 | 毛髮、LOD、快取 | 流向、團塊、碰撞、匯出 |
| Animation | Maya | Blender | 綁定、鏡頭、動作參考 | 動畫、playblast | 弧線、重心、滑步、節奏 |
| FX／Geometry nodes | Blender | Maya（Bifrost） | 場景、尺度、效能預算 | 程序化資產、快取 | 可重現、尺度、效能 |
| Lighting／Render | Blender／Maya | — | 場景、色彩管理、鏡頭 | 渲染圖、AOV、合成 | 曝光、光比、噪點、時間 |
| Export | 依目標 | — | 規格表、版本 | FBX／OBJ／Alembic／USD／glTF | 軸向、單位、材質、動畫 |
| Print | Blender／ZBrush | Maya | 實體尺寸、材料、切片器 | 封閉網格、拆分件 | 壁厚、排水、鍵位、尺度 |

## 3. 各階段的重點

### Blockout

- 輸入：企劃或設計圖、正交視圖、場景尺度、鏡頭。
- 輸出：低面數代理、主要量體、比例對照。
- 檢查：剪影是否一眼讀懂；與角色或環境的比例是否正確；鏡頭內是否被裁切。
- 常見錯誤：跳過 blockout 直接做細節，導致比例錯誤無法挽救。

### Modeling

- 輸入：已核可的 blockout、參考圖、面數與風格規格。
- 輸出：中模或低模，命名與層級乾淨。
- 檢查：平面是否平、倒角是否一致、四邊面比例、是否有未合併的重疊點。
- 工具選擇：有機角色偏 Blender 的 subdivision 或 Maya 的 subdiv；建築與道具偏 Blender 的 modifier 堆疊或 Maya 的精確建模。

### Sculpting

- 輸入：基礎網格、解剖與設計參考、細節預算。
- 輸出：高模、細節層、必要時的 polypaint。
- 檢查：大形先於細節；主要平面與轉折清楚；次級細節不搶輪廓；對稱是刻意選擇而非預設。
- 常見錯誤：在錯誤比例上雕細節，retopo 後全部丟失。

### Hard surface

- 輸入：設計圖、實際尺寸、倒角策略。
- 輸出：硬表面模型、切割與倒角乾淨。
- 檢查：每條邊有高光；切割不產生零星碎片；倒角寬度大於後續 bevel 與貼圖需求。
- 工具：Blender 的 boolean＋bevel＋weighted normal 流程快；Maya 的 bevel＋crease 在精確尺度與團隊協作上穩；ZBrush 適合有機硬表面與磨損細節。

### Retopo

- 輸入：高模、變形區、面數預算、UV 接縫策略。
- 輸出：低模、環線、UV 接縫標記。
- 檢查：眼睛、嘴巴、關節有足夠環線；極點避開變形與輪廓；三角面只在剛性或隱藏區；面數符合預算。
- 工具：Blender 的 QuadriFlow remesh 適合靜態或背景，Maya 的 Quad Draw 適合手動控制，ZBrush 的 ZRemesher 適合快速基底再手修。

### UV／Bake

- 輸入：低模、高模、材質與貼圖尺寸、法線空間。
- 輸出：UV、法線、AO、曲率、位置圖。
- 檢查：UV 無重疊、接縫藏在不易見處、texel density 一致、UDIM 編號正確、bake cage 與高低模對位、法線空間與目標引擎一致。
- 常見錯誤：UV 邊距不足導致接縫；法線空間用錯（OpenGL 與 DirectX）；高低模沒有對齊。

### Texturing／Lookdev

- 輸入：UV、材質參考、色彩管理、燈光測試場景。
- 輸出：材質、貼圖組、渲染測試。
- 檢查：金屬／粗糙度數值合理；貼圖色彩空間正確；在不同光下不崩；與鄰近資產一致。
- 工具：Blender 的 shader nodes 適合程序化與快速測試；Maya＋Arnold 適合與渲染流程整合；ZBrush polypaint 適合概念驗證，不取代正式貼圖。

### Rigging

- 輸入：模型、骨架規格、變形範圍、動畫需求。
- 輸出：骨架、控制項、權重、測試姿勢。
- 檢查：控制命名可讀；關節方向一致；極端姿勢不穿模；手指、肩膀、膝蓋、裙擺有對應處理。
- 工具：Maya 是動畫與綁定的主力；Blender 的 armature 適合獨立與中小型專案；ZBrush 不負責綁定。

### Groom

- 輸入：頭皮或衣物區域、風格參考、碰撞物件。
- 輸出：毛髮曲線或卡片、LOD、快取。
- 檢查：流向與團塊；與頭型貼合；不穿過服裝；匯出後在目標端可重建。
- 工具：Maya XGen 適合電影級；Blender hair curves 適合即時與獨立；ZBrush FiberMesh 適合雕刻式毛髮與快速提案。

### Animation

- 輸入：綁定、鏡頭、動作參考、影格率。
- 輸出：動畫、playblast。
- 檢查：重心轉移合理；腳部接觸不滑；弧線與節奏；循環首尾對得上。
- 工具：Maya 為主；Blender 適合獨立與短篇；ZBrush 不參與。

### FX／Geometry nodes

- 輸入：場景尺度、效能預算、碰撞與風場需求。
- 輸出：程序化散佈、破碎、煙火或毛髮節點樹、快取。
- 檢查：可重現（固定種子）；尺度一致；即時預覽效能可接受；匯出或烘焙後不失效。
- 工具：Blender geometry nodes 對散佈與程序化建模最快；Maya Bifrost 適合與既有流程整合。

### Lighting／Render

- 輸入：場景、鏡頭、色彩管理、參考光感、時間預算。
- 輸出：渲染圖、AOV、必要時的合成。
- 檢查：曝光與白平衡；主體與背景的明度分離；高光不爆；陰影有細節；噪點在預算內。
- 工具：Blender Cycles 適合品質與獨立流程；EEVEE 適合即時；Maya＋Arnold 適合團隊與大量資產。

### Export

- 輸入：目標引擎或客戶端規格、版本、單位與軸向。
- 輸出：FBX、OBJ、Alembic、USD、glTF 或 GoZ。
- 檢查：縮放已套用、軸向正確、骨架與動畫完整、材質與貼圖路徑可解析、在目標端實際開啟。
- 常見錯誤：匯出前沒有 apply scale；單位是公分但目標假設公尺；骨架 root 帶著多餘位移。

### Print

- 輸入：實體尺寸、材料、列印方式、切片器。
- 輸出：封閉網格、拆分件、支撐與排水規劃。
- 檢查：封閉且法線一致；壁厚足夠；中空件有排水孔；拆分件有鍵位；尺度以毫米確認。
- 工具：Blender 的 3D Print Toolbox 適合檢查；ZBrush 的 DynaMesh 與 decimation 適合整理；Maya 適合精確尺寸與拆分。

## 4. 跨軟體流程示例（虛構）

```text
ZBrush：雕刻頭像與皺褶，輸出高模
  -> Blender：retopo、UV、bake 法線與 AO
  -> Maya：綁定臉部與頸部，做表情測試
  -> Blender：打燈與 Cycles 測試渲染
  -> 引擎：匯出 FBX，確認骨架與貼圖
```

每一步都保留來源檔與版本。跨軟體不傳「最新版」這種模糊名稱，傳帶版本號的檔案。

## 5. 完成檢查

- [ ] 階段的 DCC 選擇有理由，不是因為順手。
- [ ] 每階段都有輸入、輸出與檢查點。
- [ ] 跨軟體格式、尺度、軸向已約定。
- [ ] 破壞性操作前有版本。
- [ ] 下一個階段能直接使用目前輸出。

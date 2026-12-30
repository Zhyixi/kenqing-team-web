# 立體呈現恢復的素材來源

2026-12-29 恢復原本的立體台灣地圖。主選單與選縣市沿用 2026-12-18 的 Gemini 預生成底圖 shared/art/scenes/taiwan_map.jpg 及對應的深度、光影圖。三份檔案原樣複製，來源雜湊見 assets/volume/source_manifest.json。縣市選取沿用內政部資料處理的 shared/data/taiwan_counties.json。此次沒有重新生成或消費。

2026-12-28：目前玩家預設使用 assets/volume/catalog.json。這批沿用本機既有立體渲染圖、逐格及原開場影片，以程式去背、裁切、提亮、調色和合成；沒有呼叫生成服務、付費API或購買素材。恢復立體呈現不等於新增可旋轉的角色3D模型。

角色來源包括既有黑熊、蔥鴨、水滴、酸民、名嘴、攝影記者及樁腳的立體圖。其他通用職業沿用原有虛構人類群眾圖；支持者重用志工阿姨，鴨鴨助理縮小重用完整蔥鴨家族圖，三種民怨領袖重用既有虛構連帽怨怪的立體圖與已核身體點，不能算新原畫或新增真人映射。招式卡用既有角色與道具組合，不聲稱每張有獨立新插畫。水滴衍生圖改成較明亮的紫色；衍生PNG與原檔分別保留SHA256。

夜市沿用 shared/art/scenes/fig_market_top.jpg 與對應depth/glow，以顯示shader提升暗部並作深度視差。開場沿用 shared/art/story/intro.ogv；正常播放既有影片，9張原片截格只作暖機、跳轉及缺片備援。原有旁白／配樂不因重新封裝就變成此次創作；影片靜音，由既有 intro.ogg 播放唯一可聽音軌。本批戰鬥短音效仍為程式合成。

採用動作以封包 catalog 的 motions 為準，只有經來源／角度／接觸點審查的逐格才會使用。未採用的動作不計完成，不把通用進退位移稱為精細武術，也不把原武器動作稱為徒手武術。

volume-provenance-index.json 列出當次發布的原媒體、衍生素材、來源紀錄及分包SHA256；Volume-restored-sources-*.zip 只含媒體與事實紀錄，不含遊戲程式原碼。去背、調色、合成不是原檔位元組未變，原始本機素材保留且有各自雜湊。來源索引不等於第三方權利已清查完成。

先前 Higgsfield-INK-SOURCE.md、Program-TOKEN-SOURCES.md 及墨線AI來源記錄保留為退回版本歷史；不列為目前玩家採用清單。既有AI內容仍須據實揭露，詳見 AI_DISCLOSURE_DRAFT.md。

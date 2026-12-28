<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>雲林縣無形文化資產及保存技術分布地圖資料庫</title>

  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <link rel="stylesheet" href="https://unpkg.com/leaflet.markercluster@1.5.3/dist/MarkerCluster.css" />
  <link rel="stylesheet" href="https://unpkg.com/leaflet.markercluster@1.5.3/dist/MarkerCluster.Default.css" />

  <style>
    :root {
      --bg-paper: #f7f4ee;
      --surface: #ffffff;
      --primary: #2d4c3b;
      --primary-light: #e6ede9;
      --accent: #a63d2d;
      --text-main: #2a2826;
      --text-muted: #66615b;
      --border: #ddd6ca;
      --shadow: 0 4px 16px rgba(45, 76, 59, 0.12);
      --radius: 12px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif;
      background: var(--bg-paper);
      color: var(--text-main);
      height: 100vh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    header {
      background: var(--primary);
      color: #fff;
      padding: 12px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      z-index: 1000;
      box-shadow: 0 2px 8px rgba(0,0,0,0.15);
    }

    .brand { display: flex; align-items: baseline; gap: 10px; }
    .brand h1 { font-size: 1.2rem; letter-spacing: 0.04em; }
    .brand span { font-size: 0.8rem; opacity: 0.85; }

    .controls { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
    .controls input, .controls select, .btn-toggle {
      padding: 7px 12px;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,0.25);
      background: rgba(255,255,255,0.95);
      color: var(--text-main);
      font-size: 0.88rem;
      outline: none;
    }
    .controls input { width: 200px; }
    .btn-toggle {
      background: var(--accent);
      color: #fff;
      border: none;
      cursor: pointer;
      font-weight: 600;
    }
    .btn-toggle:hover { opacity: 0.9; }

    .filter-bar {
      background: var(--surface);
      padding: 8px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      gap: 8px;
      overflow-x: auto;
      white-space: nowrap;
      z-index: 999;
    }

    .chip {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 5px 12px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--bg-paper);
      color: var(--text-main);
      font-size: 0.84rem;
      cursor: pointer;
    }
    .chip.active { background: var(--primary); color: #fff; border-color: var(--primary); }
    .chip .dot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; }

    main { position: relative; flex: 1; display: flex; overflow: hidden; }
    #map { flex: 1; height: 100%; background: #e9e4d8; }

    #list-panel {
      width: 360px;
      max-width: 100%;
      background: var(--bg-paper);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      overflow-y: auto;
      padding: 14px;
      gap: 10px;
      z-index: 900;
    }
    #list-panel.hidden { display: none; }

    .list-count { font-size: 0.85rem; color: var(--text-muted); padding-bottom: 4px; font-weight: 600; }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 12px;
      cursor: pointer;
    }
    .card:hover { transform: translateY(-2px); box-shadow: var(--shadow); border-color: var(--primary); }
    .card-meta { display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; font-size: 0.78rem; }
    .badge { padding: 2px 8px; border-radius: 6px; color: #fff; font-weight: 600; }
    .card h3 { font-size: 0.98rem; margin-bottom: 4px; color: var(--primary); }
    .card p { font-size: 0.82rem; color: var(--text-muted); line-height: 1.4; }

    #detail-drawer {
      position: absolute;
      top: 16px; right: 16px; bottom: 16px;
      width: 390px;
      max-width: calc(100% - 32px);
      background: var(--surface);
      border-radius: var(--radius);
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      border: 1px solid var(--border);
      z-index: 1100;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      transform: translateX(120%);
      transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }
    #detail-drawer.open { transform: translateX(0); }

    .drawer-header {
      background: var(--primary);
      color: #fff;
      padding: 18px 20px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
    }
    .drawer-title { font-size: 1.25rem; line-height: 1.35; }
    .btn-close {
      width: 32px; height: 32px; border-radius: 50%; border: none;
      background: rgba(255,255,255,0.2); color: #fff; font-size: 1.2rem; cursor: pointer; flex-shrink: 0;
    }
    .btn-close:hover { background: rgba(255,255,255,0.35); }

    .drawer-body { padding: 20px; overflow-y: auto; display: flex; flex-direction: column; gap: 14px; }
    .drawer-tags { display: flex; flex-wrap: wrap; gap: 6px; }
    .tag-outline { font-size: 0.78rem; padding: 3px 9px; border-radius: 6px; border: 1px solid var(--border); background: var(--bg-paper); color: var(--text-main); }

    .info-grid {
      display: grid;
      grid-template-columns: 90px 1fr;
      gap: 10px 12px;
      font-size: 0.9rem;
      background: var(--bg-paper);
      padding: 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      line-height: 1.5;
    }
    .info-label { color: var(--text-muted); font-weight: 600; }

    .custom-pin {
      width: 26px; height: 26px;
      border-radius: 50% 50% 50% 0;
      transform: rotate(-45deg);
      border: 2px solid #fff;
      box-shadow: 0 3px 8px rgba(0,0,0,0.35);
      display: flex; align-items: center; justify-content: center;
    }
    .custom-pin::after {
      content: ""; width: 9px; height: 9px; border-radius: 50%; background: #fff; transform: rotate(45deg);
    }

    .town-label {
      background: transparent;
      border: none;
      box-shadow: none;
      font-size: 0.78rem;
      font-weight: 700;
      color: #2d4c3b;
      text-shadow: 0 0 3px #fff, 0 0 3px #fff, 0 0 5px #fff;
    }

    @media (max-width: 768px) {
      #list-panel { position: absolute; inset: 0; width: 100%; border-right: none; }
      #detail-drawer {
        top: auto; left: 0; right: 0; bottom: 0;
        width: 100%; max-width: 100%; height: 70vh;
        border-radius: 16px 16px 0 0; transform: translateY(105%);
      }
      #detail-drawer.open { transform: translateY(0); }
    }
  </style>
</head>
<body>

  <header>
    <div class="brand">
      <h1>雲林縣無形文化資產分布地圖</h1>
      <span>保存者資料庫（共 68 筆）</span>
    </div>
    <div class="controls">
      <input type="text" id="searchInput" placeholder="搜尋項目、保存者、介紹..." />
      <select id="townshipFilter">
        <option value="ALL">所有鄉鎮市區</option>
      </select>
      <button class="btn-toggle" id="toggleListBtn">展開清單</button>
    </div>
  </header>

  <div class="filter-bar" id="categoryBar"></div>

  <main>
    <aside id="list-panel" class="hidden">
      <div class="list-count" id="listCount"></div>
      <div id="cardContainer" style="display:flex; flex-direction:column; gap:10px;"></div>
    </aside>

    <div id="map"></div>

    <section id="detail-drawer" aria-label="詳細資料">
      <div class="drawer-header">
        <div>
          <div class="drawer-tags" id="d-tags" style="margin-bottom:8px;"></div>
          <h2 class="drawer-title" id="d-name"></h2>
        </div>
        <button class="btn-close" id="closeDrawerBtn" title="關閉">×</button>
      </div>
      <div class="drawer-body">
        <div class="info-grid">
          <div class="info-label">保存者／團體</div><div id="d-preserver"></div>
          <div class="info-label">所屬鄉鎮</div><div id="d-township"></div>
          <div class="info-label">聯絡地址</div><div id="d-address"></div>
          <div class="info-label">參考座標</div><div id="d-coords"></div>
        </div>

        <div id="d-note" style="font-size:0.84rem; color:var(--accent); display:none;"></div>

        <!-- ★ 保存者介紹顯示區塊 -->
        <div id="d-intro-section" style="display:none;">
          <h4 style="color:var(--primary); font-size:0.95rem; margin-bottom:6px;">保存者介紹</h4>
          <p id="d-intro" style="font-size:0.9rem; line-height:1.65; color:var(--text-main); text-align:justify; white-space:pre-line;"></p>
        </div>

        <p style="font-size:0.8rem; color:var(--text-muted); line-height:1.5;">
          ※ 地圖點位目前係依各鄉鎮市區中心座標加上微幅偏移呈現，以避免同鄉鎮多筆資料重疊；未來可替換為各地址之精確經緯度。
        </p>
      </div>
    </section>
  </main>

  <!-- Leaflet、MarkerCluster 與 TopoJSON 套件 -->
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script src="https://unpkg.com/leaflet.markercluster@1.5.3/dist/leaflet.markercluster.js"></script>
  <script src="https://unpkg.com/topojson-client@3"></script>

  <script>
    const CATEGORY_COLORS = {
      "傳統表演藝術": "#2d6a4f",
      "傳統工藝": "#c27d28",
      "民俗": "#b53f2f",
      "文化資產保存技術": "#5d5a54",
      "傳統知識與實踐": "#2f6b8a"
    };

    // 內嵌雲林縣 20 鄉鎮市 TopoJSON（來源：taiwan-towns-10009.topo.json）
    const YUNLIN_TOPOJSON = {"type":"Topology","arcs":[[[3683,4291],[-116,9]],[[3567,4300],[-70,-4],[-58,-75],[-70,-27],[-106,-8],[-59,26],[-105,7],[-47,33],[-55,90]],[[2997,4342],[-45,100],[-69,74],[-87,36],[-29,43],[-92,16],[-94,-16],[-90,-75],[-408,3]],[[2083,4523],[17,28],[-76,197],[-1,104],[-72,68],[39,32],[60,112],[127,126],[-6,39],[78,66],[8,76],[118,37],[102,122],[92,152],[9,68],[-47,43],[8,50],[112,34],[60,112],[13,112],[87,-129],[103,-132],[95,-98],[138,-103],[573,-178]],[[3720,5461],[-2,-225],[-59,-21],[-46,-175],[35,-78],[-19,-103],[33,-42],[71,18],[34,-31],[11,-193],[-150,9],[-15,-45],[90,-96],[-20,-39],[0,-149]],[[6996,4563],[48,-73],[-39,-57],[41,-103],[123,-94],[44,77],[67,-156],[89,-22],[-2,-72],[75,20],[46,-67],[89,-36],[43,-42],[51,3],[112,-46],[54,14]],[[7837,3909],[21,-129],[51,-34],[-27,-48],[38,-117],[-4,-99],[25,-29],[-26,-80],[7,-70],[-29,-60]],[[7893,3243],[-70,16],[-70,92],[-58,124],[-47,32],[-23,57],[-75,97],[-82,-1],[-163,-46],[-29,24],[-198,-12],[16,-91],[-82,-40],[-41,88],[-57,-8],[-74,-42],[11,-57],[61,-25],[-6,-58],[-72,-114],[-81,29],[-78,-2],[-70,24],[-28,-40],[13,-72],[38,-44],[-51,-187]],[[6577,2987],[-114,62],[-123,50],[-39,76],[-49,6],[-28,164],[-71,68],[-28,91],[48,50],[-19,73],[-48,25],[-30,118],[25,99],[28,38],[-49,85],[31,67]],[[6111,4059],[63,64]],[[6174,4123],[96,22],[231,97],[45,107],[159,70],[88,18],[63,90],[140,36]],[[6577,2987],[-9,-42],[36,-65],[-108,-1],[-44,-68],[-88,1],[-33,-65],[-85,-23],[-40,20]],[[6206,2744],[-79,18],[-81,-26],[-46,38],[-39,-76],[-87,31],[-124,-36]],[[5750,2693],[-5,37],[77,426],[-47,53],[-130,-16],[-12,50],[-90,81],[-60,-15],[-46,-45],[-33,29],[-128,-14],[-14,47],[-80,-7],[-63,86]],[[5119,3405],[76,150],[46,-20],[200,-10],[53,-22],[67,15],[57,83],[54,37],[46,67],[86,63],[88,10],[31,45],[-45,115],[47,68],[98,9],[88,44]],[[4760,4365],[95,11],[46,-24],[112,4],[111,-19]],[[5124,4337],[65,-14],[41,-46],[158,-24],[224,-1],[-9,71],[149,-6],[57,42],[88,-15]],[[5897,4344],[77,13],[101,-7],[-27,-90],[106,-95],[20,-42]],[[5119,3405],[-59,-114],[-56,-44]],[[5004,3247],[-42,175],[-86,-17],[-40,75],[74,168],[-189,12],[4,-47],[-80,5],[-36,36],[8,82],[33,53],[5,105],[-108,8],[10,240],[27,54],[60,-48],[54,49],[-65,100],[-21,74]],[[4612,4371],[148,-6]],[[6296,5144],[-140,-237],[-43,10],[-161,-5],[-97,-49],[47,-130],[-17,-197],[12,-192]],[[5124,4337],[61,64],[64,8],[-10,80],[71,9],[-86,74],[69,42],[24,59],[-20,70],[-102,49],[-10,38],[85,115],[-8,69],[23,336],[43,-11],[38,58],[125,47]],[[5491,5444],[57,-50],[75,-17],[209,-102],[96,-36],[186,-42],[182,-53]],[[5004,3247],[-107,-81],[-134,-167]],[[4763,2999],[-78,31],[-74,-1],[-240,-94],[-163,-28],[-7,164],[28,91],[-35,122],[-20,165],[47,45],[-101,117]],[[4120,3611],[-15,29],[16,120],[69,-13],[-43,106],[71,-7],[19,151],[46,9],[8,114],[49,4],[-11,115],[-94,-1],[-81,18],[-97,100]],[[4057,4356],[24,39],[94,3],[80,-30],[58,-51],[51,18],[109,-14],[139,50]],[[3473,2745],[126,-23],[73,-32],[-21,-137],[65,0],[-2,-117],[138,-27],[-2,-44],[83,-6],[5,-35],[108,-6],[85,-52],[-6,-111]],[[4125,2155],[-20,-18],[-6,-182],[-75,-72],[-80,-26],[-104,37],[-63,-50],[47,-102],[-49,-22],[-109,24],[-60,-9],[-42,-40],[20,-145],[-51,-48],[-118,-54]],[[3415,1448],[-32,24],[-37,117],[20,142],[57,93],[-84,84],[-58,14],[-43,44],[2,80],[59,16],[38,76],[-32,73],[44,181],[-91,118],[40,181]],[[3298,2691],[66,-3],[2,65],[107,-8]],[[7893,3243],[-46,-57],[-68,-185],[3,-122],[-75,-115],[-4,-78],[27,-116],[54,-27],[40,70],[78,90],[104,-32],[-27,-181],[88,-38],[31,-45],[97,-16],[105,24],[71,-2],[30,106],[67,31],[64,-5],[101,-40],[110,54],[-13,99],[68,30],[64,-116],[84,-55],[2,-105],[-77,-103],[48,-65],[49,-27],[-32,-56],[48,-126],[-20,-111],[46,-85],[-95,-12],[-48,23],[-77,-41],[-103,43],[-5,51],[-58,-8],[-126,21],[-102,-28],[-58,-44],[-56,-11],[-67,112],[-123,-32],[-32,-49],[-88,-6],[-37,56],[-53,27],[68,66],[-23,74],[23,67],[-42,14],[-182,-51],[-66,10],[-76,-94],[-43,17],[-69,-39],[-40,23],[-83,-13],[-60,30],[-73,1],[-31,-38],[-117,10],[-70,64],[-64,21],[-96,-3],[-15,53],[-240,27],[-90,74],[-18,42],[-127,120],[-90,119],[-47,98],[14,71],[-19,40]],[[5750,2693],[-96,-13],[-63,-41],[-59,45],[-79,11],[-38,-64],[-114,-65],[-22,-45],[-96,13],[-24,86],[-52,-55],[-37,37],[-75,19],[-3,105],[-67,-6],[21,-75],[-195,-86],[-83,-160],[-106,-6],[-56,-24]],[[4506,2369],[32,101],[31,21],[140,306],[54,202]],[[7276,5016],[-95,-173],[-90,-55],[-36,-73],[-57,-29],[-2,-123]],[[6296,5144],[192,-11],[71,29],[193,-1],[116,-43],[159,-26],[163,-63],[86,-13]],[[7276,5016],[259,4],[221,-36],[88,-41],[100,-185],[91,-281],[-17,-79],[-2,-123],[17,-68],[-137,23],[-59,-145],[23,-63],[-23,-113]],[[4760,4365],[29,244],[-81,48],[-238,81],[-73,17],[24,129],[66,-40],[31,64],[-68,84],[-133,35],[25,175],[-50,48],[29,101],[-9,115]],[[4312,5466],[116,14],[124,77],[152,0],[336,-31],[99,9],[79,45],[100,0],[78,-47],[95,-89]],[[4057,4356],[-103,18],[-104,-21],[-39,-43],[-128,-19]],[[3720,5461],[74,-23],[101,-4],[204,32],[213,0]],[[3567,4300],[-6,-205],[-24,-33],[1,-81],[-50,-22],[-35,-59],[-19,-154],[-91,-8],[-27,-118],[41,-47],[65,36],[111,-34],[14,-82],[72,46],[69,-37],[65,15],[20,-50]],[[3773,3467],[-46,-63],[-125,-48],[-77,49],[-56,-29],[-47,-85]],[[3422,3291],[-88,-6],[-67,-100],[-62,-44],[-42,-66],[-98,17],[-80,-54],[-57,-5],[-128,63],[-100,-2]],[[2700,3094],[49,192],[-25,36],[17,79],[80,-6],[42,198],[20,51],[-104,89],[31,21],[20,93],[29,7],[23,98],[81,23],[36,92],[-23,55],[9,57],[-52,70],[64,93]],[[4120,3611],[-75,31],[-76,-12],[-97,-51],[-99,-112]],[[4506,2369],[-8,-70],[-73,-105],[-39,-24],[-163,-31],[-98,16]],[[3473,2745],[-18,97],[4,107],[-59,99],[-15,86],[32,62],[5,95]],[[3415,1448],[-62,-192],[-37,-8],[-67,48],[-89,181],[-143,-26],[-29,-81],[25,-88],[37,-236],[-5,-35],[-92,-88],[-196,-49],[-220,108],[-121,12],[-63,-37],[-91,-3],[12,61]],[[2274,1015],[22,94]],[[2296,1109],[41,50]],[[2337,1159],[21,47]],[[2358,1206],[7,24],[17,0],[23,1],[60,-20],[-5,17],[5,3],[0,2],[0,5],[0,6],[-2,4],[19,6],[0,158]],[[2482,1412],[34,80],[-67,-19],[10,116],[7,11],[18,5],[1,1],[2,1],[1,1],[1,3],[1,1],[6,9],[0,2],[2,4],[2,9],[21,39],[16,64],[0,1],[1,3],[3,8],[8,22],[-6,19],[-2,3],[-1,1],[-1,0],[-2,1],[-1,0],[-11,3],[-3,2],[-2,0],[-2,1],[-22,6],[-38,31],[3,10],[1,4],[3,6],[1,3],[1,3],[2,3],[9,24],[-13,20],[-1,9],[1,1],[0,2],[2,2],[1,1],[0,1],[66,25]],[[2534,1954],[46,-6]],[[2580,1948],[73,118]],[[2653,2066],[48,192],[101,52],[17,59],[59,10],[129,120],[45,17],[55,100],[20,117],[58,9],[113,-51]],[[2700,3094],[-176,46],[-122,107],[-31,8],[-152,182],[-13,39],[90,177],[12,46]],[[2308,3699],[-48,31]],[[2260,3730],[-144,-5],[-80,-17],[-106,-49],[-173,-139]],[[1757,3520],[53,64],[19,214],[113,125],[-5,58],[122,324],[12,198],[12,20]],[[2260,3730],[48,-31]],[[2653,2066],[-57,36]],[[2596,2102],[-89,37]],[[2507,2139],[-17,16],[-11,7],[-10,11],[-2,2],[-4,8],[-3,5],[-2,5],[10,8],[8,63],[-4,0],[-3,1],[-2,0],[-2,1],[-1,0],[-2,1],[-1,0],[0,1],[4,14],[17,9],[27,34]],[[2509,2325],[3,54],[-34,50]],[[2478,2429],[20,74],[-16,2],[-4,0],[-2,0],[-2,1],[-2,0],[-45,28],[-131,38],[-92,1],[-1,0],[0,1],[2,7],[0,2],[1,2],[0,2],[1,5],[2,11],[1,6],[1,2],[1,4],[2,10],[6,12],[1,4],[1,2],[1,2],[2,5],[0,1],[0,1],[-1,0],[-1,0],[-5,0],[-15,-1],[-17,-1],[-46,-14],[-37,12],[-36,11],[-9,2],[-1,0],[-2,1],[-2,1],[10,41],[1,2],[0,2],[1,5],[-1,14],[1,12],[11,25],[-24,5],[-6,1],[-4,1],[-24,6],[-35,3],[-49,-57],[-2,-56]],[[1932,2667],[0,-7]],[[1932,2660],[-95,-68],[-26,-47],[-2,0],[-27,9],[-38,4],[-15,-2],[-9,-1],[-6,-1],[-3,0],[-1,0],[14,161],[-47,35],[-40,-142],[-32,-35],[-61,-2],[-64,69],[-47,90],[6,49],[110,101],[44,129],[93,217],[49,246],[22,48]],[[1026,1160],[119,-56],[54,-69],[-21,-70],[-122,17],[-11,-46],[-73,-19],[-19,-62],[-79,-12],[8,-158],[-63,28],[-10,-133],[-32,-63],[-86,54],[-103,-88],[-187,34],[-47,-95],[-37,-31],[20,-153],[-113,-19],[18,131],[-87,-46],[-25,-55],[103,-187],[-7,-62],[-89,118],[-45,121],[-92,78],[42,104],[128,83],[64,79],[141,107],[124,76],[206,170],[40,14],[71,78],[34,2],[81,80],[95,50]],[[1250,1413],[136,-159],[-40,-46],[-100,21],[-20,-109],[-64,93],[-13,49],[69,129],[32,22]],[[1652,1486],[51,-47],[-53,-129],[-56,29],[-16,115],[74,32]],[[1651,1724],[-18,-70],[-65,7],[-36,-93],[-76,-44],[-15,-37],[-69,-24],[-16,-79],[-54,60],[16,60],[88,112],[94,12],[55,92],[96,4]],[[2478,2429],[34,-50],[-3,-54]],[[2509,2325],[-27,-34],[-17,-9],[-4,-14],[0,-1],[1,0],[2,-1],[1,0],[2,-1],[2,0],[3,-1],[4,0],[-8,-63],[1,-28],[6,-6],[4,-5],[11,-7],[17,-16]],[[2507,2139],[89,-37]],[[2596,2102],[46,-39],[-62,-115]],[[2580,1948],[-46,6]],[[2534,1954],[-66,-25],[0,-1],[-1,-1],[-2,-2],[0,-2],[-1,-1],[1,-9],[13,-20],[-9,-24],[-2,-3],[-1,-3],[-1,-3],[-3,-6],[-1,-4],[-3,-10],[30,-22],[8,-9],[22,-6],[2,-1],[2,0],[3,-2],[11,-3],[1,0],[2,-1],[1,0],[1,-1],[2,-3],[6,-19],[-8,-22],[-3,-8],[-1,-3],[0,-1],[-16,-64],[-21,-39],[-2,-9],[-2,-4],[0,-2],[-9,-14],[-2,-1],[-1,-1],[-18,-5],[-7,-11],[4,-41],[-14,-75],[33,-61]],[[2482,1412],[0,-158],[-19,-6],[2,-4],[0,-6],[0,-5],[0,-2],[-5,-3],[5,-17],[-24,5],[-36,15],[-47,-25]],[[2358,1206],[-21,-47]],[[2337,1159],[-41,-50]],[[2296,1109],[-22,-94]],[[2274,1015],[-30,-61],[-175,106],[-103,-19],[-151,75],[-4,79],[59,78],[-20,71],[-85,108],[-26,79],[6,130],[40,192],[-32,14],[12,277],[35,85],[-62,21],[10,131],[-13,87],[-76,14],[6,54],[17,13],[27,1],[1,0],[0,3],[0,1],[34,4],[38,-4],[5,-1],[22,-8],[2,0],[26,47],[95,68]],[[1932,2660],[0,7]],[[1932,2667],[2,56],[49,57],[35,-3],[24,-6],[4,-1],[6,-1],[24,-5],[-11,-25],[-1,-12],[1,-14],[-1,-5],[0,-2],[-1,-2],[-10,-41],[2,-1],[2,-1],[1,0],[9,-2],[36,-11],[37,-12],[46,14],[17,1],[15,1],[5,0],[2,0],[0,-1],[0,-1],[-2,-5],[-1,-2],[-1,-2],[-1,-4],[-6,-12],[-2,-10],[-1,-4],[-1,-2],[-1,-6],[-2,-11],[-1,-5],[0,-2],[-1,-2],[0,-2],[-2,-7],[0,-1],[1,0],[2,0],[3,0],[4,0],[7,0],[15,6],[61,-7],[131,-38],[45,-28],[2,0],[2,-1],[2,0],[4,0],[16,-2],[-20,-74]]],"bbox":[119.99689695800005,23.443821020000062,120.73598446400001,23.86622234500004],"transform":{"scale":[0.00008202968990010673,0.00006923476889034222],"translate":[119.99689695800005,23.443821020000062]},"objects":{"map":{"type":"GeometryCollection","geometries":[{"arcs":[[0,1,2,3,4]],"type":"Polygon","properties":{"id":"10009130","name":"麥寮鄉"}},{"arcs":[[5,6,7,8,9,10]],"type":"Polygon","properties":{"id":"10009010","name":"斗六市"}},{"arcs":[[-9,11,12,13,14]],"type":"Polygon","properties":{"id":"10009020","name":"斗南鎮"}},{"arcs":[[15,16,17,-10,-15,18,19,20]],"type":"Polygon","properties":{"id":"10009030","name":"虎尾鎮"}},{"arcs":[[21,-17,22,23]],"type":"Polygon","properties":{"id":"10009040","name":"西螺鎮"}},{"arcs":[[-20,24,25,26,27]],"type":"Polygon","properties":{"id":"10009050","name":"土庫鎮"}},{"arcs":[[28,29,30,31]],"type":"Polygon","properties":{"id":"10009060","name":"北港鎮"}},{"arcs":[[32,-12,-8]],"type":"Polygon","properties":{"id":"10009070","name":"古坑鄉"}},{"arcs":[[33,34,-25,-19,-14]],"type":"Polygon","properties":{"id":"10009080","name":"大埤鄉"}},{"arcs":[[35,-11,-18,-22,36]],"type":"Polygon","properties":{"id":"10009090","name":"莿桐鄉"}},{"arcs":[[-6,-36,37]],"type":"Polygon","properties":{"id":"10009100","name":"林內鄉"}},{"arcs":[[-23,-16,38,39]],"type":"Polygon","properties":{"id":"10009110","name":"二崙鄉"}},{"arcs":[[-39,-21,-28,40,-5,41]],"type":"Polygon","properties":{"id":"10009120","name":"崙背鄉"}},{"arcs":[[42,43,44,45,-2]],"type":"Polygon","properties":{"id":"10009140","name":"東勢鄉"}},{"arcs":[[-27,46,-43,-1,-41]],"type":"Polygon","properties":{"id":"10009150","name":"褒忠鄉"}},{"arcs":[[-26,-35,47,-29,48,-44,-47]],"type":"Polygon","properties":{"id":"10009170","name":"元長鄉"}},{"arcs":[[-31,49,50,51,52,53,54,55,56,57]],"type":"Polygon","properties":{"id":"10009200","name":"水林鄉"}},{"arcs":[[-46,58,59,60,61,-3]],"type":"Polygon","properties":{"id":"10009160","name":"臺西鄉"}},{"arcs":[[-61,62,-59,-45,-49,-32,-58,63,64,65,66,67,68,69]],"type":"Polygon","properties":{"id":"10009180","name":"四湖鄉"}},{"arcs":[[[70]],[[71]],[[72]],[[73]],[[74,75,76,77,78,79,80,81,82,83,84,85,86]]],"type":"MultiPolygon","properties":{"id":"10009190","name":"口湖鄉"}}]}}};

    // ★ 每筆資料最後已加上 "intro": "" 欄位，直接填入文字即可在右側顯示
    const ICH_DATA = [
      {"id":"YL-001","name":"布袋戲","category":"傳統表演藝術","township":"虎尾鎮","lat":23.7087,"lng":120.4359,"preserver":"黃俊雄","address":"雲林縣土庫鎮溪邊里竹寮52-18號(金光多媒體國際有限公司)","note":"","intro":"(範例)民國58年黃俊雄進入台視公司，以《雲州大儒俠》播出四、五百多集而風靡全台，後來因推行國語及妨礙工商作息的政令影響而停播。九○年代的霹靂、天宇等電視多媒體布袋戲運用電腦動畫演出的超想像空間，滿足了時下青年學子追求科幻刺激的感官需求。"},
      {"id":"YL-002","name":"布袋戲","category":"傳統表演藝術","township":"西螺鎮","lat":23.8001,"lng":120.4648,"preserver":"林宗男","address":"雲林縣西螺鎮七座里55號","note":"","intro":""},
      {"id":"YL-003","name":"布袋戲","category":"傳統表演藝術","township":"四湖鄉","lat":23.61544,"lng":120.23762,"preserver":"吳福訓","address":"雲林縣四湖鄉鹿場村下鹿場路56號","note":"","intro":""},
      {"id":"YL-004","name":"布袋戲","category":"傳統表演藝術","township":"西螺鎮","lat":23.79702,"lng":120.4645,"preserver":"昇平五洲園","address":"未提供地址","note":"","intro":""},
      {"id":"YL-005","name":"開路鼓樂","category":"傳統表演藝術","township":"北港鎮","lat":23.5681,"lng":120.3042,"preserver":"李春生(歿)","address":"雲林縣北港鎮益安路160巷10號","note":"含已故保存者註記","intro":""},
      {"id":"YL-006","name":"開路鼓樂","category":"傳統表演藝術","township":"北港鎮","lat":23.56959,"lng":120.30258,"preserver":"戴國勝","address":"未提供地址","note":"","intro":""},
      {"id":"YL-007","name":"北港金聲順開路鼓","category":"傳統表演藝術","township":"北港鎮","lat":23.56502,"lng":120.3039,"preserver":"社團法人雲林金聲順古樂協會","address":"雲林縣北港鎮公民路21號","note":"","intro":""},
      {"id":"YL-008","name":"白鶴獅陣","category":"傳統表演藝術","township":"北港鎮","lat":23.57078,"lng":120.30692,"preserver":"雲林縣老塗獅藝陣文化發展協會","address":"雲林縣北港鎮大同路120號","note":"","intro":""},
      {"id":"YL-009","name":"龍鳳獅陣","category":"傳統表演藝術","township":"北港鎮","lat":23.5673,"lng":120.29987,"preserver":"吳登興","address":"雲林縣北港鎮館前街12號","note":"","intro":""},
      {"id":"YL-010","name":"轎前吹","category":"傳統表演藝術","township":"北港鎮","lat":23.56448,"lng":120.30752,"preserver":"蘇仁義","address":"雲林縣北港鎮中和里新興街20號","note":"","intro":""},
      {"id":"YL-011","name":"車鼓陣","category":"傳統表演藝術","township":"土庫鎮","lat":23.6765,"lng":120.3921,"preserver":"吳現山","address":"雲林縣土庫鎮崙內里崙內8號","note":"","intro":""},
      {"id":"YL-012","name":"車鼓陣","category":"傳統表演藝術","township":"土庫鎮","lat":23.67799,"lng":120.39048,"preserver":"吳鳳珠","address":"雲林縣土庫鎮石廟里復興路87巷16號","note":"","intro":""},
      {"id":"YL-013","name":"開路鼓","category":"傳統表演藝術","township":"北港鎮","lat":23.57343,"lng":120.30469,"preserver":"北港聖震聲開路鼓","address":"未提供地址","note":"","intro":""},
      {"id":"YL-014","name":"木雕","category":"傳統工藝","township":"未註明","lat":23.68,"lng":120.38,"preserver":"張文議(歿)","address":"未提供地址","note":"含已故保存者註記","intro":""},
      {"id":"YL-015","name":"粧佛","category":"傳統工藝","township":"北港鎮","lat":23.56463,"lng":120.29963,"preserver":"陳明洲","address":"雲林縣北港鎮民生路56號","note":"","intro":""},
      {"id":"YL-016","name":"粧佛","category":"傳統工藝","township":"虎尾鎮","lat":23.71019,"lng":120.43428,"preserver":"林朝金","address":"632雲林縣虎尾鎮林森路一段558號","note":"","intro":""},
      {"id":"YL-017","name":"粧佛","category":"傳統工藝","township":"四湖鄉","lat":23.6355,"lng":120.2255,"preserver":"丁宗華","address":"654雲林縣四湖鄉四湖村環湖東路263號","note":"","intro":""},
      {"id":"YL-018","name":"粧佛","category":"傳統工藝","township":"北港鎮","lat":23.56651,"lng":120.31021,"preserver":"蔡炯容","address":"雲林縣北港鎮新街里北辰路23巷28號(古笨港玄緣軒)","note":"","intro":""},
      {"id":"YL-019","name":"粧佛","category":"傳統工藝","township":"麥寮鄉","lat":23.7533,"lng":120.2528,"preserver":"林忠輝","address":"麥寮聖藝神佛雕刻舖 / 雲林縣麥寮鄉麥豐村22鄰新興路89號","note":"","intro":""},
      {"id":"YL-020","name":"粧佛","category":"傳統工藝","township":"北港鎮","lat":23.57407,"lng":120.30129,"preserver":"蘇榮凌","address":"未提供地址","note":"","intro":""},
      {"id":"YL-021","name":"交趾陶","category":"傳統工藝","township":"斗六市","lat":23.7078,"lng":120.5435,"preserver":"吳榮","address":"雲林縣斗六市成功路198號","note":"","intro":""},
      {"id":"YL-022","name":"交趾陶","category":"傳統工藝","township":"斗六市","lat":23.70929,"lng":120.54188,"preserver":"葉星佑","address":"斗六巿文化路788巷74號1樓","note":"","intro":""},
      {"id":"YL-023","name":"錫工藝","category":"傳統工藝","township":"北港鎮","lat":23.56129,"lng":120.30465,"preserver":"蔡榮山(歿)","address":"北港鎮慶華街23巷5號","note":"含已故保存者註記","intro":""},
      {"id":"YL-024","name":"錫工藝","category":"傳統工藝","township":"北港鎮","lat":23.57282,"lng":120.30956,"preserver":"蔡明堂","address":"雲林縣北港鎮民政路112號永豐錫店","note":"","intro":""},
      {"id":"YL-025","name":"傳統彩繪","category":"傳統工藝","township":"水林鄉","lat":23.5736,"lng":120.2464,"preserver":"洪平順","address":"雲林縣水林鄉山腳村蕃東路87號","note":"","intro":""},
      {"id":"YL-026","name":"傳統彩繪","category":"傳統工藝","township":"台南仁德區","lat":22.9718,"lng":120.2517,"preserver":"許良進","address":"台南巿仁德區仁義里正義路98號","note":"","intro":""},
      {"id":"YL-027","name":"剪黏工藝","category":"傳統工藝","township":"北港鎮","lat":23.56817,"lng":120.29688,"preserver":"許哲彥","address":"雲林縣北港鎮崇德街14巷3號","note":"","intro":""},
      {"id":"YL-028","name":"剪黏工藝","category":"傳統工藝","township":"水林鄉","lat":23.57509,"lng":120.24478,"preserver":"許清樹","address":"雲林縣水林鄉海埔村65-3號","note":"","intro":""},
      {"id":"YL-029","name":"剪黏工藝","category":"傳統工藝","township":"北港鎮","lat":23.56213,"lng":120.30927,"preserver":"蘇木山","address":"651雲林縣北港鎮新街里29鄰太平路54巷38之11號","note":"","intro":""},
      {"id":"YL-030","name":"紙塑神像","category":"傳統工藝","township":"北港鎮","lat":23.57573,"lng":120.30417,"preserver":"蔡爾容(歿)","address":"雲林縣北港鎮華勝路485巷12號","note":"含已故保存者註記","intro":""},
      {"id":"YL-031","name":"風箏","category":"傳統工藝","township":"水林鄉","lat":23.57052,"lng":120.2461,"preserver":"侯順政","address":"652雲林縣水林鄉水北村文化路15號","note":"","intro":""},
      {"id":"YL-032","name":"花燈工藝","category":"傳統工藝","township":"北港鎮","lat":23.56422,"lng":120.29713,"preserver":"吳登興","address":"未提供地址","note":"","intro":""},
      {"id":"YL-033","name":"北港朝天宮迎媽祖","category":"民俗","township":"北港鎮","lat":23.56651,"lng":120.31223,"preserver":"財團法人北港朝天宮","address":"雲林縣北港鎮中山路178號","note":"","intro":""},
      {"id":"YL-034","name":"口湖牽水車藏(狀)","category":"民俗","township":"口湖鄉","lat":23.5882,"lng":120.1846,"preserver":"雲林縣萬善同歸牽水狀文化維護協會","address":"雲林縣口湖鄉港東村民主路5號","note":"","intro":""},
      {"id":"YL-035","name":"口湖牽水車藏(狀)","category":"民俗","township":"口湖鄉","lat":23.58969,"lng":120.18298,"preserver":"蚶寮萬善祠管理委員會","address":"653雲林縣口湖鄉臺子村5鄰蚶仔寮126號","note":"","intro":""},
      {"id":"YL-036","name":"口湖牽水車藏(狀)","category":"民俗","township":"口湖鄉","lat":23.58512,"lng":120.1843,"preserver":"下寮仔萬善爺廟管理委員會","address":"雲林縣口湖鄉下崙村2鄰下寮路70-6號","note":"","intro":""},
      {"id":"YL-037","name":"口湖牽水車藏(狀)","category":"民俗","township":"口湖鄉","lat":23.59088,"lng":120.18732,"preserver":"金湖萬善爺廟管理委員會","address":"雲林縣口湖鄉港東村民主路5號","note":"","intro":""},
      {"id":"YL-038","name":"雲林六房媽過爐","category":"民俗","township":"土庫鎮","lat":23.67342,"lng":120.3918,"preserver":"中華民國六房媽會","address":"633雲林縣土庫鎮大同路6巷9號","note":"","intro":""},
      {"id":"YL-039","name":"馬鳴山五年千歲吃飯擔","category":"民俗","township":"褒忠鄉","lat":23.6948,"lng":120.3119,"preserver":"馬鳴山鎮安宮管理委員會","address":"雲林縣褒忠鄉馬鳴村鎮安路31號","note":"","intro":""},
      {"id":"YL-040","name":"馬鳴山五年千歲五年大科","category":"民俗","township":"褒忠鄉","lat":23.69629,"lng":120.31028,"preserver":"馬鳴山鎮安宮管理委員會","address":"雲林縣褒忠鄉馬鳴村鎮安路31號","note":"","intro":""},
      {"id":"YL-041","name":"五股開臺尊王過爐","category":"民俗","township":"四湖鄉","lat":23.63699,"lng":120.22388,"preserver":"五股開臺尊王管理委員會","address":"雲林縣四湖鄉關聖路10號(吳宣揚) / 雲林縣斗六市廣西路86巷7號(曾美玲)","note":"","intro":""},
      {"id":"YL-042","name":"北港進香","category":"民俗","township":"北港鎮","lat":23.57582,"lng":120.30028,"preserver":"財團法人北港朝天宮","address":"雲林縣北港鎮中山路178號","note":"","intro":""},
      {"id":"YL-043","name":"水林蕃薯寮媽元宵夜巡","category":"民俗","township":"水林鄉","lat":23.57628,"lng":120.24912,"preserver":"順天宮","address":"雲林縣水林鄉蕃薯村蕃薯厝102號","note":"","intro":""},
      {"id":"YL-044","name":"北港莊儀團千耳眼爺公","category":"民俗","township":"北港鎮","lat":23.55947,"lng":120.30464,"preserver":"雲林縣莊儀團協會","address":"雲林縣北港鎮中山南路14號","note":"","intro":""},
      {"id":"YL-045","name":"崙背水汴頭跌(跋)米籮","category":"民俗","township":"崙背鄉","lat":23.7595,"lng":120.3532,"preserver":"水汴頭崇賢寺","address":"雲林縣崙背鄉港尾村嘉南23之21號","note":"","intro":""},
      {"id":"YL-046","name":"笨港如性振玄堂八家將","category":"民俗","township":"北港鎮","lat":23.57395,"lng":120.31126,"preserver":"雲林縣五聯境如性振玄堂民俗發展協會","address":"雲林縣北港鎮中正路136號","note":"","intro":""},
      {"id":"YL-047","name":"崙背詔安客庄迎暗境","category":"民俗","township":"崙背鄉","lat":23.76099,"lng":120.35158,"preserver":"水汴頭崇賢寺","address":"雲林縣崙背鄉港尾村嘉南23之21號","note":"","intro":""},
      {"id":"YL-048","name":"北港武財公扶鸞儀典","category":"民俗","township":"北港鎮","lat":23.56871,"lng":120.29519,"preserver":"北港武德宮","address":"雲林縣北港鎮華勝路330號","note":"","intro":""},
      {"id":"YL-049","name":"龍陣","category":"民俗","township":"北港鎮","lat":23.56084,"lng":120.31068,"preserver":"北港新龍團","address":"雲林縣北港鎮義民路209巷5號","note":"","intro":""},
      {"id":"YL-050","name":"西螺福天宮社口媽謁祖進香","category":"民俗","township":"西螺鎮","lat":23.80278,"lng":120.46752,"preserver":"待補","address":"未提供地址","note":"","intro":""},
      {"id":"YL-051","name":"五股開臺尊王－連芳烏紅帽唱班","category":"民俗","township":"未註明","lat":23.68149,"lng":120.37838,"preserver":"待補","address":"未提供地址","note":"","intro":""},
      {"id":"YL-052","name":"五股開臺尊王－聯美保延宮雅和軒","category":"民俗","township":"未註明","lat":23.67692,"lng":120.3797,"preserver":"待補","address":"未提供地址","note":"","intro":""},
      {"id":"YL-053","name":"虎尾中元普度","category":"民俗","township":"虎尾鎮","lat":23.70562,"lng":120.4356,"preserver":"待補","address":"未提供地址","note":"","intro":""},
      {"id":"YL-054","name":"哨角製作技術","category":"文化資產保存技術","township":"北港鎮","lat":23.57749,"lng":120.30363,"preserver":"魏幼謙(歿)","address":"雲林縣北港鎮中興街5號","note":"含已故保存者註記","intro":""},
      {"id":"YL-055","name":"泥作技術","category":"文化資產保存技術","township":"西螺鎮","lat":23.7993,"lng":120.46047,"preserver":"林坤龍","address":"西螺鎮新安里3鄰新社39-10號","note":"","intro":""},
      {"id":"YL-056","name":"藝閣","category":"文化資產保存技術","township":"北港鎮","lat":23.56372,"lng":120.29547,"preserver":"顏三泰","address":"雲林縣北港鎮興南街18號","note":"","intro":""},
      {"id":"YL-057","name":"小木作技術","category":"文化資產保存技術","township":"北港鎮","lat":23.56651,"lng":120.31377,"preserver":"蘇純亮","address":"嘉義縣六腳鄉蘇厝村58號","note":"","intro":""},
      {"id":"YL-058","name":"小木作技術","category":"文化資產保存技術","township":"西螺鎮","lat":23.79648,"lng":120.46812,"preserver":"詹文生","address":"雲林縣西螺鎮七座里2鄰15號","note":"","intro":"（範例介紹）擅長傳統建築小木作工藝，精通鑿花、神龕與廟宇木構件製作，保存重要傳統技術。"},
      {"id":"YL-059","name":"鑿花技術","category":"文化資產保存技術","township":"北港鎮","lat":23.57727,"lng":120.29909,"preserver":"張旭輝","address":"雲林縣北港鎮長安街41號","note":"","intro":""},
      {"id":"YL-060","name":"燈籠工藝","category":"文化資產保存技術","township":"北港鎮","lat":23.55825,"lng":120.30465,"preserver":"林聰賢","address":"雲林縣北港鎮中山路91號","note":"","intro":""},
      {"id":"YL-061","name":"龍獅製作技術","category":"文化資產保存技術","township":"北港鎮","lat":23.57503,"lng":120.31251,"preserver":"吳登興","address":"雲林縣北港鎮館前街12號","note":"","intro":""},
      {"id":"YL-062","name":"大木作技術","category":"文化資產保存技術","township":"北港鎮","lat":23.56917,"lng":120.29392,"preserver":"劉鴻林","address":"嘉義縣六腳鄉蘇厝村4之10號","note":"","intro":""},
      {"id":"YL-063","name":"大木作技術","category":"文化資產保存技術","township":"土庫鎮","lat":23.67918,"lng":120.39482,"preserver":"林山田","address":"雲林縣土庫鎮西平里民生路63號 / 台中市北屯區昌平路三段99巷20號","note":"","intro":""},
      {"id":"YL-064","name":"北港進香起火坩","category":"文化資產保存技術","township":"北港鎮","lat":23.55974,"lng":120.31191,"preserver":"財團法人北港朝天宮","address":"雲林縣北港鎮中山路178號","note":"","intro":""},
      {"id":"YL-065","name":"白鶴獅製作技術","category":"文化資產保存技術","township":"北港鎮","lat":23.57891,"lng":120.30306,"preserver":"黃厚銘","address":"雲林縣北港鎮大同路120號","note":"","intro":""},
      {"id":"YL-066","name":"獅頭製作","category":"文化資產保存技術","township":"西螺鎮","lat":23.80543,"lng":120.46529,"preserver":"鍾進權","address":"雲林縣西螺大園里 11鄰光明東路 6號","note":"","intro":""},
      {"id":"YL-067","name":"傳統彩繪技術","category":"文化資產保存技術","township":"北港鎮","lat":23.56327,"lng":120.29409,"preserver":"黃志偉","address":"未提供地址","note":"","intro":""},
      {"id":"YL-068","name":"四湖廣溝順武堂傳統武術","category":"傳統知識與實踐","township":"四湖鄉","lat":23.641198568935444,"lng":120.15525719574133,"preserver":"雲林縣台灣「順武堂」武術協會","address":"雲林縣四湖鄉廣溝村121號","note":"","intro":""}
    ];

    const map = L.map("map", {
      center: [23.67, 120.36],
      zoom: 11,
      minZoom: 9,
      maxZoom: 18
    });

    // 內政部國土測繪中心臺灣通用電子地圖
    L.tileLayer("https://wmts.nlsc.gov.tw/wmts/EMAP/default/GoogleMapsCompatible/{z}/{y}/{x}", {
      attribution: "© 內政部國土測繪中心",
      maxZoom: 19
    }).addTo(map);

    // 解析內嵌的 TopoJSON 並繪製雲林 20 鄉鎮市界線
    const yunlinGeoJSON = topojson.feature(YUNLIN_TOPOJSON, YUNLIN_TOPOJSON.objects.map);
    L.geoJSON(yunlinGeoJSON, {
      style: {
        color: "#2d4c3b",
        weight: 1.8,
        fillColor: "#2d4c3b",
        fillOpacity: 0.05,
        dashArray: "4 4"
      },
      onEachFeature: (feature, layer) => {
        const name = feature.properties.name || "";
        if (name) {
          layer.bindTooltip(name, {
            permanent: true,
            direction: "center",
            className: "town-label"
          });
        }
      }
    }).addTo(map);

    const markersCluster = L.markerClusterGroup({
      showCoverageOnHover: false,
      maxClusterRadius: 42
    });
    map.addLayer(markersCluster);

    let activeCategory = "ALL";
    let activeTownship = "ALL";
    let searchKeyword = "";

    const searchInput = document.getElementById("searchInput");
    const townshipFilter = document.getElementById("townshipFilter");
    const categoryBar = document.getElementById("categoryBar");
    const listPanel = document.getElementById("list-panel");
    const toggleListBtn = document.getElementById("toggleListBtn");
    const cardContainer = document.getElementById("cardContainer");
    const listCount = document.getElementById("listCount");
    const drawer = document.getElementById("detail-drawer");
    const closeDrawerBtn = document.getElementById("closeDrawerBtn");

    const uniqueTownships = [...new Set(ICH_DATA.map(d => d.township))];
    uniqueTownships.forEach(town => {
      const opt = document.createElement("option");
      opt.value = town;
      const cnt = ICH_DATA.filter(d => d.township === town).length;
      opt.textContent = `${town} (${cnt})`;
      townshipFilter.appendChild(opt);
    });

    function renderCategoryChips() {
      const allChip = document.createElement("button");
      allChip.className = "chip active";
      allChip.textContent = `全部類別 (${ICH_DATA.length})`;
      allChip.onclick = () => selectCategory("ALL", allChip);
      categoryBar.appendChild(allChip);

      Object.entries(CATEGORY_COLORS).forEach(([cat, color]) => {
        const cnt = ICH_DATA.filter(d => d.category === cat).length;
        const chip = document.createElement("button");
        chip.className = "chip";
        chip.innerHTML = `<span class="dot" style="background:${color}"></span>${cat} (${cnt})`;
        chip.onclick = () => selectCategory(cat, chip);
        categoryBar.appendChild(chip);
      });
    }

    function selectCategory(cat, clickedBtn) {
      activeCategory = cat;
      document.querySelectorAll(".chip").forEach(c => c.classList.remove("active"));
      clickedBtn.classList.add("active");
      updateView();
    }

    function createCustomMarker(item) {
      const color = CATEGORY_COLORS[item.category] || "#2d4c3b";
      const icon = L.divIcon({
        className: "",
        html: `<div class="custom-pin" style="background:${color}"></div>`,
        iconSize: [26, 26],
        iconAnchor: [13, 26]
      });
      const marker = L.marker([item.lat, item.lng], { icon });
      marker.bindTooltip(`<b>${item.name}</b><br>${item.preserver}｜${item.township}`, {
        direction: "top",
        offset: [0, -22]
      });
      marker.on("click", () => openDrawer(item));
      return marker;
    }

    function openDrawer(item) {
      const color = CATEGORY_COLORS[item.category] || "#2d4c3b";
      document.getElementById("d-name").textContent = item.name;
      document.getElementById("d-preserver").textContent = item.preserver;
      document.getElementById("d-township").textContent = item.township;
      document.getElementById("d-address").textContent = item.address;
      document.getElementById("d-coords").textContent = `${item.lat.toFixed(4)}, ${item.lng.toFixed(4)}`;

      const noteEl = document.getElementById("d-note");
      if (item.note) {
        noteEl.textContent = `備註：${item.note}`;
        noteEl.style.display = "block";
      } else {
        noteEl.style.display = "none";
      }

      // 處理保存者介紹
      const introSection = document.getElementById("d-intro-section");
      const introEl = document.getElementById("d-intro");
      if (item.intro) {
        introEl.textContent = item.intro;
        introSection.style.display = "block";
      } else {
        introSection.style.display = "none";
      }

      document.getElementById("d-tags").innerHTML = `
        <span class="badge" style="background:${color}; font-size:0.78rem;">${item.category}</span>
        <span class="tag-outline" style="color:var(--primary);">${item.id}</span>
      `;

      drawer.classList.add("open");
      map.flyTo([item.lat, item.lng], Math.max(map.getZoom(), 13), { duration: 0.5 });
    }

    function updateView() {
      const kw = searchKeyword.trim().toLowerCase();
      const filtered = ICH_DATA.filter(item => {
        const matchCat = activeCategory === "ALL" || item.category === activeCategory;
        const matchTown = activeTownship === "ALL" || item.township === activeTownship;
        const matchKw = !kw ||
          item.name.toLowerCase().includes(kw) ||
          item.preserver.toLowerCase().includes(kw) ||
          item.township.toLowerCase().includes(kw) ||
          item.address.toLowerCase().includes(kw) ||
          (item.intro && item.intro.toLowerCase().includes(kw));
        return matchCat && matchTown && matchKw;
      });

      markersCluster.clearLayers();
      filtered.forEach(item => markersCluster.addLayer(createCustomMarker(item)));

      listCount.textContent = `共篩選出 ${filtered.length} 筆保存者資料`;
      cardContainer.innerHTML = "";
      filtered.forEach(item => {
        const color = CATEGORY_COLORS[item.category] || "#2d4c3b";
        const card = document.createElement("div");
        card.className = "card";
        card.innerHTML = `
          <div class="card-meta">
            <span class="badge" style="background:${color}">${item.category}</span>
            <span style="color:var(--text-muted)">${item.township}</span>
          </div>
          <h3>${item.name}</h3>
          <p>保存者：${item.preserver}</p>
        `;
        card.onclick = () => {
          openDrawer(item);
          if (window.innerWidth <= 768) {
            listPanel.classList.add("hidden");
            toggleListBtn.textContent = "展開清單";
          }
        };
        cardContainer.appendChild(card);
      });
    }

    searchInput.addEventListener("input", e => { searchKeyword = e.target.value; updateView(); });
    townshipFilter.addEventListener("change", e => { activeTownship = e.target.value; updateView(); });
    closeDrawerBtn.addEventListener("click", () => drawer.classList.remove("open"));
    toggleListBtn.addEventListener("click", () => {
      const isHidden = listPanel.classList.toggle("hidden");
      toggleListBtn.textContent = isHidden ? "展開清單" : "收合清單";
      setTimeout(() => map.invalidateSize(), 310);
    });

    renderCategoryChips();
    updateView();
  </script>
</body>
</html>

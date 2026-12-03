[Uploading index.html…]()
# -<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>数字乡愁·道德图谱·法治印记——河北省故城县数字人文地图</title>
<!-- SECTION: style -->
<style>
:root{
  --paper:#f6f1e7; --ink:#2b2620; --sub:#6b6257; --card:#fffdf8; --line:#e4dccd;
  --river:#3f7ea6; --riverlight:#cfe2ee;
  --d1:#b03a2e; --d2:#1f6f8b; --d3:#c07f00; --d4:#6d5a9c;
  --accent:#8c5a2b;
}
*{box-sizing:border-box;margin:0;padding:0}
html{-webkit-text-size-adjust:100%}
body{font-family:"Noto Serif SC","Songti SC","SimSun",serif;background:var(--paper);color:var(--ink);line-height:1.75}
.wrap{max-width:1120px;margin:0 auto;padding:0 16px}
button{font-family:inherit;cursor:pointer}
/* SECTION: header */
header.hero{background:linear-gradient(160deg,#20313d 0%,#2f4a5a 55%,#3f7ea6 100%);color:#f3ede1;padding:34px 0 26px}
.hero h1{font-size:clamp(22px,4.2vw,34px);letter-spacing:.06em;font-weight:700}
.hero .sub{margin-top:6px;font-size:clamp(14px,2.6vw,17px);color:#d8e4ec}
.hero .meta{margin-top:14px;display:flex;flex-wrap:wrap;gap:8px}
.hero .meta span{border:1px solid rgba(255,255,255,.35);border-radius:999px;padding:3px 12px;font-size:12.5px;background:rgba(255,255,255,.08)}
.hero .lead{margin-top:14px;max-width:860px;font-size:14.5px;color:#e8e2d4}
/* SECTION: notice */
.notice{background:#fdf6e3;border-bottom:1px solid var(--line);font-size:12.5px;color:#7a6a45;padding:8px 0}
.notice .wrap{display:flex;gap:8px;align-items:flex-start}
/* SECTION: filters */
.toolbar{position:sticky;top:0;z-index:20;background:rgba(246,241,231,.96);backdrop-filter:blur(4px);border-bottom:1px solid var(--line);padding:10px 0}
.filters{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.fbtn{border:1px solid var(--line);background:var(--card);border-radius:999px;padding:7px 14px;font-size:13.5px;min-height:38px;color:var(--ink)}
.fbtn .dot{display:inline-block;width:9px;height:9px;border-radius:50%;margin-right:6px;vertical-align:1px}
.fbtn.on{color:#fff;border-color:transparent}
.fbtn[data-dim="all"].on{background:#4a4038}
.fbtn[data-dim="D1"].on{background:var(--d1)}
.fbtn[data-dim="D2"].on{background:var(--d2)}
.fbtn[data-dim="D3"].on{background:var(--d3)}
.fbtn[data-dim="D4"].on{background:var(--d4)}
.count{margin-left:auto;font-size:12.5px;color:var(--sub)}
/* SECTION: map */
.mapsec{padding:18px 0 6px}
.mapbox{background:var(--card);border:1px solid var(--line);border-radius:14px;overflow:hidden}
.mapbox svg{display:block;width:100%;height:auto}
.mk{cursor:pointer}
.mk circle.core{transition:r .15s}
.mk:hover circle.core,.mk:focus circle.core{r:9}
.mk text{pointer-events:none;font-family:"Microsoft YaHei",sans-serif}
.mk.dimmed{opacity:.22;pointer-events:none}
.legend{display:flex;flex-wrap:wrap;gap:14px;padding:10px 16px;border-top:1px dashed var(--line);font-size:12.5px;color:var(--sub)}
.legend i{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:5px}
.maphint{font-size:12px;color:var(--sub);padding:6px 2px 0}
/* SECTION: drawer */
.drawer{position:fixed;top:0;right:0;height:100%;width:min(430px,94vw);background:var(--card);box-shadow:-6px 0 24px rgba(0,0,0,.18);z-index:60;transform:translateX(105%);transition:transform .25s ease;display:flex;flex-direction:column}
.drawer.open{transform:translateX(0)}
.drawer .dhead{padding:16px 18px 10px;border-bottom:1px solid var(--line)}
.drawer .dhead .tag{display:inline-block;color:#fff;font-size:12px;border-radius:4px;padding:2px 8px;margin-bottom:8px}
.drawer h2{font-size:20px;line-height:1.4}
.drawer .addr{font-size:12.5px;color:var(--sub);margin-top:6px}
.drawer .dbody{overflow-y:auto;padding:14px 18px 24px;font-size:14px}
.drawer .dbody h3{font-size:14.5px;margin:14px 0 4px;color:var(--accent);letter-spacing:.04em}
.drawer .dbody p{margin:4px 0;text-align:justify}
.drawer .src{margin-top:14px;border-top:1px dashed var(--line);padding-top:10px;font-size:12px;color:var(--sub);word-break:break-all}
.drawer .src a{color:var(--river)}
.dclose{position:absolute;top:10px;right:12px;width:40px;height:40px;border:none;background:transparent;font-size:22px;color:var(--sub)}
.dnav{display:flex;gap:8px;margin-top:14px}
.dnav a{flex:1;text-align:center;text-decoration:none;border:1px solid var(--river);color:var(--river);border-radius:8px;padding:8px 6px;font-size:13px}
.mask{position:fixed;inset:0;background:rgba(30,25,18,.35);z-index:50;opacity:0;pointer-events:none;transition:opacity .2s}
.mask.show{opacity:1;pointer-events:auto}
.todo{background:#f4efe2;border-left:3px solid var(--accent);padding:8px 10px;font-size:12.5px;color:#6b5a3a;margin-top:10px;border-radius:0 6px 6px 0}
/* SECTION: cards */
.cardsec{padding:22px 0 10px}
.cardsec h2,.aboutsec h2{font-size:21px;letter-spacing:.05em;margin-bottom:4px}
.cardsec .hsub{font-size:13px;color:var(--sub);margin-bottom:14px}
.dimblock{margin-bottom:22px}
.dimblock h3{font-size:16px;padding-left:10px;border-left:4px solid;margin-bottom:10px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:12px}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px 14px 12px;display:flex;flex-direction:column;gap:6px;min-width:0}
.card .no{font-size:11.5px;color:var(--sub)}
.card h4{font-size:15.5px;line-height:1.45}
.card p{font-size:12.8px;color:#57503f;flex:1}
.card .more{align-self:flex-start;border:none;background:transparent;color:var(--river);font-size:13px;padding:4px 0;min-height:32px}
.card.hidden{display:none}
/* SECTION: about */
.aboutsec{padding:10px 0 30px}
.about{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:20px 22px;font-size:14px}
.about h3{font-size:15px;color:var(--accent);margin:14px 0 4px}
.about p{text-align:justify;margin:4px 0}
.about ol{padding-left:22px;margin:6px 0}
.about li{margin:3px 0}
footer{border-top:1px solid var(--line);padding:16px 0 26px;font-size:12px;color:var(--sub)}
@media (max-width:640px){
  .count{margin-left:0;width:100%}
  .drawer{width:100vw}
}
@media print{.toolbar,.drawer,.mask,.dnav{display:none}}
</style>
</head>
<body>
<!-- SECTION: hero -->
<header class="hero">
  <div class="wrap">
    <h1>数字乡愁 · 道德图谱 · 法治印记</h1>
    <div class="sub">我的家乡数字人文地图 —— 河北省衡水市故城县</div>
    <div class="meta">
      <span>运河第一湾 · 75.1公里大运河故城段</span>
      <span>道德文化 / 法治实践 / 核心价值观 / 青年责任</span>
      <span>18个点位 · 四维全覆盖</span>
    </div>
    <p class="lead">一条大运河，把故城的过去与现在串在一起：郑口的挑水坝锁了六百年蛟龙，董学村的书声传了两千年，霍庄的陵园里长眠着213位烈士。这份地图以“学术·伦理·法治”为线索，把一个平原小县的道德温度、法治刻度与发展思考，标注在真实的地理坐标上。</p>
  </div>
</header>
<!-- SECTION: notice -->
<div class="notice"><div class="wrap"><span>说明：本图为课程作业成果，采用自绘示意底图（非测绘地图），点位为乡镇/村级约略位置；全部文字资料来自政府网站与权威媒体公开报道，来源见各点位详情；标注“待补”处需实地调研后补充一手照片与访谈。</span></div></div>
<!-- SECTION: toolbar -->
<div class="toolbar"><div class="wrap filters" id="filters">
  <button class="fbtn on" data-dim="all">全部点位</button>
  <button class="fbtn" data-dim="D1"><span class="dot" style="background:var(--d1)"></span>道德文化传承</button>
  <button class="fbtn" data-dim="D2"><span class="dot" style="background:var(--d2)"></span>法治建设实践</button>
  <button class="fbtn" data-dim="D3"><span class="dot" style="background:var(--d3)"></span>核心价值观践行</button>
  <button class="fbtn" data-dim="D4"><span class="dot" style="background:var(--d4)"></span>挑战与青年责任</button>
  <span class="count" id="count"></span>
</div></div>
<!-- SECTION: map -->
<section class="mapsec"><div class="wrap">
  <div class="mapbox">
    <svg id="mapsvg" viewBox="0 0 1000 740" role="img" aria-label="故城县数字人文地图示意图">
      <defs>
        <linearGradient id="landg" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0" stop-color="#f3ecdd"/><stop offset="1" stop-color="#ece2cc"/>
        </linearGradient>
      </defs>
      <rect x="0" y="0" width="1000" height="740" fill="#e9eef2"/>
      <path id="county" d="" fill="url(#landg)" stroke="#c9b98f" stroke-width="2.5" stroke-linejoin="round"/>
      <text x="120" y="120" font-size="30" fill="#c9bd9f" letter-spacing="8" font-weight="700">故 城 县</text>
      <text x="122" y="146" font-size="12" fill="#b8ad92">河北省衡水市 · 示意底图</text>
      <text x="880" y="360" font-size="15" fill="#9db4c4" writing-mode="tb" letter-spacing="6">山东省（隔河相望）</text>
      <path id="canal" d="" fill="none" stroke="#3f7ea6" stroke-width="7" stroke-linecap="round" opacity=".85"/>
      <path id="canal2" d="" fill="none" stroke="#9cc3da" stroke-width="2.5" stroke-linecap="round"/>
      <text x="0" y="0" id="canallabel" font-size="13" fill="#2f6a90" letter-spacing="3">京杭大运河（卫运河·南运河）</text>
      <path id="qlj" d="" fill="none" stroke="#8fb8cf" stroke-width="3.5" stroke-dasharray="1 7" stroke-linecap="round"/>
      <text x="0" y="0" id="qljlabel" font-size="11.5" fill="#7ba3bc">清凉江</text>
      <g id="townlabels"></g>
      <g id="markers"></g>
      <g id="compass" transform="translate(944,60)">
        <circle r="22" fill="#fffdf8" stroke="#c9b98f"/>
        <path d="M0,-14 L5,6 L0,2 L-5,6 Z" fill="#b03a2e"/>
        <text y="18" text-anchor="middle" font-size="10" fill="#6b6257">N</text>
      </g>
      <g id="scale" transform="translate(60,700)">
        <line x1="0" y1="0" x2="100" y2="0" stroke="#6b6257" stroke-width="2"/>
        <line x1="0" y1="-5" x2="0" y2="5" stroke="#6b6257" stroke-width="2"/>
        <line x1="100" y1="-5" x2="100" y2="5" stroke="#6b6257" stroke-width="2"/>
        <text x="50" y="-8" text-anchor="middle" font-size="11" fill="#6b6257">约 5 公里</text>
      </g>
    </svg>
    <div class="legend">
      <span><i style="background:var(--d1)"></i>道德文化传承</span>
      <span><i style="background:var(--d2)"></i>法治建设实践</span>
      <span><i style="background:var(--d3)"></i>核心价值观践行</span>
      <span><i style="background:var(--d4)"></i>挑战与青年责任</span>
      <span style="margin-left:auto">点击编号圆点查看点位深度解读</span>
    </div>
  </div>
  <p class="maphint">底图为按乡镇相对方位手绘的示意图，蓝色粗线为大运河故城段走向（含郑口“运河第一湾”），点位坐标为约略位置，导航请以详情中的地图链接为准。</p>
</div></section>
<!-- SECTION: cards -->
<section class="cardsec"><div class="wrap">
  <h2>点位总览 · 四维图谱</h2>
  <div class="hsub">每个点位对应地图上同编号圆点；点击“查看解读”打开详情。</div>
  <div id="cardblocks"></div>
</div></section>
<!-- SECTION: about -->
<section class="aboutsec"><div class="wrap">
  <h2>设计理念与使用说明</h2>
  <div class="about">
    <h3>一、为什么这样画故城</h3>
    <p>故城是一座“河边的县”：京杭大运河纵贯县境75.1公里，是全国大运河在县级境内纵贯最长的一段，串联64个村庄。本地图以运河为主轴组织叙事——道德文化点位多沿河分布（挑水坝、历史街区、贡面老街、曹口村），法治与民生点位落在县城和乡镇驻地，形成“一条文脉主轴 + 一张治理网络”的空间结构，呼应作业“数字乡愁·道德图谱·法治印记”三个关键词。</p>
    <h3>二、四个维度如何对应课程理论</h3>
    <ol>
      <li><b>道德文化传承</b>：董子学村（董仲舒“下帷讲学”之地、苏氏家训）、甘陵书院、冀南“四·二九”烈士陵园与十里铺第一个党支部（革命道德）、龙凤贡面与山西会馆（诚信商道）——对应家国情怀与传统美德的当代转化。</li>
      <li><b>法治建设实践</b>：县综治中心“1+6+N”与“无人律所”、刘堂村法治文化墙与村规民约、董学村省级民主法治示范村、运河生态治理（依法治河）——对应公平正义、权利保障与基层治理法治化。</li>
      <li><b>核心价值观践行</b>：开发区智能制造（富强/创新）、西牟村“五位一体”（民主/富强）、文明实践中心与图书馆（文明）、孝老食堂与爱心志愿者协会（友善/和谐）。</li>
      <li><b>发展挑战与青年责任</b>：空巢老人与留守儿童（后里老村、辛庄乡）、甘陵书院仅存正堂的濒危现状、贡面技艺的代际传承压力——并给出青年可执行的行动清单。</li>
    </ol>
    <h3>三、资料与诚实性声明</h3>
    <p>本页面全部事实性内容均出自政府网站、党报党网及权威媒体公开报道，逐点在详情底部标注来源；人口、里程等数字保留原文口径。点位坐标为乡镇/村级约略位置，非实测坐标。<b>实地照片、访谈口述史等一手资料尚未采集，已在相关点位标注“待补”</b>，请按调查报告附带的调研提纲完成田野环节后替换补充，切勿以网络资料冒充一手调研。</p>
    <h3>四、如何获得“可公开访问的在线链接”</h3>
    <p>本文件为单文件网页，双击即可离线打开。提交作业时可任选其一：① 将本 HTML 文件上传至支持静态网页托管的服务（如 GitHub Pages、Gitee Pages、Netlify 等）获得公开链接；② 按作业推荐路径，将各点位名称与解读文字逐条录入高德/百度地图“我的地图”自定义标注并分享。两种方式均建议同时提交配套调查报告。</p>
  </div>
</div></section>
<footer><div class="wrap">“数字乡愁·道德图谱·法治印记”课程实践作业 · 家乡：河北省衡水市故城县 · 资料检索截至2026年12月 · 本页面为自绘示意地图，不用于测绘与导航</div></footer>
<!-- SECTION: drawer -->
<div class="mask" id="mask"></div>
<aside class="drawer" id="drawer" aria-hidden="true">
  <button class="dclose" id="dclose" aria-label="关闭">×</button>
  <div class="dhead">
    <span class="tag" id="dtag"></span>
    <h2 id="dtitle"></h2>
    <div class="addr" id="daddr"></div>
  </div>
  <div class="dbody">
    <h3>点位故事</h3><p id="dstory"></p>
    <h3>深度解读 · 学术 / 伦理 / 法治</h3><p id="dread"></p>
    <h3>青年行动</h3><p id="dact"></p>
    <div class="todo" id="dtodo"></div>
    <div class="dnav">
      <a id="dnavamap" target="_blank" rel="noopener">高德地图查看</a>
      <a id="dnavbmap" target="_blank" rel="noopener">百度地图查看</a>
    </div>
    <div class="src" id="dsrc"></div>
  </div>
</aside>
<!-- SECTION: script -->
<script>
"use strict";
/* SECTION: data */
var DIMS = {
  D1:{name:"道德文化传承", color:"#b03a2e"},
  D2:{name:"法治建设实践", color:"#1f6f8b"},
  D3:{name:"核心价值观践行", color:"#c07f00"},
  D4:{name:"发展挑战与青年责任", color:"#6d5a9c"}
};
var POINTS = [
 {id:1,dim:"D1",name:"董子学村（董学园）",short:"董子学村",town:"房庄镇董学村",lon:115.90,lat:37.34,addr:"故城县房庄镇董学村（董子学村景区，国家4A级旅游景区）",
  story:"西汉大儒董仲舒幼年在此求学、青年在此“下帷讲诵”，村因“下帷讲学”得名，2023年房庄镇榆林村出土的明万历四十二年（1614年）石碑佐证了这段历史。今天的董子学村建成董学园、十里长街、垦学田、思源河四大功能区，2021年入选全国乡村治理示范村，2025年12月获评国家4A级旅游景区。村中苏氏移民中心纪念馆悬挂《苏氏家训》：“凡我子孙，父慈子孝，兄友弟恭，夫正妇顺……”董学园“留真书屋”每逢周末坐满周边村庄来读书的孩子。",
  read:"董仲舒“大一统”思想对维护国家统一、“天人合一”对生态文明、“德主刑辅”对基层治理现代化，都有可挖掘的当代价值（2025年第五届儒学史研讨会即在此召开）。一个村庄把两千年书声转化为研学产业与乡风治理，正是“文化自信”从理论落到日常的样本：家训不是挂在墙上的古董，而是村民调解、议事时仍在引用的活规则。",
  act:"参加董学园研学志愿讲解；用短视频记录《苏氏家训》与村中老人的家风故事；把“德主刑辅”与现代村规民约的对照写成课程小论文。",
  todo:"待补一手资料：董学园实地照片、《苏氏家训》展陈照片、对村干部或研学讲解员的访谈录音。",
  src:[["澎湃新闻·乡村振兴看故城｜房庄镇董学村","https://www.thepaper.cn/newsDetail_forward_28830376"],["央广网·故城出土明代石碑佐证董仲舒下帷授徒","https://www.cnr.cn/hebei/gstjhebei/20230318/t20230318_526186168.shtml"],["河北共产党员网·董子学村获评国家4A级景区","http://www.hebgcdy.com/dfpd/system/2025/12/17/030915446.shtml"]]},
 {id:2,dim:"D1",name:"甘陵书院",short:"甘陵书院",town:"故城镇东关村",lon:115.80,lat:37.24,addr:"故城县故城镇东关村（现仅存五间正堂，为故城镇中心小学一部分）",
  story:"故城县人民政府官网记载：甘陵书院创建于明洪武年间，后两经迁址、屡有修葺，宏盛时坐北朝南三进三出院落，自明初至清末一直是方圆几百里学术文化交流的盛地，明代马中锡等名人能士均于此走出；清末以后日渐残破，现址仅存一五间正堂，灰瓦青砖，古意盎然。（另有清代文献记载雍正五年县令蔡维义倡设重建，创建年代表述存在分歧，本图如实并存。）",
  read:"书院是传统中国“教化在基层”的制度载体——它把科举、乡约、藏书、讲会揉在一起，是理解“礼义廉耻”如何下沉到乡土社会的钥匙。仅存的正堂如今在小学校园里继续听读书声，是文化传承最朴素的延续；但建筑本体的濒危状态，也把它同时列入了本图第四维度的观察名单。",
  act:"为书院正堂拍摄现状影像档案；查阅县志整理书院沿革（含创建年代分歧）；向文物部门或学校提出保护性利用的青年建议。",
  todo:"待补一手资料：正堂现状照片、与小学师生关于书院记忆的访谈。",
  src:[["故城县人民政府·走进故城","http://www.gucheng.gov.cn/col/col410/index.html"],["史书中的故城·掌上阅读（故城宣传）","https://mp.weixin.qq.com/s?__biz=Mzg3ODcwODczMQ==&idx=1&mid=2247542872&sn=6c905b2ccd5cf5a19355b2ba38fe2eca"]]},
 {id:3,dim:"D1",name:"冀南“四·二九”烈士陵园",short:"四·二九陵园",town:"建国镇霍庄村",lon:115.97,lat:37.10,addr:"故城县建国镇霍庄村北（省级重点烈士纪念物保护单位、省国防教育基地、省爱国主义教育基地）",
  story:"1942年4月29日，日伪军对冀南抗日根据地实施“铁壁合围”，冀南区党政军机关及部队在霍庄一带浴血突围。陵园始建于1958年，1986—1987年重修，安葬213位烈士，纪念碑上镌刻徐向前、宋任穷、陈再道、王任重、刘志坚等题词。霍庄村孙立元、孙志昌一家三代人近70年守护陵园；2026年4月28日，故城、武城两县在此联合举行反“扫荡”胜利84周年纪念活动。",
  read:"革命道德的核心是“为人民牺牲”的集体主义与理想信念。当年仅60余户的小村冒死掩护八路军伤员，是“鱼水情深”最具体的注脚；今天两县共祭、三代守陵，说明红色记忆已经内化为村庄的身份认同与日常伦理——这正是课程所说“个人成长与家国命运的同构性”。",
  act:"清明与“四·二九”前后参加祭扫志愿服务；为陵园做一份口述史（采访守陵人后代与村里老人）；把突围战斗故事讲给低年级同学听。",
  todo:"待补一手资料：陵园与纪念堂照片、守陵家庭或村中老人的口述访谈。",
  src:[["河北共产党员网·“四·二九”烈士纪念碑碑文敬读","https://www.hebgcdy.com/hswh/system/2022/08/15/030603459.shtml"],["故城县人民政府·反扫荡胜利84周年纪念活动","http://www.gucheng.gov.cn/art/2026/4/29/art_486_624812.html"],["故城霍庄：红色家园日日新（河北日报）","https://mp.weixin.qq.com/s?__biz=MzU0ODE4NzMzNw==&idx=2&mid=2247538017&sn=51a63e5ce08e9724cf4838d80e76ba5b"]]},
 {id:4,dim:"D1",name:"中共故城县第一个党支部旧址·周浩然故居",short:"第一个党支部",town:"故城镇东十里铺村",lon:115.82,lat:37.22,addr:"故城县故城镇东十里铺村（十里铺村党支部旧址、周浩然故居）",
  story:"1926年，周浩然受中共天津地委派遣回故城，在十里铺村以教书为掩护宣传革命思想，同年7月在其外祖母家秘密建立故城县第一个党支部——中共故城县十里铺村党支部并任书记。如今旧址与故居辟为展陈，成为全县党性教育阵地；故居院中一棵约130年树龄、见证革命经历的老枣树于2025年挂牌保护，成为红色故城的“活文物”。",
  read:"一个乡村教师把讲台变成火种，说明理想信念的传播从来依托具体的人与具体的信任网络。党支部旧址、故居与百年枣树构成“人—事—物”完整的记忆链条，是观察革命道德如何在乡土生根的最好切片，也提示我们：保护红色遗产既要保建筑，也要保故事与生态见证物。",
  act:"报名旧址志愿讲解；整理周浩然生平年表；拍摄“老枣树下的党课”主题影像，参与沉浸式情景党课体验并撰写观后思考。",
  todo:"待补一手资料：展陈与老枣树照片、对村党支部书记或讲解员的访谈。",
  src:[["中国经济网·衡水故城：追寻红色足迹 传承革命精神","http://city.ce.cn/xx/202506/t20250630_2345206.shtml"],["故城县人民检察院·十里铺村党支部史料","https://www.hegucheng.jcy.gov.cn/yasf/202506/t20250626_7012736.shtml"]]},
 {id:5,dim:"D1",name:"龙凤贡面非遗工坊（二道街·大运河历史文化街区）",short:"龙凤贡面",town:"郑口镇二道街",lon:116.005,lat:37.243,addr:"故城县郑口镇二道街大运河历史文化街区（技艺源起故城镇齐氏，产地限定故城、青罕、郑口三镇）",
  story:"龙凤贡面制作起源于明代故城镇齐氏，清乾隆年间经大运河输入京城，御封“上用龙须凤尾贡面”，成品“白如雪、细如丝、空如竹、韧如藤”，2006年入选河北省首批省级非遗，2023年1月获批国家地理标志保护产品。第六代省级代表性传承人刁建民做面40年，坚守23道古法工序。2026年11月14日，首届龙凤贡面技艺大赛在二道街开赛，10余家企业与家庭工坊同台抻面；据报道全县贡面年销售额约4000万元，带动500余人就业。",
  read:"一根空心面里藏着三重伦理：手艺人对工序的诚实（不省一道工）、老字号对顾客的诚信（齐福源1900年天津九国评比获铜牌靠的是质量）、师徒代际间的信义（口传心授40年）。地理标志保护则把“诚信”从道德自律升级为法治保障——产地、面筋质、断条率都有法定标准，传统商道与现代知识产权制度在此握手。",
  act:"到工坊体验桄纤、抻面并记录工序；采访一位传承人与一位年轻学徒，比较两代人的职业选择；为贡面设计一版面向青年的短视频传播方案。",
  todo:"待补一手资料：工坊制作过程照片/视频、传承人或学徒访谈。",
  src:[["中新网·故城贡面大赛：看匠人手中拉出银丝","https://www.chinanews.com/sh/shipin/cns-d/2026/11-15/news1074928.shtml"],["中国经济网·小贡面做成富民大产业","http://district.ce.cn/newarea/roll/202611/t20261124_3303897.shtml"],["中国质量新闻网·故城龙凤贡面获批国家地理标志保护产品","https://www.cqn.com.cn/zj/content/2023-01/20/content_8902395.htm"]]},
 {id:6,dim:"D1",name:"郑口挑水坝·运河第一湾",short:"挑水坝",town:"郑口镇运河左岸",lon:116.015,lat:37.232,addr:"故城县郑口镇大运河左岸（全国重点文物保护单位“大运河”组成部分，河北省大运河申遗预备名单8处遗址点之一）",
  story:"大运河故城段全长75.1公里，为大运河在县级境内纵贯最长的一段，串联64个村庄。运河行至郑口骤然折转，形成长约2.5公里、接近180度的大拐弯，被誉为“运河第一湾”。古人在弯道迎水面修筑挑水坝分流减势，现存6处，形成“六坝锁蛟龙”奇观，坝体“土筑砖包”，2011年被纳入京杭大运河申遗点位，2026年修缮工程基本完工。71岁的南镇村村民郑洪喜常约好友骑行来看新变化：“这样原汁原味的大运河，真好。”",
  read:"挑水坝是“顺应水势、因势利导”的中国治水智慧实物：不与水硬碰，而以巧劲化解冲突——这与“和谐”“天人合一”的哲学同构。故城段拒绝“造景式”开发、沿线建起52个村史馆留住文脉，体现的是一种克制的、对历史负责的科技伦理与发展伦理：遗产保护优先于短期流量。",
  act:"沿堤顶路做一次“运河遗产观察”徒步并绘制坝体分布草图；采访堤畔村民的运河记忆；对比“造景式开发”与“原汁原味保护”写一则评论。",
  todo:"待补一手资料：六座挑水坝与第一湾照片、堤顶路骑行/徒步记录、村民访谈。",
  src:[["河北省文物局·古坝凝巧智 老街展新颜","https://wenwu.hebei.gov.cn/system/2026/07/15/030389562.shtml"],["中国青年网·这里的运河“静悄悄”","https://tour.youth.cn/xw/202610/t20261016_16917714.htm"],["河北省文化和旅游厅·大运河衡水段建成15处文旅地标","https://whly.hebei.gov.cn/c/2026-08-19/586174.html"]]},
 {id:7,dim:"D1",name:"曹口村运河文化博物馆（村史馆）",short:"曹口村史馆",town:"建国镇曹口村",lon:115.985,lat:37.115,addr:"故城县建国镇曹口村运河东路北八巷1号（大运河西畔）",
  story:"据河北省文物局登记信息，曹口村运河文化博物馆展览区420平方米，藏品319件：运河文化55件（渔船、蓑衣、渔网）、民俗159件、抗战文化19件、农耕86件（独轮车、木耧等）。曹口村旧称“河北龙湾口”，村名源自曹家渡口，现存明代王道、王士嘉“双贤”故里遗迹，建有纪念王金兰的烈士纪念亭；2025年举办“四季村晚”示范活动。全村发展50个温室大棚，是县内较富裕村之一。",
  read:"一座村级博物馆把“乡愁”做成了可触摸的公共财产：船工的蓑衣与烈士的遗物同馆陈列，说明村庄把生产记忆、道德记忆与革命记忆当作同等重要的传家宝。“双贤”遗迹与烈士亭并存，恰好呈现传统士人美德与现代革命道德在一个村庄的叠合。村集体以大棚致富、以村史馆聚心，是“富而好礼”的当代注脚。",
  act:"担任村史馆周末义务讲解员；为319件藏品中的农具做“老物件新说明”二维码卡片；记录“四季村晚”的组织过程，观察民俗活动如何凝聚协作。",
  todo:"待补一手资料：馆内展陈照片、村干部/藏品捐赠人访谈。",
  src:[["河北省文物局·曹口村运河文化博物馆","http://wenwu.hebei.gov.cn/system/2026/03/30/030379431.shtml"],["百度百科·曹口村（词条资料，需现场核实）","https://baike.baidu.com/item/%E6%9B%B9%E5%8F%A3%E6%9D%91"]]},
 {id:8,dim:"D2",name:"故城县综治中心·公共法律服务（含“无人律所”）",short:"综治中心",town:"郑口镇（县城）",lon:115.975,lat:37.245,addr:"故城县县城（县群众工作中心设“无人律所”智能一体机；具体门牌以实地核实为准）",
  story:"故城县推进综治中心规范化建设，搭建“1+6+N”平台：1个“智慧综治”指挥平台，综治中心、群众工作中心、诉讼服务中心、检察服务中心、公共法律服务中心与12345热线6个功能中心融合，N个部门与调解组织常驻轮驻。据《河北法治报》报道，2025年以来全县受理矛盾纠纷217件、化解率98.6%。2023年县司法局投资15万元在县群众工作中心安装全县首个“无人律所”智能一体机，可免费视频咨询全国签约律师；12348热线为农民工、老年人开辟无偿法律援助绿色通道。",
  read:"公平正义不只写在法条里，更要看一个普通村民打得起官司、找得到律师。故城的答案是“把法律服务做成基础设施”：线下六中心合一让群众“只进一扇门”，线上无人律所与12348补齐律师资源不足的短板。这既是法治实践，也是科技伦理的正面案例——技术被用来抹平城乡法律资源差距，而非制造新的门槛。",
  act:"以“模拟当事人”身份体验一次无人律所咨询流程并写体验报告；面向村里老人制作12348热线与法律援助申请的大字版指引；旁听一次公开调解（经允许）。",
  todo:"待补一手资料：综治中心/无人律所现场照片、工作人员或受援群众访谈（注意保护当事人隐私）。",
  src:[["《河北法治报》头版·故城县综治中心规范化建设","https://mp.weixin.qq.com/s?__biz=MzA5OTg4Mzk1NQ==&idx=1&mid=2247492339&sn=0e6301a2416bd30f2d863fa47a6c5b2c"],["衡水长安网·“无人律所”入驻县群众工作中心","http://www.hspeace.gov.cn/system/2023/07/05/030235099.shtml"],["澎湃新闻·故城县公共法律服务数字化","https://www.thepaper.cn/newsDetail_forward_26021451"]]},
 {id:9,dim:"D2",name:"刘堂村：法治文化墙·村规民约·节振国纪念馆",short:"刘堂村",town:"郑口镇刘堂村",lon:115.955,lat:37.215,addr:"故城县郑口镇刘堂村（抗日英雄节振国故乡，河北省第二批革命老区振兴发展示范村）",
  story:"刘堂村是抗日英雄节振国的故乡。节振国1938年起率部活跃于矿区与农村，打击日伪军、威震冀东，1940年8月1日作战牺牲，年仅30岁。村里建成节振国纪念馆、绘制红色文化墙与法治文化宣传画，组建治安巡逻队，配备村居法律顾问与调解员。村民节文路说：“村里有治安巡逻队，路口有摄像头，还有村居法律顾问、调解员及时化解矛盾，住在村里感觉很安全很和谐。”故城县各村普遍推行“村规民约”治理模式，组建由法律顾问、十户普法宣传员、法律明白人组成的法治宣传队。",
  read:"英雄故里把“红色+法治”拧成一股绳：纪念堂讲的是昨天的牺牲，法治墙管的是今天的秩序。村规民约是法律与道德之间的“软法”——它由村民自己议定，把移风易俗、邻里义务写成大家认可的规则，再靠法律顾问守住不与法律抵触的底线。这正是“自治、法治、德治相结合”的基层样本。",
  act:"抄录并逐条分析刘堂村村规民约，标注每条对应的法律依据；采访“法律明白人”一次调解经历；为纪念馆做一份面向小学生的英雄故事讲稿。",
  todo:"待补一手资料：村规民约公示栏照片、法治文化墙照片、法律顾问/调解员访谈。",
  src:[["长城网·河北故城：法治乡村建设助力乡村振兴","http://hs.hebei.com.cn/system/2023/02/17/101103468.shtml"],["河北共产党员网·故城刘堂村：“红色+”助力乡村全面振兴","http://www.pub.hebgcdy.com/dfpd/system/2023/02/22/030660399.shtml"],["中华英烈网·预定新兵参观节振国纪念馆","http://www.chinamartyrs.gov.cn/x_xwzx/gdyw/202403/t20240319_406505.html"]]},
 {id:10,dim:"D2",name:"董学村：省级民主法治示范村",short:"民主法治示范村",town:"房庄镇董学村",lon:115.905,lat:37.355,addr:"故城县房庄镇董学村（2021年全国乡村治理示范村，2022年省级民主法治示范村、省级乡村旅游重点村）",
  story:"董学村全村521户1524人，绝大多数村民姓苏，600多年前先辈因仰慕董仲舒讲学之地迁居于此。村党支部带领“两委”把旧街改造作为“开门一件事”，党员与村民代表组成调解小组上门协调历史遗留问题；全村硬化道路胡同、修建文化广场、铺设污水管道、安装路灯。良好家风给基层治理打底，2021年获“全国乡村治理示范村”，2022年被列为省级民主法治示范村。",
  read:"与8号点位的“县里平台”相对，这里是“村里机制”：大事怎么定（党员村民代表议事）、纠纷怎么解（调解小组上门）、规矩从哪来（家训与村规互证）。民主不是抽象名词，而是修一条路时挨家挨户的协商。德治（家风）降低治理成本，法治（示范村标准）划定底线，二者互为表里——可以在调研中验证：村里近年纠纷类型与化解方式究竟如何。",
  act:"列席一次村民代表会议（经村委会同意）并做记录；对比《苏氏家训》与村规民约的条目异同；就“旅游开发中的村民权益保障”做一次小问卷。",
  todo:"待补一手资料：议事/调解场景照片（经允许）、村两委或村民访谈。",
  src:[["百度百科·董学村（荣誉与沿革，需与官方文件核对）","https://baike.baidu.com/item/%E8%91%A3%E5%AD%A6%E6%9D%91/58485554"],["澎湃新闻·房庄镇董学村：文明风吹阡陌间","https://www.thepaper.cn/newsDetail_forward_28830376"],["搜狐·文脉传承 衡水故城董学村（故城宣传）","https://history.sohu.com/a/574017021_121106842"]]},
 {id:11,dim:"D2",name:"大运河故城段生态治理（依法治河样本）",short:"运河生态治理",town:"郑口—青罕沿线",lon:116.02,lat:37.27,addr:"大运河故城段沿线（郑口镇至青罕镇河段为观察样段）",
  story:"据故城县政府公开信息：全县严格落实“三线一单”生态环境管控，将南运河0.28平方千米区域划入生态保护红线；重建2座引水闸，持续引水3.3亿立方米，水质稳定在Ⅲ类；沿线建制镇污水设施全覆盖，畜禽粪污综合利用率超95%，沿线64个村庄实现污水处理全循环利用。曾经的尘土堤顶路变成集休闲、观光、健身于一体的风景长廊，运河畔建成万亩花海与运河风情公园。",
  read:"“绿水青山就是金山银山”在这里是一套可核查的制度动作：生态红线是空间管制，污水全覆盖是基础设施，水质Ⅲ类是结果指标。河流治理最能检验法治成色——排污监管、河长责任、公众监督缺一不可。作业要求“解读一项法律法规如何落地”，此处正适合以《水污染防治法》与河长制为线索，追问：64个村的污水设施谁来运维？经费从哪来？",
  act:"选一段河道做水质外观与排口观察记录（不采危险样本）；访谈一位村级河长；对照《水污染防治法》条款制作“依法治河”图解。",
  todo:"待补一手资料：治理前后对比资料（可向县水利/生态环境部门申请公开）、河长访谈、河段观察照片。",
  src:[["衡水市政务公开·故城县大运河文化保护传承利用","http://xxgk.hengshui.gov.cn/hssgcx/bm61/gcxzfbgs15/fdzdgknr2282/gzdt46464/3142545/index.html"],["中国经济网·衡水故城：千年运河书写古韵今风","http://city.ce.cn/xx/202504/t20250410_1977208.shtml"]]},
 {id:12,dim:"D3",name:"故城经济开发区：智能制造一线（富强·创新）",short:"经济开发区",town:"县城东部园区",lon:116.045,lat:37.262,addr:"河北故城经济开发区（省级开发区，2003年建区，2010年获批省级）",
  story:"故城县形成裘皮服装服饰、汽车零部件、农副产品加工、印刷软包装四大特色产业集群，其中裘皮列入省级重点县域特色产业集群。2025年11月，河北沃嘉智能设备有限公司新投产的乘用车盘式制动总成桁架式热压自动化生产线运行，投产以来获订单3500万元，6万平方米智能厂房在建；2026年11月，衡水祥润汽车配件有限公司年产300万套新能源汽车制动总成项目冲刺投产，园区“专属管家”上门解决用工等难题。",
  read:"一个平原农业县靠“制动”这个细分赛道切入新能源汽车产业链，说明“富强”不是口号而是产业升级的具体路径：智能化改造让每道工序可追溯、可优化。“专属管家”制度则提示政府角色的转变——从管理者到服务者。科技伦理视角下值得追问：自动化替代了哪些岗位？新岗位的技能培训跟上了吗？（报道中企业正为缺熟练技工发愁。）",
  act:"联系园区做一次企业参观或工人访谈，记录“机器换人”前后岗位变化；为返乡青年整理一份园区岗位技能需求清单。",
  todo:"待补一手资料：车间照片（需企业许可）、产业工人或“专属管家”访谈。",
  src:[["河北新闻网·河北故城：智能制造集聚成势","https://hs.hebnews.cn/2025-11/27/content_9447121.htm"],["河北省人民政府·“专属管家”接力 项目建设加速","https://www.hebei.gov.cn/columns/580d0301-2e0b-4152-9dd1-7d7f4e0f4980/202611/29/6fd0e042-44d4-47fb-bc51-594faadc4a9b.html"],["衡水市政务公开·政协提案答复（产业集群）","http://xxgk.hengshui.gov.cn/hssgcx/bm61/gcxfgj/fdzdgknr41/3003661/3154379/index.html"]]},
 {id:13,dim:"D3",name:"西牟村：“五位一体”乡村振兴示范（民主·富强）",short:"西牟村",town:"三朗镇西牟村",lon:115.86,lat:37.31,addr:"故城县三朗镇西牟村（全县首个整村推行“五位一体”模式的行政村）",
  story:"2020年以前西牟村是典型的经济薄弱村。作为全县首个整村推行“党支部+村集体经济合作社+龙头企业+银行+保险”五位一体新型农业经营模式的村，土地整合之初村民曾追问“土地归了公，万一赔钱怎么办”。据《乡村干部报》2026年报道，故城全县538个村集体经济收入全部突破10万元、37个村超100万元；西牟村建成“兴业善治”党建示范点，村街游园成为和美乡村一景。",
  read:"“万一赔了怎么向乡亲们交代”——这句村干部的原话，是理解基层民主决策的最好材料：集体经济的每一步都要过村民同意这一关，保险与银行入局则是对风险的制度化兜底。共同富裕不是平均主义，而是把分散农户组织进现代经营体系，同时保住每个人的知情权与退出权。可调研的真问题：分红方案如何议定？弱势农户如何被照顾？",
  act:"访谈合作社理事长与普通社员各一位，记录同一件事的两种视角；绘制“五位一体”利益联结图；就收益分配写一份青年观察建议。",
  todo:"待补一手资料：村街游园与合作社照片、社员访谈、分红公示资料（经允许）。",
  src:[["乡村干部报·一个农业大县的八年“破局”","https://www.dxscg.com.cn/zxts/202607/t20260713_8583064.shtml"],["长城网·和美乡村“日日新”","https://www.hubpd.com/detail/index.html?contentId=4035225266127149962"]]},
 {id:14,dim:"D3",name:"新时代文明实践中心·县图书馆（文明）",short:"文明实践中心",town:"郑口镇（县城）",lon:115.97,lat:37.252,addr:"故城县新时代文明实践中心（2022年建成投用）；县图书馆位于市政文化广场南侧",
  story:"故城县新时代文明实践中心2022年完成建设装修并投用，“学雷锋·文明实践我行动”主题活动在此启动，志愿者进社区、乡村、学校、敬老院开展义诊、理发、家电维修等服务。县图书馆为国家三级公共图书馆，2014年10月免费开放，藏书10万余册，设24小时智能书房；每年寒暑假招募大学生志愿者，与团县委联办“七彩假期”公益课堂，面向县域小学3—6年级学生免费开设作业辅导、手工、主题教育课程。",
  read:"“文明”的度量衡是公共服务的可及性：一座县城愿不愿意为免费书房、假期公益课堂投入真金白银，检验的是发展成果是否惠及最普通的孩子。图书馆暑假志愿者岗位（图书整理、阅读推广、环境维护）恰好是大学生可直接参与的文明实践入口——价值观不是背诵24个字，而是在书架间、课桌旁做出来的。",
  act:"报名一期图书馆假期志愿者并记录服务日志；为“七彩假期”设计一节结合故城运河文化的乡土课程；统计智能书房夜间使用人群，观察公共文化服务的真实需求。",
  todo:"待补一手资料：志愿服务现场照片、服务对象（学生/家长）访谈。",
  src:[["中国河北政府采购网·新时代文明实践中心建设装修项目合同公告","https://www.ccgp-hebei.gov.cn/hs/hs_gc/cggg/htggAAAA/202211/t20221123_1716267.html"],["百度百科·故城县图书馆","https://baike.baidu.com/item/%E6%95%85%E5%9F%8E%E5%8E%BF%E5%9B%BE%E4%B9%A6%E9%A6%86/23757393"],["故城县社区服务中心·“七彩假期”活动","https://mp.weixin.qq.com/s?__biz=Mzk2NDgyODkyNw==&idx=1&mid=2247508541&sn=3481386221e7e2d7e2d7eac5b216970b71cd"]]},
 {id:15,dim:"D3",name:"辛庄乡孝老食堂（友善·和谐）",short:"孝老食堂",town:"辛庄乡",lon:115.84,lat:37.20,addr:"故城县辛庄乡（各村孝老食堂；里老乡后里老村为另一处典型样本）",
  story:"故城县以助餐服务破解独居、空巢老人“吃饭难”：坚持“政府主导、村集体主办、多元参与、共建共享、老人受益”，辛庄乡孝老食堂实行梯度收费——90岁及以上免费，80—89岁每餐2元，五保户、孤寡老人等行动不便群体享受上门送餐。里老乡后里老村2024年9月由村两委筹资40万元建成“公益+村集体”食堂，老人可“出钱、出物、出力”三种方式用餐：70岁以上2元、80岁以上免费，自家蔬菜粮食可按市价抵餐费，择菜洗碗也算贡献。",
  read:"“出物、出力”的设计最见伦理智慧：它让受助老人同时是贡献者，保住尊严、避免“被施舍感”，把孝老从家庭私德扩展为村庄公共制度。友善与和谐在此不是标语，而是一顿两块钱的热饭、一次上门送餐。可持续性是真正的考题——村集体收入、社会捐赠与政府补贴能否长期平衡，值得作为调研问题追问。",
  act:"到食堂帮厨一天并记录运营成本与就餐人数；访谈三位不同年龄段老人对“三出”方式的看法；为食堂设计一份可持续筹资的青年方案。",
  todo:"待补一手资料：食堂就餐场景照片（经老人同意）、运营账目访谈。",
  src:[["河北新闻网·河北故城：孝老食堂暖胃更暖心","https://hs.hebnews.cn/2025-12/26/content_9459187.htm"],["中国经济网·故城县里老乡打造农村养老服务新亮点","http://city.ce.cn/xx/202501/06/t20250106_7399957.shtml"],["衡水新闻网·“小食堂”托起“大民生”","https://m.hsrb.com.cn/detail/173478396021206.html"]]},
 {id:16,dim:"D3",name:"故城县爱心志愿者协会（友善）",short:"爱心志愿者协会",town:"郑口镇平安大道",lon:115.98,lat:37.238,addr:"故城县平安大道交警队对过（协会登记地址）",
  story:"故城县爱心志愿者协会是全县首家经民政部门注册的民间公益组织，前身为2009年李彦博创建的爱心联盟，2015年2月更现名。协会以“扶孤助残、扶危济困”为宗旨，会员200多人，获“河北省优秀志愿服务组织”称号；先后救助近百名贫困学生、帮扶孤寡贫困老人130多名，2017年起每年慰问孤寡与百岁老人，定期到光荣院义诊。创始人李彦博2015年入选“感动河北”十大候选人物。",
  read:"从一个人的善念到一群人的制度：注册、章程、会员、年度项目，民间公益把“友善”组织化、可持续化。与政府主导的文明实践体系相比，志愿协会更灵活地触达“政策缝隙”里的人——大病患儿、突发困境家庭。观察点：协会如何甄别求助真实性？资金如何公示？这正是公益伦理与法治（慈善法）的交汇处。",
  act:"申请成为协会注册志愿者并参与一次慰问；学习其项目公示方式，为协会做一次透明度小评估；结合所学为困境儿童开设一次课业辅导。",
  todo:"待补一手资料：协会活动照片（经允许）、骨干志愿者访谈。",
  src:[["百度百科·故城县爱心志愿者协会（登记信息，需现场核实）","https://baike.baidu.com/item/%E6%95%85%E5%9F%8E%E5%8E%BF%E7%88%B1%E5%BF%83%E5%BF%97%E6%84%BF%E8%80%85%E5%8D%8F%E4%BC%9A/16985475"]]},
 {id:17,dim:"D4",name:"后里老村：空巢老人的村庄（挑战与回应）",short:"空巢老人观察",town:"里老乡后里老村",lon:115.93,lat:37.39,addr:"故城县里老乡后里老村（典型农业村，孝老食堂所在地）",
  story:"后里老村是典型农业村，随着城镇化推进和中青年劳动力转移，空巢老人现象日益凸显——这是报道原文的直白判断。村庄的回应是2024年建起的孝老食堂与送餐上门；但一顿热饭之外，就医陪护、精神孤独、数字鸿沟（不会用智能手机挂号缴费）仍是悬而未决的日常难题。共青团故城县委“寸草心”行动、衡水市“老帮老”互助养老试点等正在探索补充路径。",
  read:"把15号点位（友善的成就）与本点位（未竟的挑战）并置，是这份地图最重要的诚实：成就与挑战常常是同一件事的两面。青年责任不是空喊“关爱老人”，而是可执行的小时数——每周固定两小时的智能手机教学、每月一次的代购陪诊，都比一次性慰问更有价值。制度层面则可追问：互助养老的激励（时间储蓄、积分）能否在本村落地？",
  act:"发起“银发数字课堂”：编写大字版智能手机教程并每周授课；建立返乡大学生与独居老人的假期结对名单；就村级互助养老写一份建言献策提交村委会。",
  todo:"待补一手资料：入户访谈（经老人及家属同意，注意隐私）、村庄人口结构资料（向村委会了解）。",
  src:[["中国经济网·故城县里老乡打造农村养老服务新亮点","http://city.ce.cn/xx/202501/06/t20250106_7399957.shtml"],["共青团故城县委·“寸草心”爱老敬老志愿服务","https://mp.weixin.qq.com/s?__biz=Mzg4Nzg5ODY4OQ==&idx=1&mid=2247499443&sn=648d6a57915750262122c310c2ca0111"]]},
 {id:18,dim:"D4",name:"甘陵书院正堂：濒危的历史建筑（守护行动）",short:"濒危书院",town:"故城镇东关村",lon:115.795,lat:37.252,addr:"故城县故城镇东关村（与2号点位同一建筑，此处聚焦保护议题）",
  story:"与董子学村的焕新形成对照，甘陵书院——这座自明初至清末方圆几百里的学术盛地——如今仅存五间正堂，其余建筑已毁，长期“日渐残破”。它没有景区身份，没有研学流量，安静地立在小学校园一角。类似处境的还有散落乡间的古民居、老作坊：它们不在文保名单的聚光灯下，却同样是乡愁的物质载体。",
  read:" 遗产保护的资源总是稀缺的，注意力更是。青年能做的不是替政府修房子，而是三件具体的事：记录（影像与测绘草图）、讲述（让公众知道它值得留）、建言（通过人大代表建议、政务平台等正规渠道提出保护性利用方案）。把“仅存正堂”的现状如实呈现，本身就是对家乡负责任的理性热爱——不粉饰，也不放弃。",
  act:"完成正堂现状影像档案与病害记录（裂缝、渗漏、瓦损）；联合本地同学发起“给书院写一封信”传播活动；起草一份保护性利用建议提交县文旅部门或政务热线。",
  todo:"待补一手资料：正堂细部病害照片、学校与文物部门访谈、县志中书院沿革复印件。",
  src:[["故城县人民政府·走进故城（甘陵书院现状）","http://www.gucheng.gov.cn/col/col410/index.html"],["史书中的故城·掌上阅读（故城宣传）","https://mp.weixin.qq.com/s?__biz=Mzg3ODcwODczMQ==&idx=1&mid=2247542872&sn=6c905b2ccd5cf5a19355b2ba38fe2eca"]]}
];
/* SECTION: geo */
var LON0=115.733,LON1=116.283,LAT0=37.045,LAT1=37.55;
var W=1000,H=740,PAD=40;
function px(lon){return PAD+(lon-LON0)/(LON1-LON0)*(W-2*PAD);}
function py(lat){return PAD+(LAT1-lat)/(LAT1-LAT0)*(H-2*PAD);}
var COUNTY=[[115.76,37.52],[115.90,37.535],[116.02,37.50],[116.06,37.44],[116.04,37.38],[116.055,37.32],[116.03,37.27],[116.045,37.245],[116.02,37.225],[116.04,37.19],[116.02,37.14],[116.00,37.09],[115.96,37.065],[115.88,37.075],[115.80,37.10],[115.765,37.17],[115.775,37.25],[115.755,37.33],[115.77,37.42],[115.755,37.48]];
var CANAL=[[115.985,37.065],[115.995,37.10],[116.005,37.14],[116.02,37.185],[116.035,37.215],[116.045,37.235],[116.03,37.252],[116.005,37.243],[115.998,37.26],[116.015,37.285],[116.03,37.32],[116.045,37.37],[116.05,37.42],[116.04,37.47],[116.025,37.505]];
var QLJ=[[115.76,37.47],[115.80,37.42],[115.83,37.36],[115.86,37.30],[115.88,37.24],[115.90,37.18],[115.92,37.12],[115.94,37.07]];
var TOWNS=[["郑口镇",115.972,37.247],["故城镇",115.80,37.235],["房庄镇",115.90,37.345],["建国镇",115.975,37.095],["三朗镇",115.86,37.315],["青罕镇",115.975,37.315],["夏庄镇",115.93,37.28],["武官寨镇",115.94,37.185],["饶阳店镇",115.90,37.245],["军屯镇",115.86,37.155],["西半屯镇",115.90,37.125],["辛庄乡",115.84,37.195],["里老乡",115.93,37.395]];
function smoothPath(pts){
  var p=pts.map(function(c){return [px(c[0]),py(c[1])];});
  var d="M"+p[0][0].toFixed(1)+","+p[0][1].toFixed(1);
  for(var i=1;i<p.length-1;i++){
    var mx=(p[i][0]+p[i+1][0])/2,my=(p[i][1]+p[i+1][1])/2;
    d+=" Q"+p[i][0].toFixed(1)+","+p[i][1].toFixed(1)+" "+mx.toFixed(1)+","+my.toFixed(1);
  }
  var last=p[p.length-1];
  d+=" L"+last[0].toFixed(1)+","+last[1].toFixed(1);
  return d;
}
document.getElementById("county").setAttribute("d",smoothPath(COUNTY)+" Z");
document.getElementById("canal").setAttribute("d",smoothPath(CANAL));
document.getElementById("canal2").setAttribute("d",smoothPath(CANAL));
document.getElementById("qlj").setAttribute("d",smoothPath(QLJ));
var cl=document.getElementById("canallabel");
cl.setAttribute("x",px(116.06));cl.setAttribute("y",py(37.40));
var ql=document.getElementById("qljlabel");
ql.setAttribute("x",px(115.775));ql.setAttribute("y",py(37.435));
/* SECTION: render map */
var SVGNS="http://www.w3.org/2000/svg";
var tg=document.getElementById("townlabels");
TOWNS.forEach(function(t){
  var tx=document.createElementNS(SVGNS,"text");
  tx.setAttribute("x",px(t[1]));tx.setAttribute("y",py(t[2]));
  tx.setAttribute("font-size","12");tx.setAttribute("fill","#a4977c");
  tx.setAttribute("text-anchor","middle");tx.textContent=t[0];
  tg.appendChild(tx);
});
var mg=document.getElementById("markers");
POINTS.forEach(function(pt){
  var g=document.createElementNS(SVGNS,"g");
  g.setAttribute("class","mk");g.setAttribute("data-id",pt.id);g.setAttribute("data-dim",pt.dim);
  g.setAttribute("tabindex","0");g.setAttribute("role","button");
  var x=px(pt.lon),y=py(pt.lat);
  var halo=document.createElementNS(SVGNS,"circle");
  halo.setAttribute("cx",x);halo.setAttribute("cy",y);halo.setAttribute("r","13");
  halo.setAttribute("fill",DIMS[pt.dim].color);halo.setAttribute("opacity","0.15");
  var core=document.createElementNS(SVGNS,"circle");
  core.setAttribute("class","core");
  core.setAttribute("cx",x);core.setAttribute("cy",y);core.setAttribute("r","8");
  core.setAttribute("fill",DIMS[pt.dim].color);core.setAttribute("stroke","#fffdf8");core.setAttribute("stroke-width","2");
  var num=document.createElementNS(SVGNS,"text");
  num.setAttribute("x",x);num.setAttribute("y",y+3.5);num.setAttribute("text-anchor","middle");
  num.setAttribute("font-size","10");num.setAttribute("fill","#fff");num.setAttribute("font-weight","700");
  num.textContent=pt.id;
  var lab=document.createElementNS(SVGNS,"text");
  lab.setAttribute("x",x+12);lab.setAttribute("y",y+4);
  lab.setAttribute("font-size","12.5");lab.setAttribute("fill","#3d372e");
  lab.setAttribute("paint-order","stroke");lab.setAttribute("stroke","#f6f1e7");lab.setAttribute("stroke-width","3");
  lab.textContent=pt.short;
  g.appendChild(halo);g.appendChild(core);g.appendChild(num);g.appendChild(lab);
  g.addEventListener("click",function(){openDrawer(pt.id);});
  g.addEventListener("keydown",function(e){if(e.key==="Enter"||e.key===" "){e.preventDefault();openDrawer(pt.id);}});
  mg.appendChild(g);
});
/* SECTION: render cards */
var cb=document.getElementById("cardblocks");
Object.keys(DIMS).forEach(function(dk){
  var block=document.createElement("div");block.className="dimblock";block.dataset.dim=dk;
  var h=document.createElement("h3");h.style.borderColor=DIMS[dk].color;h.textContent=DIMS[dk].name;
  var grid=document.createElement("div");grid.className="grid";
  POINTS.filter(function(p){return p.dim===dk;}).forEach(function(pt){
    var card=document.createElement("div");card.className="card";card.dataset.dim=dk;card.dataset.id=pt.id;
    var no=document.createElement("div");no.className="no";no.textContent="点位 "+String(pt.id).padStart(2,"0")+" · "+pt.town;
    var h4=document.createElement("h4");h4.textContent=pt.name;
    var p=document.createElement("p");p.textContent=pt.story.slice(0,72)+"……";
    var btn=document.createElement("button");btn.className="more";btn.textContent="查看解读 →";
    btn.addEventListener("click",function(){openDrawer(pt.id);});
    card.appendChild(no);card.appendChild(h4);card.appendChild(p);card.appendChild(btn);
    grid.appendChild(card);
  });
  block.appendChild(h);block.appendChild(grid);cb.appendChild(block);
});
/* SECTION: filter */
var curDim="all";
function applyFilter(dim){
  curDim=dim;
  document.querySelectorAll(".fbtn").forEach(function(b){b.classList.toggle("on",b.dataset.dim===dim);});
  var n=0;
  document.querySelectorAll(".mk").forEach(function(m){
    var show=(dim==="all"||m.dataset.dim===dim);
    m.classList.toggle("dimmed",!show);if(show)n++;
  });
  document.querySelectorAll(".card").forEach(function(c){c.classList.toggle("hidden",!(dim==="all"||c.dataset.dim===dim));});
  document.querySelectorAll(".dimblock").forEach(function(b){b.style.display=(dim==="all"||b.dataset.dim===dim)?"":"none";});
  document.getElementById("count").textContent="当前显示 "+n+" / "+POINTS.length+" 个点位";
}
document.getElementById("filters").addEventListener("click",function(e){
  var b=e.target.closest(".fbtn");if(b)applyFilter(b.dataset.dim);
});
applyFilter("all");
/* SECTION: drawer logic */
var drawer=document.getElementById("drawer"),mask=document.getElementById("mask");
function openDrawer(id){
  var pt=POINTS.find(function(p){return p.id===id;});if(!pt)return;
  var tag=document.getElementById("dtag");
  tag.textContent=String(pt.id).padStart(2,"0")+" · "+DIMS[pt.dim].name;
  tag.style.background=DIMS[pt.dim].color;
  document.getElementById("dtitle").textContent=pt.name;
  document.getElementById("daddr").textContent=pt.addr+" ｜ 约略坐标 "+pt.lon.toFixed(3)+"°E, "+pt.lat.toFixed(3)+"°N";
  document.getElementById("dstory").textContent=pt.story;
  document.getElementById("dread").textContent=pt.read;
  document.getElementById("dact").textContent=pt.act;
  document.getElementById("dtodo").textContent=pt.todo;
  var src=document.getElementById("dsrc");src.textContent="";
  var t=document.createElement("div");t.textContent="资料来源（公开报道，检索于2026年12月）：";src.appendChild(t);
  pt.src.forEach(function(s,i){
    var line=document.createElement("div");
    line.textContent="["+(i+1)+"] "+s[0]+" ";
    var a=document.createElement("a");a.href=s[1];a.target="_blank";a.rel="noopener";a.textContent="原文链接";
    line.appendChild(a);src.appendChild(line);
  });
  var am=document.getElementById("dnavamap");
  am.href="https://uri.amap.com/search?keyword="+encodeURIComponent("故城县"+pt.town+pt.short);
  var bm=document.getElementById("dnavbmap");
  bm.href="https://map.baidu.com/search/"+encodeURIComponent("故城县"+pt.short);
  drawer.classList.add("open");drawer.setAttribute("aria-hidden","false");
  mask.classList.add("show");
  drawer.querySelector(".dbody").scrollTop=0;
}
function closeDrawer(){drawer.classList.remove("open");drawer.setAttribute("aria-hidden","true");mask.classList.remove("show");}
document.getElementById("dclose").addEventListener("click",closeDrawer);
mask.addEventListener("click",closeDrawer);
document.addEventListener("keydown",function(e){if(e.key==="Escape")closeDrawer();});
</script>
</body>
</html>

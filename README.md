[Uploading index.html…]()
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>银龄乐活 · 南京老年活动助手</title>
<style>
:root{
  --primary:#F26A3D; --primary-dark:#D9542A; --primary-soft:#FFF0E8;
  --secondary:#2E8B7A; --secondary-soft:#E7F4F0;
  --bg:#F7F3ED; --card:#FFFFFF; --text:#22201E; --muted:#6E6862;
  --border:#E6DED3; --danger:#E5484D; --danger-soft:#FFF0F0; --gold:#E9A23B;
  --shadow:0 6px 24px rgba(80,55,35,.09); --radius:20px;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0;height:100%;font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;background:#E9E4DC;color:var(--text);font-size:17px}
body{display:flex;align-items:center;justify-content:center}
.phone{position:relative;width:100%;max-width:440px;height:100vh;max-height:900px;background:var(--bg);overflow:hidden;display:flex;flex-direction:column;box-shadow:0 20px 60px rgba(0,0,0,.18)}
@media(min-width:500px){.phone{border-radius:38px;border:8px solid #1E1B18;height:880px}}

/* 状态栏 */
.statusbar{height:36px;flex:none;display:flex;align-items:center;justify-content:space-between;padding:0 24px;font-size:14px;font-weight:600;color:#3A3632;background:var(--bg)}
.statusbar .sb-icons{display:flex;gap:5px;align-items:center}
.statusbar .sb-icons svg{width:17px;height:17px}
.proxy-banner{flex:none;background:var(--secondary);color:#fff;font-size:14px;padding:9px 16px;display:flex;align-items:center;gap:8px}
.proxy-banner svg{width:17px;height:17px;flex:none}
.proxy-banner .pb-close{margin-left:auto;background:rgba(255,255,255,.22);border:0;color:#fff;border-radius:10px;padding:5px 11px;font-size:13px;font-weight:700;cursor:pointer}

/* 屏幕 */
.screens{flex:1;position:relative;overflow:hidden}
.screen{position:absolute;inset:0;overflow-y:auto;overflow-x:hidden;padding:18px 18px 100px;display:none;-webkit-overflow-scrolling:touch}
.screen.active{display:block}
.screen::-webkit-scrollbar{display:none}
.phone.detail-mode .tabbar,.phone.detail-mode .sos-fab{display:none}

/* 通用 */
h1,h2,h3,p{margin:0}
.icon{width:24px;height:24px;flex:none;stroke:currentColor;fill:none;stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round}
.section-head{display:flex;align-items:center;justify-content:space-between;margin:26px 2px 14px}
.section-head h2{font-size:23px;font-weight:800;letter-spacing:.5px}
.section-head .more{font-size:16px;color:var(--primary);font-weight:700;cursor:pointer}
.muted{color:var(--muted)}
.safe-note{background:var(--secondary-soft);border-radius:12px;padding:11px 13px;font-size:14px;line-height:1.55;color:#206254;display:flex;gap:8px;align-items:flex-start}
.safe-note svg{width:19px;height:19px;flex:none;margin-top:2px}

/* 首页 */
.greet h1{font-size:27px;font-weight:800;line-height:1.3}
.greet p{font-size:16px;color:var(--muted);margin-top:5px}
.hero-top{display:flex;justify-content:space-between;align-items:center;padding:4px 2px}
.avatar{width:58px;height:58px;border-radius:50%;background:linear-gradient(135deg,#F6A07B,#F26A3D);color:#fff;display:flex;align-items:center;justify-content:center;font-size:23px;font-weight:800;box-shadow:0 4px 12px rgba(242,106,61,.3)}
.weather-strip{margin-top:14px;display:flex;align-items:center;gap:8px;font-size:15px;color:#5C5751}
.weather-strip svg{width:19px;height:19px;color:var(--gold)}
.safety-banner{margin:16px 0 0;background:linear-gradient(135deg,#FFF4EC,#FFEADB);border:2px solid #FBD0B6;border-radius:16px;padding:14px 15px;display:flex;gap:12px;align-items:flex-start}
.safety-banner .sb-icon{width:36px;height:36px;flex:none;border-radius:11px;background:var(--primary);color:#fff;display:flex;align-items:center;justify-content:center}
.safety-banner .sb-icon svg{width:22px;height:22px}
.safety-banner .sb-text b{font-size:16px;color:var(--primary-dark)}
.safety-banner .sb-text p{font-size:15px;line-height:1.6;color:#7A5B48;margin-top:3px}
.search{margin-top:16px;background:#fff;border:2px solid var(--border);border-radius:15px;display:flex;align-items:center;gap:10px;padding:14px 15px;font-size:16px;color:#8C857E}
.search svg{width:22px;height:22px;color:var(--muted)}
.search .voice{margin-left:auto;background:var(--secondary-soft);color:var(--secondary);border:0;border-radius:10px;padding:8px 12px;font-size:14px;font-weight:700;cursor:pointer;white-space:nowrap}
.hotwords{display:flex;flex-wrap:wrap;gap:8px;margin-top:11px}
.hotwords span{background:#fff;border:1.5px solid var(--border);border-radius:18px;padding:7px 13px;font-size:14px;color:#6A645E;cursor:pointer}
.hotwords span:active{background:var(--primary-soft)}
.cats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:20px}
.cat{display:flex;align-items:center;gap:10px;background:#fff;border-radius:15px;padding:12px 11px;box-shadow:var(--shadow);cursor:pointer;border:2px solid transparent}
.cat:active{border-color:var(--primary)}
.cat .cat-ic{width:44px;height:44px;border-radius:13px;display:flex;align-items:center;justify-content:center;color:#fff;flex:none}
.cat .cat-ic svg{width:26px;height:26px}
.cat span{font-size:15px;font-weight:700;color:#4A4540}
.filters{display:flex;gap:9px;overflow-x:auto;padding-bottom:5px;margin-bottom:6px}
.filters::-webkit-scrollbar{display:none}
.chip{flex:none;padding:9px 16px;border-radius:22px;background:#fff;border:2px solid var(--border);font-size:15px;color:#6A645E;font-weight:700;cursor:pointer;white-space:nowrap}
.chip.active{background:var(--primary);border-color:var(--primary);color:#fff}

/* 活动卡 */
.act-card{background:#fff;border-radius:var(--radius);box-shadow:var(--shadow);margin-bottom:16px;overflow:hidden;cursor:pointer;border:2px solid transparent}
.act-card:active{border-color:var(--primary)}
.act-top{height:130px;position:relative;display:flex;align-items:center;justify-content:center;color:#fff}
.act-top .src{position:absolute;top:12px;left:12px;background:rgba(255,255,255,.95);color:#3A3632;font-size:13px;font-weight:800;padding:6px 12px;border-radius:13px}
.act-top .safety-dot{position:absolute;top:12px;right:12px;width:36px;height:36px;border-radius:50%;background:rgba(46,139,122,.95);display:flex;align-items:center;justify-content:center}
.act-top .safety-dot svg{width:20px;height:20px}
.act-top .big-ic svg{width:56px;height:56px;opacity:.92}
.act-body{padding:15px 16px 17px}
.act-body h3{font-size:19px;font-weight:800;line-height:1.4}
.act-meta{margin-top:11px;display:flex;flex-direction:column;gap:8px}
.act-meta div{display:flex;align-items:center;gap:8px;font-size:15px;color:#605A54}
.act-meta svg{width:18px;height:18px;color:var(--primary)}
.act-foot{margin-top:14px;display:flex;align-items:center;justify-content:space-between;gap:10px}
.price{font-size:21px;font-weight:800;color:var(--primary)}
.price.free{color:var(--secondary)}
.btn-join{background:var(--primary);color:#fff;border:0;border-radius:13px;padding:13px 22px;font-size:16px;font-weight:800;cursor:pointer;box-shadow:0 4px 12px rgba(242,106,61,.28);min-height:48px}
.btn-join:active{transform:scale(.96)}

/* 页标题 */
.page-title{font-size:27px;font-weight:800;padding:4px 2px}
.page-sub{font-size:15px;color:var(--muted);padding:6px 2px 16px;line-height:1.5}

/* 附近 */
.loc-card{background:linear-gradient(135deg,#2E8B7A,#24705F);color:#fff;border-radius:var(--radius);padding:18px;display:flex;align-items:center;gap:13px;box-shadow:0 6px 20px rgba(46,139,122,.25)}
.loc-card .loc-ic{width:48px;height:48px;border-radius:13px;background:rgba(255,255,255,.18);display:flex;align-items:center;justify-content:center;flex:none}
.loc-card .loc-ic svg{width:26px;height:26px}
.loc-card b{font-size:17px}
.loc-card p{font-size:14px;opacity:.9;margin-top:4px}
.loc-card .reloc{margin-left:auto;background:rgba(255,255,255,.22);border:0;color:#fff;border-radius:11px;padding:10px 12px;font-size:14px;font-weight:800;cursor:pointer;white-space:nowrap;min-height:44px}
.map{position:relative;height:230px;border-radius:var(--radius);overflow:hidden;margin-top:16px;background:#EAF1E6;box-shadow:var(--shadow)}
.map-road{position:absolute;background:#fff;border-radius:3px}
.map-park{position:absolute;background:#BFE0B2;border-radius:40% 55% 45% 50%}
.map-water{position:absolute;background:#BBDCEA;border-radius:50%}
.map-pin{position:absolute;width:34px;height:34px;border-radius:50% 50% 50% 0;background:var(--primary);transform:rotate(-45deg);display:flex;align-items:center;justify-content:center;box-shadow:0 3px 8px rgba(0,0,0,.2);cursor:pointer}
.map-pin::after{content:"";position:absolute;width:11px;height:11px;background:#fff;border-radius:50%}
.map-pin.me{background:var(--secondary);width:30px;height:30px}
.map-label{position:absolute;font-size:13px;background:rgba(255,255,255,.94);padding:3px 8px;border-radius:7px;color:#4A5548;font-weight:700}
.seg{display:flex;background:#fff;border:2px solid var(--border);border-radius:14px;padding:5px;margin:16px 0;box-shadow:var(--shadow)}
.seg button{flex:1;border:0;background:transparent;padding:12px;border-radius:10px;font-size:16px;font-weight:800;color:var(--muted);cursor:pointer;min-height:46px}
.seg button.active{background:var(--secondary);color:#fff}
.venue{background:#fff;border-radius:var(--radius);box-shadow:var(--shadow);padding:16px;margin-bottom:14px;display:flex;gap:14px}
.venue .v-thumb{width:78px;height:78px;border-radius:15px;flex:none;display:flex;align-items:center;justify-content:center;color:#fff}
.venue .v-thumb svg{width:38px;height:38px}
.venue .v-info{flex:1;min-width:0}
.venue .v-info h3{font-size:18px;font-weight:800}
.venue .v-tags{display:flex;flex-wrap:wrap;gap:6px;margin-top:9px}
.venue .v-tags span{font-size:13px;background:var(--secondary-soft);color:#206254;padding:4px 9px;border-radius:9px;font-weight:700}
.venue .v-dist{font-size:14px;color:var(--muted);margin-top:9px;display:flex;align-items:center;gap:5px}
.venue .v-dist svg{width:16px;height:16px;color:var(--primary)}

/* 表单（选项为主，少打字） */
.form-card{background:#fff;border-radius:var(--radius);box-shadow:var(--shadow);padding:20px 18px}
.fgroup{margin-bottom:19px}
.fgroup label{display:block;font-size:16px;font-weight:800;color:#4A4540;margin-bottom:9px}
.fgroup input,.fgroup select,.fgroup textarea{width:100%;border:2px solid var(--border);border-radius:13px;padding:14px 15px;font-size:16px;font-family:inherit;color:var(--text);background:#FDFBF8;outline:none;min-height:52px}
.fgroup input:focus,.fgroup select:focus,.fgroup textarea:focus{border-color:var(--primary);background:#fff}
.fgroup textarea{resize:none;height:90px;line-height:1.6}
.frow{display:flex;gap:12px}
.frow>*{flex:1;min-width:0}
.opt-grid{display:flex;flex-wrap:wrap;gap:9px}
.opt{padding:11px 15px;border-radius:12px;background:#F7F3ED;border:2px solid var(--border);font-size:15px;font-weight:700;color:#5A554F;cursor:pointer;min-height:46px}
.opt.on{background:var(--primary-soft);border-color:var(--primary);color:var(--primary-dark)}
.opt.green.on{background:var(--secondary-soft);border-color:var(--secondary);color:#206254}
.btn-submit{width:100%;background:var(--primary);color:#fff;border:0;border-radius:15px;padding:17px;font-size:18px;font-weight:800;cursor:pointer;box-shadow:0 5px 16px rgba(242,106,61,.3);min-height:56px}
.btn-submit:active{transform:scale(.98)}
.tip-card{background:var(--secondary-soft);border-radius:15px;padding:15px 16px;margin-bottom:16px;display:flex;gap:11px}
.tip-card svg{width:24px;height:24px;color:var(--secondary);flex:none}
.tip-card p{font-size:15px;line-height:1.65;color:#206254}
.proposal{background:#fff;border-radius:15px;box-shadow:var(--shadow);padding:15px 16px;margin-bottom:12px}
.proposal .p-top{display:flex;justify-content:space-between;align-items:center;gap:8px}
.proposal .p-top b{font-size:16px}
.proposal .p-status{font-size:13px;font-weight:800;padding:4px 11px;border-radius:11px;background:#FFF4E3;color:#B67A18;white-space:nowrap}
.proposal .p-status.done{background:var(--secondary-soft);color:#206254}
.proposal p{font-size:14px;color:var(--muted);margin-top:9px;line-height:1.55}

/* 报名流程可视化 */
.stepper{background:#fff;border-radius:var(--radius);box-shadow:var(--shadow);padding:20px 18px}
.stepper h3{font-size:18px;font-weight:800;margin-bottom:5px}
.step{display:flex;gap:14px;position:relative;padding-bottom:22px}
.step:last-child{padding-bottom:0}
.step::before{content:"";position:absolute;left:17px;top:36px;bottom:0;width:3px;background:var(--border)}
.step:last-child::before{display:none}
.step .s-num{width:36px;height:36px;border-radius:50%;background:var(--primary-soft);color:var(--primary);display:flex;align-items:center;justify-content:center;font-size:16px;font-weight:800;flex:none;z-index:1}
.step.done .s-num{background:var(--secondary);color:#fff}
.step .s-body b{font-size:16px;display:block}
.step .s-body p{font-size:14px;color:var(--muted);margin-top:5px;line-height:1.6}
.step.done .s-body b{color:var(--secondary)}
.pay-box{margin-top:16px;background:linear-gradient(135deg,#FFF4EC,#FFE9DA);border-radius:15px;padding:16px;display:flex;align-items:center;justify-content:space-between;gap:10px}
.pay-box .pb-l b{font-size:15px;color:var(--primary-dark)}
.pay-box .pb-l p{font-size:13px;color:#9A6A50;margin-top:4px}
.pay-box button{background:var(--primary);color:#fff;border:0;border-radius:11px;padding:12px 16px;font-size:15px;font-weight:800;cursor:pointer;min-height:46px}
.subtabs{display:flex;gap:10px;margin-bottom:16px}
.subtabs button{flex:1;border:2px solid var(--border);background:#fff;border-radius:13px;padding:12px;font-size:16px;font-weight:800;color:var(--muted);cursor:pointer;min-height:48px}
.subtabs button.active{background:var(--primary);border-color:var(--primary);color:#fff}
.myreg{background:#fff;border-radius:15px;box-shadow:var(--shadow);padding:15px 16px;margin-bottom:12px;display:flex;align-items:center;gap:13px}
.myreg .mr-ic{width:48px;height:48px;border-radius:13px;background:var(--primary-soft);color:var(--primary);display:flex;align-items:center;justify-content:center;flex:none}
.myreg .mr-ic svg{width:25px;height:25px}
.myreg .mr-info{flex:1;min-width:0}
.myreg .mr-info b{font-size:15px;display:block}
.myreg .mr-info p{font-size:13px;color:var(--muted);margin-top:4px;line-height:1.4}
.myreg .mr-status{font-size:13px;font-weight:800;color:var(--secondary);background:var(--secondary-soft);padding:5px 10px;border-radius:10px;white-space:nowrap}
.empty{text-align:center;padding:38px 16px;color:var(--muted);font-size:15px;line-height:1.8}
.empty svg{width:52px;height:52px;color:#CFC7BD;margin-bottom:12px}

/* 详情页 */
.detail-bar{display:flex;align-items:center;gap:12px;padding:4px 2px 16px}
.detail-bar .back{width:46px;height:46px;border-radius:13px;background:#fff;border:2px solid var(--border);display:flex;align-items:center;justify-content:center;cursor:pointer;flex:none;font-size:24px;color:var(--text)}
.detail-bar b{font-size:18px}
.detail-cover{height:170px;border-radius:var(--radius);display:flex;align-items:center;justify-content:center;color:#fff;position:relative;overflow:hidden}
.detail-cover svg{width:74px;height:74px;opacity:.9}
.detail-cover .badge{position:absolute;left:14px;top:14px;background:rgba(255,255,255,.95);color:#3A3632;font-size:14px;font-weight:800;padding:6px 13px;border-radius:12px}
.detail-title{font-size:25px;font-weight:800;line-height:1.4;margin:18px 2px 8px}
.detail-tags{display:flex;flex-wrap:wrap;gap:8px;margin:0 2px 18px}
.detail-tags span{font-size:14px;background:var(--primary-soft);color:var(--primary-dark);padding:5px 11px;border-radius:10px;font-weight:700}
.info-card{background:#fff;border-radius:var(--radius);box-shadow:var(--shadow);padding:18px;margin-bottom:16px}
.info-card h3{font-size:19px;font-weight:800;margin-bottom:14px;display:flex;align-items:center;gap:9px}
.info-card h3 svg{width:22px;height:22px;color:var(--primary)}
.info-row{display:flex;gap:12px;padding:12px 0;border-bottom:1px solid var(--border);font-size:16px;line-height:1.6}
.info-row:last-child{border-bottom:0}
.info-row .ir-k{color:var(--muted);flex:none;width:76px;font-weight:700}
.info-row .ir-v{flex:1;color:var(--text);font-weight:600}
.addr-box{background:#FDFBF8;border:2px dashed var(--border);border-radius:13px;padding:14px;margin-top:10px;font-size:15px;line-height:1.7;color:#4A4540}
.addr-box b{color:var(--primary-dark)}
.flow-step{display:flex;gap:13px;position:relative;padding-bottom:20px}
.flow-step:last-child{padding-bottom:0}
.flow-step::before{content:"";position:absolute;left:18px;top:40px;bottom:0;width:3px;background:var(--border)}
.flow-step:last-child::before{display:none}
.flow-step .fnum{width:38px;height:38px;border-radius:50%;background:var(--primary);color:#fff;display:flex;align-items:center;justify-content:center;font-size:17px;font-weight:800;flex:none;z-index:1}
.flow-step .fbody b{font-size:16px;display:block}
.flow-step .fbody p{font-size:14px;color:var(--muted);margin-top:5px;line-height:1.6}
.flow-step .fbody .safe-mini{display:inline-flex;align-items:center;gap:5px;background:var(--secondary-soft);color:#206254;font-size:13px;font-weight:700;padding:4px 9px;border-radius:9px;margin-top:7px}
.flow-step .fbody .safe-mini svg{width:15px;height:15px}
.safety-list{display:flex;flex-direction:column;gap:11px}
.safety-list .sl{display:flex;gap:11px;align-items:flex-start;font-size:15px;line-height:1.55}
.safety-list .sl svg{width:20px;height:20px;color:var(--danger);flex:none;margin-top:2px}
.detail-join{position:sticky;bottom:0;background:linear-gradient(to top,var(--bg) 70%,transparent);padding:14px 0 4px;margin-top:8px}
.detail-join .btn-submit{font-size:19px}

/* 我的 */
.profile-head{background:linear-gradient(135deg,#F6A07B,#F26A3D);border-radius:var(--radius);padding:22px;color:#fff;display:flex;align-items:center;gap:16px;box-shadow:0 6px 20px rgba(242,106,61,.25)}
.profile-head .big-avatar{width:70px;height:70px;border-radius:50%;background:rgba(255,255,255,.25);display:flex;align-items:center;justify-content:center;font-size:29px;font-weight:800;border:2px solid rgba(255,255,255,.6)}
.profile-head b{font-size:22px}
.profile-head p{font-size:14px;opacity:.92;margin-top:5px;line-height:1.5}
.list-card{background:#fff;border-radius:var(--radius);box-shadow:var(--shadow);margin-top:16px;overflow:hidden}
.list-item{display:flex;align-items:center;gap:14px;padding:17px 18px;border-bottom:1px solid var(--border);cursor:pointer;min-height:66px}
.list-item:last-child{border-bottom:0}
.list-item .li-ic{width:42px;height:42px;border-radius:12px;display:flex;align-items:center;justify-content:center;flex:none;background:var(--primary-soft);color:var(--primary)}
.list-item .li-ic svg{width:23px;height:23px}
.list-item .li-ic.green{background:var(--secondary-soft);color:var(--secondary)}
.list-item .li-ic.red{background:var(--danger-soft);color:var(--danger)}
.list-item .li-txt{flex:1}
.list-item .li-txt b{font-size:16px;display:block}
.list-item .li-txt p{font-size:13px;color:var(--muted);margin-top:3px;line-height:1.4}
.list-item .li-val{font-size:14px;color:var(--muted)}
.toggle{width:54px;height:30px;border-radius:16px;background:#D9D3CB;position:relative;cursor:pointer;transition:.2s;flex:none}
.toggle::after{content:"";position:absolute;top:3px;left:3px;width:24px;height:24px;border-radius:50%;background:#fff;transition:.2s;box-shadow:0 1px 3px rgba(0,0,0,.2)}
.toggle.on{background:var(--secondary)}
.toggle.on::after{left:27px}
.family-member{display:flex;align-items:center;gap:12px;padding:14px 18px;border-bottom:1px solid var(--border)}
.family-member:last-child{border-bottom:0}
.family-member .fm-av{width:44px;height:44px;border-radius:50%;background:var(--secondary-soft);color:var(--secondary);display:flex;align-items:center;justify-content:center;font-weight:800;font-size:16px}
.family-member .fm-info{flex:1}
.family-member .fm-info b{font-size:15px;display:block}
.family-member .fm-info p{font-size:13px;color:var(--muted);margin-top:3px}
.family-member .fm-tag{font-size:12px;color:var(--secondary);background:var(--secondary-soft);padding:4px 10px;border-radius:9px;font-weight:800}
.safety-center .list-item .li-ic{background:var(--danger-soft);color:var(--danger)}

/* 导航 */
.tabbar{flex:none;height:72px;background:#fff;border-top:2px solid var(--border);display:flex;z-index:20;padding-bottom:env(safe-area-inset-bottom)}
.tab{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;color:#9C958D;cursor:pointer;position:relative}
.tab svg{width:27px;height:27px}
.tab span{font-size:12px;font-weight:700}
.tab.active{color:var(--primary)}
.tab .badge{position:absolute;top:10px;right:calc(50% - 22px);width:9px;height:9px;background:var(--danger);border-radius:50%;border:2px solid #fff}
.sos-fab{position:absolute;right:18px;bottom:88px;width:62px;height:62px;border-radius:50%;background:var(--danger);color:#fff;border:3px solid #fff;font-size:17px;font-weight:900;letter-spacing:.5px;box-shadow:0 6px 18px rgba(229,72,77,.45);cursor:pointer;z-index:30}
.sos-fab:active{transform:scale(.93)}

/* 弹层 */
.overlay{position:absolute;inset:0;background:rgba(30,25,20,.5);z-index:50;display:none;align-items:flex-end}
.overlay.show{display:flex}
.sheet{width:100%;background:#fff;border-radius:24px 24px 0 0;padding:24px 20px 30px;max-height:90%;overflow-y:auto;animation:slideUp .25s ease}
@keyframes slideUp{from{transform:translateY(100%)}to{transform:translateY(0)}}
.sheet .sh-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.sheet .sh-head h2{font-size:22px;font-weight:800}
.sheet .sh-head .sh-close{background:#F2EEE8;border:0;width:36px;height:36px;border-radius:50%;font-size:22px;color:var(--muted);cursor:pointer}
.sheet .act-mini{display:flex;gap:13px;align-items:center;background:var(--bg);border-radius:15px;padding:14px;margin-bottom:16px}
.sheet .act-mini .am-ic{width:54px;height:54px;border-radius:13px;display:flex;align-items:center;justify-content:center;color:#fff;flex:none}
.sheet .act-mini .am-ic svg{width:28px;height:28px}
.sheet .act-mini b{font-size:16px;display:block;line-height:1.4}
.sheet .act-mini p{font-size:14px;color:var(--muted);margin-top:5px;line-height:1.5}
.field-row{display:flex;justify-content:space-between;gap:10px;padding:13px 0;border-bottom:1px solid var(--border);font-size:15px;line-height:1.5}
.field-row span:first-child{color:var(--muted);flex:none}
.field-row span:last-child{font-weight:700;text-align:right}
.check-box{display:flex;gap:10px;align-items:flex-start;background:var(--secondary-soft);border-radius:13px;padding:14px;margin:16px 0;font-size:14px;line-height:1.6;color:#206254;cursor:pointer}
.check-box .cb-mark{width:22px;height:22px;border-radius:6px;border:2px solid var(--secondary);flex:none;display:flex;align-items:center;justify-content:center;color:#fff;font-size:14px}
.check-box.checked .cb-mark{background:var(--secondary)}
.sheet .btn-submit{margin-top:6px}
.sos-sheet{background:linear-gradient(160deg,#FFF5F5,#FFE9E9)}
.sos-sheet .sos-big{text-align:center;padding:10px 0 6px}
.sos-sheet .sos-big .sos-ring{width:88px;height:88px;border-radius:50%;background:var(--danger);color:#fff;font-size:24px;font-weight:900;display:flex;align-items:center;justify-content:center;margin:0 auto 14px;box-shadow:0 6px 20px rgba(229,72,77,.4)}
.sos-sheet .sos-big p{font-size:15px;color:#8A4A4A;line-height:1.7}
.sos-actions{display:flex;gap:12px;margin-top:20px}
.sos-actions button{flex:1;border:0;border-radius:13px;padding:15px;font-size:15px;font-weight:800;cursor:pointer;min-height:52px}
.sos-actions .call{background:var(--danger);color:#fff}
.sos-actions .contact{background:#fff;color:var(--danger);border:2px solid #F3C9CA}
.toast{position:absolute;left:50%;bottom:104px;transform:translateX(-50%) translateY(20px);background:rgba(40,35,30,.93);color:#fff;padding:14px 22px;border-radius:13px;font-size:15px;font-weight:700;z-index:80;opacity:0;pointer-events:none;transition:.28s;white-space:nowrap;max-width:88%;overflow:hidden;text-overflow:ellipsis}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

/* ========== 全局再放大（适老化） ========== */
body{font-size:20px}
.statusbar{font-size:16px}
.proxy-banner{font-size:16px}.proxy-banner .pb-close{font-size:15px}
.section-head h2{font-size:26px}.section-head .more{font-size:18px}
.safe-note{font-size:17px}
.greet h1{font-size:30px}.greet p{font-size:18px}
.weather-strip{font-size:17px}
.safety-banner .sb-text b{font-size:18px}.safety-banner .sb-text p{font-size:17px}
.search{font-size:18px}.search .voice{font-size:16px}
.hotwords span{font-size:16px}
.cat span{font-size:17px}
.chip{font-size:17px}
.act-top .src{font-size:15px}
.act-body h3{font-size:22px}
.act-meta div{font-size:17px}
.price{font-size:24px}.btn-join{font-size:18px}
.page-title{font-size:30px}.page-sub{font-size:17px}
.loc-card b{font-size:19px}.loc-card p{font-size:16px}.loc-card .reloc{font-size:16px}
.map-label{font-size:15px}
.seg button{font-size:18px}
.venue .v-info h3{font-size:21px}.venue .v-tags span{font-size:15px}.venue .v-dist{font-size:16px}
.fgroup label{font-size:18px}.fgroup input,.fgroup select,.fgroup textarea{font-size:18px}
.opt{font-size:17px}
.btn-submit{font-size:21px}
.tip-card p{font-size:17px}
.proposal .p-top b{font-size:18px}.proposal .p-status{font-size:15px}.proposal p{font-size:16px}
.stepper h3{font-size:21px}.step .s-body b{font-size:18px}.step .s-body p{font-size:16px}
.pay-box .pb-l b{font-size:17px}.pay-box .pb-l p{font-size:15px}.pay-box button{font-size:17px}
.subtabs button{font-size:18px}
.myreg .mr-info b{font-size:17px}.myreg .mr-info p{font-size:15px}.myreg .mr-status{font-size:15px}
.empty{font-size:17px}
.detail-bar b{font-size:20px}.detail-cover .badge{font-size:16px}
.detail-title{font-size:28px}.detail-tags span{font-size:16px}
.info-card h3{font-size:21px}.info-row{font-size:18px}.addr-box{font-size:17px}
.flow-step .fnum{font-size:19px}.flow-step .fbody b{font-size:18px}.flow-step .fbody p{font-size:16px}.flow-step .fbody .safe-mini{font-size:15px}
.profile-head b{font-size:25px}.profile-head p{font-size:16px}
.list-item .li-txt b{font-size:18px}.list-item .li-txt p{font-size:15px}.list-item .li-val{font-size:16px}
.family-member .fm-info b{font-size:17px}.family-member .fm-info p{font-size:15px}.family-member .fm-tag{font-size:14px}
.tab span{font-size:14px}
.sos-fab{font-size:19px}
.sheet .sh-head h2{font-size:25px}.sheet .act-mini b{font-size:18px}.sheet .act-mini p{font-size:16px}
.field-row{font-size:17px}.check-box{font-size:16px}
.sos-sheet .sos-big p{font-size:17px}.sos-actions button{font-size:17px}
.toast{font-size:17px}

/* 超大字体模式：在放大基础上再提升 */
.phone.huge .greet h1,.phone.huge .page-title{font-size:34px}
.phone.huge .detail-title{font-size:32px}
.phone.huge .section-head h2{font-size:30px}
.phone.huge .act-body h3,.phone.huge .venue .v-info h3,.phone.huge .detail-bar b{font-size:26px}
.phone.huge .price{font-size:27px}
.phone.huge .act-meta div,.phone.huge .safe-note,.phone.huge .page-sub,
.phone.huge .info-row,.phone.huge .tip-card p,.phone.huge .field-row,
.phone.huge .flow-step .fbody b,.phone.huge .step .s-body b,
.phone.huge .btn-join,.phone.huge .btn-submit,.phone.huge .opt,.phone.huge .chip,
.phone.huge .seg button,.phone.huge .subtabs button,
.phone.huge .list-item .li-txt b,.phone.huge .proposal .p-top b{font-size:20px}
.phone.huge .safety-banner .sb-text p,.phone.huge .list-item .li-txt p,
.phone.huge .act-mini b,.phone.huge .proposal p{font-size:18px}
.phone.huge .tab span{font-size:16px}
/* ========== 主办方 / 活动群 / 评价 ========== */
.org-logo{width:58px;height:58px;border-radius:16px;display:flex;align-items:center;justify-content:center;color:#fff;font-size:22px;font-weight:800;flex:none}
.org-name{font-size:19px;font-weight:800;display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.org-verified{font-size:13px;color:#fff;background:var(--secondary);padding:3px 10px;border-radius:9px}
.org-desc{font-size:16px;color:#5A554F;line-height:1.7;margin-top:12px}
.org-stats{display:flex;margin-top:14px;border-top:1px solid var(--border);padding-top:14px}
.org-stats div{flex:1;text-align:center}
.org-stats b{display:block;font-size:20px;color:var(--primary);font-weight:800}
.org-stats span{font-size:14px;color:var(--muted)}
.flow-extra{background:var(--primary-soft);border-radius:13px;padding:12px 14px;margin-top:14px}
.flow-extra .fe-title{font-size:17px;font-weight:800;color:var(--primary-dark);display:flex;align-items:center;gap:7px}
.flow-extra .fe-desc{font-size:14px;color:#8A5B48;margin-top:5px;line-height:1.6}
.flow-extra button{width:100%;margin-top:11px;background:var(--primary);color:#fff;border:0;border-radius:12px;padding:12px;font-size:17px;font-weight:800;cursor:pointer;min-height:48px}
.flow-extra button.done{background:var(--secondary)}
.review-card{margin-top:14px;background:var(--secondary-soft);border-radius:13px;padding:14px}
.review-card h4{font-size:17px;font-weight:800;color:#206254;margin-bottom:10px}
.rating-stars{display:flex;gap:6px;justify-content:center;font-size:36px;line-height:1}
.rating-stars span{cursor:pointer;color:#D9D3CB;transition:.15s}
.rating-stars span.on{color:#F5B731}
.tag-opt{display:inline-block;padding:10px 14px;border-radius:11px;background:#fff;border:2px solid var(--border);font-size:15px;font-weight:700;color:#5A554F;cursor:pointer;margin:0 8px 8px 0;min-height:44px}
.tag-opt.on{background:var(--secondary-soft);border-color:var(--secondary);color:#206254}
.photo-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:9px;margin-top:6px}
.photo-cell{aspect-ratio:1;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:26px;cursor:pointer;color:#fff;font-weight:800;position:relative;overflow:hidden}
.photo-cell.add{background:#F7F3ED;border:2px dashed var(--border);color:#A9A29A;font-size:24px}
.group-banner{background:linear-gradient(135deg,#2E8B7A,#24705F);color:#fff;border-radius:15px;padding:16px;display:flex;align-items:center;gap:13px}
.group-banner .gb-ic{width:50px;height:50px;border-radius:14px;background:rgba(255,255,255,.2);display:flex;align-items:center;justify-content:center;flex:none}
.group-banner .gb-ic svg{width:28px;height:28px}
.group-banner b{font-size:18px}
.group-banner p{font-size:14px;opacity:.9;margin-top:4px}
.group-notice{background:#FFF4E3;border-radius:12px;padding:12px 14px;margin:14px 0;font-size:14px;color:#8A5B1E;line-height:1.6;display:flex;gap:8px}
.group-notice svg{width:19px;height:19px;flex:none;margin-top:2px}
.group-msg{display:flex;gap:10px;align-items:flex-start;margin:14px 0}
.group-msg .gm-av{width:38px;height:38px;border-radius:50%;display:flex;align-items:center;justify-content:center;color:#fff;font-weight:800;font-size:14px;flex:none}
.group-msg .gm-bubble{background:#F7F3ED;border-radius:12px;padding:10px 13px;font-size:15px;line-height:1.6;max-width:82%}
.group-msg .gm-bubble b{font-size:13px;color:var(--primary-dark);display:block;margin-bottom:3px}
.group-actions{display:flex;gap:10px;margin-top:16px}
.group-actions button{flex:1;background:#F7F3ED;border:2px solid var(--border);border-radius:12px;padding:12px 6px;font-size:15px;font-weight:700;color:#5A554F;cursor:pointer;min-height:48px}
</style>
</head>
<body>
<div class="phone" id="phone">
  <div class="statusbar">
    <span>9:41</span>
    <div class="sb-icons">
      <svg viewBox="0 0 24 24" fill="currentColor" stroke="none"><path d="M2 17h3v4H2zm5-4h3v8H7zm5-4h3v12h-3zm5-5h3v17h-3z"/></svg>
      <svg viewBox="0 0 24 24" fill="currentColor" stroke="none"><path d="M12 18a2 2 0 1 0 0 4 2 2 0 0 0 0-4zm0-5c-2.5 0-4.5 1.6-5.5 4h11c-1-2.4-3-4-5.5-4zm0-5C8 8 4.5 10.2 2.8 14h18.4C19.5 10.2 16 8 12 8z"/></svg>
      <svg viewBox="0 0 26 24" fill="currentColor" stroke="none"><rect x="1" y="6" width="20" height="12" rx="3"/><rect x="23" y="9" width="2.5" height="6" rx="1"/></svg>
    </div>
  </div>

  <div class="proxy-banner" id="proxyBanner" style="display:none">
    <svg class="icon" viewBox="0 0 24 24"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/></svg>
    <span>亲友代操作：李小明（儿子）正在协助您</span>
    <button class="pb-close" onclick="toggleProxy()">退出</button>
  </div>

  <div class="screens">
    <!-- 首页 -->
    <section class="screen active" id="home">
      <div class="hero-top">
        <div class="greet"><h1>早上好，王阿姨</h1><p>南京今天也有精彩活动等您参加</p></div>
        <div class="avatar">王</div>
      </div>
      <div class="weather-strip">
        <svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/></svg>
        南京市玄武区 · 晴 22℃ · 适宜外出
      </div>
      <div class="safety-banner">
        <div class="sb-icon"><svg class="icon" viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg></div>
        <div class="sb-text"><b>今日安全提醒</b><p>午后有阵雨，外出请带伞、注意防滑。遇紧急情况请点右下角红色 SOS，家人和社区会立即收到通知。</p></div>
      </div>
      <div class="search">
        <svg class="icon" viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><path d="m21 21-4-4"/></svg>
        搜索活动、地点
        <button class="voice" onclick="voiceSearch()">语音搜索</button>
      </div>
      <div class="hotwords" id="hotwords"></div>
      <div class="section-head"><h2>活动类别</h2><span class="more" onclick="toast('已展示全部类别')">全部 ›</span></div>
      <div class="cats" id="cats"></div>
      <div class="section-head"><h2>南京精选活动</h2><span class="more" onclick="clearFilter()">清除筛选</span></div>
      <div class="filters" id="filters"></div>
      <div id="activityList"></div>
    </section>

    <!-- 附近 -->
    <section class="screen" id="nearby">
      <h1 class="page-title">附近推荐</h1>
      <p class="page-sub">基于您在南京的位置，发现身边的公园与活动地点</p>
      <div class="loc-card">
        <div class="loc-ic"><svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="10" r="3"/><path d="M12 21s7-6.3 7-11a7 7 0 1 0-14 0c0 4.7 7 11 7 11z"/></svg></div>
        <div><b>南京市玄武区 · 丹凤街</b><p>定位成功，正在为您推荐附近地点</p></div>
        <button class="reloc" onclick="toast('已重新定位 ✓')">重新定位</button>
      </div>
      <div class="map" id="map">
        <div class="map-road" style="left:0;top:100px;width:100%;height:18px;transform:rotate(-4deg)"></div>
        <div class="map-road" style="left:140px;top:0;width:16px;height:100%;transform:rotate(8deg)"></div>
        <div class="map-park" style="left:16px;top:18px;width:105px;height:78px"></div>
        <div class="map-park" style="right:20px;top:130px;width:115px;height:80px"></div>
        <div class="map-water" style="left:105px;top:150px;width:65px;height:45px"></div>
        <div class="map-pin me" style="left:185px;top:95px"></div>
        <div class="map-pin" style="left:55px;top:38px"></div>
        <div class="map-pin" style="left:300px;top:150px"></div>
        <div class="map-label" style="left:26px;top:98px">玄武湖公园</div>
        <div class="map-label" style="left:270px;top:198px">鼓楼活动中心</div>
      </div>
      <div class="seg">
        <button class="active" data-seg="park" onclick="switchSeg('park',this)">附近公园</button>
        <button data-seg="venue" onclick="switchSeg('venue',this)">活动地点</button>
      </div>
      <div id="venueList"></div>
      <div class="safe-note" style="margin-top:8px">
        <svg class="icon" viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
        <span>安全提示：公园夜间部分区域照明较弱，建议结伴出行；场馆均设有无障碍通道与急救箱，可放心前往。</span>
      </div>
    </section>

    <!-- 提案 -->
    <section class="screen" id="proposal">
      <h1 class="page-title">活动提案</h1>
      <p class="page-sub">没找到心仪的活动？点选下面的选项告诉我们，我们来帮您组织</p>
      <div class="tip-card">
        <svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4M12 8h.01"/></svg>
        <p>提案提交后，社区工作人员会在 3 个工作日内审核。采纳后短信通知您，并可协助您完成报名与缴费。尽量点选，少打字。</p>
      </div>
      <div class="form-card">
        <div class="fgroup"><label>活动名称（点选或自己填）</label>
          <div class="opt-grid" id="pTemplates"></div>
          <input id="pName" placeholder="也可自己输入名称" style="margin-top:11px">
        </div>
        <div class="fgroup"><label>活动类型</label><div class="opt-grid" id="pType"></div></div>
        <div class="fgroup"><label>期望时间</label><div class="opt-grid" id="pTime"></div></div>
        <div class="fgroup"><label>期望地点</label>
          <select id="pLoc"><option>玄武湖公园</option><option>南京市老年大学</option><option>鼓楼区社区活动中心</option><option>夫子庙街道活动中心</option><option>南京博物院</option><option>莫愁湖公园</option><option>建邺区滨江公园</option></select>
        </div>
        <div class="fgroup"><label>预计人数</label><div class="opt-grid" id="pNum"></div></div>
        <div class="fgroup"><label>安全需求（可多选）</label><div class="opt-grid" id="pSafe"></div></div>
        <div class="fgroup"><label>联系电话</label><input id="pPhone" type="tel" placeholder="用于审核结果通知"></div>
        <button class="btn-submit" onclick="submitProposal()">提交提案</button>
      </div>
      <div class="section-head"><h2>我的提案</h2></div>
      <div id="proposalList"></div>
    </section>

    <!-- 报名 -->
    <section class="screen" id="signup">
      <h1 class="page-title">报名与缴费</h1>
      <p class="page-sub">查看报名状态，每一步办理进度都清清楚楚</p>
      <div class="subtabs">
        <button class="active" data-sub="mine" onclick="switchSub('mine',this)">我的报名</button>
        <button data-sub="organizer" onclick="switchSub('organizer',this)">我是主办方</button>
      </div>
      <div id="subContent"></div>
    </section>

    <!-- 详情 -->
    <section class="screen" id="detail">
      <div class="detail-bar"><div class="back" onclick="backFromDetail()">‹</div><b>活动详情</b></div>
      <div id="detailContent"></div>
    </section>

    <!-- 我的 -->
    <section class="screen" id="profile">
      <div class="profile-head">
        <div class="big-avatar">王</div>
        <div><b>王淑兰</b><p>68岁 · 南京市玄武区 · 已实名认证</p></div>
      </div>
      <div class="list-card">
        <div class="list-item" onclick="toggleBigFont()">
          <div class="li-ic"><svg class="icon" viewBox="0 0 24 24"><path d="M4 7V4h16v3M9 20h6M12 4v16"/></svg></div>
          <div class="li-txt"><b>超大字体模式</b><p>字体已默认放大，可再切换超大</p></div><div class="toggle" id="fontToggle"></div>
        </div>
        <div class="list-item" onclick="toggleProxy()">
          <div class="li-ic green"><svg class="icon" viewBox="0 0 24 24"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/></svg></div>
          <div class="li-txt"><b>亲友代操作</b><p>让家人帮您浏览与报名</p></div><div class="toggle" id="proxyToggle"></div>
        </div>
      </div>
      <div class="section-head"><h2>我的亲友</h2><span class="more" onclick="toast('已发送添加邀请')">+ 添加</span></div>
      <div class="list-card">
        <div class="family-member"><div class="fm-av">李</div><div class="fm-info"><b>李小明</b><p>儿子 · 已绑定代操作权限</p></div><span class="fm-tag">已授权</span></div>
        <div class="family-member"><div class="fm-av">张</div><div class="fm-info"><b>张小雨</b><p>女儿 · 紧急联系人</p></div><span class="fm-tag">紧急联系人</span></div>
      </div>
      <div class="section-head"><h2>安全中心</h2></div>
      <div class="list-card safety-center">
        <div class="list-item" onclick="openSOS()"><div class="li-ic red"><svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 8v4M12 16h.01"/></svg></div><div class="li-txt"><b>紧急求助 SOS</b><p>一键联系子女与社区</p></div><span class="li-val">›</span></div>
        <div class="list-item" onclick="toast('健康档案：高血压，日常用药已记录')"><div class="li-ic"><svg class="icon" viewBox="0 0 24 24"><path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.7l-1.1-1.1a5.5 5.5 0 0 0-7.8 7.8l1.1 1.1L12 21l7.8-7.5 1.1-1.1a5.5 5.5 0 0 0 0-7.8z"/></svg></div><div class="li-txt"><b>我的健康档案</b><p>用药、过敏史、基础疾病</p></div><span class="li-val">›</span></div>
        <div class="list-item" onclick="toast('出行报备：已开启活动自动报备')"><div class="li-ic"><svg class="icon" viewBox="0 0 24 24"><path d="M22 11.1V12a10 10 0 1 1-5.9-9.1"/><path d="M22 4 12 14.01l-3-3"/></svg></div><div class="li-txt"><b>出行安全报备</b><p>活动行程自动同步给家人</p></div><span class="li-val">›</span></div>
        <div class="list-item" onclick="toast('安全提醒设置：短信+电话提醒已开启')"><div class="li-ic"><svg class="icon" viewBox="0 0 24 24"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9M13.7 21a2 2 0 0 1-3.4 0"/></svg></div><div class="li-txt"><b>安全提醒设置</b><p>天气、活动变更、缴费提醒</p></div><span class="li-val">›</span></div>
      </div>
      <p style="text-align:center;font-size:13px;color:#A9A29A;margin-top:24px">银龄乐活 v2.0 · 南京 · 守护每一段精彩晚年</p>
    </section>
  </div>

  <nav class="tabbar">
    <div class="tab active" data-target="home"><svg class="icon" viewBox="0 0 24 24"><path d="M3 10.5 12 3l9 7.5V21a1 1 0 0 1-1 1h-5v-7H9v7H4a1 1 0 0 1-1-1z"/></svg><span>首页</span></div>
    <div class="tab" data-target="nearby"><svg class="icon" viewBox="0 0 24 24"><path d="M12 21s7-6.3 7-11a7 7 0 1 0-14 0c0 4.7 7 11 7 11z"/><circle cx="12" cy="10" r="2.5"/></svg><span>附近</span></div>
    <div class="tab" data-target="proposal"><svg class="icon" viewBox="0 0 24 24"><path d="M12 20h9M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4z"/></svg><span>提案</span></div>
    <div class="tab" data-target="signup"><svg class="icon" viewBox="0 0 24 24"><rect x="5" y="4" width="14" height="17" rx="2"/><path d="M9 4V2h6v2m-6 10 2 2 4-4"/></svg><span>报名</span><span class="badge"></span></div>
    <div class="tab" data-target="profile"><svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 3.6-7 8-7s8 3 8 7"/></svg><span>我的</span></div>
  </nav>
  <button class="sos-fab" onclick="openSOS()">SOS</button>
</div>

<div class="overlay" id="overlay"><div class="sheet" id="sheet"></div></div>
<div class="toast" id="toast"></div>

<script>
/* ========== 图标 ========== */
const ICONS={
  cap:'<path d="M22 10 12 5 2 10l10 5 10-5z"/><path d="M6 12v5c3.5 2 8.5 2 12 0v-5"/>',
  music:'<path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/>',
  dumbbell:'<path d="M6.5 6.5 17.5 17.5M2 8l2-2M8 2 6 4M16 20l2-2M22 16l-2 2"/><rect x="5" y="5" width="4" height="4" rx="1"/><rect x="15" y="15" width="4" height="4" rx="1"/>',
  health:'<path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.7l-1.1-1.1a5.5 5.5 0 0 0-7.8 7.8l1.1 1.1L12 21l7.8-7.5 1.1-1.1a5.5 5.5 0 0 0 0-7.8z"/>',
  travel:'<path d="M17.8 19.2 16 11l3.5-3.5a2.1 2.1 0 0 0-3-3L13 8 4.8 6.2a1 1 0 0 0-.9 1.7L8 11l-2 2-3-.5-.5 2L6 16l1.5 3.5 2-.5L9 18l2-2 3.1 4.1a1 1 0 0 0 1.7-.9z"/>',
  people:'<circle cx="9" cy="7" r="3"/><path d="M3 21v-2a5 5 0 0 1 10 0v2M16 3.1a3 3 0 0 1 0 5.8M17 14a5 5 0 0 1 4 5v2"/>',
  pin:'<path d="M12 21s7-6.3 7-11a7 7 0 1 0-14 0c0 4.7 7 11 7 11z"/><circle cx="12" cy="10" r="2.5"/>',
  clock:'<circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/>',
  shield:'<path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>',
  tree:'<path d="M12 22v-6M8 16h8l-4-6 3-2-3-5-3 5-3 2 4 6z"/>',
  building:'<rect x="4" y="3" width="16" height="18" rx="2"/><path d="M9 8h1M14 8h1M9 12h1M14 12h1M9 16h6"/>'
};
function svg(n){return '<svg class="icon" viewBox="0 0 24 24">'+ICONS[n]+'</svg>'}
function colorIcon(n){return '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">'+ICONS[n]+'</svg>'}
function shade(hex,amt){let n=parseInt(hex.slice(1),16);let r=Math.max(0,Math.min(255,(n>>16)+amt)),g=Math.max(0,Math.min(255,((n>>8)&255)+amt)),b=Math.max(0,Math.min(255,(n&255)+amt));return '#'+((1<<24)+(r<<16)+(g<<8)+b).toString(16).slice(1)}

/* ========== 类别（每类都有活动） ========== */
const CATS=[
  {name:'老年大学',ic:'cap',c:'#F26A3D'},
  {name:'文艺娱乐',ic:'music',c:'#9B6DD6'},
  {name:'健身运动',ic:'dumbbell',c:'#2E8B7A'},
  {name:'健康讲座',ic:'health',c:'#E5484D'},
  {name:'旅游出行',ic:'travel',c:'#3B82C4'},
  {name:'社交聚会',ic:'people',c:'#E9A23B'}
];
const HOT=['国画班','合唱团','太极晨练','健康讲座','玄武湖','免费活动','老年大学'];

/* ========== 南京活动数据（18个，每类3个） ========== */
const ACTIVITIES=[
  /* 老年大学 */
  {id:1,src:'南京市老年大学',type:'老年大学',title:'水墨国画研修班 · 秋季招生',time:'每周三 14:00-16:00',
   loc:'南京市玄武区北京东路43号 南京市老年大学3楼书画室',fee:'¥180/期',dist:'1.2km',ic:'cap',c:'#F26A3D',
   safe:'教室铺设防滑地垫，配备无障碍电梯，每层设休息区与饮水点',timeKey:'week',distKey:'near',
   traffic:'地铁4号线鸡鸣寺站2号口出，步行约8分钟；门口有公交2路、11路',
   flow:['签到领取教材','安全须知与课程介绍','老师示范与分组指导','作品交流点评','签退并同步家人'],
   suit:'适合零基础、行动方便的长者',bring:'自带毛笔与水杯，穿舒适防滑鞋'},
  {id:2,src:'鼓楼区老年大学',type:'老年大学',title:'智能手机与反诈课堂',time:'每周二 09:30-11:00',
   loc:'南京市鼓楼区中山北路88号 鼓楼区社区老年大学2楼机房',fee:'免费',dist:'2.4km',ic:'cap',c:'#E07B39',
   safe:'机房配老花镜、座椅扶手，每班配2名志愿者一对一指导',timeKey:'week',distKey:'near',
   traffic:'地铁1号线鼓楼站4号口出，步行约10分钟',
   flow:['签到领取讲义','手机安全与反诈提醒','手把手操作练习','一对一答疑','签退报备'],
   suit:'适合想学手机、防诈骗的长者',bring:'带自己的手机与充电器'},
  {id:3,src:'建邺区老年大学',type:'老年大学',title:'银发声乐基础班',time:'每周四 15:00-16:30',
   loc:'南京市建邺区江东中路129号 建邺区老年大学4楼音乐教室',fee:'¥120/期',dist:'4.8km',ic:'cap',c:'#D9532A',
   safe:'教室通风良好，配座椅与饮水机，走廊有防滑提示',timeKey:'week',distKey:'far',
   traffic:'地铁2号线云锦路站3号口出，步行约12分钟',
   flow:['签到与嗓音热身','安全与用嗓提示','发声练习','分声部合唱','签退并同步家人'],
   suit:'适合喜欢唱歌、愿意练习的长者',bring:'带水杯，避免空腹参加'},

  /* 文艺娱乐 */
  {id:4,src:'小红书热帖',type:'文艺娱乐',title:'夫子庙社区合唱团周末欢唱会',time:'本周六 09:30-11:30',
   loc:'南京市秦淮区夫子庙街道瞻园路128号 社区活动中心3楼礼堂',fee:'免费',dist:'3.1km',ic:'music',c:'#9B6DD6',
   safe:'礼堂配无障碍通道、急救箱与饮水点，安排4名志愿者引导',timeKey:'week',distKey:'near',
   traffic:'地铁3号线夫子庙站2号口出，步行约6分钟',
   flow:['签到领取歌单','安全与集合点说明','合唱排练','自由欢唱与茶歇','合影签退报备'],
   suit:'适合喜欢合唱、愿意结交老友的长者',bring:'带水杯，可自带乐器'},
  {id:5,src:'老门东戏台',type:'文艺娱乐',title:'银发戏曲票友会 · 越剧专场',time:'10月18日 14:00',
   loc:'南京市秦淮区老门东历史街区箍桶巷56号 戏曲小剧场',fee:'¥30/人',dist:'3.5km',ic:'music',c:'#8A5FC7',
   safe:'剧场设无障碍座位与疏散引导员，街区路面平整防滑',timeKey:'month',distKey:'near',
   traffic:'地铁3号线武定门站3号口出，步行约10分钟',
   flow:['签到入座','安全与疏散通道说明','票友演唱','名家点评互动','有序离场报备'],
   suit:'适合戏曲爱好者',bring:'按需带水与常用药'},
  {id:6,src:'南京博物院',type:'文艺娱乐',title:'重阳节银发书画摄影展',time:'10月22日 10:00-16:00',
   loc:'南京市玄武区中山东路321号 南京博物院特展厅',fee:'免费（需预约）',dist:'1.8km',ic:'music',c:'#7B4FB8',
   safe:'展厅全程无障碍，配轮椅借用与医疗点，人流限制保障舒适',timeKey:'month',distKey:'near',
   traffic:'地铁2号线明故宫站1号口出，步行约7分钟',
   flow:['预约核验入场','安全与参观路线说明','参观书画摄影展','作者交流','签退报备'],
   suit:'适合喜欢书画摄影的长者',bring:'带身份证，穿舒适鞋'},

  /* 健身运动 */
  {id:7,src:'玄武湖公园',type:'健身运动',title:'太极养生晨练班',time:'每日 07:00-08:00',
   loc:'南京市玄武区玄武门路1号 玄武湖公园东门内晨练区',fee:'免费',dist:'1.5km',ic:'dumbbell',c:'#2E8B7A',
   safe:'晨练区设急救箱与休息长椅，教练持急救证，建议量力而行',timeKey:'today',distKey:'near',
   traffic:'地铁1号线玄武门站3号口出，步行约5分钟',
   flow:['签到与热身','安全与强度提示','太极拳教学','舒缓拉伸','签退报备'],
   suit:'适合行动方便、想温和锻炼的长者',bring:'穿宽松衣服与防滑运动鞋'},
  {id:8,src:'紫金山绿道',type:'健身运动',title:'银发健步走俱乐部',time:'每周六 07:30',
   loc:'南京市玄武区紫金山绿道白马公园入口（玄武区白马路1号）',fee:'免费',dist:'5.6km',ic:'dumbbell',c:'#267A6B',
   safe:'全程有志愿者陪走，设2个休息点与医疗包，路线平缓',timeKey:'week',distKey:'far',
   traffic:'公交20路白马公园站下，步行约3分钟',
   flow:['签到集合','路线与安全说明','分组健步走','休息点补给','终点签退报备'],
   suit:'适合有一定步行能力的长者',bring:'带水杯、毛巾，穿运动鞋'},
  {id:9,src:'建邺区滨江公园',type:'健身运动',title:'老友广场舞友谊赛',time:'10月20日 09:00',
   loc:'南京市建邺区江东中路与梦都大街交叉口 滨江公园广场',fee:'免费',dist:'6.2km',ic:'dumbbell',c:'#1F6B5E',
   safe:'广场地面防滑，设遮阳棚与饮水车，配随场医护',timeKey:'month',distKey:'far',
   traffic:'地铁2号线奥体东站1号口出，步行约12分钟',
   flow:['签到抽签','安全与热身提示','队伍展示','友谊评比','合影签退报备'],
   suit:'适合喜欢舞蹈的长者',bring:'带水杯，避免剧烈运动'},

  /* 健康讲座 */
  {id:10,src:'鼓楼区社区卫生站',type:'健康讲座',title:'三高防治与合理用药讲座',time:'本周五 15:00-16:30',
   loc:'南京市鼓楼区云南路社区卫生服务中心2楼健康教室',fee:'免费',dist:'0.6km',ic:'health',c:'#E5484D',
   safe:'教室配软座与扶手，现场提供免费血压测量与用药咨询',timeKey:'week',distKey:'near',
   traffic:'地铁4号线云南路站5号口出，步行约5分钟',
   flow:['签到测血压','安全与用药提示','医生专题讲解','一对一咨询','领取资料签退'],
   suit:'适合有三高困扰的长者',bring:'带近期体检报告与常用药清单'},
  {id:11,src:'南京市中医院',type:'健康讲座',title:'中医养生与穴位保健课堂',time:'10月19日 10:00',
   loc:'南京市秦淮区大明路156号 南京市中医院门诊楼5楼报告厅',fee:'免费（需预约）',dist:'4.2km',ic:'health',c:'#D63F45',
   safe:'报告厅无障碍，配轮椅通道与医护值守，座位充足',timeKey:'month',distKey:'near',
   traffic:'地铁3号线大明路站2号口出，步行约8分钟',
   flow:['签到领手册','安全与体质提示','中医养生讲解','穴位实操教学','签退报备'],
   suit:'适合想学养生保健的长者',bring:'穿宽松衣物，便于实操'},
  {id:12,src:'玄武区卫生站',type:'健康讲座',title:'骨关节保养与科学运动',time:'10月24日 14:00',
   loc:'南京市玄武区丹凤街社区卫生服务站1楼健教室',fee:'免费',dist:'0.8km',ic:'health',c:'#C9363C',
   safe:'现场配扶手座椅与急救设备，讲座后免费骨密度筛查',timeKey:'month',distKey:'near',
   traffic:'地铁4号线鸡鸣寺站3号口出，步行约7分钟',
   flow:['签到领取资料','安全与运动注意讲解','骨关节保养课程','免费筛查','签退报备'],
   suit:'适合关节不适、爱运动的学长者',bring:'带既往检查单'},

  /* 旅游出行 */
  {id:13,src:'小红书热帖',type:'旅游出行',title:'银发徒步 · 玄武湖环湖半日游',time:'10月18日 08:00',
   loc:'南京市玄武区玄武门路1号 玄武湖公园东门集合（环湖路线）',fee:'¥58/人',dist:'1.6km',ic:'travel',c:'#3B82C4',
   safe:'全程配随队医护，统一购买意外险，路线平缓设3个休息点',timeKey:'month',distKey:'near',
   traffic:'地铁1号线玄武门站3号口出，步行约5分钟',
   flow:['集合签到','安全与路线说明','环湖慢行','湖畔茶歇交流','终点签退报备'],
   suit:'适合体力较好、喜欢户外漫步的长者',bring:'带水、帽子、防晒用品'},
  {id:14,src:'秦淮区文旅',type:'旅游出行',title:'夫子庙秦淮河文化游',time:'10月21日 09:00',
   loc:'南京市秦淮区贡院街90号 夫子庙景区游客中心集合',fee:'¥88/人',dist:'3.2km',ic:'travel',c:'#2F6FB0',
   safe:'景区无障碍通行，配备讲解员与随队志愿者，人流错峰安排',timeKey:'month',distKey:'near',
   traffic:'地铁3号线夫子庙站2号口出，步行约4分钟',
   flow:['集合签到','安全与集合点说明','景区文化讲解','自由参观与茶歇','签退报备'],
   suit:'适合喜欢历史文化的长者',bring:'带身份证，穿舒适鞋'},
  {id:15,src:'紫金山景区',type:'旅游出行',title:'南京博物院银发专场参观',time:'10月25日 09:30',
   loc:'南京市玄武区中山东路321号 南京博物院门口集合',fee:'免费（需预约）',dist:'1.9km',ic:'travel',c:'#255E9C',
   safe:'全程无障碍参观，提供轮椅借用与医疗点，限定50人保障体验',timeKey:'month',distKey:'near',
   traffic:'地铁2号线明故宫站1号口出，步行约7分钟',
   flow:['预约核验签到','安全与参观路线说明','专场讲解参观','文物互动交流','签退报备'],
   suit:'适合喜欢文博、希望安静参观的长者',bring:'带身份证与水杯'},

  /* 社交聚会 */
  {id:16,src:'秦淮区社区',type:'社交聚会',title:'重阳节茶话会 · 老友相聚',time:'10月22日 10:00',
   loc:'南京市秦淮区长白街社区老年活动室（秦淮区长白街56号2楼）',fee:'免费',dist:'2.7km',ic:'people',c:'#E9A23B',
   safe:'场地防滑处理，备常用药与血压计，安排志愿者全程照应',timeKey:'month',distKey:'near',
   traffic:'地铁3号线常府街站4号口出，步行约8分钟',
   flow:['签到入座','安全与应急说明','茶点交流','趣味小游戏','合影签退报备'],
   suit:'喜欢聊天交友、性格开朗的长者',bring:'可带老照片分享'},
  {id:17,src:'颐和路社区',type:'社交聚会',title:'银发读书会 · 金陵旧事',time:'每周三 10:00',
   loc:'南京市鼓楼区颐和路12号 社区图书室',fee:'免费',dist:'2.2km',ic:'people',c:'#D9912E',
   safe:'图书室安静舒适，配老花镜、放大镜与饮水，走廊防滑',timeKey:'week',distKey:'near',
   traffic:'地铁4号线云南路站2号口出，步行约9分钟',
   flow:['签到领书单','安全与安静须知','共读与分享','好书推荐','签退报备'],
   suit:'喜欢阅读、愿意分享的长者',bring:'可带一本闲置好书交换'},
  {id:18,src:'鼓楼区活动中心',type:'社交聚会',title:'老友棋牌友谊赛',time:'每周五 14:00',
   loc:'南京市鼓楼区中央路73号 区老年活动中心2楼棋牌室',fee:'免费',dist:'1.4km',ic:'people',c:'#C97F22',
   safe:'棋牌室配扶手椅与饮水机，限时休息提醒，避免久坐',timeKey:'week',distKey:'near',
   traffic:'地铁1号线鼓楼站3号口出，步行约7分钟',
   flow:['签到抽签','安全与限时提示','棋牌友谊赛','交流茶歇','签退报备'],
   suit:'喜欢棋牌、想以牌会友的长者',bring:'带水杯，注意休息'}
];

const VENUES={
  park:[
    {name:'玄武湖公园',ic:'tree',c:'#2E8B7A',tags:['无障碍通道','夜间照明','休息座椅','急救箱'],dist:'距您 1.5km · 步行约 18 分钟'},
    {name:'莫愁湖公园',ic:'tree',c:'#3B8C5A',tags:['湖景步道','急救箱','卫生间','遮阳亭'],dist:'距您 3.2km · 骑行约 15 分钟'},
    {name:'紫金山绿道',ic:'tree',c:'#2E8B7A',tags:['平缓步道','志愿服务站','直饮水','休息点'],dist:'距您 5.6km · 公交 20 分钟'}
  ],
  venue:[
    {name:'南京市老年大学',ic:'cap',c:'#F26A3D',tags:['无障碍电梯','医务室','多功能厅'],dist:'距您 1.2km · 步行约 15 分钟'},
    {name:'鼓楼区社区活动中心',ic:'building',c:'#9B6DD6',tags:['电梯','书画室','急救箱'],dist:'距您 1.4km · 步行约 17 分钟'},
    {name:'南京博物院',ic:'building',c:'#3B82C4',tags:['轮椅借用','医疗点','无障碍展厅'],dist:'距您 1.9km · 步行约 22 分钟'}
  ]
};

/* ========== 状态 ========== */
let state={time:'all',dist:'all',type:'all',keyword:'',seg:'park',sub:'mine',proxy:false,bigFont:false};
let proposals=[{name:'周末书法交流小组',type:'老年大学',time:'周末',safe:'无障碍通道、休息座椅',desc:'希望有老师和桌椅。'}];
let form={pType:'老年大学',pTime:'周末',pNum:'6-10人',pSafe:[]};
let detailFrom='home';
/* 全流程状态：已报名、已缴费、已开始、已评价、已入群 */
let joined=new Set([4]);          // 已报名活动 id
let paid=new Set([4]);            // 已缴费活动 id
let started=new Set();            // 已开始活动 id
let rated=new Set();              // 已评价活动 id
let inGroup=new Set();            // 已进活动群 id
/* 主办方介绍（根据来源/类型生成，含简单介绍） */
function orgOf(a){
  const descMap={
    '老年大学':'由市级老年大学坚持办学，专注银发教育与艺术修养，配备专业师资与无障碍教室，让长者学得安心、学得开心。',
    '文艺娱乐':'由社区文艺骨干与热心的老朋友自发组成，常年组织合唱、戏曲、书画等公益文化交流，志愿者经验丰富。',
    '健身运动':'由持证健身教练与社区体育志愿者共同发起，倡导科学、安全、适度的运动方式，配备急救人员随场。',
    '健康讲座':'联合市三甲医院与社区卫生服务中心的专家团队定期义诊，专注长者慢病管理与合理用药科普。',
    '旅游出行':'专注中老年友好出行的社区服务平台，线路全程配备随队医护、意外保险与休息补给点。',
    '社交聚会':'由社区老年联谊会组织，定期举办茶话会、读书会、棋牌友谊赛，帮助长者结交新朋友、乐享晚年。'
  };
  const name=a.src&&a.src.length<=10?a.src:(a.type+'活动组委会');
  return {
    name,
    phone:'025-'+(80000000+(a.id*137)%9999999).toString().padStart(7,'0').slice(0,7),
    desc:descMap[a.type]||'南京本地社区公益组织，长期服务老年朋友，活动安全有序、广受好评。',
    years:3+(a.id%7),
    events:40+(a.id%9)*12
  };
}

/* ========== 渲染 ========== */
function renderCats(){
  document.getElementById('cats').innerHTML=CATS.map(c=>`<div class="cat" onclick="filterType('${c.name}')"><div class="cat-ic" style="background:${c.c}">${colorIcon(c.ic)}</div><span>${c.name}</span></div>`).join('');
}
function renderHot(){
  document.getElementById('hotwords').innerHTML='<span style="background:var(--primary-soft);border-color:var(--primary);color:var(--primary-dark);font-weight:800">热门搜索</span>'+HOT.map(h=>`<span onclick="searchWord('${h}')">${h}</span>`).join('');
}
function renderFilters(){
  const groups=[
    {key:'time',opts:[['all','全部时间'],['today','今天'],['week','本周'],['month','本月']]},
    {key:'dist',opts:[['all','全部距离'],['near','附近'],['far','较远']]},
    {key:'type',opts:[['all','全部类别'],...CATS.map(c=>[c.name,c.name])]}
  ];
  document.getElementById('filters').innerHTML=groups.map(g=>g.opts.map(([v,l])=>`<div class="chip ${state[g.key]===v?'active':''}" onclick="setFilter('${g.key}','${v}')">${l}</div>`).join('')).join('');
}
function renderActivities(){
  let list=ACTIVITIES.filter(a=>
    (state.time==='all'||a.timeKey===state.time)&&
    (state.dist==='all'||a.distKey===state.dist)&&
    (state.type==='all'||a.type===state.type)&&
    (!state.keyword||(a.title+a.loc+a.type).includes(state.keyword))
  );
  document.getElementById('activityList').innerHTML=list.length?list.map(a=>`
    <div class="act-card" onclick="openDetail(${a.id})">
      <div class="act-top" style="background:linear-gradient(135deg,${a.c},${shade(a.c,-25)})">
        <span class="src">${a.src}</span>
        <div class="safety-dot" title="安全提示">${svg('shield')}</div>
        <div class="big-ic">${colorIcon(a.ic)}</div>
      </div>
      <div class="act-body">
        <h3>${a.title}</h3>
        <div class="act-meta">
          <div>${svg('clock')} ${a.time}</div>
          <div>${svg('pin')} ${a.loc}</div>
        </div>
        <div class="safe-note" style="margin-top:12px">${svg('shield')}<span>${a.safe}</span></div>
        <div class="act-foot">
          <span class="price ${a.fee.startsWith('免费')?'free':''}">${a.fee}</span>
          <button class="btn-join" onclick="event.stopPropagation();openJoin(${a.id})">一键报名</button>
        </div>
      </div>
    </div>`).join(''):'<div class="empty">没有符合条件的活动<br>您可以到「提案」页点选想参加的活动</div>';
}
function renderVenues(){
  document.getElementById('venueList').innerHTML=VENUES[state.seg].map(v=>`
    <div class="venue">
      <div class="v-thumb" style="background:${v.c}">${colorIcon(v.ic)}</div>
      <div class="v-info"><h3>${v.name}</h3>
        <div class="v-tags">${v.tags.map(t=>`<span>${t}</span>`).join('')}</div>
        <div class="v-dist">${svg('pin')} ${v.dist}</div>
      </div>
    </div>`).join('');
}
function renderProposals(){
  document.getElementById('proposalList').innerHTML=proposals.map(p=>`
    <div class="proposal"><div class="p-top"><b>${p.name}</b><span class="p-status ${p.status==='已采纳'?'done':''}">${p.status}</span></div>
    <p>${p.type} · ${p.time} · ${p.safe}<br>${p.desc}</p></div>`).join('');
}
function renderSub(){
  if(state.sub==='mine'){
    document.getElementById('subContent').innerHTML=`
      <div class="myreg"><div class="mr-ic">${svg('music')}</div><div class="mr-info"><b>夫子庙社区合唱团</b><p>本周六 09:30 · 秦淮区瞻园路128号</p></div><span class="mr-status">已报名</span></div>
      <div class="stepper">
        <h3>缴费报名流程可视化</h3><p class="muted" style="font-size:14px;margin:5px 0 18px">以「水墨国画研修班」为例，每一步都可查询</p>
        <div class="step done"><div class="s-num">✓</div><div class="s-body"><b>1. 浏览活动详情</b><p>查看详细地址、流程图与安全须知，系统同步安全提醒</p></div></div>
        <div class="step done"><div class="s-num">✓</div><div class="s-body"><b>2. 填写报名信息</b><p>姓名、联系方式、健康信息（可由亲友代填）</p></div></div>
        <div class="step done"><div class="s-num">✓</div><div class="s-body"><b>3. 在线缴费</b><p>微信或子女代付，费用透明，电子凭证留档</p></div></div>
        <div class="step"><div class="s-num">4</div><div class="s-body"><b>4. 报名成功 · 进入活动群</b><p>缴费后自动进入活动群，可看群消息、群相册与安全签到</p></div></div>
        <div class="step"><div class="s-num">5</div><div class="s-body"><b>5. 活动提醒与安全跟踪</b><p>活动前1天提醒，现场确认活动开始，结束后评价打分</p></div></div>
      </div>
      <div class="pay-box"><div class="pb-l"><b>待缴费：水墨国画研修班</b><p>¥180 / 期 · 支持亲友代付</p></div><button onclick="openPay(1)">去缴费</button></div>`;
  }else{
    document.getElementById('subContent').innerHTML=`
      <div class="tip-card"><svg class="icon" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4M12 8h.01"/></svg><p>主办方发布活动后需平台审核。系统自动附加安全提醒模板，支持老年人一键报名与亲友代付。尽量点选，少打字。</p></div>
      <div class="form-card">
        <div class="fgroup"><label>活动名称（点选或自己填）</label>
          <div class="opt-grid">${['书法交流班','合唱活动','健康讲座','健步走','茶话会'].map(t=>`<div class="opt" onclick="fillValue('oName','${t}',this)">${t}</div>`).join('')}</div>
          <input id="oName" placeholder="也可自己输入名称" style="margin-top:11px">
        </div>
        <div class="frow">
          <div class="fgroup"><label>活动类型</label><select id="oType"><option>老年大学</option><option>文艺娱乐</option><option>健身运动</option><option>健康讲座</option><option>旅游出行</option><option>社交聚会</option></select></div>
          <div class="fgroup"><label>举办日期</label><input id="oDate" type="date"></div>
        </div>
        <div class="fgroup"><label>活动地点</label><select id="oLoc"><option>玄武湖公园</option><option>南京市老年大学</option><option>鼓楼区社区活动中心</option><option>南京博物院</option><option>秦淮区社区活动中心</option></select></div>
        <div class="frow">
          <div class="fgroup"><label>费用（元）</label><div class="opt-grid">${['免费','30','58','88','180'].map(t=>`<div class="opt" onclick="fillValue('oFee','${t==='免费'?'0':t}',this)">${t}</div>`).join('')}</div><input id="oFee" type="number" placeholder="也可输入金额" style="margin-top:11px"></div>
          <div class="fgroup"><label>人数上限</label><select id="oCap"><option>20人</option><option>30人</option><option>50人</option><option>100人</option></select></div>
        </div>
        <div class="fgroup"><label>安全说明（必填，可点选）</label>
          <div class="opt-grid" id="oSafeOpts">${['无障碍通道','医护在场','急救箱','防滑地面','休息座椅','志愿引导','意外保险'].map(t=>`<div class="opt green" onclick="this.classList.toggle('on')">${t}</div>`).join('')}</div>
        </div>
        <button class="btn-submit" onclick="publishActivity()">发布活动</button>
      </div>`;
  }
}

/* ========== 详情 ========== */
function openDetail(id){
  const a=ACTIVITIES.find(x=>x.id===id);
  detailFrom=document.querySelector('.tab.active')?.dataset.target||'home';
  document.getElementById('phone').classList.add('detail-mode');
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById('detail').classList.add('active');
  document.getElementById('detail').scrollTop=0;
  document.getElementById('detailContent').innerHTML=`
    <div class="detail-cover" style="background:linear-gradient(135deg,${a.c},${shade(a.c,-25)})">
      <span class="badge">${a.src}</span>${colorIcon(a.ic)}
    </div>
    <h2 class="detail-title">${a.title}</h2>
    <div class="detail-tags"><span>${a.type}</span><span>${a.fee}</span><span>${a.dist}</span><span>安全认证</span></div>

    <div class="info-card">
      <h3>${svg('clock')}活动基本信息</h3>
      <div class="info-row"><span class="ir-k">活动时间</span><span class="ir-v">${a.time}</span></div>
      <div class="info-row"><span class="ir-k">详细地址</span><span class="ir-v">${a.loc}<div class="addr-box"><b>交通方式：</b>${a.traffic}</div></span></div>
      <div class="info-row"><span class="ir-k">适合人群</span><span class="ir-v">${a.suit}</span></div>
      <div class="info-row"><span class="ir-k">自备物品</span><span class="ir-v">${a.bring}</span></div>
    </div>

    <div class="info-card">
      <h3>${svg('people')}主办方介绍</h3>
      <div class="org-head">
        <div class="org-logo" style="background:${a.c}">${orgOf(a).name.slice(0,1)}</div>
        <div><div class="org-name">${orgOf(a).name}<span class="org-verified">平台认证</span></div><div class="muted" style="font-size:14px;margin-top:4px">联系电话：${orgOf(a).phone}</div></div>
      </div>
      <p class="org-desc">${orgOf(a).desc}</p>
      <div class="org-stats">
        <div><b>${orgOf(a).years}年</b><span>服务年限</span></div>
        <div><b>${orgOf(a).events}场</b><span>已办活动</span></div>
        <div><b>4.9分</b><span>长者好评</span></div>
      </div>
    </div>

    <div class="info-card">
      <h3>${svg('shield')}安全须知</h3>
      <div class="safety-list">
        <div class="sl">${svg('shield')}<span>${a.safe}</span></div>
        <div class="sl">${svg('shield')}<span>出行前请告知家人行程，活动期间手机保持畅通。</span></div>
        <div class="sl">${svg('shield')}<span>现场如感不适，请立即告知穿马甲的志愿者或拨打右下角 SOS。</span></div>
        <div class="sl">${svg('shield')}<span>本活动已通过安全审核，报名后自动向紧急联系人报备。</span></div>
      </div>
    </div>

    <div class="info-card">
      <h3>${svg('clock')}活动流程图</h3>
      ${a.flow.map((f,i)=>`<div class="flow-step"><div class="fnum">${i+1}</div><div class="fbody"><b>${f}</b><p>${['工作人员核对报名信息','讲解当日安全与注意事项','在志愿者引导下有序进行','茶歇交流与工作人员答疑','签退并同步家人行程结束'][i]}</p>${(i===1||i===4)?`<span class="safe-mini">${svg('shield')}安全环节</span>`:''}</div></div>`).join('')}
      <div class="flow-extra">
        <div class="fe-title">${svg('clock')}活动开始</div>
        <div class="fe-desc" id="startDesc_${a.id}">${started.has(a.id)?'活动已开始，祝您玩得开心！':'到达现场后点此确认开始，家人将收到通知。'}</div>
        <button id="startBtn_${a.id}" class="${started.has(a.id)?'done':''}" onclick="startActivity(${a.id})">${started.has(a.id)?'✓ 活动已开始':'确认活动开始'}</button>
      </div>
      <div class="flow-extra" style="background:var(--secondary-soft)">
        <div class="fe-title" style="color:#206254">${svg('shield')}活动结束评价</div>
        <div class="fe-desc" style="color:#206254">活动结束后，给本次活动和照片打个分吧。</div>
        <button id="evalBtn_${a.id}" class="${rated.has(a.id)?'done':''}" onclick="openEvaluate(${a.id})">${rated.has(a.id)?'✓ 已评价，查看':'去评价 · 选项+贴图'}</button>
      </div>
    </div>

    <div class="detail-join" id="detailJoin_${a.id}"></div>
  `;
  renderDetailJoin(a);
}
function backFromDetail(){
  document.getElementById('phone').classList.remove('detail-mode');
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(detailFrom).classList.add('active');
}

/* ========== 交互 ========== */
function toast(m){const t=document.getElementById('toast');t.textContent=m;t.classList.add('show');clearTimeout(t._t);t._t=setTimeout(()=>t.classList.remove('show'),2600)}
function openSheet(h){document.getElementById('sheet').innerHTML=h;document.getElementById('overlay').classList.add('show')}
function closeSheet(){document.getElementById('overlay').classList.remove('show')}
document.getElementById('overlay').addEventListener('click',e=>{if(e.target.id==='overlay')closeSheet()});

document.querySelectorAll('.tab').forEach(tab=>tab.addEventListener('click',()=>{
  document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));tab.classList.add('active');
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(tab.dataset.target).classList.add('active');
}));
function setFilter(k,v){state[k]=v;state.keyword='';renderFilters();renderActivities();toast('筛选已更新')}
function filterType(n){state.type=n;state.keyword='';renderFilters();renderActivities();switchTab('home');toast('已筛选：'+n)}
function searchWord(w){state.keyword=w;state.type='all';state.time='all';state.dist='all';renderFilters();renderActivities();switchTab('home');toast('搜索：'+w)}
function voiceSearch(){toast('语音搜索已开启，请说出活动名称（演示：已为您搜索"合唱团"）');setTimeout(()=>searchWord('合唱团'),900)}
function clearFilter(){state.time='all';state.dist='all';state.type='all';state.keyword='';renderFilters();renderActivities();toast('已清除全部筛选')}
function switchTab(id){document.querySelector(`.tab[data-target="${id}"]`)?.click()}
function switchSeg(seg,el){state.seg=seg;document.querySelectorAll('.seg button').forEach(b=>b.classList.remove('active'));el.classList.add('active');renderVenues()}
function switchSub(sub,el){state.sub=sub;document.querySelectorAll('.subtabs button').forEach(b=>b.classList.remove('active'));el.classList.add('active');renderSub()}
function fillValue(id,val,el){document.getElementById(id).value=val;el.parentElement.querySelectorAll('.opt').forEach(o=>o.classList.remove('on'));el.classList.add('on')}

function openJoin(id){
  const a=ACTIVITIES.find(x=>x.id===id);
  activeJoinId=id;
  openSheet(`<div class="sh-head"><h2>一键报名</h2><button class="sh-close" onclick="closeSheet()">×</button></div>
    <div class="act-mini"><div class="am-ic" style="background:${a.c}">${colorIcon(a.ic)}</div><div><b>${a.title}</b><p>${a.time}<br>${a.loc}</p></div></div>
    <div class="field-row"><span>报名人</span><span>王淑兰（本人）</span></div>
    <div class="field-row"><span>联系方式</span><span>138****0000</span></div>
    <div class="field-row"><span>费用</span><span>${a.fee}</span></div>
    <div class="field-row"><span>出行报备</span><span>将同步给女儿张小雨</span></div>
    <div class="field-row"><span>安全须知</span><span style="text-align:left">${a.safe}</span></div>
    <div class="check-box checked" id="safeCheck" onclick="this.classList.toggle('checked')"><div class="cb-mark">✓</div><span>我已阅读《安全须知》并了解活动流程，活动中注意身体状况，必要时及时求助。</span></div>
    <button class="btn-submit" onclick="confirmJoin()">确认报名</button>
    <p class="muted" style="text-align:center;font-size:13px;margin-top:12px">需要家人协助？可在「我的」开启亲友代操作</p>`);
}
function confirmJoin(){
  const a=ACTIVITIES.find(x=>x.id===activeJoinId);
  if(!document.getElementById('safeCheck').classList.contains('checked')){toast('请先阅读并勾选安全须知');return}
  if(a.fee&&!a.fee.startsWith('免费')){closeSheet();openPay(a.id);return}
  joined.add(a.id);paid.add(a.id);
  closeSheet();renderDetailJoin(a);toast('报名成功！行程已报备给家人 ✓');
  setTimeout(()=>openGroup(a.id),500);
}
let activeJoinId=null;
function openPay(id){
  const a=ACTIVITIES.find(x=>x.id===id);
  const amount=a.fee.replace(/[^\d]/g,'')||'0';
  openSheet(`<div class="sh-head"><h2>确认缴费</h2><button class="sh-close" onclick="closeSheet()">×</button></div>
    <div class="field-row"><span>项目</span><span>${a.title}</span></div>
    <div class="field-row"><span>金额</span><span style="color:var(--primary)">¥${amount||'0'}.00</span></div>
    <div class="field-row"><span>支付方式</span><span>微信 / 亲友代付</span></div>
    <div class="safe-note" style="margin-top:16px">${svg('shield')}<span>缴费凭证将留存，费用透明可查。如需帮助，家人可通过代操作模式协助支付。</span></div>
    <button class="btn-submit" style="margin-top:18px" onclick="payDone(${a.id})">确认支付 ¥${amount||'0'}</button>`);
}
function payDone(id){
  const a=ACTIVITIES.find(x=>x.id===id);
  joined.add(id);paid.add(id);
  closeSheet();renderDetailJoin(a);toast('缴费成功，报名已确认 ✓');
  setTimeout(()=>openGroup(id),500);
}
/* 详情页底部按钮：未报名→报名；已报名未缴费→缴费；已缴费→进活动群 */
function renderDetailJoin(a){
  const el=document.getElementById('detailJoin_'+a.id);
  if(!el)return;
  if(joined.has(a.id)&&paid.has(a.id)){
    el.innerHTML=`<button class="btn-submit" onclick="openGroup(${a.id})">进入活动群 · 查看群消息</button>`;
  }else if(joined.has(a.id)&&!paid.has(a.id)){
    el.innerHTML=`<button class="btn-submit" onclick="openPay(${a.id})">待缴费 · 立即支付</button>`;
  }else{
    el.innerHTML=`<button class="btn-submit" onclick="openJoin(${a.id})">一键报名 ${a.fee}</button>`;
  }
}
/* 缴费成功后进入活动群 */
function openGroup(id){
  const a=ACTIVITIES.find(x=>x.id===id);
  inGroup.add(id);
  openSheet(`<div class="sh-head"><h2>活动群</h2><button class="sh-close" onclick="closeSheet()">×</button></div>
    <div class="group-banner">
      <div class="gb-ic">${svg('people')}</div>
      <div><b>${a.title} · 活动群</b><p>${joined.has(id)?'您已报名成功，欢迎加入':'群内共 36 位老朋友'} · 安全提醒已开启</p></div>
    </div>
    <div class="group-notice">${svg('shield')}<span><b>群公告</b>：请于活动当天提前 15 分钟到达集合点，如遇阴雨天气注意防滑。群内可随时联系志愿者与家人，安全有保障。</span></div>
    <div class="group-msg"><div class="gm-av" style="background:${a.c}">主</div><div class="gm-bubble"><b>主办方 · ${orgOf(a).name}</b>欢迎大家加入！本次活动已通过安全审核，详细地址与流程见活动详情页，有任何需要随时在群里说。</div></div>
    <div class="group-msg"><div class="gm-av" style="background:#2E8B7A">志</div><div class="gm-bubble"><b>志愿者 · 小李</b>大家好～我是本次活动的志愿者，现场会穿蓝色马甲。活动当天我会在这提醒大家集合与签到哦。</div></div>
    <div class="group-actions">
      <button onclick="toast('已打开群相册，可查看往期活动照片')">群相册</button>
      <button onclick="toast('安全签到已开启，到达现场后点击签到')">安全签到</button>
      <button onclick="toast('正在拨打主办方电话 ${orgOf(a).phone}')">联系主办方</button>
    </div>
    <button class="btn-submit" style="margin-top:16px" onclick="closeSheet();toast('已进入活动群，安全提醒持续守护中 ✓')">进入群聊</button>`);
}
/* 活动开始确认 */
function startActivity(id){
  started.add(id);
  const d=document.getElementById('startDesc_'+id),b=document.getElementById('startBtn_'+id);
  if(d)d.textContent='活动已开始，祝您玩得开心！行程已同步给家人。';
  if(b){b.textContent='✓ 活动已开始';b.classList.add('done')}
  toast('活动已开始，家人已收到通知 ✓');
}
/* 活动结束评价：星级 + 选项 + 照片贴图 */
let evalState={id:null,star:0,tags:new Set(),photos:[]};
function openEvaluate(id){
  evalState={id,star:5,tags:new Set(),photos:[]};
  const a=ACTIVITIES.find(x=>x.id===id);
  const tags=['组织有序','收获很大','安全放心','交到朋友','场地舒适','讲解耐心','值得推荐'];
  const photoColors=['#F2A07B','#9B6DD6','#2E8B7A','#3B82C4'];
  openSheet(`<div class="sh-head"><h2>活动结束评价</h2><button class="sh-close" onclick="closeSheet()">×</button></div>
    <div class="act-mini"><div class="am-ic" style="background:${a.c}">${colorIcon(a.ic)}</div><div><b>${a.title}</b><p>活动已结束，感谢您的参与</p></div></div>
    <div class="review-card"><h4>给本次活动打分</h4>
      <div class="rating-stars" id="starBox">${[1,2,3,4,5].map(n=>`<span class="on" onclick="pickStar(${n})">★</span>`).join('')}</div>
    </div>
    <div class="review-card"><h4>满意度选项（可多选）</h4>
      <div>${tags.map(t=>`<span class="tag-opt" onclick="pickTag('${t}',this)">${t}</span>`).join('')}</div>
    </div>
    <div class="review-card"><h4>上传活动照片贴图</h4>
      <div class="photo-grid" id="photoGrid">${renderPhotos()}</div>
    </div>
    <button class="btn-submit" style="margin-top:18px" onclick="submitEvaluate()">提交评价</button>`);
}
function pickStar(n){
  evalState.star=n;
  document.querySelectorAll('#starBox span').forEach((s,i)=>s.classList.toggle('on',i<n));
}
function pickTag(t,el){if(evalState.tags.has(t)){evalState.tags.delete(t);el.classList.remove('on')}else{evalState.tags.add(t);el.classList.add('on')}}
function renderPhotos(){
  const cells=evalState.photos.map((c,i)=>`<div class="photo-cell" style="background:${c}" onclick="removePhoto(${i})">📷</div>`);
  if(evalState.photos.length<4)cells.push(`<div class="photo-cell add" onclick="addPhoto()">＋</div>`);
  return cells.join('');
}
function addPhoto(){
  const colors=['#F2A07B','#9B6DD6','#2E8B7A','#3B82C4','#E9A23B','#E5484D'];
  evalState.photos.push(colors[evalState.photos.length%colors.length]);
  document.getElementById('photoGrid').innerHTML=renderPhotos();
  toast('已添加一张活动照片（演示贴图）');
}
function removePhoto(i){evalState.photos.splice(i,1);document.getElementById('photoGrid').innerHTML=renderPhotos()}
function submitEvaluate(){
  const id=evalState.id;
  rated.add(id);
  closeSheet();
  const b=document.getElementById('evalBtn_'+id);
  if(b){b.textContent='✓ 已评价，查看';b.classList.add('done')}
  toast('评价已提交：'+evalState.star+'星 · '+evalState.tags.size+'项标签 · '+evalState.photos.length+'张照片 ✓');
}

/* 提案：选项式（少打字） */
function renderProposalForm(){
  const templates=['周末书法交流','合唱团活动','太极晨练班','健康讲座','玄武湖健步走','茶话会联谊'];
  document.getElementById('pTemplates').innerHTML=templates.map(t=>`<div class="opt" onclick="pickTemplate('${t}',this)">${t}</div>`).join('');
  document.getElementById('pType').innerHTML=CATS.map(c=>`<div class="opt ${form.pType===c.name?'on':''}" onclick="pickOpt('pType','${c.name}',this)">${c.name}</div>`).join('');
  document.getElementById('pTime').innerHTML=['工作日上午','工作日下午','周末','每日清晨','不限'].map(t=>`<div class="opt ${form.pTime===t?'on':''}" onclick="pickOpt('pTime','${t}',this)">${t}</div>`).join('');
  document.getElementById('pNum').innerHTML=['5人以下','6-10人','11-20人','20人以上'].map(t=>`<div class="opt ${form.pNum===t?'on':''}" onclick="pickOpt('pNum','${t}',this)">${t}</div>`).join('');
  document.getElementById('pSafe').innerHTML=['无障碍通道','休息座椅','医护在场','防滑地面','无障碍卫生间','志愿引导'].map(t=>`<div class="opt green ${form.pSafe.includes(t)?'on':''}" onclick="toggleSafe('${t}',this)">${t}</div>`).join('');
}
function pickTemplate(t,el){document.getElementById('pName').value=t;el.parentElement.querySelectorAll('.opt').forEach(o=>o.classList.remove('on'));el.classList.add('on')}
function pickOpt(k,v,el){form[k]=v;el.parentElement.querySelectorAll('.opt').forEach(o=>o.classList.remove('on'));el.classList.add('on')}
function toggleSafe(t,el){const i=form.pSafe.indexOf(t);if(i>=0)form.pSafe.splice(i,1);else form.pSafe.push(t);el.classList.toggle('on')}
function submitProposal(){
  const name=document.getElementById('pName').value.trim();
  if(!name){toast('请先点选一个活动名称');return}
  proposals.unshift({name,type:form.pType,time:form.pTime,safe:form.pSafe.length?form.pSafe.join('、'):'无障碍通道',desc:'联系方式：'+(document.getElementById('pPhone').value||'未填写')});
  document.getElementById('pName').value='';document.getElementById('pPhone').value='';
  document.querySelectorAll('#pTemplates .opt,#pSafe .opt').forEach(o=>o.classList.remove('on'));form.pSafe=[];
  renderProposals();toast('提案已提交，3个工作日内审核 ✓');
}
function publishActivity(){
  const name=document.getElementById('oName').value.trim();
  const safeOpts=[...document.querySelectorAll('#oSafeOpts .opt.on')].map(o=>o.textContent);
  if(!name){toast('请先点选或填写活动名称');return}
  if(!safeOpts.length){toast('请至少点选一项安全说明');return}
  ACTIVITIES.unshift({id:Date.now(),src:'主办方发布',type:document.getElementById('oType').value,title:name,
    time:document.getElementById('oDate').value||'待定',loc:'南京市'+document.getElementById('oLoc').value,
    fee:document.getElementById('oFee').value==='0'||!document.getElementById('oFee').value?'免费':'¥'+document.getElementById('oFee').value+'/人',
    dist:'—',ic:'cap',c:'#F26A3D',safe:safeOpts.join('、'),timeKey:'week',distKey:'near',
    traffic:'详细交通信息将在审核通过后补充',
    flow:['签到集合','安全须知讲解','活动进行','交流茶歇','签退报备'],
    suit:'活动详情以审核通过后公布为准',bring:'带水杯，穿舒适鞋'});
  document.getElementById('oName').value='';document.getElementById('oFee').value='';
  document.querySelectorAll('#oSafeOpts .opt').forEach(o=>o.classList.remove('on'));
  renderActivities();toast('活动已发布，等待平台审核 ✓');
}

function toggleProxy(){
  state.proxy=!state.proxy;
  document.getElementById('proxyBanner').style.display=state.proxy?'flex':'none';
  document.getElementById('proxyToggle').classList.toggle('on',state.proxy);
  toast(state.proxy?'已开启亲友代操作模式':'已退出亲友代操作模式');
}
function toggleBigFont(){
  state.bigFont=!state.bigFont;
  document.getElementById('fontToggle').classList.toggle('on',state.bigFont);
  document.querySelector('.phone').classList.toggle('huge',state.bigFont);
  toast(state.bigFont?'已切换超大字体':'已恢复大字体');
}
function openSOS(){
  openSheet(`<div class="sos-sheet"><div class="sh-head"><h2 style="color:var(--danger)">紧急求助 SOS</h2><button class="sh-close" onclick="closeSheet()">×</button></div>
    <div class="sos-big"><div class="sos-ring">SOS</div><p>如遇突发情况，我们将立即通知您的紧急联系人<br>并同步位置给社区工作人员</p></div>
    <div class="field-row"><span>当前位置</span><span>南京市玄武区丹凤街 · 已定位</span></div>
    <div class="field-row"><span>紧急联系人</span><span>张小雨（女儿）</span></div>
    <div class="field-row"><span>健康档案</span><span>高血压 · 已记录</span></div>
    <div class="sos-actions"><button class="call" onclick="closeSheet();toast('正在呼叫女儿 张小雨…')">呼叫家人</button><button class="contact" onclick="closeSheet();toast('位置已发送给社区工作人员 ✓')">通知社区</button></div>
  </div>`);
}

/* 初始化 */
renderCats();renderHot();renderFilters();renderActivities();renderVenues();renderProposals();renderSub();renderProposalForm();
</script>
</body>
</html>

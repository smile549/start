<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>星空实验室 · 治愈系星空的化学发光</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;}
html,body{
  width:100%;height:100%;overflow:hidden;
  background:#7c93f2;
  font-family:"Songti SC","STSong","Noto Serif SC","Source Han Serif SC","KaiTi","STKaiti",serif;
  color:#fffaf4;user-select:none;-webkit-tap-highlight-color:transparent;
}
canvas{position:fixed;inset:0;display:block;}
#sky{z-index:0;}
#fx{z-index:3;pointer-events:none;}

/* 柔光与颗粒 */
.soft-glow{
  position:fixed;inset:0;z-index:1;pointer-events:none;
  background:radial-gradient(ellipse 76% 64% at 50% 42%,rgba(255,255,255,0.16) 0%,transparent 62%,rgba(65,45,125,0.18) 100%);
}
.grain{
  position:fixed;inset:0;z-index:98;pointer-events:none;opacity:.07;mix-blend-mode:soft-light;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.82' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='180' height='180' filter='url(%23n)'/%3E%3C/svg%3E");
  background-size:180px 180px;
}

/* ============ 通用场景 ============ */
.scene{
  position:fixed;inset:0;z-index:10;
  opacity:0;pointer-events:none;
  transition:opacity .9s ease;
  display:flex;align-items:center;justify-content:center;
}
.scene.active{opacity:1;pointer-events:auto;}

/* ============ 封面（宫崎骏治愈风） ============ */
#sceneTitle{
  align-items:center;justify-content:center;
  padding:0 20px;
}
.cover-illustration{
  position:absolute;right:-2vw;bottom:-1vh;
  width:min(58vw,760px);
  pointer-events:none;z-index:2;
  filter:drop-shadow(0 12px 30px rgba(70,45,130,0.22));
  animation:floatBench 6s ease-in-out infinite;
}
@keyframes floatBench{
  0%,100%{transform:translateY(0);}
  50%{transform:translateY(-6px);}
}

.cover-clouds{
  position:absolute;left:0;right:0;bottom:0;height:38vh;
  pointer-events:none;z-index:1;
  background:
    radial-gradient(ellipse 42% 55% at 12% 96%, rgba(255,224,244,.78), transparent 70%),
    radial-gradient(ellipse 38% 48% at 36% 102%, rgba(235,210,255,.75), transparent 72%),
    radial-gradient(ellipse 46% 52% at 78% 104%, rgba(255,226,214,.72), transparent 72%);
  filter:blur(12px);
}

.cover-inner{
  position:relative;z-index:4;
  max-width:580px;
  margin-right:min(34vw,390px);
  text-align:center;
  padding:26px 30px 24px;
  border-radius:28px;
  background:linear-gradient(180deg,rgba(255,255,255,0.16) 0%,rgba(130,118,225,0.16) 55%,rgba(88,72,168,0.24) 100%);
  border:1.5px solid rgba(255,248,235,0.55);
  box-shadow:
    0 18px 56px rgba(62,45,128,0.26),
    inset 0 1px 0 rgba(255,255,255,0.65);
  backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);
  animation:coverIn 1.4s cubic-bezier(.2,.8,.2,1) both;
}
@keyframes coverIn{
  0%{opacity:0;transform:translateY(34px) scale(.96);}
  100%{opacity:1;transform:translateY(0) scale(1);}
}

.cover-seal{
  width:48px;height:48px;margin:0 auto 16px;
  display:flex;align-items:center;justify-content:center;
  background:linear-gradient(145deg,#ff8ea6,#c85a8e);
  border:1.5px solid #fff5e0;
  color:#fffdf7;font-size:22px;border-radius:14px;
  transform:rotate(-4deg);
  box-shadow:0 6px 18px rgba(200,90,142,0.35), 0 0 22px rgba(255,215,235,0.55);
  animation:sealFloat 4s ease-in-out infinite;
}
@keyframes sealFloat{
  0%,100%{transform:rotate(-4deg) translateY(0);}
  50%{transform:rotate(-4deg) translateY(-5px);}
}

.cover-kicker{
  font-size:11px;letter-spacing:.38em;text-indent:.38em;
  color:rgba(255,248,236,0.9);
  margin-bottom:10px;
  text-shadow:0 2px 8px rgba(85,65,160,0.35);
}

.cover-title{
  font-family:"STXingkai","Xingkai SC","KaiTi","STKaiti",serif;
  font-size:clamp(48px,7.6vw,88px);
  font-weight:400;
  line-height:1.08;
  letter-spacing:.12em;text-indent:.12em;
  background:linear-gradient(180deg,#ffffff 0%,#fff6dc 36%,#ffe2b8 68%,#ffd0e2 100%);
  -webkit-background-clip:text;background-clip:text;
  -webkit-text-fill-color:transparent;
  filter:
    drop-shadow(0 0 24px rgba(255,240,210,0.85))
    drop-shadow(0 4px 14px rgba(92,68,165,0.45));
  margin-bottom:8px;
}
.cover-en{
  font-family:Georgia,"Times New Roman",serif;
  font-size:10px;letter-spacing:.44em;text-indent:.44em;
  color:rgba(255,246,232,0.78);
  margin-bottom:18px;
}
.cover-divider{
  width:140px;height:2px;margin:0 auto 18px;
  background:linear-gradient(90deg,transparent,rgba(255,246,224,0.95),transparent);
  border-radius:2px;
}
.cover-lead{
  font-size:14px;line-height:2.05;letter-spacing:.12em;
  color:rgba(255,251,244,0.95);
  margin-bottom:24px;
  text-shadow:0 2px 10px rgba(72,52,140,0.42);
}
.cover-lead em{
  font-style:normal;
  color:#fff3be;
  font-weight:600;
}
.cover-actions{
  display:flex;gap:12px;justify-content:center;flex-wrap:wrap;
}
.enter-btn{
  padding:13px 42px;
  border-radius:999px;
  border:1.5px solid rgba(255,250,240,0.92);
  background:linear-gradient(135deg,#ff9cb8 0%,#c69cff 55%,#8fc7ff 100%);
  color:#fffef9;
  font-family:inherit;font-size:15px;
  letter-spacing:.36em;text-indent:.36em;
  cursor:pointer;
  box-shadow:0 8px 26px rgba(145,100,230,0.38), inset 0 1px 0 rgba(255,255,255,0.75);
  transition:all .4s cubic-bezier(.2,.8,.2,1);
}
.enter-btn:hover{
  transform:translateY(-2px) scale(1.03);
  box-shadow:0 12px 34px rgba(165,120,245,0.5), 0 0 28px rgba(255,228,245,0.75);
  filter:brightness(1.06);
}

.cover-hint{
  margin-top:14px;
  font-size:10px;letter-spacing:.28em;
  color:rgba(255,248,238,0.75);
}

/* ============ 第一幕：焰色认元素 ============ */
.hud{
  position:fixed;top:0;left:0;right:0;z-index:15;
  display:flex;justify-content:space-between;align-items:center;
  padding:20px 28px;pointer-events:none;
}
.hud-title{
  display:flex;align-items:center;gap:9px;
  padding:7px 16px;border-radius:999px;
  background:rgba(255,255,255,0.22);
  border:1px solid rgba(255,250,240,0.6);
  font-size:12px;letter-spacing:.22em;color:#fffdf8;
  backdrop-filter:blur(6px);
}
.seal-sm{
  width:22px;height:22px;border-radius:7px;
  display:flex;align-items:center;justify-content:center;
  background:linear-gradient(145deg,#ff8ea6,#c85a8e);
  color:#fff;font-size:12px;
}
.hud-count{
  padding:7px 16px;border-radius:999px;
  background:rgba(255,255,255,0.22);
  border:1px solid rgba(255,250,240,0.6);
  font-family:Georgia,serif;font-size:13px;letter-spacing:.18em;color:#fffdf8;
  backdrop-filter:blur(6px);
}

.stage{
  position:absolute;left:50%;top:47%;
  width:520px;height:520px;margin:-260px 0 0 -260px;
  transform-origin:center center;
}
.ring{position:absolute;inset:0;}

.el-node{
  position:absolute;width:78px;height:78px;margin:-39px 0 0 -39px;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  cursor:pointer;
  transition:transform .4s cubic-bezier(.2,.8,.2,1),opacity .5s;
}
.orb{
  width:60px;height:60px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  background:
    radial-gradient(circle at 32% 28%,rgba(255,255,255,0.75),transparent 48%),
    radial-gradient(circle at 55% 62%,rgba(185,155,255,0.42),rgba(102,88,198,0.78) 78%);
  border:2px solid rgba(255,250,240,0.85);
  box-shadow:
    0 8px 22px rgba(76,56,155,0.28),
    inset 0 2px 8px rgba(255,255,255,0.65);
  transition:all .4s cubic-bezier(.2,.8,.2,1);
}
.sym{
  font-family:Georgia,"Times New Roman",serif;
  font-size:21px;font-weight:600;color:#fffef9;
  text-shadow:0 1px 6px rgba(62,45,130,0.45);
}
.cn{
  font-size:11px;color:#fffdf7;font-weight:600;
  margin-top:5px;letter-spacing:2px;text-indent:2px;
  text-shadow:0 1px 6px rgba(60,42,125,0.55);
}
.el-node:hover .orb{
  transform:scale(1.1);
  border-color:#fff;
  box-shadow:0 0 26px rgba(255,246,210,0.95),0 10px 28px rgba(90,65,180,0.36);
}
.el-node.done{opacity:.22;pointer-events:none;filter:saturate(.35);}
.el-node.lit .orb{
  transform:scale(1.38);
  border-color:#fff;
  box-shadow:0 0 40px rgba(255,248,220,0.98),0 0 80px rgba(255,200,235,0.85);
}
.el-node.lit{opacity:0;transition:opacity .85s .3s;}
.el-node.fail{animation:shake .5s;}
@keyframes shake{
  0%,100%{transform:translate(0,0);}
  20%{transform:translate(-6px,2px);}
  40%{transform:translate(6px,-2px);}
  60%{transform:translate(-4px,-3px);}
  80%{transform:translate(4px,3px);}
}

/* 中央星炉 */
.furnace{
  position:absolute;left:260px;top:260px;width:156px;height:156px;margin:-78px 0 0 -78px;
  display:flex;align-items:center;justify-content:center;
  pointer-events:none;
}
.furnace-ring{position:absolute;inset:0;width:100%;height:100%;animation:ringSpin 36s linear infinite;}
@keyframes ringSpin{to{transform:rotate(360deg);}}
.furnace-core{
  position:absolute;width:84px;height:84px;border-radius:50%;
  background:radial-gradient(circle,rgba(255,252,235,0.88),rgba(255,215,238,0.42) 52%,transparent 74%);
  animation:pulse 3.6s ease-in-out infinite;
}
@keyframes pulse{
  0%,100%{transform:scale(1);opacity:.82;}
  50%{transform:scale(1.14);opacity:1;}
}
.furnace.burning .furnace-core{
  background:radial-gradient(circle,rgba(255,255,245,0.98),rgba(255,200,240,0.72) 48%,transparent 74%);
  animation:pulse 1s ease-in-out infinite;
}

/* 对话卡 */
.dialog{
  position:fixed;left:50%;bottom:26px;transform:translateX(-50%);
  width:min(720px,calc(100vw - 40px));z-index:16;
  padding:22px 28px 18px;
  border-radius:20px;
  background:linear-gradient(180deg,rgba(255,255,255,0.30),rgba(116,98,205,0.42));
  border:1.5px solid rgba(255,250,240,0.72);
  box-shadow:0 12px 38px rgba(65,45,135,0.28), inset 0 1px 0 rgba(255,255,255,0.75);
  backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);
}
.dlg-name{
  position:absolute;left:22px;top:-13px;
  padding:3px 16px;border-radius:999px;
  background:linear-gradient(135deg,#ff9ab6,#b48cff);
  border:1px solid #fff8ee;
  font-size:11px;letter-spacing:.3em;text-indent:.3em;
  color:#fffef9;
  box-shadow:0 4px 12px rgba(120,85,210,0.35);
}
.dlg-text{
  font-size:15px;line-height:1.95;letter-spacing:.06em;
  color:#fffdf8;
  text-shadow:0 1px 6px rgba(65,48,135,0.42);
  min-height:56px;
}

/* 星体揭晓 */
.reveal{
  position:fixed;inset:0;z-index:25;pointer-events:none;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  text-align:center;padding:0 28px;
  opacity:0;transition:opacity .8s ease;
}
.reveal.show{opacity:1;}
.reveal-star{
  font-family:"STXingkai","Xingkai SC","KaiTi",serif;
  font-size:clamp(40px,7.6vw,78px);
  letter-spacing:.16em;text-indent:.16em;
  margin-bottom:12px;
}
.reveal-sub{
  font-family:Georgia,serif;font-size:13px;letter-spacing:.26em;
  color:#fff7e6;margin-bottom:16px;
  text-shadow:0 2px 10px rgba(60,45,130,0.5);
}
.reveal-lore{
  max-width:540px;font-size:14px;line-height:1.95;
  letter-spacing:.05em;color:#fffaf2;
  padding:16px 24px;border-radius:16px;
  background:rgba(76,58,155,0.38);
  border:1px solid rgba(255,248,236,0.55);
  backdrop-filter:blur(8px);
}

/* 终章 */
.finale{
  position:fixed;inset:0;z-index:30;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  background:radial-gradient(ellipse at 50% 45%,rgba(255,240,250,0.26),rgba(84,62,162,0.62));
  opacity:0;pointer-events:none;transition:opacity 1.2s ease;
  text-align:center;padding:0 28px;
}
.finale.show{opacity:1;pointer-events:auto;}
.finale-card{
  max-width:580px;padding:32px 34px 28px;border-radius:26px;
  background:linear-gradient(180deg,rgba(255,255,255,0.28),rgba(105,86,198,0.44));
  border:1.5px solid rgba(255,250,240,0.78);
  box-shadow:0 18px 56px rgba(56,38,122,0.35), inset 0 1px 0 rgba(255,255,255,0.8);
  backdrop-filter:blur(12px);
}
.finale h2{
  font-family:"STXingkai","Xingkai SC","KaiTi",serif;
  font-size:clamp(34px,5.8vw,54px);font-weight:400;
  letter-spacing:.22em;text-indent:.22em;
  color:#fffdf7;
  text-shadow:0 0 28px rgba(255,236,190,0.85),0 4px 14px rgba(65,45,140,0.45);
  margin-bottom:16px;
}
.finale p{
  font-size:14px;line-height:2.05;letter-spacing:.12em;
  color:#fffaf2;margin-bottom:26px;
}
.again-btn{
  padding:12px 38px;border-radius:999px;
  border:1.5px solid #fffaf0;
  background:linear-gradient(135deg,#ff9cb8,#c69cff 55%,#8fc7ff);
  color:#fffef9;font-family:inherit;font-size:14px;
  letter-spacing:.34em;text-indent:.34em;cursor:pointer;
  box-shadow:0 8px 26px rgba(140,95,230,0.4);
  transition:all .4s;
}
.again-btn:hover{
  transform:translateY(-2px) scale(1.03);
  box-shadow:0 12px 34px rgba(165,120,245,0.52);
}

/* ============ 第二幕：化学发光调色沙盒 ============ */
.game-ui{
  position:fixed;inset:0;z-index:20;pointer-events:none;
  opacity:0;visibility:hidden;transition:opacity .9s ease,visibility .9s ease;
}
.game-ui.active{opacity:1;visibility:visible;pointer-events:auto;}
.top-bar{
  position:absolute;top:0;left:0;right:0;
  display:flex;justify-content:space-between;align-items:center;
  padding:18px 26px;pointer-events:none;
}
.brand{
  display:flex;align-items:center;gap:9px;
  padding:7px 16px;border-radius:999px;
  background:rgba(255,255,255,0.24);
  border:1px solid rgba(255,250,240,0.65);
  font-size:12px;letter-spacing:.22em;color:#fffdf8;
  backdrop-filter:blur(6px);
}
.brand .seal{
  width:22px;height:22px;border-radius:7px;
  display:flex;align-items:center;justify-content:center;
  background:linear-gradient(145deg,#ff8ea6,#c85a8e);
  color:#fff;font-size:12px;
}
.top-actions{display:flex;gap:8px;pointer-events:auto;}
.top-btn{
  padding:8px 16px;border-radius:999px;
  background:rgba(255,255,255,0.26);
  border:1.2px solid rgba(255,250,240,0.72);
  color:#fffdf8;font-family:inherit;
  font-size:11px;letter-spacing:.22em;text-indent:.22em;
  cursor:pointer;transition:all .35s;
  backdrop-filter:blur(6px);
}
.top-btn:hover{
  background:rgba(255,255,255,0.42);
  box-shadow:0 0 20px rgba(255,240,210,0.7);
  transform:translateY(-1px);
}

/* 底部试剂瓶 */
.dock{
  position:absolute;left:50%;bottom:20px;transform:translateX(-50%);
  display:flex;gap:10px;align-items:flex-end;
  padding:12px 20px 10px;
  border-radius:22px;
  background:linear-gradient(180deg,rgba(255,255,255,0.26),rgba(110,92,204,0.38));
  border:1.5px solid rgba(255,250,240,0.68);
  backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);
  box-shadow:0 12px 38px rgba(65,45,135,0.28);
  pointer-events:auto;
}
.dock-item{
  display:flex;flex-direction:column;align-items:center;gap:4px;
  cursor:pointer;transition:transform .25s;position:relative;
}
.dphial{
  width:44px;height:44px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-family:Georgia,serif;font-size:12px;font-weight:600;color:#fffef9;
  background:radial-gradient(circle at 34% 28%,rgba(255,255,255,0.85),rgba(var(--rc),0.72) 52%,rgba(78,62,165,0.88) 100%);
  border:2px solid rgba(255,252,244,0.9);
  box-shadow:0 6px 16px rgba(65,45,140,0.26),0 0 16px rgba(var(--rc),0.45);
  transition:all .3s;
}
.dock-item:hover .dphial{
  transform:scale(1.14) translateY(-4px);
  box-shadow:0 8px 22px rgba(70,45,150,0.34),0 0 28px rgba(var(--rc),0.85);
}
.dock-item:active .dphial{transform:scale(0.94);}
.dname{
  font-size:9px;letter-spacing:.5px;color:#fffdf7;font-weight:600;
  text-shadow:0 1px 5px rgba(58,42,125,0.55);
  white-space:nowrap;
}
.dbar{
  width:30px;height:3px;background:rgba(255,255,255,0.32);
  border-radius:2px;overflow:hidden;
}
.dfill{
  height:100%;width:0%;background:#fffbe8;
  transition:width .35s ease;
  box-shadow:0 0 8px rgba(255,248,220,0.9);
}
.dock-sep{width:1px;height:30px;background:rgba(255,250,240,0.35);align-self:center;}

.hint-bar{
  position:absolute;left:50%;bottom:122px;transform:translateX(-50%);
  padding:7px 20px;border-radius:999px;
  background:rgba(255,255,255,0.24);
  border:1px solid rgba(255,250,240,0.58);
  font-size:11px;letter-spacing:.18em;color:#fffdf8;
  text-align:center;white-space:nowrap;
  backdrop-filter:blur(6px);
  transition:opacity .6s;
  z-index:22;
}
.hint-bar.hidden{opacity:0;}

/* 配方手册与视频弹窗 */
.modal{
  position:fixed;inset:0;z-index:40;
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  background:rgba(44,32,102,0.62);
  backdrop-filter:blur(8px);
  opacity:0;visibility:hidden;transition:opacity .4s,visibility .4s;
  padding:20px;
}
.modal.show{opacity:1;visibility:visible;}
.modal-card{
  width:min(680px,92vw);max-height:82vh;overflow-y:auto;
  padding:26px 28px 24px;border-radius:22px;
  background:linear-gradient(180deg,rgba(255,252,248,0.94),rgba(235,226,255,0.94));
  color:#4a3a78;
  border:2px solid #fff;
  box-shadow:0 20px 60px rgba(45,28,110,0.42);
}
.modal-card::-webkit-scrollbar{width:5px;}
.modal-card::-webkit-scrollbar-thumb{background:#b7a4f0;border-radius:4px;}
.modal-card h3{
  font-family:"STKaiti","KaiTi",serif;
  font-size:23px;color:#6d4fc4;margin-bottom:4px;
}
.modal-sub{
  font-size:11px;letter-spacing:.24em;color:#9482c6;margin-bottom:18px;
}
.formula-box{
  padding:13px 16px;margin-bottom:12px;border-radius:14px;
  background:rgba(255,255,255,0.78);
  border-left:4px solid #b48cff;
  box-shadow:0 4px 12px rgba(130,105,220,0.12);
}
.f-tag{
  font-size:11px;font-weight:700;letter-spacing:.2em;color:#8b66e0;margin-bottom:5px;
}
.f-eq{
  font-family:"Cambria Math",Georgia,serif;
  font-size:15px;line-height:1.85;color:#3f2f70;font-weight:600;
}
.f-eq em{font-style:normal;color:#e05297;}
.f-note{
  font-size:12px;line-height:1.75;color:#6f5e9c;margin-top:5px;
}
.dye-list{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px;}
.dye-pill{
  display:flex;align-items:center;gap:6px;
  padding:5px 12px;border-radius:999px;
  background:#fff;
  border:1.5px solid rgba(var(--dc),0.65);
  font-size:12px;color:#4d3c7d;font-weight:600;
}
.dye-pill i{
  width:10px;height:10px;border-radius:50%;
  background:rgb(var(--dc));box-shadow:0 0 8px rgba(var(--dc),0.8);
}
.modal-close{
  margin-top:16px;padding:11px 36px;width:100%;
  border-radius:999px;border:none;
  background:linear-gradient(135deg,#ff9cb8,#b88cff 55%,#87c4ff);
  color:#fff;font-family:inherit;font-size:14px;font-weight:600;
  letter-spacing:.3em;text-indent:.3em;cursor:pointer;
  box-shadow:0 8px 22px rgba(150,105,240,0.36);
}
.modal-close:hover{filter:brightness(1.05);transform:translateY(-1px);}

.video-box{
  width:min(760px,92vw);aspect-ratio:16/9;
  border-radius:18px;overflow:hidden;
  border:2px solid rgba(255,250,242,0.85);
  box-shadow:0 18px 56px rgba(28,16,75,0.55);
  background:#1b1435;
}
.video-box iframe{width:100%;height:100%;border:none;display:block;}

@media (max-width:820px){
  .cover-illustration{
    width:74vw;right:-6vw;bottom:-2vh;opacity:.78;
  }
  .cover-inner{
    margin-right:0;
    max-width:92vw;
    padding:22px 20px 20px;
  }
  .cover-title{font-size:clamp(42px,11vw,66px);}
  .cover-lead{font-size:13px;}
  .dock{gap:6px;padding:10px 12px 8px;bottom:12px;}
  .dphial{width:35px;height:35px;font-size:11px;}
  .dname{font-size:8px;}
  .dbar{width:22px;}
  .hint-bar{bottom:98px;font-size:10px;}
  .top-bar{padding:12px 14px;}
}
</style>
</head>
<body>

<canvas id="sky"></canvas>
<div class="soft-glow"></div>
<canvas id="fx"></canvas>
<div class="grain"></div>

<!-- ============ 封面 ============ -->
<section class="scene active" id="sceneTitle">
  <div class="cover-clouds"></div>

  <!-- 治愈系动漫实验室木桌与发光试管插画 -->
  <div class="cover-illustration" aria-hidden="true">
    <svg viewBox="0 0 680 420" fill="none" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <linearGradient id="woodTop" x1="0" y1="0" x2="1" y2="0">
          <stop offset="0%" stop-color="#c59c82"/>
          <stop offset="50%" stop-color="#dfc0a2"/>
          <stop offset="100%" stop-color="#b8896f"/>
        </linearGradient>
        <linearGradient id="woodFront" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#9c715a"/>
          <stop offset="100%" stop-color="#6f4b3e"/>
        </linearGradient>
        <linearGradient id="glass" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="rgba(255,255,255,0.85)"/>
          <stop offset="45%" stop-color="rgba(255,255,255,0.26)"/>
          <stop offset="100%" stop-color="rgba(255,255,255,0.52)"/>
        </linearGradient>
        <linearGradient id="liqBlue" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#5ea8ff"/>
          <stop offset="100%" stop-color="#b7ecff"/>
        </linearGradient>
        <linearGradient id="liqPurple" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#a570ff"/>
          <stop offset="100%" stop-color="#ffc4f4"/>
        </linearGradient>
        <linearGradient id="liqPink" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#ff7ca8"/>
          <stop offset="100%" stop-color="#ffd8e8"/>
        </linearGradient>
        <linearGradient id="liqOrange" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#ffa45c"/>
          <stop offset="100%" stop-color="#ffe8a8"/>
        </linearGradient>
        <linearGradient id="liqMint" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#42e0c8"/>
          <stop offset="100%" stop-color="#c2fff4"/>
        </linearGradient>
        <linearGradient id="liqAqua" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#3dd6f5"/>
          <stop offset="100%" stop-color="#c7f9ff"/>
        </linearGradient>
        <filter id="glowL" x="-30%" y="-30%" width="160%" height="160%">
          <feGaussianBlur stdDeviation="8" result="b"/>
          <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
        </filter>
      </defs>

      <!-- 桌面 -->
      <rect x="30" y="338" width="640" height="24" rx="8" fill="url(#woodTop)" stroke="#f6e5d2" stroke-width="1.5"/>
      <rect x="76" y="362" width="560" height="58" rx="6" fill="url(#woodFront)"/>

      <!-- 试管架 -->
      <rect x="150" y="302" width="270" height="10" rx="5" fill="#b48b73" stroke="#f3dfd0" stroke-width="1.4"/>
      <rect x="150" y="332" width="270" height="10" rx="5" fill="#9c725c"/>
      <rect x="168" y="302" width="10" height="40" rx="4" fill="#b48b73"/>
      <rect x="392" y="302" width="10" height="40" rx="4" fill="#b48b73"/>

      <!-- 试管1：蓝色 -->
      <g>
        <rect x="176" y="182" width="34" height="156" rx="17" fill="url(#glass)" stroke="#fff8f0" stroke-width="2"/>
        <rect x="181" y="238" width="24" height="94" rx="12" fill="url(#liqBlue)" opacity="0.88"/>
        <ellipse cx="193" cy="238" rx="12" ry="4" fill="#e6f8ff"/>
        <circle cx="189" cy="260" r="2.5" fill="#fff" opacity="0.9"/>
        <circle cx="197" cy="282" r="2" fill="#fff" opacity="0.85"/>
        <ellipse cx="193" cy="338" rx="22" ry="6" fill="#62b8ff" opacity="0.35" filter="url(#glowL)"/>
      </g>

      <!-- 试管2：紫色 -->
      <g>
        <rect x="222" y="212" width="32" height="128" rx="16" fill="url(#glass)" stroke="#fff8f0" stroke-width="2"/>
        <rect x="227" y="256" width="22" height="80" rx="11" fill="url(#liqPurple)" opacity="0.88"/>
        <ellipse cx="238" cy="256" rx="11" ry="3.5" fill="#f5e4ff"/>
        <circle cx="234" cy="276" r="2.2" fill="#fff" opacity="0.9"/>
        <circle cx="242" cy="296" r="2" fill="#fff" opacity="0.85"/>
      </g>

      <!-- 试管3：粉色 -->
      <g>
        <rect x="268" y="168" width="36" height="172" rx="18" fill="url(#glass)" stroke="#fff8f0" stroke-width="2"/>
        <rect x="274" y="226" width="24" height="110" rx="12" fill="url(#liqPink)" opacity="0.9"/>
        <ellipse cx="286" cy="226" rx="12" ry="4" fill="#ffe8f2"/>
        <circle cx="282" cy="250" r="2.6" fill="#fff" opacity="0.9"/>
        <circle cx="291" cy="274" r="2.2" fill="#fff" opacity="0.85"/>
        <ellipse cx="286" cy="338" rx="24" ry="6" fill="#ff88b8" opacity="0.38" filter="url(#glowL)"/>
      </g>

      <!-- 试管4：橙色 -->
      <g>
        <rect x="318" y="200" width="30" height="140" rx="15" fill="url(#glass)" stroke="#fff8f0" stroke-width="2"/>
        <rect x="323" y="252" width="20" height="84" rx="10" fill="url(#liqOrange)" opacity="0.9"/>
        <ellipse cx="333" cy="252" rx="10" ry="3.5" fill="#fff2dc"/>
        <circle cx="330" cy="274" r="2.2" fill="#fff" opacity="0.9"/>
      </g>

      <!-- 试管5：薄荷青 -->
      <g>
        <rect x="356" y="180" width="30" height="160" rx="15" fill="url(#glass)" stroke="#fff8f0" stroke-width="2"/>
        <rect x="361" y="236" width="20" height="100" rx="10" fill="url(#liqMint)" opacity="0.9"/>
        <ellipse cx="371" cy="236" rx="10" ry="3.5" fill="#e6fff9"/>
        <circle cx="368" cy="262" r="2.3" fill="#fff" opacity="0.9"/>
        <circle cx="374" cy="288" r="2" fill="#fff" opacity="0.85"/>
      </g>

      <!-- 烧瓶：湖蓝 -->
      <g>
        <path d="M492 138 H536 M502 138 V214 L450 328 C444 340 452 350 466 350 H562 C576 350 584 340 578 328 L526 214 V138"
              fill="url(#glass)" stroke="#fff8f0" stroke-width="2.4" stroke-linejoin="round"/>
        <path d="M482 282 L452 330 C448 338 454 346 464 346 H564 C574 346 580 338 576 330 L546 282 Z"
              fill="url(#liqAqua)" opacity="0.88"/>
        <ellipse cx="514" cy="282" rx="32" ry="6" fill="#e8fcff" opacity="0.9"/>
        <circle cx="494" cy="306" r="3" fill="#fff" opacity="0.9"/>
        <circle cx="528" cy="314" r="2.6" fill="#fff" opacity="0.85"/>
        <ellipse cx="514" cy="342" rx="52" ry="9" fill="#48dcff" opacity="0.35" filter="url(#glowL)"/>
      </g>
    </svg>
  </div>

  <div class="cover-inner">
    <div class="cover-seal">星</div>
    <div class="cover-kicker">宫 崎 骏 治 愈 系 · 星 空 化 学 实 验</div>
    <h1 class="cover-title">星空实验室</h1>
    <div class="cover-en">S T A R L I G H T &nbsp; L A B O R A T O R Y</div>
    <div class="cover-divider"></div>
    <p class="cover-lead">
      先点亮八种焰色，<br>
      再把<em>鲁米诺、氧化剂与染料</em>倒进星盘——<br>
      让温柔的星云，从你的试管里缓缓升起。
    </p>
    <div class="cover-actions">
      <button class="enter-btn" id="enterBtn">入 局</button>
    </div>
    <div class="cover-hint">焰色反应 · 八星归位 · 鲁米诺化学发光调色</div>
  </div>
</section>

<!-- ============ 第一幕：焰色认元素 ============ -->
<section class="scene" id="sceneGame">
  <div class="hud">
    <div class="hud-title"><span class="seal-sm">星</span>第一幕 · 焰色认元素</div>
    <div class="hud-count"><span id="starCount">0</span> / 8</div>
  </div>

  <div class="stage" id="stage">
    <div class="furnace" id="furnace">
      <svg class="furnace-ring" viewBox="0 0 200 200">
        <defs>
          <linearGradient id="goldGrad" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="rgba(255,250,235,.95)"/>
            <stop offset="50%" stop-color="rgba(255,214,238,.45)"/>
            <stop offset="100%" stop-color="rgba(185,165,255,.8)"/>
          </linearGradient>
        </defs>
        <circle cx="100" cy="100" r="88" fill="none" stroke="url(#goldGrad)" stroke-width="1.8"/>
        <circle cx="100" cy="100" r="70" fill="none" stroke="rgba(255,248,240,.55)" stroke-width="1.2" stroke-dasharray="3 8"/>
        <circle cx="100" cy="100" r="98" fill="none" stroke="rgba(255,245,235,.25)" stroke-width="1"/>
      </svg>
      <div class="furnace-core"></div>
    </div>
    <div class="ring" id="ring"></div>
  </div>

  <div class="dialog">
    <div class="dlg-name">星 使</div>
    <div class="dlg-text" id="dlgText">……</div>
  </div>
</section>

<!-- 揭晓层 -->
<div class="reveal" id="reveal">
  <div class="reveal-star" id="revealStar"></div>
  <div class="reveal-sub" id="revealSub"></div>
  <div class="reveal-lore" id="revealLore"></div>
</div>

<!-- 终章 -->
<div class="finale" id="finale">
  <div class="finale-card">
    <h2>八星归位</h2>
    <p>
      钠的金、钾的紫、锂的洋红、钙的暖橙、<br>
      锶的猩红、钡的黄绿、铜的翠、铯的幽蓝——<br>
      你已把八种焰色收入星盘。<br>
      现在，去调配属于你自己的化学星河吧。
    </p>
    <button class="again-btn" id="againBtn">进 入 星 空 实 验 室</button>
  </div>
</div>

<!-- ============ 第二幕：化学发光沙盒 ============ -->
<div class="game-ui" id="gameUI">
  <div class="top-bar">
    <div class="brand"><span class="seal">星</span>第二幕 · 化学发光调色沙盒</div>
    <div class="top-actions">
      <button class="top-btn" id="formulaBtn">星 空 配 方</button>
      <button class="top-btn" id="videoBtn">参 考 星 河</button>
      <button class="top-btn" id="resetBtn">清 空</button>
    </div>
  </div>
  <div class="hint-bar" id="hintBar">点击下方试剂倒入星盘 · 鲁米诺 + 氧化剂 + 催化剂 = 发光</div>
  <div class="dock" id="dock"></div>
</div>

<!-- 化学公式 / 星空配方弹窗 -->
<div class="modal" id="formulaModal">
  <div class="modal-card">
    <h3>星空配方手册 · 化学公式</h3>
    <div class="modal-sub">C H E M I L U M I N E S C E N C E &nbsp; R E C I P E</div>

    <div class="formula-box">
      <div class="f-tag">① 核心发光反应（鲁米诺 · 蓝光 425 nm）</div>
      <div class="f-eq">
        C₈H₇N₃O₂（鲁米诺） + H₂O₂ + OH⁻ <em>→</em> 3-APA* <em>→</em> 3-APA + hν
      </div>
      <div class="f-note">
        鲁米诺在碱性催化剂与氧化剂作用下生成激发态 3-氨基邻苯二甲酸根，回落基态时放出约 425 nm 的幽蓝光子。
      </div>
    </div>

    <div class="formula-box">
      <div class="f-tag">② 必备三要素</div>
      <div class="f-eq">
        鲁米诺 + 氧化剂（H₂O₂） + 催化剂（OH⁻ / 金属离子）
      </div>
      <div class="f-note">
        三者同时达到阈值才会持续发光；缺少任意一种时，星盘只保留液体原色。
      </div>
    </div>

    <div class="formula-box">
      <div class="f-tag">③ 染料能量转移调色</div>
      <div class="f-eq">
        3-APA* + 染料 <em>→</em> 3-APA + 染料* <em>→</em> 染料 + hν（新颜色）
      </div>
      <div class="f-note">
        激发能转移给染料分子后，发光颜色由染料比例实时决定，三种染料按比例混合可调出任意星云色。
      </div>
      <div class="dye-list">
        <span class="dye-pill" style="--dc:168,255,110"><i></i>荧光素 · 黄绿 525 nm</span>
        <span class="dye-pill" style="--dc:255,120,190"><i></i>罗丹明B · 紫红 580 nm</span>
        <span class="dye-pill" style="--dc:255,96,96"><i></i>曙红 · 珊瑚红 620 nm</span>
      </div>
    </div>

    <button class="modal-close" id="formulaClose">合 上 配 方</button>
  </div>
</div>

<!-- 参考视频弹窗 -->
<div class="modal" id="videoModal">
  <div class="video-box">
    <iframe id="videoIframe" src="" title="化学星空参考" allowfullscreen loading="lazy"></iframe>
  </div>
  <button class="modal-close" style="max-width:300px;margin-top:16px;" id="videoClose">关 闭</button>
</div>

<script>
(function(){
'use strict';

/* ============================================================
   基础画布
   ============================================================ */
const sky = document.getElementById('sky');
const sctx = sky.getContext('2d');
const fx = document.getElementById('fx');
const fctx = fx.getContext('2d');
let W = 0, H = 0, DPR = 1;
let basinCX = 0, basinCY = 0, basinR = 0;

function resizeAll(){
  DPR = Math.min(window.devicePixelRatio || 1, 2);
  W = window.innerWidth; H = window.innerHeight;
  [sky, fx].forEach(c=>{
    c.width = W*DPR; c.height = H*DPR;
    c.style.width = W+'px'; c.style.height = H+'px';
  });
  sctx.setTransform(DPR,0,0,DPR,0,0);
  fctx.setTransform(DPR,0,0,DPR,0,0);
  basinCX = W / 2;
  basinCY = H * 0.45;
  basinR = Math.min(W, H) * 0.145;
  layoutStage();
}

function layoutStage(){
  const el = document.getElementById('stage');
  const s = Math.min(W/620, H/840);
  el.style.transform = 'scale(' + s + ')';
}

/* ============================================================
   宫崎骏治愈风粉彩星空背景
   ============================================================ */
const bgStars = [];
const bgClouds = [];
const meteors = [];
const galaxySpecks = [];

function initBackground(){
  // 背景小星星
  for(let i=0;i<220;i++){
    const warm = Math.random() < 0.35;
    bgStars.push({
      x:Math.random(), y:Math.random()*0.78,
      size:Math.random()*1.8 + 0.4,
      r: warm ? 255 : 245,
      g: warm ? 242 : 248,
      b: warm ? 208 : 255,
      a:Math.random()*0.75 + 0.2,
      ph:Math.random()*Math.PI*2,
      sp:Math.random()*1.4 + 0.4,
      cross: Math.random() < 0.12
    });
  }

  // 银河斜带星尘
  for(let i=0;i<240;i++){
    const u = Math.random();
    const spread = (Math.random()-0.5)*0.34;
    const gx = 0.12 + u*0.82;
    const gy = 0.08 + u*0.56 + spread;
    galaxySpecks.push({
      x:gx, y:gy,
      size:Math.random()*1.5 + 0.35,
      a:Math.random()*0.65 + 0.2,
      ph:Math.random()*Math.PI*2
    });
  }

  // 柔和云团
  const cloudDefs = [
    {x:0.12, y:0.74, rx:0.28, ry:0.14, c:'rgba(255,226,245,0.62)'},
    {x:0.30, y:0.82, rx:0.32, ry:0.15, c:'rgba(255,236,228,0.68)'},
    {x:0.78, y:0.80, rx:0.34, ry:0.16, c:'rgba(244,224,255,0.62)'},
    {x:0.55, y:0.88, rx:0.36, ry:0.14, c:'rgba(255,240,234,0.58)'},
    {x:0.06, y:0.56, rx:0.22, ry:0.10, c:'rgba(214,210,255,0.48)'},
    {x:0.92, y:0.64, rx:0.24, ry:0.11, c:'rgba(255,225,240,0.45)'}
  ];
  cloudDefs.forEach((c,i)=>{
    bgClouds.push({
      ...c,
      vx: (i%2===0 ? 1 : -1) * (0.000015 + Math.random()*0.000015),
      ph: Math.random()*Math.PI*2
    });
  });
}

function spawnMeteor(){
  if(meteors.length >= 2) return;
  const startLeft = Math.random() < 0.55;
  meteors.push({
    x: startLeft ? (0.14 + Math.random()*0.25)*W : (0.68 + Math.random()*0.25)*W,
    y: (0.04 + Math.random()*0.22)*H,
    vx: startLeft ? (2.2 + Math.random()*1.8) : -(2.4 + Math.random()*1.8),
    vy: 1.5 + Math.random()*1.2,
    len: 110 + Math.random()*110,
    life: 1
  });
}

function drawBackground(t){
  sctx.globalCompositeOperation = 'source-over';

  // 治愈系粉彩天空渐变：紫蓝 -> 浅蓝 -> 粉紫 -> 暖桃
  const g = sctx.createLinearGradient(0, 0, 0, H);
  g.addColorStop(0.00, '#5f72df');
  g.addColorStop(0.24, '#7e97f2');
  g.addColorStop(0.50, '#9fd0ff');
  g.addColorStop(0.72, '#d5e6ff');
  g.addColorStop(0.88, '#f3dbfb');
  g.addColorStop(1.00, '#ffe6df');
  sctx.fillStyle = g;
  sctx.fillRect(0, 0, W, H);

  // 银河柔和光带
  sctx.save();
  sctx.globalCompositeOperation = 'screen';
  sctx.translate(W*0.54, H*0.34);
  sctx.rotate(-0.48);
  const gw = Math.max(W, H)*0.72;
  const gh = Math.max(W, H)*0.18;
  const gg = sctx.createRadialGradient(0,0,0, 0,0, gw);
  gg.addColorStop(0, 'rgba(255,252,244,0.52)');
  gg.addColorStop(0.32, 'rgba(255,222,246,0.36)');
  gg.addColorStop(0.65, 'rgba(196,188,255,0.20)');
  gg.addColorStop(1, 'rgba(165,195,255,0)');
  sctx.fillStyle = gg;
  sctx.scale(1, gh/gw);
  sctx.beginPath();
  sctx.arc(0,0,gw,0,Math.PI*2);
  sctx.fill();
  sctx.restore();

  // 星尘
  sctx.globalCompositeOperation = 'lighter';
  for(const p of galaxySpecks){
    const tw = 0.5 + 0.5*Math.sin(t*1.8 + p.ph);
    sctx.fillStyle = 'rgba(255,252,244,'+(p.a*tw)+')';
    sctx.beginPath();
    sctx.arc(p.x*W, p.y*H, p.size, 0, Math.PI*2);
    sctx.fill();
  }

  // 闪烁星星
  for(const s of bgStars){
    const tw = 0.32 + 0.68*Math.abs(Math.sin(t*s.sp + s.ph));
    const a = s.a * tw;
    const px = s.x*W, py = s.y*H;
    sctx.fillStyle = 'rgba('+s.r+','+s.g+','+s.b+','+a+')';
    if(s.cross){
      const len = s.size * 3.6;
      sctx.strokeStyle = 'rgba(255,253,246,'+(a*0.85)+')';
      sctx.lineWidth = 1;
      sctx.beginPath();
      sctx.moveTo(px-len, py); sctx.lineTo(px+len, py);
      sctx.moveTo(px, py-len); sctx.lineTo(px, py+len);
      sctx.stroke();
    }
    sctx.beginPath();
    sctx.arc(px, py, s.size, 0, Math.PI*2);
    sctx.fill();
  }

  // 流星
  for(let i = meteors.length - 1; i >= 0; i--){
    const m = meteors[i];
    m.x += m.vx; m.y += m.vy;
    m.life -= 0.011;
    if(m.life <= 0 || m.x < -100 || m.x > W+100 || m.y > H*0.75){
      meteors.splice(i,1); continue;
    }
    const speed = Math.hypot(m.vx, m.vy) || 1;
    const nx = m.x - (m.vx/speed)*m.len;
    const ny = m.y - (m.vy/speed)*m.len;
    const lg = sctx.createLinearGradient(m.x, m.y, nx, ny);
    lg.addColorStop(0, 'rgba(255,254,246,'+(0.95*m.life)+')');
    lg.addColorStop(0.3, 'rgba(255,236,215,'+(0.55*m.life)+')');
    lg.addColorStop(1, 'rgba(255,236,215,0)');
    sctx.strokeStyle = lg;
    sctx.lineWidth = 2.4;
    sctx.lineCap = 'round';
    sctx.beginPath();
    sctx.moveTo(m.x, m.y);
    sctx.lineTo(nx, ny);
    sctx.stroke();

    // 流星头光晕
    const hg = sctx.createRadialGradient(m.x, m.y, 0, m.x, m.y, 12);
    hg.addColorStop(0, 'rgba(255,255,250,'+(0.95*m.life)+')');
    hg.addColorStop(1, 'rgba(255,235,205,0)');
    sctx.fillStyle = hg;
    sctx.beginPath();
    sctx.arc(m.x, m.y, 12, 0, Math.PI*2);
    sctx.fill();
  }

  // 柔和云海
  sctx.globalCompositeOperation = 'source-over';
  for(const c of bgClouds){
    c.x += c.vx;
    if(c.x < -0.35) c.x = 1.35;
    if(c.x > 1.35) c.x = -0.35;
    const cx = c.x*W;
    const cy = (c.y + 0.008*Math.sin(t*0.5 + c.ph))*H;
    const rx = c.rx*W;
    const ry = c.ry*H;
    const cg = sctx.createRadialGradient(cx, cy, 0, cx, cy, Math.max(rx, ry));
    cg.addColorStop(0, c.c);
    cg.addColorStop(0.62, c.c.replace(/[\d.]+\)$/, '0.26)'));
    cg.addColorStop(1, 'rgba(255,255,255,0)');
    sctx.save();
    sctx.translate(cx, cy);
    sctx.scale(1, ry/Math.max(rx, ry));
    sctx.fillStyle = cg;
    sctx.beginPath();
    sctx.arc(0, 0, Math.max(rx, ry), 0, Math.PI*2);
    sctx.fill();
    sctx.restore();
  }
}

/* ============================================================
   第一幕：焰色认元素
   ============================================================ */
const STARS = [
  { el:'Na', cn:'钠', star:'金煌星', salt:'NaCl', wl:'589 nm', c1:'#ffd35c', c2:'#ff9d3b',
    hint:'海水里最多的阳离子，焰中开出太阳的金。',
    lore:'钠原子受热，外层电子跃迁回落，放出 589 nm 金黄色光——这是人类最早认识的焰色反应，也是暖黄路灯的秘密。' },
  { el:'K', cn:'钾', star:'紫电星', salt:'KCl', wl:'766 / 404 nm', c1:'#c39bff', c2:'#7b4dff',
    hint:'它比钠更活泼，藏在香蕉与紫菜里，焰色是一抹淡紫。',
    lore:'钾的焰色很浅，透过蓝色钴玻璃滤去钠的干扰后，能看见 766 nm 深红与 404 nm 紫色的谱线。' },
  { el:'Li', cn:'锂', star:'洋霞星', salt:'LiCl', wl:'670 nm', c1:'#ff6f9c', c2:'#ff2d55',
    hint:'宇宙中最轻的金属，焰中开出胭脂与洋红。',
    lore:'锂只有三个电子，却能在焰中烧出最艳的洋红；670.8 nm 的红光，是锂电池之外它浪漫的一面。' },
  { el:'Ca', cn:'钙', star:'橘暖星', salt:'CaCl₂', wl:'622 nm', c1:'#ffa65c', c2:'#ff7026',
    hint:'骨骼与贝壳里的常客，焰色是温暖的橙。',
    lore:'钙的焰色介于橙与砖红之间，622 nm 主谱线让它成为烟花里最温柔的一笔。' },
  { el:'Sr', cn:'锶', star:'猩焰星', salt:'SrCl₂', wl:'606 / 674 nm', c1:'#ff5268', c2:'#ff1730',
    hint:'烟花里最惹眼的那抹红，猩红如血。',
    lore:'锶盐是红色烟花的灵魂，606 与 674 nm 双线构成了那种炽烈又纯粹的猩红。' },
  { el:'Ba', cn:'钡', star:'碧落星', salt:'BaCl₂', wl:'524 nm', c1:'#cdf262', c2:'#8ed62e',
    hint:'焰色是一抹黄绿，医院里用它做「钡餐」。',
    lore:'钡的焰色是 524 nm 黄绿；硫酸钡不溶于水，因此成了胃肠造影的经典造影剂。' },
  { el:'Cu', cn:'铜', star:'翠羽星', salt:'CuCl₂', wl:'510–580 nm', c1:'#4de89a', c2:'#16bd70',
    hint:'电线里的红金，焰中却开成翠绿。',
    lore:'铜的焰色并非单一色，而是一片 510–580 nm 的绿光带，在焰中像羽翼一样层层晕开。' },
  { el:'Cs', cn:'铯', star:'幽兰星', salt:'CsCl', wl:'455 nm', c1:'#6d9dff', c2:'#3b67ff',
    hint:'最活泼的金属之一，焰色是幽深的蓝紫。',
    lore:'铯的拉丁名 Caesium 意为「天蓝」，455 nm 蓝光正是它被发现时的证据，原子钟至今用它的跃迁定义一秒。' }
];

const ring = document.getElementById('ring');
STARS.forEach((s, i)=>{
  const a = (i / STARS.length) * Math.PI * 2 - Math.PI / 2;
  const R = 188;
  const x = 260 + Math.cos(a) * R;
  const y = 260 + Math.sin(a) * R;
  const d = document.createElement('div');
  d.className = 'el-node';
  d.style.left = x + 'px';
  d.style.top = y + 'px';
  d.innerHTML = '<div class="orb"><span class="sym">' + s.el + '</span></div><span class="cn">' + s.cn + '</span>';
  d.addEventListener('click', ()=>onPick(s, d));
  ring.appendChild(d);
  s.node = d;
});

let level = 0;
let locked = false;
let collected = 0;
let stageMode = 'flame';

const dlgText = document.getElementById('dlgText');
const furnace = document.getElementById('furnace');
const revealEl = document.getElementById('reveal');
const revealStar = document.getElementById('revealStar');
const revealSub = document.getElementById('revealSub');
const revealLore = document.getElementById('revealLore');
const starCountEl = document.getElementById('starCount');

function setLevel(i){
  level = i;
  locked = false;
  STARS.forEach((s, idx)=>{
    s.node.classList.remove('lit','fail');
    s.node.classList.toggle('done', idx < i);
  });
  furnace.classList.remove('burning');
  dlgText.textContent = STARS[i].hint;
}

function onPick(star, node){
  if(locked) return;
  const cur = STARS[level];
  if(star.el === cur.el){
    locked = true;
    ignite(cur, node);
  } else {
    node.classList.add('fail');
    setTimeout(()=>node.classList.remove('fail'), 600);
    dlgText.textContent = '「' + star.el + '」在焰中没有动静。再读一遍线索——' + cur.hint;
    burst(window.innerWidth/2, window.innerHeight/2, '#e8d9ff', '#b8c6ff', 0.38);
  }
}

function ignite(star, node){
  node.classList.add('lit');
  furnace.classList.add('burning');
  const r = node.getBoundingClientRect();
  const cx = r.left + r.width/2;
  const cy = r.top + r.height/2;
  burst(cx, cy, star.c1, star.c2, 1.0);
  setTimeout(()=>{
    burst(window.innerWidth/2, window.innerHeight*0.45, star.c1, star.c2, 2.2);
  }, 320);
  setTimeout(()=>{
    dlgText.textContent = star.star + ' 诞生了 · ' + star.salt + ' · 特征谱线 ' + star.wl;
  }, 460);
  setTimeout(()=>showReveal(star), 700);
  setTimeout(()=>{
    collected++;
    starCountEl.textContent = collected;
    if(collected >= STARS.length){
      document.getElementById('finale').classList.add('show');
      burst(W/2, H*0.45, '#ffd35c', '#ff8a2b', 2.2);
      setTimeout(()=>burst(W*0.32, H*0.38, '#c39bff', '#7b4dff', 1.5), 260);
      setTimeout(()=>burst(W*0.68, H*0.55, '#4de89a', '#16bd70', 1.5), 520);
    } else {
      setLevel(level + 1);
    }
  }, 3100);
}

function showReveal(star){
  revealStar.textContent = star.star;
  revealStar.style.color = '#fffdf7';
  revealStar.style.textShadow = '0 0 34px ' + star.c1 + ', 0 0 80px ' + star.c2 + ', 0 4px 14px rgba(60,42,130,0.45)';
  revealSub.textContent = star.salt + ' · ' + star.wl;
  revealLore.textContent = star.lore;
  revealEl.classList.add('show');
  setTimeout(()=>revealEl.classList.remove('show'), 2400);
}

/* ============================================================
   第二幕：化学发光调色沙盒
   ============================================================ */
const REAGENT_DEFS = {
  luminol:     { cn:'鲁米诺', sym:'Lu', rgb:[96,168,255],  role:'lum' },
  oxidizer:    { cn:'氧化剂', sym:'Ox', rgb:[190,165,255], role:'ox' },
  catalyst:    { cn:'催化剂', sym:'Ct', rgb:[255,214,150], role:'cat' },
  fluorescein: { cn:'荧光素', sym:'Fl', rgb:[168,255,110], role:'dye' },
  rhodamineB:  { cn:'罗丹明B', sym:'Rh', rgb:[255,120,195], role:'dye' },
  eosin:       { cn:'曙红',   sym:'Eo', rgb:[255,104,104], role:'dye' }
};
const REAGENT_ORDER = ['luminol','oxidizer','catalyst','fluorescein','rhodamineB','eosin'];
const basin = { luminol:0, oxidizer:0, catalyst:0, fluorescein:0, rhodamineB:0, eosin:0 };

const emissionParticles = [];
const pouringDrops = [];
const ripples = [];

function getEmissionStrength(){
  if (basin.luminol < 0.04 || basin.oxidizer < 0.04 || basin.catalyst < 0.025) return 0;
  const f1 = Math.min(1, basin.luminol / 0.25);
  const f2 = Math.min(1, basin.oxidizer / 0.25);
  const f3 = Math.min(1, basin.catalyst / 0.12);
  return Math.min(f1, f2, f3);
}

function getEmissionColor(){
  const totalDye = basin.fluorescein + basin.rhodamineB + basin.eosin;
  if (totalDye < 0.01) return [96, 168, 255];
  const fr = basin.fluorescein / totalDye;
  const rr = basin.rhodamineB / totalDye;
  const er = basin.eosin / totalDye;
  const dyeR = 168*fr + 255*rr + 255*er;
  const dyeG = 255*fr + 120*rr + 104*er;
  const dyeB = 110*fr + 195*rr + 104*er;
  const ds = Math.min(1, totalDye * 2.8);
  return [
    96*(1-ds) + dyeR*ds,
    168*(1-ds) + dyeG*ds,
    255*(1-ds) + dyeB*ds
  ];
}

function getLiquidColor(){
  let r = 136, g = 118, b = 232, total = 0;
  for (const key in REAGENT_DEFS){
    const amt = basin[key];
    if (amt > 0.001){
      const c = REAGENT_DEFS[key].rgb;
      r += c[0]*amt; g += c[1]*amt; b += c[2]*amt;
      total += amt;
    }
  }
  if (total < 0.005) return [136, 118, 232];
  return [r/(total+1), g/(total+1), b/(total+1)];
}

function spawnEmissionParticle(ec){
  const angle = Math.random() * Math.PI * 2;
  const dist = Math.random() * basinR * 0.8;
  const speed = 3.8 + Math.random() * 9.5;
  emissionParticles.push({
    x: basinCX + Math.cos(angle) * dist,
    y: basinCY + Math.sin(angle) * dist,
    vx: Math.cos(angle) * speed,
    vy: Math.sin(angle) * speed - 0.12,
    r: ec[0] + (Math.random()-0.5)*38,
    g: ec[1] + (Math.random()-0.5)*38,
    b: ec[2] + (Math.random()-0.5)*38,
    size: 1.1 + Math.random()*3.1,
    life: 1,
    decay: 0.0012 + Math.random()*0.0018,
    phase: Math.random()*Math.PI*2,
    flicker: 0.7 + Math.random()*0.6,
    fixed: false
  });
}

function pourReagent(key){
  const def = REAGENT_DEFS[key];
  const btn = document.querySelector('.dock-item[data-key="' + key + '"]');
  if (!btn) return;
  const rect = btn.getBoundingClientRect();
  pouringDrops.push({
    x: rect.left + rect.width / 2,
    y: rect.top + rect.height / 2,
    sx: rect.left + rect.width / 2,
    sy: rect.top + rect.height / 2,
    tx: basinCX, ty: basinCY,
    key: key, color: def.rgb, role: def.role, t: 0
  });
}

function updateDrops(dt){
  for (let i = pouringDrops.length - 1; i >= 0; i--){
    const d = pouringDrops[i];
    d.t += dt * 2.4;
    if (d.t >= 1){
      basin[d.key] = Math.min(1, basin[d.key] + 0.24);
      const def = REAGENT_DEFS[d.key];

      ripples.push({
        x: basinCX, y: basinCY,
        r: basinR * 0.18,
        maxR: basinR * 1.65,
        life: 1,
        color: def.rgb
      });

      if (def.role === 'dye'){
        const target = getEmissionColor();
        for (const p of emissionParticles){
          if (p.fixed) continue;
          p.r = target[0] + (Math.random()-0.5)*26;
          p.g = target[1] + (Math.random()-0.5)*26;
          p.b = target[2] + (Math.random()-0.5)*26;
        }
      }

      const n = def.role === 'dye' ? 18 : 9;
      for (let j = 0; j < n; j++){
        const a = Math.random() * Math.PI * 2;
        const dist = Math.random() * basinR * 0.68;
        emissionParticles.push({
          x: basinCX + Math.cos(a)*dist,
          y: basinCY + Math.sin(a)*dist,
          vx: Math.cos(a)*(0.45+Math.random()*1.2),
          vy: Math.sin(a)*(0.45+Math.random()*1.2),
          r: def.rgb[0], g: def.rgb[1], b: def.rgb[2],
          size: 1.6 + Math.random()*2.4,
          life: def.role === 'dye' ? 1.15 : 0.72,
          decay: def.role === 'dye' ? 0.0048 : 0.0085,
          phase: Math.random()*Math.PI*2,
          flicker: 0.8,
          fixed: true
        });
      }

      pouringDrops.splice(i, 1);
      updateHint();
    }
  }
}

const hintBar = document.getElementById('hintBar');
let startedSandbox = false;
function updateHint(){
  if (!startedSandbox) return;
  const hasLum = basin.luminol >= 0.04;
  const hasOx = basin.oxidizer >= 0.04;
  const hasCat = basin.catalyst >= 0.025;
  const totalDye = basin.fluorescein + basin.rhodamineB + basin.eosin;

  if (hasLum && hasOx && hasCat){
    if (totalDye < 0.02){
      hintBar.textContent = '鲁米诺发光已点亮 · 倒入荧光素 / 罗丹明B / 曙红调出星河色';
    } else {
      hintBar.textContent = '染料能量转移进行中 · 发光已实时变色，可继续叠加调色';
    }
  } else {
    const miss = [];
    if (!hasLum) miss.push('鲁米诺');
    if (!hasOx) miss.push('氧化剂');
    if (!hasCat) miss.push('催化剂');
    hintBar.textContent = '点击下方试剂倒入星盘 · 还缺：' + miss.join(' + ');
  }
  hintBar.classList.remove('hidden');
}

let emissionAccumulator = 0;

function updateSandbox(dt, t){
  const strength = getEmissionStrength();
  const ec = getEmissionColor();

  if (strength > 0.02){
    emissionAccumulator += strength * 40 * dt;
    while (emissionAccumulator >= 1){
      spawnEmissionParticle(ec);
      emissionAccumulator -= 1;
    }
  }

  if (strength > 0){
    basin.luminol = Math.max(0, basin.luminol - strength * 0.0065 * dt);
    basin.oxidizer = Math.max(0, basin.oxidizer - strength * 0.0045 * dt);
  }

  const trans = Math.min(1, dt * 3.4);
  for (let i = emissionParticles.length - 1; i >= 0; i--){
    const p = emissionParticles[i];
    if (!p.fixed){
      p.r += (ec[0] + (p.r - ec[0])*0.35 - p.r + ec[0] - ec[0]) * 0; // 占位保持稳定
      // 平滑向当前发光色靠拢，同时保留一点颗粒色差
      const jitterR = (p.phase*13 % 1 - 0.5)*28;
      const jitterG = (p.phase*17 % 1 - 0.5)*28;
      const jitterB = (p.phase*19 % 1 - 0.5)*28;
      p.r += (ec[0] + jitterR - p.r) * trans;
      p.g += (ec[1] + jitterG - p.g) * trans;
      p.b += (ec[2] + jitterB - p.b) * trans;
    }
    p.x += p.vx; p.y += p.vy;
    p.vx *= 0.992; p.vy *= 0.992;
    p.vy -= 0.002;
    p.life -= p.decay * dt * 60;
    if (p.life <= 0) emissionParticles.splice(i, 1);
  }

  if (emissionParticles.length > 3600){
    emissionParticles.splice(0, emissionParticles.length - 3600);
  }

  for (let i = ripples.length - 1; i >= 0; i--){
    const rp = ripples[i];
    rp.r += (rp.maxR - rp.r) * dt * 3.2;
    rp.life -= dt * 1.15;
    if (rp.life <= 0) ripples.splice(i, 1);
  }

  updateDrops(dt);
  if (Math.random() < 0.004) spawnMeteor();
}

/* ============================================================
   绘制星盘（治愈玻璃星盘）
   ============================================================ */
function drawBasin(t){
  const cx = basinCX, cy = basinCY, R = basinR;

  // 外光晕
  fctx.globalCompositeOperation = 'lighter';
  const rimG = fctx.createRadialGradient(cx, cy, R*0.8, cx, cy, R*1.35);
  rimG.addColorStop(0, 'rgba(255,246,220,0)');
  rimG.addColorStop(0.5, 'rgba(255,236,250,0.28)');
  rimG.addColorStop(1, 'rgba(255,246,220,0)');
  fctx.fillStyle = rimG;
  fctx.beginPath();
  fctx.arc(cx, cy, R*1.35, 0, Math.PI*2);
  fctx.fill();
  fctx.globalCompositeOperation = 'source-over';

  // 玻璃盘底
  const baseG = fctx.createRadialGradient(cx - R*0.25, cy - R*0.25, 0, cx, cy, R);
  baseG.addColorStop(0, 'rgba(255,255,255,0.44)');
  baseG.addColorStop(0.65, 'rgba(145,132,232,0.38)');
  baseG.addColorStop(1, 'rgba(86,68,172,0.55)');
  fctx.fillStyle = baseG;
  fctx.beginPath();
  fctx.arc(cx, cy, R, 0, Math.PI*2);
  fctx.fill();

  // 混合液体色
  const lc = getLiquidColor();
  const liquidG = fctx.createRadialGradient(cx - R*0.22, cy - R*0.22, 0, cx, cy, R);
  liquidG.addColorStop(0, 'rgba('+Math.round(lc[0])+','+Math.round(lc[1])+','+Math.round(lc[2])+',0.58)');
  liquidG.addColorStop(0.65, 'rgba('+Math.round(lc[0])+','+Math.round(lc[1])+','+Math.round(lc[2])+',0.38)');
  liquidG.addColorStop(1, 'rgba('+Math.round(lc[0])+','+Math.round(lc[1])+','+Math.round(lc[2])+',0.22)');
  fctx.fillStyle = liquidG;
  fctx.beginPath();
  fctx.arc(cx, cy, R*0.94, 0, Math.PI*2);
  fctx.fill();

  // 玻璃高光
  const hlG = fctx.createRadialGradient(cx - R*0.35, cy - R*0.35, 0, cx - R*0.35, cy - R*0.35, R*0.62);
  hlG.addColorStop(0, 'rgba(255,255,255,0.45)');
  hlG.addColorStop(1, 'rgba(255,255,255,0)');
  fctx.fillStyle = hlG;
  fctx.beginPath();
  fctx.arc(cx, cy, R*0.94, 0, Math.PI*2);
  fctx.fill();

  // 发光核心
  const strength = getEmissionStrength();
  if (strength > 0.01){
    const ec = getEmissionColor();
    fctx.globalCompositeOperation = 'lighter';

    const glowG = fctx.createRadialGradient(cx, cy, 0, cx, cy, R*3.0);
    glowG.addColorStop(0, 'rgba('+ec[0]+','+ec[1]+','+ec[2]+','+(0.62*strength)+')');
    glowG.addColorStop(0.32, 'rgba('+ec[0]+','+ec[1]+','+ec[2]+','+(0.26*strength)+')');
    glowG.addColorStop(0.68, 'rgba('+ec[0]+','+ec[1]+','+ec[2]+','+(0.08*strength)+')');
    glowG.addColorStop(1, 'rgba('+ec[0]+','+ec[1]+','+ec[2]+',0)');
    fctx.fillStyle = glowG;
    fctx.beginPath();
    fctx.arc(cx, cy, R*3.0, 0, Math.PI*2);
    fctx.fill();

    const coreG = fctx.createRadialGradient(cx, cy, 0, cx, cy, R*0.84);
    coreG.addColorStop(0, 'rgba(255,255,250,'+(0.82*strength)+')');
    coreG.addColorStop(0.42, 'rgba('+ec[0]+','+ec[1]+','+ec[2]+','+(0.52*strength)+')');
    coreG.addColorStop(1, 'rgba('+ec[0]+','+ec[1]+','+ec[2]+',0)');
    fctx.fillStyle = coreG;
    fctx.beginPath();
    fctx.arc(cx, cy, R*0.84, 0, Math.PI*2);
    fctx.fill();

    if (strength > 0.25){
      fctx.save();
      fctx.translate(cx, cy);
      const rayCount = 14;
      for (let i = 0; i < rayCount; i++){
        const a = (i/rayCount)*Math.PI*2 + t*0.16;
        const len = R*(1.55 + 0.45*Math.sin(t*1.4 + i));
        const rg = fctx.createLinearGradient(0,0,Math.cos(a)*len,Math.sin(a)*len);
        rg.addColorStop(0, 'rgba('+ec[0]+','+ec[1]+','+ec[2]+','+(0.18*strength)+')');
        rg.addColorStop(1, 'rgba('+ec[0]+','+ec[1]+','+ec[2]+',0)');
        fctx.strokeStyle = rg;
        fctx.lineWidth = 1.8;
        fctx.beginPath();
        fctx.moveTo(0,0);
        fctx.lineTo(Math.cos(a)*len, Math.sin(a)*len);
        fctx.stroke();
      }
      fctx.restore();
    }
    fctx.globalCompositeOperation = 'source-over';
  }

  // 涟漪
  fctx.globalCompositeOperation = 'lighter';
  for (const rp of ripples){
    const a = rp.life * 0.65;
    fctx.strokeStyle = 'rgba('+rp.color[0]+','+rp.color[1]+','+rp.color[2]+','+a+')';
    fctx.lineWidth = 2.2 * rp.life;
    fctx.beginPath();
    fctx.arc(rp.x, rp.y, rp.r, 0, Math.PI*2);
    fctx.stroke();
  }
  fctx.globalCompositeOperation = 'source-over';

  // 玻璃盘沿
  fctx.strokeStyle = 'rgba(255,252,244,0.86)';
  fctx.lineWidth = 2.6;
  fctx.beginPath();
  fctx.arc(cx, cy, R, 0, Math.PI*2);
  fctx.stroke();

  fctx.strokeStyle = 'rgba(215,195,255,0.42)';
  fctx.lineWidth = 8;
  fctx.beginPath();
  fctx.arc(cx, cy, R, 0, Math.PI*2);
  fctx.stroke();
}

/* ============================================================
   绘制发光粒子与倾倒液滴
   ============================================================ */
function drawSandboxParticles(t){
  if (emissionParticles.length === 0 && pouringDrops.length === 0) return;
  fctx.globalCompositeOperation = 'lighter';

  for (const p of emissionParticles){
    const life = Math.max(0, p.life);
    const osc = 0.6 + 0.4 * Math.sin(t * 2.2 * p.flicker + p.phase);
    const alpha = life * 0.78 * osc;
    const rad = p.size * (0.68 + life * 0.62);

    fctx.fillStyle = 'rgba('+Math.round(p.r)+','+Math.round(p.g)+','+Math.round(p.b)+','+alpha+')';
    fctx.beginPath();
    fctx.arc(p.x, p.y, rad, 0, Math.PI*2);
    fctx.fill();

    if (life > 0.3){
      const gd = fctx.createRadialGradient(p.x, p.y, 0, p.x, p.y, rad*6.5);
      gd.addColorStop(0, 'rgba('+Math.round(p.r)+','+Math.round(p.g)+','+Math.round(p.b)+','+(alpha*0.28)+')');
      gd.addColorStop(1, 'rgba('+Math.round(p.r)+','+Math.round(p.g)+','+Math.round(p.b)+',0)');
      fctx.fillStyle = gd;
      fctx.beginPath();
      fctx.arc(p.x, p.y, rad*6.5, 0, Math.PI*2);
      fctx.fill();
    }
  }

  for (const d of pouringDrops){
    const ease = 1 - Math.pow(1 - d.t, 3);
    const x = d.sx + (d.tx - d.sx)*ease;
    const y = d.sy + (d.ty - d.sy)*ease - Math.sin(d.t*Math.PI)*70;
    const alpha = d.t < 0.82 ? 0.95 : (1-d.t)*5.2;
    const rad = 5.5 + Math.sin(d.t*Math.PI)*4.2;

    const gd = fctx.createRadialGradient(x,y,0,x,y,rad*3.4);
    gd.addColorStop(0, 'rgba('+d.color[0]+','+d.color[1]+','+d.color[2]+','+(alpha*0.95)+')');
    gd.addColorStop(0.42, 'rgba('+d.color[0]+','+d.color[1]+','+d.color[2]+','+(alpha*0.42)+')');
    gd.addColorStop(1, 'rgba('+d.color[0]+','+d.color[1]+','+d.color[2]+',0)');
    fctx.fillStyle = gd;
    fctx.beginPath();
    fctx.arc(x,y,rad*3.4,0,Math.PI*2);
    fctx.fill();

    fctx.fillStyle = 'rgba(255,255,250,'+alpha+')';
    fctx.beginPath();
    fctx.arc(x,y,rad*0.42,0,Math.PI*2);
    fctx.fill();
  }

  fctx.globalCompositeOperation = 'source-over';
}

/* ============================================================
   UI 与 第一幕爆发粒子
   ============================================================ */
function updateUI(){
  for (const key of REAGENT_ORDER){
    const btn = document.querySelector('.dock-item[data-key="'+key+'"]');
    if (!btn) continue;
    const fill = btn.querySelector('.dfill');
    if (fill) fill.style.width = (basin[key]*100)+'%';
  }
}

function buildDock(){
  const dock = document.getElementById('dock');
  dock.innerHTML = '';
  REAGENT_ORDER.forEach((key, idx) => {
    if (idx === 3){
      const sep = document.createElement('div');
      sep.className = 'dock-sep';
      dock.appendChild(sep);
    }
    const def = REAGENT_DEFS[key];
    const item = document.createElement('div');
    item.className = 'dock-item';
    item.dataset.key = key;
    item.style.setProperty('--rc', def.rgb.join(','));
    item.innerHTML =
      '<div class="dphial">'+def.sym+'</div>' +
      '<span class="dname">'+def.cn+'</span>' +
      '<div class="dbar"><div class="dfill"></div></div>';
    item.addEventListener('click', () => pourReagent(key));
    dock.appendChild(item);
  });
}

const flameParticles = [];
let flashVal = 0, flashCol = '#fff6d8';

function burst(x, y, c1, c2, scale){
  const n = Math.floor(88 * scale);
  for(let i=0;i<n;i++){
    const a = Math.random()*Math.PI*2;
    const sp = Math.pow(Math.random(), 2.0) * 7.6 * scale + 0.4;
    flameParticles.push({
      x, y,
      vx: Math.cos(a)*sp,
      vy: Math.sin(a)*sp,
      r: (Math.random()*2.5 + 0.55) * (0.6 + scale*0.45),
      c: Math.random() < 0.55 ? c1 : c2,
      life: 1,
      decay: 0.006 + Math.random()*0.011
    });
  }
  flashVal = Math.max(flashVal, 0.14 * scale);
  flashCol = c1;
}

function drawFlameFx(){
  if(flashVal > 0.001){
    fctx.globalCompositeOperation = 'lighter';
    fctx.fillStyle = flashCol;
    fctx.globalAlpha = flashVal * 0.28;
    fctx.fillRect(0,0,W,H);
    fctx.globalAlpha = 1;
    flashVal *= 0.88;
  }
  fctx.globalCompositeOperation = 'lighter';
  for(let i=flameParticles.length-1;i>=0;i--){
    const p = flameParticles[i];
    p.x += p.vx; p.y += p.vy;
    p.vx *= 0.976; p.vy *= 0.976;
    p.vy += 0.014;
    p.life -= p.decay;
    if(p.life <= 0){ flameParticles.splice(i,1); continue; }
    fctx.globalAlpha = p.life;
    fctx.fillStyle = p.c;
    fctx.beginPath();
    fctx.arc(p.x, p.y, p.r * p.life, 0, Math.PI*2);
    fctx.fill();
  }
  fctx.globalAlpha = 1;
  fctx.globalCompositeOperation = 'source-over';
}

/* ============================================================
   主循环
   ============================================================ */
let lastT = 0;
function loop(ts){
  const t = ts * 0.001;
  let dt = t - lastT;
  if (dt > 0.05 || dt <= 0) dt = 0.016;
  lastT = t;

  drawBackground(t);
  fctx.clearRect(0,0,W,H);

  if (stageMode === 'flame'){
    drawFlameFx();
  } else {
    updateSandbox(dt, t);
    drawBasin(t);
    drawSandboxParticles(t);
    updateUI();
  }

  requestAnimationFrame(loop);
}

/* ============================================================
   流程控制
   ============================================================ */
document.getElementById('enterBtn').addEventListener('click', ()=>{
  document.getElementById('sceneTitle').classList.remove('active');
  document.getElementById('sceneGame').classList.add('active');
  stageMode = 'flame';
  setTimeout(()=>setLevel(0), 650);
});

document.getElementById('againBtn').addEventListener('click', ()=>{
  document.getElementById('finale').classList.remove('show');
  document.getElementById('sceneGame').classList.remove('active');
  document.getElementById('gameUI').classList.add('active');
  stageMode = 'sandbox';
  startedSandbox = true;
  buildDock();
  updateHint();
  setTimeout(()=>hintBar.classList.add('hidden'), 7500);
});

document.getElementById('resetBtn').addEventListener('click', ()=>{
  for (const key in basin) basin[key] = 0;
  emissionParticles.length = 0;
  pouringDrops.length = 0;
  ripples.length = 0;
  flashVal = 0;
  updateHint();
  setTimeout(()=>hintBar.classList.add('hidden'), 4500);
});

/* 配方手册弹窗 */
const formulaModal = document.getElementById('formulaModal');
document.getElementById('formulaBtn').addEventListener('click', ()=>{
  formulaModal.classList.add('show');
});
document.getElementById('formulaClose').addEventListener('click', ()=>{
  formulaModal.classList.remove('show');
});
formulaModal.addEventListener('click', (e)=>{
  if (e.target === formulaModal) formulaModal.classList.remove('show');
});

/* 参考视频弹窗 */
const videoModal = document.getElementById('videoModal');
const videoIframe = document.getElementById('videoIframe');
let videoLoaded = false;
document.getElementById('videoBtn').addEventListener('click', ()=>{
  if (!videoLoaded){
    videoIframe.src = 'https://player.bilibili.com/player.html?bvid=BV1Ay4y1J7SW&page=1&high_quality=1&danmaku=0';
    videoLoaded = true;
  }
  videoModal.classList.add('show');
});
document.getElementById('videoClose').addEventListener('click', ()=>{
  videoModal.classList.remove('show');
  videoIframe.src = '';
  videoLoaded = false;
});

window.addEventListener('resize', resizeAll);

initBackground();
buildDock();
resizeAll();
spawnMeteor();
setTimeout(spawnMeteor, 1800);
requestAnimationFrame(loop);

})();
</script>
</body>
</html>

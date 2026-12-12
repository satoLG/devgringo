# Página do system_design_me

Este arquivo guarda a página completa do system_design_me. O conteúdo entre as cercas `~~~~html` e `~~~~` é o arquivo index.html inteiro: copie exatamente esse trecho, sem as linhas das cercas, sem mudar nada.

~~~~html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>system_design_me</title>
<meta name="claude:search" content="Simulador de entrevista de system design com um entrevistador animado que conversa no rodapé: escolha com ele o modo (entrevista guiada com tempo ou treino livre), o desafio e a duração, desenhe a arquitetura num quadro de diagramas com cards e setas, responda perguntas de múltipla escolha e receba um parecer com nota e nível de contratação.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@600;700;800;900&display=swap" rel="stylesheet">
<style>
/* VOICE a friendly interviewer who keeps the session light and game-like
   IDEA a playful practice app: a person who talks to you, chunky buttons, a whiteboard, XP at the end
   PICTURE the human interviewer avatar; the coin mark
   COLOUR deep slate ground, sky blue for actions, gold for XP and the brand, orange for streak, pink and purple as quiet category hues
   TYPE Nunito 800/900 everywhere, uppercase on buttons
   LAYOUT splash with the mark; lobby: stats bar, avatar, speech bubble, choice tiles; room: slim header, full board, floating interviewer dock, side drawers; XP reward screen at the end */
:root{color-scheme:light dark;--bg:light-dark(#fff,#131c23);--ink:light-dark(#3c4650,#eef4f8);--mut:light-dark(#7d8a94,#8ca0ad);--line:light-dark(#e2e8ec,#2a3842);--panel:light-dark(#f6f8fa,#17222b);--card:light-dark(#fff,#18242d);--acc:#3cb4f6;--accd:#1b8fcf;--accink:#0b2333;--mist:light-dark(#e6f5fe,#173246);--gold:#ffc22e;--goldd:#d99a00;--ok:light-dark(#3fae4a,#6fd37c);--bad:light-dark(#e5484d,#ff6b6b);--warn:light-dark(#d97706,#ff9f43);--orange:#ff9600;--grid:light-dark(#d5dde3,#24333d);--edge:light-dark(#5b6873,#9db2c0);
--c-cl:light-dark(#62717d,#a9bac6);--c-net:light-dark(#1b8fcf,#5cc3fa);--c-cmp:light-dark(#c98a00,#ffc22e);--c-dat:light-dark(#8b4fe0,#c08cff);--c-msg:light-dark(#d1459d,#ff8fd2);--c-note:light-dark(#d26b00,#ff9f43)}
*{box-sizing:border-box;min-width:0}
html,body{height:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:600 15px/1.5 Nunito,system-ui,sans-serif;overflow:hidden}
h1,h2,h3{font-family:Nunito,sans-serif;font-weight:900;letter-spacing:-.01em;line-height:1.15;margin:0}
button,select,input,textarea{font:inherit;color:inherit}
button{cursor:pointer;-webkit-tap-highlight-color:transparent}
[hidden]{display:none!important}
:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
.btn{min-height:46px;padding:6px 18px;border:2px solid var(--line);border-bottom-width:4px;border-radius:16px;background:var(--card);font:800 14px Nunito,sans-serif;text-transform:uppercase;letter-spacing:.05em;white-space:nowrap;display:inline-flex;align-items:center;justify-content:center;gap:8px;transition:transform .08s}
.btn:active,.tile:active,.opt:active:not(:disabled),.ic:active{transform:translateY(2px);border-bottom-width:2px}
.btn.pri{background:var(--acc);color:var(--accink);border-color:var(--accd)}
.btn.wide{width:100%}
.btn svg,.ic svg,.mini svg,.dok svg{fill:none;stroke:currentColor;stroke-width:2.2;stroke-linecap:round;stroke-linejoin:round}
.btn svg{width:18px;height:18px}
.ready{animation:pulse 1.4s infinite}
@keyframes pulse{0%{box-shadow:0 0 0 0 color-mix(in srgb,var(--acc) 60%,transparent)}100%{box-shadow:0 0 0 14px transparent}}
@keyframes pop{from{opacity:0;transform:translateY(12px) scale(.9)}}

/* brand */
.mark{width:36px;height:36px;flex:none}
.word{font:900 22px Nunito,sans-serif;letter-spacing:-.02em;line-height:1}
.word i{font-style:normal;color:var(--gold)}
.splash{position:fixed;inset:0;z-index:20;display:grid;place-items:center;background:var(--acc);transition:opacity .35s}
.splash.out{opacity:0;pointer-events:none}
.splash .mark{width:min(150px,38vw);height:auto;animation:coin 1s cubic-bezier(.2,.9,.3,1.3) both}
@keyframes coin{from{transform:scale(.4) rotate(-30deg);opacity:0}}
.splash .word{position:absolute;bottom:calc(64px + env(safe-area-inset-bottom));font-size:44px;color:#fff}
.splash .word i{color:#fff0b8}

/* face: a person */
.face{display:block;border-radius:50%;overflow:hidden;background:light-dark(#dff2fe,#1f4058)}
.fsv{width:100%;height:100%;display:block}
.fbob{transform-box:fill-box;transform-origin:50% 100%;animation:bob 4.5s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(-1.5px) rotate(-1.5deg)}}
.face.nod .fbob{animation:nod .55s ease}
@keyframes nod{30%{transform:translateY(3px) rotate(1deg)}65%{transform:translateY(-1px)}}
.face.shake .fbob{animation:shake .5s ease}
@keyframes shake{20%{transform:translateX(-3px)}50%{transform:translateX(3px)}80%{transform:translateX(-2px)}}
.face.joy .fbob{animation:joy .9s ease infinite}
@keyframes joy{30%{transform:translateY(-4px) rotate(-3deg)}60%{transform:translateY(0) rotate(2deg)}}
.skin{fill:#f6c4a2}.ear,.neck{fill:#eab08c}.hair{fill:#3b2a22}.shirt{fill:var(--acc)}
.collar{fill:#fff}
.sclera{fill:#fff}.pupil{fill:#262a33}.shine{fill:#fff}
.nose{fill:none;stroke:#d58f69;stroke-width:2.2;stroke-linecap:round}
.cheek{fill:#ff8a8a;opacity:.35}
.brow{fill:none;stroke:#3b2a22;stroke-width:3;stroke-linecap:round;transition:transform .25s}
.look,.eyes-in{transform-box:fill-box;transform-origin:center;transition:transform .25s}
.eyes{transform-box:fill-box;transform-origin:center;animation:blink 4.6s infinite}
@keyframes blink{0%,92%,97%,100%{transform:scaleY(1)}94.5%{transform:scaleY(.08)}}
.m{fill:none;stroke:#6b2626;stroke-width:2.8;stroke-linecap:round;stroke-linejoin:round;opacity:0;transition:opacity .07s}
.m-h,.m-o{fill:#7a2a2a}
.face[data-mood=n] .m-n,.face[data-mood=h] .m-h,.face[data-mood=t] .m-t,.face[data-mood=s] .m-s,.face[data-mood=o] .m-o{opacity:1}
.face.open .m{opacity:0}
.face.open .m-o{opacity:1}
.face[data-mood=h] .eyes-in{transform:scaleY(.6)}
.face[data-mood=t] .look{transform:translate(2.5px,-2.5px)}
.face[data-mood=t] .bw2{transform:translateY(-3px)}
.face[data-mood=s] .brow{transform:translateY(2px)}
.face[data-mood=o] .brow{transform:translateY(-4px)}

/* lobby */
.lobby{height:100%;overflow:auto;display:grid;grid-template-rows:auto 1fr;padding:0 0 calc(24px + env(safe-area-inset-bottom))}
.lbar{display:flex;align-items:center;gap:10px;padding:12px 16px;border-bottom:2px solid var(--line)}
.brand{display:flex;align-items:center;gap:8px;margin-right:auto}
.stat{display:flex;align-items:center;gap:4px;font:900 17px Nunito,sans-serif;font-variant-numeric:tabular-nums}
.stat svg{width:24px;height:24px}
.stat.xp{color:var(--gold)}.stat.fire{color:var(--orange)}.stat.best{color:var(--acc)}
.stage{width:min(560px,100%);margin:0 auto;padding:22px 16px 0;display:grid;justify-items:center;align-content:start;gap:16px;text-align:center}
.face.big{width:min(150px,38vw);aspect-ratio:1;border:4px solid var(--line)}
.bubble{position:relative;width:100%;padding:14px 18px;border:2px solid var(--line);border-radius:18px;background:var(--card)}
.bubble::before{content:"";position:absolute;top:-10px;left:50%;width:16px;height:16px;background:var(--card);border-left:2px solid var(--line);border-top:2px solid var(--line);transform:translateX(-50%) rotate(45deg)}
.th{visibility:hidden}.say0{min-height:2.9em;margin:0;font:800 19px/1.45 Nunito,sans-serif;cursor:pointer}
.typing::after{content:"";display:inline-block;width:3px;height:1.05em;margin-left:2px;vertical-align:-3px;border-radius:2px;background:var(--acc);animation:car .9s steps(1) infinite}
@keyframes car{50%{opacity:0}}
.choices{display:grid;gap:10px;width:100%}
.tile{display:grid;justify-items:center;align-content:start;gap:8px;padding:14px 6px 12px;border:2px solid var(--line);border-bottom-width:5px;border-radius:18px;background:var(--card);font:800 14px/1.2 Nunito,sans-serif;animation:pop .4s cubic-bezier(.2,.9,.3,1.35) both;animation-delay:calc(var(--i)*55ms);transition:transform .08s}
.tile:hover{border-color:var(--acc)}
.tile .ti{width:48px;height:48px;border-radius:14px;display:grid;place-items:center;background:var(--tc);box-shadow:inset 0 -4px 0 rgb(0 0 0/.18)}
.tile .ti svg{width:26px;height:26px;fill:none;stroke:#fff;stroke-width:2.4;stroke-linecap:round;stroke-linejoin:round}
.tile small{font:700 12px Nunito,sans-serif;color:var(--mut)}
.tile.pri{border-color:var(--accd);background:var(--acc);color:var(--accink)}

/* room */
.room{height:100%;display:grid;grid-template-rows:auto minmax(0,1fr)}
.top{display:flex;align-items:center;gap:8px;padding:8px 10px;border-bottom:2px solid var(--line)}
.ttl{flex:1;display:grid;line-height:1.2}
.ttl b{font:900 17px Nunito,sans-serif;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.ph{font:800 12px Nunito,sans-serif;color:var(--acc);text-transform:uppercase;letter-spacing:.06em}
.ic{width:42px;height:42px;flex:none;display:grid;place-items:center;padding:0;border:2px solid var(--line);border-bottom-width:4px;border-radius:12px;background:var(--card)}
.ic:hover{border-color:var(--acc)}
.ic svg{width:20px;height:20px}
.ic.dn{color:var(--bad)}
.top>.ic:first-child{border:0;background:none;color:var(--mut)}
.top>.ic:first-child svg{width:26px;height:26px;stroke-width:2.6}
.clock{font:900 17px Nunito,sans-serif;font-variant-numeric:tabular-nums;padding:5px 10px;border-radius:12px;background:var(--mist);color:var(--acc);min-width:70px;text-align:center}
.clock.over{background:var(--bad);color:#fff}
.board{display:grid;grid-template-rows:auto minmax(0,1fr);min-height:0}
.pal{display:flex;gap:6px;overflow-x:auto;padding:8px 10px;border-bottom:2px solid var(--line);scrollbar-width:none}
.chip{display:flex;align-items:center;gap:6px;flex:none;min-height:42px;padding:4px 12px 4px 6px;border:2px solid var(--line);border-bottom-width:4px;border-radius:14px;background:var(--card);font:800 13px Nunito,sans-serif;cursor:grab;touch-action:pan-x}
.chip:hover{border-color:var(--acc)}.chip.ghost{position:fixed;z-index:9;pointer-events:none;translate:-50% -50%;scale:1.06;box-shadow:0 12px 28px rgb(0 0 0/.4);opacity:.85}.chip.ghost.in{border-color:var(--acc);opacity:1}
.chip svg{width:26px;height:26px}
.cv{position:relative;overflow:hidden;background-color:var(--bg);background-image:radial-gradient(circle,var(--grid) 1.3px,transparent 1.4px);background-size:24px 24px;touch-action:none}
.cv>svg{position:absolute;inset:0;width:100%;height:100%;display:block;-webkit-user-select:none;user-select:none}
.cv.panning{cursor:grabbing}
.tools{position:absolute;display:flex;gap:6px;z-index:2}
.tl{top:10px;left:10px}
.br{top:10px;right:10px;flex-direction:column}
.hint{position:absolute;top:62px;left:12px;margin:0;color:var(--acc);font-weight:800;font-size:14px;pointer-events:none}
.hint:empty{display:none}
.box{fill:var(--card);stroke:var(--line);stroke-width:2}
.node{cursor:move}
.node:hover .box{stroke:var(--mut)}
.node.on .box{stroke:var(--acc);stroke-width:3}
.node.pend .box{stroke:var(--acc);stroke-dasharray:5 4;stroke-width:3}
.ty{font:700 12px Nunito,sans-serif;fill:var(--mut)}
.lb{font:800 14px Nunito,sans-serif;fill:var(--ink)}
.icn{fill:none;stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round}
.dot{fill:var(--gold)}
.port{fill:var(--card);stroke:var(--acc);stroke-width:2.5;opacity:0;cursor:crosshair}
.node:hover .port,.node.on .port,.linking .port{opacity:1}
.k-cl .icn{stroke:var(--c-cl)}.k-cl .bub{fill:color-mix(in srgb,var(--c-cl) 18%,transparent)}
.k-net .icn{stroke:var(--c-net)}.k-net .bub{fill:color-mix(in srgb,var(--c-net) 18%,transparent)}
.k-cmp .icn{stroke:var(--c-cmp)}.k-cmp .bub{fill:color-mix(in srgb,var(--c-cmp) 18%,transparent)}
.k-dat .icn{stroke:var(--c-dat)}.k-dat .bub{fill:color-mix(in srgb,var(--c-dat) 18%,transparent)}
.k-msg .icn{stroke:var(--c-msg)}.k-msg .bub{fill:color-mix(in srgb,var(--c-msg) 18%,transparent)}
.k-note .icn{stroke:var(--c-note)}.k-note .bub{fill:color-mix(in srgb,var(--c-note) 18%,transparent)}
.k-note .box{fill:color-mix(in srgb,var(--c-note) 10%,var(--card))}
.edge{cursor:pointer}
.hit{stroke:transparent;stroke-width:16;fill:none}
.ln{stroke:var(--edge);stroke-width:2;fill:none}
.edge.as .ln{stroke-dasharray:6 5}
.edge.on .ln{stroke:var(--acc);stroke-width:3}
.el{font:700 13px Nunito,sans-serif;fill:var(--ink);paint-order:stroke;stroke:var(--bg);stroke-width:5px;stroke-linejoin:round;text-anchor:middle}
.tmp{stroke:var(--acc);stroke-width:2.5;stroke-dasharray:5 4;fill:none}

/* interviewer dock */
.dock{position:fixed;z-index:6;left:12px;bottom:calc(12px + env(safe-area-inset-bottom));width:min(540px,calc(100vw - 24px));display:flex;align-items:flex-end;gap:10px;pointer-events:none}
.dock>*{pointer-events:auto}
.dface{position:relative;flex:none;width:70px;height:70px;padding:0;border-radius:50%;border:3px solid var(--acc);background:none;box-shadow:0 5px 0 var(--accd),0 10px 24px rgb(0 0 0/.3)}
.dface .face{width:100%;height:100%}
.dface.unread::after{content:"";position:absolute;top:0;right:0;width:16px;height:16px;border-radius:50%;background:var(--orange);border:3px solid var(--bg)}
.dcard{flex:1;display:grid;padding:12px 14px 14px;border:2px solid var(--line);border-bottom-width:5px;border-radius:20px 20px 20px 6px;background:var(--card);box-shadow:0 12px 30px rgb(0 0 0/.3);transform-origin:0 100%;animation:pop .3s cubic-bezier(.2,.9,.3,1.2)}
.dock.min .dcard{display:none}
.dhead{display:flex;align-items:center;gap:4px;font:800 13px Nunito,sans-serif;color:var(--mut)}
.dhead b{color:var(--ink);font-weight:900;margin-right:auto}
.pts{display:flex;align-items:center;gap:3px;font-weight:900;color:var(--gold);margin-right:4px;font-variant-numeric:tabular-nums}
.pts:empty{display:none}
.mini{width:36px;height:36px;display:grid;place-items:center;padding:0;border:0;border-radius:10px;background:none;color:var(--mut)}
.mini:hover{background:var(--mist);color:var(--ink)}
.mini svg{width:20px;height:20px}
.dlog{display:none;max-height:36svh;overflow:auto;gap:8px;margin:6px 0 4px;padding:2px 4px 8px 0;border-bottom:2px solid var(--line)}
.dock.hist .dlog{display:grid}
.dlog p{margin:0;font-size:14px;color:var(--mut)}
.dlog p.me{color:var(--acc);text-align:right}
.dtxt{margin:4px 0 0;font:700 16px/1.45 Nunito,sans-serif;min-height:2.9em;max-height:34svh;overflow:auto;cursor:pointer}
.dcd{height:8px;margin-top:12px;border-radius:4px;background:var(--line);overflow:hidden}
.dcd i{display:block;height:100%;border-radius:4px;background:var(--orange);transition:width 1s linear}
.dopts{display:grid;gap:8px}
.dopts:not(:empty){margin-top:12px}
.opt{text-align:left;padding:10px 14px;border:2px solid var(--line);border-bottom-width:4px;border-radius:14px;background:var(--bg);font:700 14px/1.35 Nunito,sans-serif;min-height:48px;animation:pop .36s cubic-bezier(.2,.9,.3,1.35) both;animation-delay:calc(var(--i)*70ms);transition:transform .08s}
.opt:hover:not(:disabled){border-color:var(--acc)}
.opt:disabled{cursor:default}
.opt.ok{border-color:var(--ok);background:color-mix(in srgb,var(--ok) 16%,var(--card));color:var(--ok)}
.opt.bad{border-color:var(--bad);background:color-mix(in srgb,var(--bad) 14%,var(--card));color:var(--bad)}
.opt.fade{opacity:.5}
.dact{display:flex;flex-wrap:wrap;gap:10px;justify-content:flex-end}.dact .btn{flex:1 1 auto}
.dact:not(:empty){margin-top:12px}
.dact .btn{animation:pop .32s cubic-bezier(.2,.9,.3,1.35) both;animation-delay:calc(var(--i)*70ms)}
.dok{display:none;flex:none;width:54px;height:54px;margin-bottom:10px;place-items:center;border:0;border-radius:50%;background:var(--acc);color:var(--accink);box-shadow:0 4px 0 var(--accd),0 8px 18px rgb(0 0 0/.3)}
.dok svg{width:26px;height:26px;stroke-width:3}
.dock.min.wait .dok{display:grid;animation:pop .3s cubic-bezier(.2,.9,.3,1.35)}

/* reward */
.win{position:fixed;inset:0;z-index:12;display:grid;grid-template-rows:1fr auto;padding:24px 20px calc(24px + env(safe-area-inset-bottom));background:var(--bg);animation:fade .3s}
@keyframes fade{from{opacity:0}}
.win .wc{display:grid;place-items:center;align-content:center;gap:10px;text-align:center}
.win .face{width:min(170px,44vw);aspect-ratio:1;border:4px solid var(--gold);animation:pop .5s cubic-bezier(.2,.9,.3,1.4) both}
.xpn{font:900 clamp(64px,22vw,108px)/1 Nunito,sans-serif;color:#fff;-webkit-text-stroke:3px var(--goldd);text-shadow:0 6px 0 var(--goldd);paint-order:stroke fill;background:none;margin-top:-26px;animation:pop .5s .15s cubic-bezier(.2,.9,.3,1.5) both}
.xpn span{color:var(--gold)}
.wl{font:900 24px Nunito,sans-serif;max-width:16em}
.wdate{font:900 14px Nunito,sans-serif;color:var(--gold);text-transform:uppercase;letter-spacing:.06em;padding:8px 14px;border-radius:12px;background:var(--panel)}
.win .wb{display:grid;gap:10px;width:min(480px,100%);margin:0 auto}
.conf{position:absolute;inset:0;pointer-events:none;overflow:hidden}
.conf i{position:absolute;top:-12px;width:9px;height:14px;border-radius:2px;animation:drop linear forwards}
@keyframes drop{to{transform:translateY(105vh) rotate(540deg)}}

/* drawers */
.scrim{position:fixed;inset:0;z-index:7;background:rgb(0 0 0/.45);opacity:0;pointer-events:none;transition:opacity .2s}
.scrim.on{opacity:1;pointer-events:auto}
.drawer{position:fixed;z-index:8;top:0;right:0;bottom:0;width:min(430px,100vw);overflow:auto;padding:14px 18px calc(28px + env(safe-area-inset-bottom));background:var(--panel);border-left:2px solid var(--line);transform:translateX(105%);transition:transform .3s cubic-bezier(.2,.8,.2,1);visibility:hidden}
.drawer.on{transform:none;visibility:visible}
.dhd{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:10px}
.dhd h2{font-size:24px}
.drawer h3{font-size:16px;margin:18px 0 6px;text-transform:uppercase;letter-spacing:.05em;color:var(--mut)}
.drawer ul{margin:0;padding-left:18px}
.drawer li{margin:4px 0}
.tag{color:var(--mut);font-size:13px;margin:0 0 10px}
details{margin-top:16px;border:2px solid var(--line);border-radius:14px;padding:10px 14px;background:var(--card)}
summary{cursor:pointer;font-weight:800}
.expl{display:grid;gap:14px;margin-bottom:6px}.ex{display:grid;gap:6px}.exh{display:flex;align-items:baseline;gap:8px;font:800 14px Nunito,sans-serif}.exh b{flex:none;display:grid;place-items:center;width:22px;height:22px;border-radius:50%;background:var(--line);font:900 12px Nunito,sans-serif}.exh small{font:700 12px Nunito,sans-serif;color:var(--mut)}.ex.cur .exh b{background:var(--acc);color:var(--accink)}.ex.cur textarea{border-color:var(--acc)}textarea.notes{width:100%;min-height:6.5em;resize:vertical;padding:12px;border:2px solid var(--line);border-radius:14px;background:var(--card);font:14px/1.5 ui-monospace,Menlo,Consolas,monospace}
.row{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.status{font-size:14px;color:var(--mut);margin:8px 0 0}
.status:empty{display:none}
.small{font-size:13px;color:var(--mut)}
.verdict{display:flex;align-items:baseline;justify-content:space-between;gap:10px;margin-top:12px;padding:14px 16px;border-radius:16px;border:2px solid var(--accd);border-bottom-width:5px;background:var(--mist)}
.verdict b{font:900 26px Nunito,sans-serif}
.verdict span{font:900 20px Nunito,sans-serif;font-variant-numeric:tabular-nums;white-space:nowrap}
.verdict.no{border-color:var(--bad);background:color-mix(in srgb,var(--bad) 14%,var(--card))}
.verdict.lean{border-color:var(--warn);background:color-mix(in srgb,var(--warn) 14%,var(--card))}
.dim{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:2px 10px;padding:10px 0;border-bottom:2px solid var(--line)}
.dim strong{font-weight:800;font-size:14px}
.dim em{font-style:normal;font-weight:800;font-variant-numeric:tabular-nums;font-size:14px;white-space:nowrap}
.dim em.okc{color:var(--ok)}
.dim em.bdc{color:var(--warn)}
.bar{grid-column:1/-1;height:10px;border-radius:5px;background:var(--line);overflow:hidden}
.bar i{display:block;height:100%;border-radius:5px;background:var(--acc)}
.dim p{grid-column:1/-1;margin:2px 0 0;font-size:14px;color:var(--mut)}
.sev{display:inline-block;font-size:12px;font-weight:900;padding:0 7px;border-radius:6px;margin-right:6px}
.sev.alta{background:color-mix(in srgb,var(--bad) 20%,transparent);color:var(--bad)}
.sev.media{background:color-mix(in srgb,var(--warn) 20%,transparent);color:var(--warn)}
.sev.baixa{background:var(--line);color:var(--mut)}
.sev.ok{background:color-mix(in srgb,var(--ok) 20%,transparent);color:var(--ok)}
textarea.out{width:100%;min-height:160px;margin-top:8px;font:13px ui-monospace,monospace;padding:8px;border:2px solid var(--line);border-radius:12px;background:var(--card)}

dialog{border:2px solid var(--line);border-radius:20px;padding:0;width:min(440px,calc(100vw - 32px));background:var(--card);color:var(--ink)}
dialog::backdrop{background:rgb(0 0 0/.5)}
dialog form{padding:18px;display:grid;gap:12px}
dialog h2{font-size:22px}
dialog label{display:grid;gap:4px;font-weight:800;font-size:14px}
dialog input[type=text],dialog textarea{font-size:16px;padding:10px 12px;border:2px solid var(--line);border-radius:12px;background:var(--bg)}
dialog textarea{min-height:110px;resize:vertical}
.chk{display:flex!important;align-items:center;gap:8px}
.chk input{width:22px;height:22px;accent-color:var(--acc)}
.foot{display:grid;gap:10px;margin-top:6px}.foot .btn{width:100%}.foot .pri{order:-1}.foot .del{order:2;color:var(--bad)}
dialog .btn:focus:not(:focus-visible){outline:none}
.toast{position:fixed;left:50%;top:16px;translate:-50% 0;background:var(--ink);color:var(--bg);padding:8px 14px;border-radius:12px;font-weight:800;font-size:14px;opacity:0;transition:opacity .2s;pointer-events:none;z-index:30}
.toast.show{opacity:1}

@media (max-width:600px){
.top{gap:6px;padding:8px}
.ttl b{font-size:15px}
.lbar{padding:10px 12px;gap:8px}
.lbar .word{font-size:19px}
.stat{font-size:15px}
.stat svg{width:21px;height:21px}
.dock{left:14px;right:14px;width:auto;bottom:calc(14px + env(safe-area-inset-bottom))}
.top{padding:8px 14px}
.pal{padding:8px 14px;scroll-padding:0 14px}
.tl{left:14px}.br{right:16px}
.dface{width:56px;height:56px}
.dtxt{font-size:15px}
}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
.nx{display:none;position:absolute;right:12px;bottom:5px;width:20px;height:20px;fill:none;stroke:var(--acc);stroke-width:2.8;stroke-linecap:round;stroke-linejoin:round;animation:nxb 1s ease-in-out infinite}.dcard{position:relative;padding-bottom:22px}.more .nx{display:block}.more{cursor:pointer}@keyframes nxb{50%{transform:translateY(3px)}}.spot{position:fixed;z-index:5;border-radius:16px;box-shadow:0 0 0 100vmax rgb(0 0 0/.55);pointer-events:none;animation:spf .35s both}.spot::after{content:"";position:absolute;inset:0;border-radius:inherit;border:3px solid var(--acc);animation:spr 1.4s ease-in-out infinite}@keyframes spf{from{opacity:0}}@keyframes spr{50%{box-shadow:inset 0 0 0 4px rgb(60 180 246/.35);opacity:.55}}.tile.flag{padding:16px 10px 14px}.fl svg{display:block;width:min(110px,26vw);height:auto;border-radius:7px;box-shadow:0 0 0 1px rgb(0 0 0/.1)}.brand .word{font-size:clamp(14px,4.2vw,20px)}.splash .word{font-size:min(44px,8.6vw)}
</style>
</head>
<body>

<div class="splash" id="splash"><svg class="mark" viewBox="0 0 64 64" aria-hidden="true"><circle cx="32" cy="34" r="27" fill="#d99a00"/><circle cx="32" cy="30" r="27" fill="#ffc22e"/><circle cx="32" cy="30" r="20" fill="none" stroke="#ffe28a" stroke-width="3"/><path d="M25 22l-8 8 8 8M39 22l8 8-8 8M35 19l-6 22" fill="none" stroke="#8a5a00" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M52 4l2 5 5 2-5 2-2 5-2-5-5-2 5-2z" fill="#fff"/></svg><div class="word">system_design_<i>me</i></div></div>
<section class="lobby" id="lobby">
  <div class="lbar"><div class="brand"><svg class="mark" viewBox="0 0 64 64" aria-hidden="true"><circle cx="32" cy="34" r="27" fill="#d99a00"/><circle cx="32" cy="30" r="27" fill="#ffc22e"/><circle cx="32" cy="30" r="20" fill="none" stroke="#ffe28a" stroke-width="3"/><path d="M25 22l-8 8 8 8M39 22l8 8-8 8M35 19l-6 22" fill="none" stroke="#8a5a00" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M52 4l2 5 5 2-5 2-2 5-2-5-5-2 5-2z" fill="#fff"/></svg><span class="word">system_design_<i>me</i></span></div><span class="stat xp" title="XP total"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M13 2L4 14h7l-1 8 9-12h-7z"/></svg><b id="sXp">0</b></span><span class="stat fire" title="Dias seguidos"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M12 2c1 4 6 6 6 12a6 6 0 0 1-12 0c0-3 2-5 3-7 0 2 1 3 2 3 0-3-1-5 1-8z"/></svg><b id="sDays">0</b></span><span class="stat best" title="Melhor nota"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d="M6 3h12v5a6 6 0 0 1-12 0zM6 5H3a3 3 0 0 0 3 5M18 5h3a3 3 0 0 1-3 5M10 14h4v4h-4zM7 19h10v2H7z"/></svg><b id="sBest">–</b></span><button class="mini" type="button" data-snd></button></div>
  <div class="stage">
    <div class="face big" id="face0" data-mood="n"></div>
    <div class="bubble" id="bub0"><p class="say0" id="say0"></p><svg class="nx" viewBox="0 0 24 24" aria-hidden="true"><path d="M6 9l6 6 6-6"/></svg></div>
    <div class="choices" id="ch0"></div>
  </div>
</section>
<section class="win" id="win" hidden>
  <div class="conf" id="conf"></div>
  <div class="wc"><div class="face" id="face2" data-mood="h"></div><div class="xpn" id="xpn"></div><p class="wl" id="wl"></p><span class="wdate" id="wdate"></span></div>
  <div class="wb"><button class="btn pri wide" type="button" id="wSee">Ver avaliação</button><button class="btn wide" type="button" id="wNew">Nova entrevista</button></div>
</section>

<section class="room" id="room" hidden>
  <header class="top">
    <button class="ic" type="button" id="bExit" aria-label="Encerrar" title="Encerrar"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18"/></svg></button>
    <div class="ttl"><b id="pt"></b><span class="ph" id="phl"></span></div>
    <span class="clock" id="clock" aria-live="off">45:00</span>
    <button class="ic" type="button" id="bBrief" aria-label="Enunciado" title="Enunciado"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7 3h7l4 4v14H7zM14 3v4h4M10 12h5M10 16h5"/></svg></button>
    <button class="ic" type="button" id="bNotes" aria-label="Explicações e avaliação" title="Explicações"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 20h4L19 9l-4-4L4 16zM14 6l4 4"/></svg></button>
  </header>
  <section class="board" aria-label="Quadro do diagrama">
    <div class="pal" id="pal" aria-label="Componentes"></div>
    <div class="cv" id="cv">
      <svg id="svg" role="application" aria-label="Diagrama da solução">
        <defs>
          <marker id="ar" viewBox="0 0 10 10" refX="10" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" style="fill:var(--edge)"/></marker>
          <marker id="ars" viewBox="0 0 10 10" refX="10" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" style="fill:var(--acc)"/></marker>
        </defs>
        <g id="vp"><g id="gE"></g><path id="tmp" class="tmp" d=""/><g id="gN"></g></g>
      </svg>
      <div class="tools tl" id="seltools" hidden>
        <button class="ic" type="button" data-a="edit" aria-label="Editar" title="Editar"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 20h4L19 9l-4-4L4 16zM14 6l4 4"/></svg></button>
        <button class="ic" type="button" data-a="link" id="blink" aria-label="Ligar a outro card" title="Ligar"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="6" cy="18" r="2"/><path d="M7.5 16.5L18 6M12 6h6v6"/></svg></button>
        <button class="ic" type="button" data-a="dup" id="bdup" aria-label="Duplicar" title="Duplicar"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="8" y="8" width="12" height="12" rx="2"/><path d="M16 4H6a2 2 0 0 0-2 2v10"/></svg></button>
        <button class="ic dn" type="button" data-a="del" aria-label="Excluir" title="Excluir"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 7h16M9 7V4h6v3M6 7l1 13h10l1-13M10 11v5M14 11v5"/></svg></button>
      </div>
      <div class="tools br">
        <button class="ic" type="button" id="undo" aria-label="Desfazer" title="Desfazer"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M9 14L4 9l5-5M4 9h10a6 6 0 0 1 0 12h-3"/></svg></button>
        <button class="ic" type="button" id="zi" aria-label="Aumentar zoom" title="Aumentar zoom"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="M8 11h6M11 8v6M16 16l4 4"/></svg></button>
        <button class="ic" type="button" id="zo" aria-label="Diminuir zoom" title="Diminuir zoom"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="11" cy="11" r="7"/><path d="M8 11h6M16 16l4 4"/></svg></button>
        <button class="ic" type="button" id="fit" aria-label="Ver o diagrama inteiro" title="Ver tudo"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 9V4h5M15 4h5v5M20 15v5h-5M9 20H4v-5"/></svg></button>
      </div>
      <p class="hint" id="hint"></p>
    </div>
  </section>

  <div class="spot" id="spot" hidden></div>
  <div class="dock" id="dock">
    <button class="dface" type="button" id="dfaceBtn" aria-label="Entrevistador"><div class="face" id="dface" data-mood="n"></div></button>
    <div class="dcard" id="dcard" role="status" aria-live="polite">
      <div class="dhead"><b>Entrevistador</b><span class="pts" id="dpts"></span>
        <button class="mini" type="button" data-snd></button>
        <button class="mini" type="button" id="dhist" aria-label="Rever a conversa" title="Conversa"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 7v5l3 2M4.5 12a7.5 7.5 0 1 0 2.2-5.3M4 4v4h4"/></svg></button>
        <button class="mini" type="button" id="dmin" aria-label="Recolher" title="Recolher"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 9l6 6 6-6"/></svg></button>
      </div>
      <div class="dlog" id="dlog"></div>
      <p class="dtxt" id="dtxt"></p><svg class="nx" viewBox="0 0 24 24" aria-hidden="true"><path d="M6 9l6 6 6-6"/></svg>
      <div class="dcd" id="dcd" hidden><i></i></div>
      <div class="dopts" id="dopts"></div>
      <div class="dact" id="dact"></div>
    </div>
    <button class="dok" type="button" id="dok" aria-label="Pronto" title="Pronto"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 12.5l4.5 4.5L19 7.5"/></svg></button>
  </div>
</section>

<div class="scrim" id="scrim"></div>
<aside class="drawer" id="drBrief" aria-label="Enunciado">
  <div class="dhd"><h2 id="bt"></h2><button class="ic" type="button" data-close aria-label="Fechar"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18"/></svg></button></div>
  <div id="briefBody"></div>
</aside>
<aside class="drawer" id="drNotes" aria-label="Explicações e avaliação">
  <div class="dhd"><h2>Explicações</h2><button class="ic" type="button" data-close aria-label="Fechar"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18"/></svg></button></div>
  <div class="expl" id="expl"></div>
  <div id="evBox" hidden>
    <h3>Avaliação</h3>
    <p class="status" id="evs" aria-live="polite"></p>
    <div id="resAI"></div>
    <div id="resLoc"></div>
    <div class="row"><button class="btn" type="button" id="cp">Copiar para o chat</button></div>
    <div id="cpOut"></div>
  </div>
</aside>

<dialog id="dlg" closedby="any" aria-labelledby="dt">
  <form method="dialog">
    <h2 id="dt" tabindex="-1" autofocus>Editar</h2>
    <label>Nome<input type="text" id="fName" autocomplete="off"></label>
    <label id="wNotes">Detalhes<textarea id="fNotes"></textarea></label>
    <label class="chk" id="wAsync"><input type="checkbox" id="fAsync"> Assíncrono</label>
    <button class="btn" type="button" id="fFlip">Inverter direção</button>
    <div class="foot">
      <button class="btn pri" value="ok">Salvar</button>
      <button class="btn" value="cancel" formnovalidate>Cancelar</button>
      <button class="btn del" value="del">Excluir</button>
    </div>
  </form>
</dialog>
<dialog id="dx" closedby="any" aria-labelledby="dxt">
  <form method="dialog">
    <h2 id="dxt">Encerrar a entrevista?</h2>
    <div class="foot">
      <button class="btn" value="c">Continuar</button>
      <button class="btn" value="q">Sair</button>
      <button class="btn pri" value="e">Encerrar e avaliar</button>
    </div>
  </form>
</dialog>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
{
const T={
client:{n:'Cliente',c:'cl',i:'M2 3h16v10H2zM7 17h6M10 13v4'},
dns:{n:'DNS',c:'net',i:'M10 2a8 8 0 1 0 .01 0M2 10h16M10 2c3.5 3 3.5 13 0 16M10 2c-3.5 3-3.5 13 0 16'},
cdn:{n:'CDN',c:'net',i:'M10 2.5a2 2 0 1 0 .01 0M3.5 14a2 2 0 1 0 .01 0M16.5 14a2 2 0 1 0 .01 0M10 6.5v4M10 10.5l-5 3M10 10.5l5 3'},
lb:{n:'Load balancer',c:'net',i:'M10 2v6M10 8L3 17M10 8v9M10 8l7 9'},
gw:{n:'API gateway',c:'net',i:'M3 2h14v16H3zM10 2v16M6 10h1M13 10h1'},
svc:{n:'Serviço',c:'cmp',i:'M10 1.5l7.5 4.2v8.6L10 18.5l-7.5-4.2V5.7z'},
ws:{n:'WebSocket',c:'cmp',i:'M11 1.5L4 11h5l-1 7.5L15 9h-5z'},
worker:{n:'Worker',c:'cmp',i:'M3 4h14M3 8h14M3 12h9M3 16h6M15 13l3 3-3 3'},
cron:{n:'Scheduler',c:'cmp',i:'M10 2a8 8 0 1 0 .01 0M10 5.5V10l3 2'},
cache:{n:'Cache',c:'dat',i:'M2 4h16v5H2zM2 11h16v5H2zM5 6.5h1M5 13.5h1'},
sql:{n:'Banco SQL',c:'dat',i:'M3 4.5c0-3.5 14-3.5 14 0v11c0 3.5-14 3.5-14 0zM3 4.5c0 3.5 14 3.5 14 0'},
nosql:{n:'Banco NoSQL',c:'dat',i:'M3 4.5c0-3.5 14-3.5 14 0v11c0 3.5-14 3.5-14 0zM3 4.5c0 3.5 14 3.5 14 0M3 10c0 3.5 14 3.5 14 0'},
obj:{n:'Object storage',c:'dat',i:'M2 5h16l-2.2 12.5H4.2zM2 5c0 2.5 16 2.5 16 0'},
search:{n:'Índice de busca',c:'dat',i:'M8.5 2.5a6 6 0 1 0 .01 0M13 13l5 5'},
queue:{n:'Fila / stream',c:'msg',i:'M1.5 6h4.5v8H1.5zM7.8 6h4.5v8H7.8zM14 6h4.5v8H14z'},
pubsub:{n:'Pub/Sub',c:'msg',i:'M10 8a2 2 0 1 0 .01 0M3 3l5.5 5.5M17 3l-5.5 5.5M3 17l5.5-5.5M17 17l-5.5-5.5'},
note:{n:'Nota',c:'note',i:'M3 2h14v11l-5 5H3zM12 18v-5h5'}
};
const DATA=['cache','sql','nosql','obj','search'];
let P=[
{id:'url',t:'Encurtador de URL',tag:'Clássico de aquecimento em entrevistas de big tech',ctx:'Projete um serviço como bit.ly: recebe uma URL longa, devolve um código curto e redireciona quem acessa o link curto.',
fr:['Criar link curto a partir de URL longa','Redirecionar código → URL original','Alias personalizado opcional','Expiração configurável','Contagem de cliques por link'],
nfr:['Redirect com p99 < 50 ms','Disponibilidade 99,99% no redirect','Códigos não sequenciais (difíceis de adivinhar)','Leitura domina escrita'],
sc:['100 M links novos por mês','Leitura:escrita = 100:1','Retenção de 5 anos'],
ex:['Estimativas: ~40 escritas/s, ~4 mil leituras/s, ~6 bi links ≈ 3 TB','Geração de ID: base62 de contador com ranges por servidor, ou hash + checagem de colisão','Armazenamento KV particionado pelo código','Cache dos links quentes (Redis) com read-through','301 vs 302 e o impacto na contagem de cliques','Analytics assíncrono via fila, fora do caminho do redirect','Tratamento de alias duplicado e de expiração (TTL / limpeza)']},
{id:'feed',t:'Feed de notícias',tag:'Comum em entrevistas de redes sociais',ctx:'Projete a timeline inicial de uma rede social: usuários publicam posts e veem os posts de quem seguem, ordenados.',
fr:['Publicar post com texto e foto','Seguir / deixar de seguir','Ver timeline home paginada','Curtidas e contadores'],
nfr:['Timeline carrega em < 200 ms','Consistência eventual aceitável (segundos)','Contas com 100 M de seguidores','Alta disponibilidade na leitura'],
sc:['500 M usuários ativos por dia','~100 M posts por dia','Cada usuário abre o feed ~10x por dia'],
ex:['Fan-out na escrita vs na leitura e o modelo híbrido para celebridades','Cache de timeline por usuário (listas de IDs no Redis)','Serviço de grafo social separado','Mídia em object storage servida por CDN','Fila para fan-out assíncrono','Paginação por cursor, não por offset','Ranking como etapa separada, contadores aproximados']},
{id:'chat',t:'Chat em tempo real',tag:'Pergunta frequente sobre conexões persistentes',ctx:'Projete um mensageiro como WhatsApp: conversas 1:1 e em grupo, entrega em tempo real e status de leitura.',
fr:['Mensagens 1:1 e grupos de até 500 pessoas','Status enviado / entregue / lido','Presença online e "visto por último"','Histórico sincronizado entre dispositivos','Entrega para quem estava offline'],
nfr:['Latência ponta a ponta < 200 ms','Ordem garantida por conversa','Nenhuma mensagem perdida','Escala global'],
sc:['2 bi usuários, 500 M conectados simultâneos','100 bi mensagens por dia','Mensagem média de 100 bytes'],
ex:['Gateways WebSocket com conexões persistentes e registro de sessão (usuário → gateway)','Roteamento entre gateways via pub/sub ou service discovery','Banco wide-column particionado por conversa, ordenado por sequência','IDs de sequência por conversa, acks e retry idempotente','Push notification para offline','Fan-out em grupos e serviço de presença com heartbeat','Estimativa de conexões por servidor e armazenamento diário']},
{id:'rate',t:'Rate limiter distribuído',tag:'Pergunta de infraestrutura e consistência',ctx:'Projete um rate limiter que protege as APIs de uma empresa, aplicado em uma frota de gateways.',
fr:['Limitar por usuário, IP e API key','Regras configuráveis por endpoint','Responder 429 com cabeçalhos de limite restante','Mudança de regra sem deploy'],
nfr:['Overhead < 5 ms por requisição','Funciona em 100+ instâncias de gateway','Decisão sobre falha: fail-open ou fail-closed','Precisão "boa o bastante"'],
sc:['1 M requisições por segundo','10 M chaves ativas'],
ex:['Escolha do algoritmo: token bucket, sliding window log ou counter','Contadores centralizados no Redis com operação atômica (Lua / INCR+EXPIRE)','Condição de corrida entre gateways e como evitá-la','Sharding das chaves e hot keys','Cache local com sincronização em lote para reduzir latência','Armazenamento e propagação das regras','Comportamento quando o Redis cai']},
{id:'ride',t:'Pareamento de corridas',tag:'Pergunta de dados geoespaciais',ctx:'Projete o núcleo de um app de mobilidade: motoristas enviam localização e passageiros pedem corridas que são pareadas com o motorista próximo.',
fr:['Motorista envia localização a cada 4 s','Passageiro pede corrida e vê estimativa','Parear com motorista próximo disponível','Acompanhamento ao vivo da corrida','Estados da corrida até o pagamento'],
nfr:['Pareamento em poucos segundos','Um motorista nunca recebe duas corridas','Escrita de localização muito alta','Consistência forte no estado da corrida'],
sc:['5 M motoristas online no pico','~1,25 M atualizações de localização por segundo','~1 M pedidos de corrida por hora no pico'],
ex:['Índice geoespacial (geohash, H3 ou quadtree) em memória','Serviço de localização separado, otimizado para escrita','Matching com oferta e lock/lease para evitar dupla atribuição','Conexão persistente para push ao motorista e ao passageiro','Máquina de estados da corrida em banco transacional','Stream de localização para ETA, preço dinâmico e analytics','Particionamento por região/cidade']},
{id:'video',t:'Plataforma de vídeo',tag:'Pergunta de mídia, filas e CDN',ctx:'Projete uma plataforma como YouTube: upload de vídeos, processamento e reprodução para milhões de pessoas.',
fr:['Upload de vídeos grandes','Transcodificação em várias resoluções','Reprodução com bitrate adaptativo','Metadados, busca e contagem de visualizações'],
nfr:['Início da reprodução < 2 s','Upload resumível','Durabilidade alta dos originais','Custo de banda controlado'],
sc:['500 horas de vídeo enviadas por minuto','1 bi visualizações por dia'],
ex:['Upload direto ao object storage com URL pré-assinada e chunks','Fila de processamento e workers de transcodificação em paralelo (segmentos)','HLS/DASH com segmentos curtos e manifestos','CDN para segmentos, com origem no object storage','Banco de metadados separado do armazenamento de mídia','Contagem de views agregada em lote, aproximada','Estimativa de armazenamento e banda']},
{id:'type',t:'Autocomplete de busca',tag:'Pergunta de latência e pré-computação',ctx:'Projete as sugestões que aparecem enquanto a pessoa digita na caixa de busca.',
fr:['Top 10 sugestões para o prefixo digitado','Ordenado por popularidade','Atualizar com tendências recentes','Filtrar termos impróprios'],
nfr:['p99 < 100 ms','Alta disponibilidade','Atualização das sugestões em horas, não segundos'],
sc:['10 bi buscas por dia','Cada busca gera ~6 requisições de sugestão'],
ex:['Trie com top-k pré-computado por nó, ou mapa prefixo → top-k','Pipeline offline: logs → agregação → construção do índice','Sharding por prefixo e replicação para leitura','Cache no navegador e na CDN para prefixos curtos','Debounce no cliente','Camada de tendências com janela recente','Estimativa de QPS: ~700 mil/s']},
{id:'crawl',t:'Web crawler',tag:'Pergunta de processamento distribuído',ctx:'Projete um crawler que baixa páginas da web para alimentar um mecanismo de busca.',
fr:['Rastrear a partir de URLs semente','Respeitar robots.txt','Extrair links e conteúdo','Evitar páginas duplicadas','Recrawl de páginas que mudam'],
nfr:['Polidez: não sobrecarregar nenhum host','Escala horizontal','Robusto a armadilhas e páginas ruins'],
sc:['1 bi páginas por mês','Página média de 500 KB'],
ex:['URL frontier com filas por host e prioridade','Cache de DNS e de robots.txt','Fetchers distribuídos e parsers separados','Deduplicação de URL (Bloom filter) e de conteúdo (simhash)','Armazenamento das páginas em object storage','Detecção de armadilhas (profundidade, parâmetros infinitos)','Estimativa: ~400 páginas/s, ~500 TB por mês']}
];
/* what each phase of the diagram should contain: [types that satisfy it, what the interviewer says when it is missing] */
let CHK={
url:{hl:[[['client'],'Quem acessa o sistema? Não vejo o cliente no quadro.'],[['lb','gw'],'Por onde as requisições entram e são distribuídas?'],[['svc'],'Onde roda a lógica de encurtar e de redirecionar?'],[['nosql','sql'],'Onde os links ficam guardados?']],
 dp:[[['cache'],'Com 100 leituras para cada escrita, como o redirect fica rápido para links muito acessados?'],[['queue','pubsub'],'Como a contagem de cliques sai do caminho do redirect?']]},
feed:{hl:[[['client'],'Quem acessa o sistema? Não vejo o cliente no quadro.'],[['lb','gw'],'Por onde as requisições entram?'],[['svc'],'Quem cuida de publicar e de montar a timeline?'],[['nosql','sql'],'Onde ficam os posts e quem segue quem?']],
 dp:[[['cache'],'Como a timeline abre em menos de 200 ms?'],[['queue','pubsub'],'Como o post chega aos seguidores sem travar a publicação?'],[['obj','cdn'],'Onde ficam as fotos dos posts?']]},
chat:{hl:[[['client'],'Quem acessa o sistema? Não vejo o cliente no quadro.'],[['ws'],'Como o cliente mantém uma conexão aberta para receber mensagens na hora?'],[['nosql','sql'],'Onde o histórico das conversas fica guardado?']],
 dp:[[['pubsub','queue'],'Como uma mensagem chega a quem está conectado em outro servidor?'],[['cache'],'Onde você guarda em qual servidor cada pessoa está conectada?']]},
rate:{hl:[[['client'],'Quem faz as requisições? Não vejo o cliente no quadro.'],[['gw','lb'],'Em que ponto o limite é aplicado?'],[['cache'],'Onde ficam os contadores compartilhados entre os gateways?']],
 dp:[[['sql','nosql'],'Onde ficam as regras de limite?'],[['pubsub','queue'],'Como uma regra nova chega a todos os gateways sem deploy?']]},
ride:{hl:[[['client'],'Quem usa o app? Não vejo o cliente no quadro.'],[['lb','gw'],'Por onde as requisições entram?'],[['svc'],'Quem faz o pareamento?'],[['sql','nosql'],'Onde fica o estado de cada corrida?']],
 dp:[[['ws'],'Como você avisa o motorista na hora em que aparece uma corrida?'],[['cache','search'],'Como você acha motoristas próximos em poucos milissegundos?'],[['queue','pubsub'],'Para onde vão 1,25 milhão de atualizações de localização por segundo?']]},
video:{hl:[[['client'],'Quem envia e assiste? Não vejo o cliente no quadro.'],[['svc'],'Quem recebe o upload e serve os metadados?'],[['obj'],'Onde ficam os arquivos de vídeo?'],[['sql','nosql'],'Onde ficam título, dono e status de cada vídeo?']],
 dp:[[['queue'],'Como o processamento começa depois do upload?'],[['worker'],'Quem transcodifica os vídeos?'],[['cdn'],'Como o vídeo chega rápido para milhões de pessoas?']]},
type:{hl:[[['client'],'Quem digita? Não vejo o cliente no quadro.'],[['lb','gw'],'Por onde as requisições entram?'],[['svc'],'Quem responde as sugestões?'],[['cache','nosql','search'],'Onde ficam os prefixos e as sugestões prontas?']],
 dp:[[['worker','cron'],'Quem recalcula as sugestões a partir das buscas?'],[['queue'],'Como os logs de busca chegam ao processamento?'],[['cdn'],'Como você alivia os prefixos curtos, que todo mundo digita?']]},
crawl:{hl:[[['queue'],'Onde ficam as URLs que ainda vão ser visitadas?'],[['worker'],'Quem baixa as páginas?'],[['obj'],'Onde as páginas baixadas ficam guardadas?']],
 dp:[[['cache'],'Como você evita resolver DNS e baixar robots.txt toda hora?'],[['nosql','sql'],'Como você sabe quais URLs já viu?'],[['cron'],'Quando uma página é visitada de novo?']]}
};
const XT=k=>document.querySelector(`#expl textarea[data-k="${k}"]`),allEx=()=>PH.map(x=>[x.n,XT(x.k).value.trim()]).filter(a=>a[1]).map(a=>`[${a[0]}]\n${a[1]}`).join('\n\n');
let PH=[{k:'req',n:'Requisitos',f:.1},{k:'est',n:'Estimativas',f:.1},{k:'api',n:'APIs e dados',f:.1},{k:'hl',n:'Arquitetura',f:.3},{k:'dp',n:'Aprofundamento',f:.4}];
let EXQ={req:'funcionais, não funcionais e fora do escopo',est:'requisições por segundo e armazenamento',api:'rotas e modelo de dados',hl:'por que esse desenho',dp:'o que você mudaria e os trade-offs'};
let INTRO={
req:p=>['Antes de desenhar, me conta: quais requisitos você vai considerar?','Escreve nas explicações o que é funcional, o que não é, e o que fica de fora.'],
est:p=>['Agora quero uma noção de escala.',`Considera isto: ${p.sc.join('; ')}.`,'Quantas requisições por segundo e quanto armazenamento isso dá?'],
api:p=>['Quais APIs o sistema expõe?','E como fica o modelo de dados? Qual é a chave principal?'],
hl:p=>['Agora desenha a arquitetura de alto nível no quadro.',p.id==='crawl'?'Começa simples: de onde vêm as URLs até onde as páginas ficam.':'Começa simples: do cliente até onde os dados ficam.'],
dp:p=>['Boa base. Vamos aprofundar.',`Lembra dos requisitos: ${p.nfr.slice(0,2).join('; ')}.`,'O que você mudaria ou adicionaria no desenho?']
};
let OKS=['Faz sentido.','Gostei, isso cobre bem.','Boa. É isso que eu queria ver.','Certo, ficou claro.'];
let NUDGES=['Como está indo? Me avisa quando terminar.','Sem pressa, mas fica de olho no tempo.','Pode me chamar quando quiser seguir.'];
let GEN={
est:{q:'Como você chegou nos números de carga?',o:['Usuários ativos vezes ações por dia, dividido por 86.400 para o QPS médio, com um fator de pico; tamanho dos dados vezes retenção para o armazenamento','Pergunto ao time de infraestrutura e sigo sem estimar','Assumo 1 milhão de QPS em qualquer caso, por segurança','Estimo só o armazenamento, porque QPS não muda o desenho']},
part:{q:'Como você escolhe a chave de partição do banco principal?',o:['Pelo padrão de acesso mais comum, com distribuição uniforme para evitar partições quentes','Pela data de criação, para manter tudo em ordem','Sempre pelo ID auto-incremento','Não particiono, um servidor grande basta']},
fail:{q:'O componente de dados principal do seu desenho caiu agora. Qual é a resposta mais sólida?',o:['Réplicas com failover automático, degradar funções não críticas e reprocessar o que ficou na fila','Reiniciar o servidor manualmente e esperar voltar','Mostrar erro 500 até o plantão resolver','Isso não acontece com bancos gerenciados']},
grow:{q:'Se o tráfego crescer 10 vezes, o que você faz primeiro?',o:['Meço para achar o gargalo, escalo horizontalmente os serviços sem estado e particiono ou adiciono réplicas e cache nos dados','Troco todos os servidores por máquinas 10 vezes maiores','Reescrevo o sistema em outra linguagem','Limito o cadastro de novos usuários']}
};
let CB={
url:[{q:'Uma campanha vai mandar 10 vezes o tráfego normal para um único link em uma hora. Como você protege o redirect?',o:['Cache do link quente perto do usuário (CDN ou cache local) com read-through, sem ir ao banco em cada acesso','Aumentar a máquina do banco principal','Bloquear o link até a campanha acabar','Gerar um código novo a cada acesso']},{q:'O jurídico quer bloquear links maliciosos sem estourar os 50 ms do redirect. Onde entra a checagem?',o:['Na criação do link e num job assíncrono que reavalia e marca o link, e o redirect só consulta essa marca','Chamar um serviço externo de reputação em todo redirect','Checar uma vez por ano','Deixar a checagem para o navegador']}],
feed:[{q:'Uma celebridade com 100 milhões de seguidores postou. O que acontece no seu fan-out?',o:['Modelo híbrido: sem fan-out na escrita para contas grandes, e os posts delas entram na leitura','Escrevo o post em 100 milhões de timelines de forma síncrona','Bloqueio posts de contas grandes','Envio o post por e-mail aos seguidores']},{q:'O feed vai ser ordenado por relevância, não por data. O que muda?',o:['Busco os candidatos como hoje e adiciono uma etapa de ranking separada, com cache do resultado','Ordeno tudo no banco com ORDER BY relevancia','Nada, a ordem por data já serve','Removo a paginação']}],
chat:[{q:'A pessoa usa o celular e o notebook ao mesmo tempo. Como as sessões ficam em sincronia?',o:['Sessão registrada por dispositivo, entrega para todos e um cursor de sequência por conversa em cada dispositivo','Só o último dispositivo conectado recebe mensagens','O notebook copia as mensagens do celular','Cada dispositivo vira uma conta diferente']},{q:'Um gateway com 500 mil conexões caiu. O que acontece?',o:['Os clientes reconectam com backoff em outros gateways, o registro de sessão é atualizado e o que não teve ack é reenviado','As mensagens em trânsito se perdem e tudo bem','Os usuários precisam reinstalar o app','Outro gateway assume as conexões abertas sem reconexão']}],
rate:[{q:'O Redis central ficou lento, com 50 ms de latência. O que o limiter faz?',o:['Usa contadores locais com sincronização periódica e, se o Redis falhar, aplica a política de fail-open ou fail-closed já decidida','Espera o Redis em toda requisição','Bloqueia todo o tráfego','Desliga o rate limiting para sempre']},{q:'Um cliente usa várias regiões e foi bloqueado. Como tratar limites globais?',o:['Cota por região que soma o limite global, com rebalanceamento periódico entre regiões','Um único Redis global síncrono para todas as regiões','Ignorar regiões e limitar só por IP','Dobrar o limite em cada região']}],
ride:[{q:'Véspera de Ano Novo: os pedidos multiplicaram por 5 numa cidade. Onde o desenho sofre?',o:['No matching e no índice geoespacial daquela partição: divido em células menores, escalo o serviço e uso preço dinâmico','No banco de pagamentos das outras cidades','Na CDN de imagens','Em lugar nenhum, o sistema é elástico por natureza']},{q:'Dois pedidos no mesmo segundo pegaram o mesmo motorista. Como garantir só um?',o:['Lock ou lease atômico no motorista com expiração, e a oferta só vale para quem conseguir o lock','Deixar os dois e o motorista escolhe','Ordenar pelo relógio do celular do passageiro','Verificar depois e cancelar uma das corridas']}],
video:[{q:'Um vídeo viralizou e a CDN não tinha os segmentos, então tudo bate na origem. E agora?',o:['Juntar requisições iguais (request coalescing) e uma camada de cache na frente da origem, para cada segmento sair uma vez','Aumentar o banco de metadados','Tirar o vídeo do ar','Servir o arquivo original sem transcodificar']},{q:'Um upload de 20 GB caiu aos 90%. Como continuar?',o:['Upload em partes com URL pré-assinada e registro das partes recebidas para retomar da última','Recomeçar do zero','Pedir para a pessoa comprimir o arquivo','Enviar por e-mail']}],
type:[{q:'Um termo novo explodiu e as sugestões levam horas para mudar. Como reduzir?',o:['Camada de tendências quase em tempo real, com janela recente de eventos, mesclada ao índice offline','Reconstruir a trie inteira a cada minuto','Desligar o cache','Mostrar só as buscas da própria pessoa']},{q:'As sugestões precisam ser personalizadas. O que muda?',o:['Mantenho o top-k global e reordeno na leitura com sinais do usuário guardados num store por usuário','Uma trie inteira por usuário','Mandar para o cliente o histórico de buscas de todo mundo','Nada, personalização não cabe em autocomplete']}],
crawl:[{q:'Um site gera URLs infinitas com parâmetros de calendário. Como não ficar preso?',o:['Limite de profundidade e de páginas por host, normalização de URL e detecção de padrões repetidos','Rastrear tudo, uma hora termina','Ignorar o site inteiro sem avaliar','Aumentar o número de fetchers']},{q:'Um host pequeno caiu por causa do crawler. Onde fica a polidez?',o:['Fila por host no frontier, com intervalo mínimo entre requisições e respeito ao crawl-delay','No parser de HTML','No armazenamento das páginas','Polidez não é responsabilidade do crawler']}]};
let IVA={
cache:{q:'Você colocou um cache. Como invalida quando o dado muda?',o:['TTL junto com invalidação ou atualização na escrita (cache-aside), aceitando um pouco de dado velho','Nunca invalida, o cache vira a fonte da verdade','Limpa o cache inteiro a cada escrita','Desliga o cache no horário de pico']},
nosql:{q:'Como você evita uma partição quente nesse banco NoSQL?',o:['Chave com alta cardinalidade e acesso bem distribuído, com sufixo aleatório ou cache para chaves muito acessadas','Usando a data do dia como chave','Colocando tudo numa partição só','Aumentando o TTL']},
sql:{q:'Por que um banco relacional aqui?',o:['Preciso de transações e consultas com joins, e o volume cabe com réplicas de leitura e particionamento','Porque SQL é sempre mais rápido','Porque NoSQL não guarda dados de verdade','Porque é o que eu conheço']},
queue:{q:'Se o consumidor da fila falhar no meio, o que acontece com a mensagem?',o:['Entrega pelo menos uma vez: ela volta depois do timeout, então o consumidor precisa ser idempotente','Ela some, filas não reentregam','O produtor fica bloqueado até o consumidor voltar','A fila garante exatamente uma vez sem nenhum cuidado']},
ws:{q:'Como você sabe em qual servidor WebSocket a pessoa está conectada?',o:['Registro de sessão (usuário para gateway) num store rápido, atualizado na conexão e por heartbeat','Mando cada mensagem para todos os servidores','Pelo IP do usuário','O cliente informa em cada mensagem']},
lb:{q:'Os serviços atrás do load balancer guardam estado?',o:['Não: ficam sem estado, com a sessão em cache ou em token, para escalar e trocar instâncias livremente','Sim, cada servidor guarda a sessão em memória sem réplica','Depende do dia','Sim, e o load balancer copia a memória entre eles']},
cdn:{q:'O que vai para a CDN e como você invalida?',o:['Conteúdo estático ou imutável, com nomes versionados e TTL, e purge só quando necessário','Tudo, inclusive as respostas de escrita','Só o HTML da página inicial','Nada é invalidado, a CDN descobre sozinha']},
pubsub:{q:'E se um assinante estiver fora do ar quando o evento for publicado?',o:['Assinatura durável ou stream com offset, para ele consumir quando voltar','O evento se perde e não importa','O publicador espera todos os assinantes','Republico tudo a cada minuto']},
obj:{q:'Como o cliente envia arquivos ao object storage?',o:['Direto ao storage com URL pré-assinada, sem o arquivo passar pelos meus servidores','Pelo serviço de API, segurando o arquivo em memória','Pelo banco SQL como BLOB','Por WebSocket']},
search:{q:'Como o índice de busca fica em sincronia com o banco?',o:['Captura de mudanças ou eventos atualizam o índice de forma assíncrona, aceitando segundos de atraso','Transação distribuída entre índice e banco em toda escrita','Reindexo tudo uma vez por dia, sem exceção','O índice consulta o banco a cada busca']},
worker:{q:'E se dois workers pegarem a mesma tarefa?',o:['Tarefas idempotentes com chave de deduplicação ou lease, então repetir não causa efeito duplicado','Isso nunca acontece','Uso um único worker para evitar','O segundo worker apaga o resultado do primeiro']},
cron:{q:'Se o scheduler rodar duas vezes ou perder uma execução, o que acontece?',o:['Eleição de líder ou lock distribuído, jobs idempotentes e recuperação das execuções perdidas','Nada, scheduler não falha','Rodo o job em todas as máquinas','Agendo manualmente quando perceber']},
gw:{q:'O que o gateway faz além de rotear?',o:['Autenticação, rate limiting, terminação TLS e observabilidade centralizadas','Guarda os dados dos usuários','Executa a lógica de negócio','Nada, é só um proxy']},
as:{q:'Você marcou uma ligação como assíncrona. O que o usuário vê?',o:['Recebe confirmação na hora e o resultado chega depois, porque o trabalho lento saiu do caminho crítico','Tudo fica consistente na hora','O usuário espera o processamento terminar','Não muda nada para o usuário']}};
let DIMS=['Requisitos e escopo','Estimativas de capacidade','Arquitetura de alto nível','APIs e modelo de dados','Escalabilidade e gargalos','Confiabilidade e falhas','Trade-offs e comunicação'];
const EN={
T:{client:'Client',svc:'Service',sql:'SQL database',nosql:'NoSQL database',search:'Search index',queue:'Queue / stream',note:'Note'},
P:[
{id:'url',t:'URL shortener',tag:'Classic warm-up at big tech interviews',ctx:'Design a service like bit.ly: it takes a long URL, returns a short code and redirects anyone who opens the short link.',
fr:['Create a short link from a long URL','Redirect code → original URL','Optional custom alias','Configurable expiration','Click count per link'],
nfr:['Redirect with p99 < 50 ms','99.99% availability on redirect','Non-sequential codes (hard to guess)','Reads dominate writes'],
sc:['100 M new links per month','Read:write = 100:1','5-year retention'],
ex:['Estimates: ~40 writes/s, ~4k reads/s, ~6 B links ≈ 3 TB','ID generation: base62 of a counter with ranges per server, or hash + collision check','KV storage partitioned by code','Cache for hot links (Redis) with read-through','301 vs 302 and the impact on click counting','Async analytics through a queue, off the redirect path','Handling duplicate aliases and expiration (TTL / cleanup)']},
{id:'feed',t:'News feed',tag:'Common at social network interviews',ctx:'Design the home timeline of a social network: users publish posts and see posts from people they follow, in order.',
fr:['Publish a post with text and photo','Follow / unfollow','See a paginated home timeline','Likes and counters'],
nfr:['Timeline loads in < 200 ms','Eventual consistency is fine (seconds)','Accounts with 100 M followers','High availability on reads'],
sc:['500 M daily active users','~100 M posts per day','Each user opens the feed ~10x per day'],
ex:['Fan-out on write vs on read and the hybrid model for celebrities','Per-user timeline cache (ID lists in Redis)','Separate social graph service','Media in object storage served by a CDN','Queue for async fan-out','Cursor pagination, not offset','Ranking as a separate step, approximate counters']},
{id:'chat',t:'Real-time chat',tag:'Frequent question about persistent connections',ctx:'Design a messenger like WhatsApp: 1:1 and group chats, real-time delivery and read receipts.',
fr:['1:1 messages and groups of up to 500 people','Sent / delivered / read status','Online presence and "last seen"','History synced across devices','Delivery to users who were offline'],
nfr:['End-to-end latency < 200 ms','Ordering guaranteed per conversation','No lost messages','Global scale'],
sc:['2 B users, 500 M connected at once','100 B messages per day','Average message of 100 bytes'],
ex:['WebSocket gateways with persistent connections and a session registry (user → gateway)','Routing between gateways via pub/sub or service discovery','Wide-column database partitioned by conversation, ordered by sequence','Per-conversation sequence IDs, acks and idempotent retry','Push notifications for offline users','Group fan-out and a presence service with heartbeat','Estimate of connections per server and daily storage']},
{id:'rate',t:'Distributed rate limiter',tag:'Infrastructure and consistency question',ctx:'Design a rate limiter that protects a company\'s APIs, enforced across a fleet of gateways.',
fr:['Limit by user, IP and API key','Configurable rules per endpoint','Return 429 with remaining-limit headers','Rule changes without a deploy'],
nfr:['Overhead < 5 ms per request','Works across 100+ gateway instances','Failure decision: fail-open or fail-closed','"Good enough" accuracy'],
sc:['1 M requests per second','10 M active keys'],
ex:['Algorithm choice: token bucket, sliding window log or counter','Centralized counters in Redis with an atomic operation (Lua / INCR+EXPIRE)','Race conditions between gateways and how to avoid them','Key sharding and hot keys','Local cache with batched sync to cut latency','Storing and propagating the rules','Behavior when Redis goes down']},
{id:'ride',t:'Ride matching',tag:'Geospatial data question',ctx:'Design the core of a ride-hailing app: drivers send their location and riders request rides that get matched with a nearby driver.',
fr:['Driver sends location every 4 s','Rider requests a ride and sees an estimate','Match with a nearby available driver','Live ride tracking','Ride states through payment'],
nfr:['Matching in a few seconds','A driver never gets two rides','Very high location write rate','Strong consistency on ride state'],
sc:['5 M drivers online at peak','~1.25 M location updates per second','~1 M ride requests per hour at peak'],
ex:['In-memory geospatial index (geohash, H3 or quadtree)','Separate location service, optimized for writes','Matching with offers and a lock/lease to avoid double assignment','Persistent connection to push to driver and rider','Ride state machine in a transactional database','Location stream for ETA, surge pricing and analytics','Partitioning by region/city']},
{id:'video',t:'Video platform',tag:'Media, queues and CDN question',ctx:'Design a platform like YouTube: video uploads, processing and playback for millions of people.',
fr:['Upload large videos','Transcoding into several resolutions','Adaptive bitrate playback','Metadata, search and view counts'],
nfr:['Playback starts in < 2 s','Resumable upload','High durability of originals','Controlled bandwidth cost'],
sc:['500 hours of video uploaded per minute','1 B views per day'],
ex:['Direct upload to object storage with a presigned URL and chunks','Processing queue and parallel transcoding workers (segments)','HLS/DASH with short segments and manifests','CDN for segments, with object storage as origin','Metadata database separate from media storage','View counts aggregated in batches, approximate','Storage and bandwidth estimate']},
{id:'type',t:'Search autocomplete',tag:'Latency and precomputation question',ctx:'Design the suggestions that show up while someone types in the search box.',
fr:['Top 10 suggestions for the typed prefix','Ordered by popularity','Update with recent trends','Filter inappropriate terms'],
nfr:['p99 < 100 ms','High availability','Suggestions update within hours, not seconds'],
sc:['10 B searches per day','Each search triggers ~6 suggestion requests'],
ex:['Trie with precomputed top-k per node, or a prefix → top-k map','Offline pipeline: logs → aggregation → index build','Sharding by prefix and read replicas','Browser and CDN cache for short prefixes','Client-side debounce','Trends layer with a recent window','QPS estimate: ~700k/s']},
{id:'crawl',t:'Web crawler',tag:'Distributed processing question',ctx:'Design a crawler that downloads web pages to feed a search engine.',
fr:['Crawl starting from seed URLs','Respect robots.txt','Extract links and content','Avoid duplicate pages','Recrawl pages that change'],
nfr:['Politeness: never overload any host','Horizontal scale','Robust to traps and bad pages'],
sc:['1 B pages per month','Average page of 500 KB'],
ex:['URL frontier with per-host queues and priority','DNS and robots.txt cache','Distributed fetchers and separate parsers','URL dedup (Bloom filter) and content dedup (simhash)','Pages stored in object storage','Trap detection (depth, infinite parameters)','Estimate: ~400 pages/s, ~500 TB per month']}
],
CHK:{
url:{hl:[[['client'],"Who uses the system? I don't see the client on the board."],[['lb','gw'],'Where do requests come in and get distributed?'],[['svc'],'Where does the shorten and redirect logic run?'],[['nosql','sql'],'Where are the links stored?']],
 dp:[[['cache'],'With 100 reads for every write, how does the redirect stay fast for very popular links?'],[['queue','pubsub'],'How does click counting get off the redirect path?']]},
feed:{hl:[[['client'],"Who uses the system? I don't see the client on the board."],[['lb','gw'],'Where do requests come in?'],[['svc'],'Who handles publishing and building the timeline?'],[['nosql','sql'],'Where do posts and the follow graph live?']],
 dp:[[['cache'],'How does the timeline open in under 200 ms?'],[['queue','pubsub'],'How does a post reach followers without blocking the publish?'],[['obj','cdn'],'Where do the post photos live?']]},
chat:{hl:[[['client'],"Who uses the system? I don't see the client on the board."],[['ws'],'How does the client keep an open connection to get messages instantly?'],[['nosql','sql'],'Where is the chat history stored?']],
 dp:[[['pubsub','queue'],'How does a message reach someone connected to another server?'],[['cache'],'Where do you keep which server each person is connected to?']]},
rate:{hl:[[['client'],"Who makes the requests? I don't see the client on the board."],[['gw','lb'],'At what point is the limit enforced?'],[['cache'],'Where do the counters shared across gateways live?']],
 dp:[[['sql','nosql'],'Where are the limit rules stored?'],[['pubsub','queue'],'How does a new rule reach every gateway without a deploy?']]},
ride:{hl:[[['client'],"Who uses the app? I don't see the client on the board."],[['lb','gw'],'Where do requests come in?'],[['svc'],'Who does the matching?'],[['sql','nosql'],'Where is the state of each ride kept?']],
 dp:[[['ws'],'How do you notify the driver the moment a ride shows up?'],[['cache','search'],'How do you find nearby drivers in a few milliseconds?'],[['queue','pubsub'],'Where do 1.25 million location updates per second go?']]},
video:{hl:[[['client'],"Who uploads and watches? I don't see the client on the board."],[['svc'],'Who receives the upload and serves the metadata?'],[['obj'],'Where do the video files live?'],[['sql','nosql'],'Where do the title, owner and status of each video live?']],
 dp:[[['queue'],'How does processing start after the upload?'],[['worker'],'Who transcodes the videos?'],[['cdn'],'How does the video reach millions of people quickly?']]},
type:{hl:[[['client'],"Who types? I don't see the client on the board."],[['lb','gw'],'Where do requests come in?'],[['svc'],'Who serves the suggestions?'],[['cache','nosql','search'],'Where do the prefixes and ready suggestions live?']],
 dp:[[['worker','cron'],'Who recomputes the suggestions from the searches?'],[['queue'],'How do the search logs reach the processing?'],[['cdn'],'How do you take load off the short prefixes everyone types?']]},
crawl:{hl:[[['queue'],'Where do the URLs still to be visited live?'],[['worker'],'Who downloads the pages?'],[['obj'],'Where are the downloaded pages stored?']],
 dp:[[['cache'],'How do you avoid resolving DNS and fetching robots.txt all the time?'],[['nosql','sql'],'How do you know which URLs you have already seen?'],[['cron'],'When does a page get visited again?']]}
},
PH:[{k:'req',n:'Requirements',f:.1},{k:'est',n:'Estimates',f:.1},{k:'api',n:'APIs and data',f:.1},{k:'hl',n:'Architecture',f:.3},{k:'dp',n:'Deep dive',f:.4}],
EXQ:{req:'functional, non-functional and out of scope',est:'requests per second and storage',api:'routes and data model',hl:'why this design',dp:'what you would change and the trade-offs'},
INTRO:{
req:p=>['Before drawing, tell me: which requirements will you consider?','Write in the explanations what is functional, what is not, and what is out of scope.'],
est:p=>['Now I want a sense of scale.',`Consider this: ${p.sc.join('; ')}.`,'How many requests per second and how much storage does that come to?'],
api:p=>['Which APIs does the system expose?',"And what does the data model look like? What's the main key?"],
hl:p=>['Now draw the high-level architecture on the board.',p.id==='crawl'?'Start simple: from where the URLs come from to where the pages are stored.':'Start simple: from the client to where the data lives.'],
dp:p=>["Solid base. Let's go deeper.",`Remember the requirements: ${p.nfr.slice(0,2).join('; ')}.`,'What would you change or add to the design?']
},
OKS:['Makes sense.','Nice, that covers it well.',"Good. That's what I wanted to see.",'Right, that was clear.'],
NUDGES:["How's it going? Let me know when you're done.",'No rush, but keep an eye on the time.','Call me whenever you want to move on.'],
GEN:{
est:{q:'How did you arrive at the load numbers?',o:['Active users times actions per day, divided by 86,400 for average QPS, with a peak factor; data size times retention for storage','I ask the infrastructure team and move on without estimating','I assume 1 million QPS in every case, to be safe','I only estimate storage, because QPS doesn\'t change the design']},
part:{q:'How do you choose the partition key for the main database?',o:['By the most common access pattern, with even distribution to avoid hot partitions','By creation date, to keep everything in order','Always by the auto-increment ID','I don\'t partition, one big server is enough']},
fail:{q:'The main data component in your design just went down. What is the strongest answer?',o:['Replicas with automatic failover, degrade non-critical features and reprocess what stayed in the queue','Restart the server manually and wait for it to come back','Show a 500 error until on-call fixes it','That doesn\'t happen with managed databases']},
grow:{q:'If traffic grows 10x, what do you do first?',o:['Measure to find the bottleneck, scale stateless services horizontally and partition or add replicas and cache for the data','Replace every server with machines 10 times bigger','Rewrite the system in another language','Cap new user sign-ups']}
},
CB:{
url:[{q:'A campaign will send 10 times the normal traffic to a single link within an hour. How do you protect the redirect?',o:['Cache the hot link close to the user (CDN or local cache) with read-through, without hitting the database on every access','Upgrade the main database machine','Block the link until the campaign ends','Generate a new code on every access']},{q:'Legal wants to block malicious links without breaking the 50 ms redirect. Where does the check go?',o:['At link creation and in an async job that re-evaluates and flags the link, and the redirect only reads that flag','Call an external reputation service on every redirect','Check once a year','Leave the check to the browser']}],
feed:[{q:'A celebrity with 100 million followers just posted. What happens in your fan-out?',o:['Hybrid model: no fan-out on write for big accounts, and their posts are merged at read time','I write the post into 100 million timelines synchronously','I block posts from big accounts','I email the post to the followers']},{q:'The feed will be ordered by relevance, not by date. What changes?',o:['I fetch candidates as today and add a separate ranking step, caching the result','I sort everything in the database with ORDER BY relevance','Nothing, date order is good enough','I remove pagination']}],
chat:[{q:'The person uses their phone and laptop at the same time. How do sessions stay in sync?',o:['A session registered per device, delivery to all of them and a sequence cursor per conversation on each device','Only the last connected device gets messages','The laptop copies messages from the phone','Each device becomes a separate account']},{q:'A gateway with 500k connections went down. What happens?',o:['Clients reconnect with backoff to other gateways, the session registry is updated and anything not acked is resent','In-flight messages are lost and that\'s fine','Users have to reinstall the app','Another gateway takes over the open connections without reconnecting']}],
rate:[{q:'The central Redis got slow, with 50 ms latency. What does the limiter do?',o:['Uses local counters with periodic sync and, if Redis fails, applies the fail-open or fail-closed policy already decided','Waits for Redis on every request','Blocks all traffic','Turns rate limiting off for good']},{q:'A customer uses several regions and got blocked. How do you handle global limits?',o:['A quota per region that adds up to the global limit, with periodic rebalancing between regions','A single synchronous global Redis for all regions','Ignore regions and limit only by IP','Double the limit in each region']}],
ride:[{q:'New Year\'s Eve: requests went up 5x in one city. Where does the design struggle?',o:['In matching and in that partition\'s geospatial index: I split into smaller cells, scale the service and use surge pricing','In the payments database of the other cities','In the image CDN','Nowhere, the system is elastic by nature']},{q:'Two requests in the same second got the same driver. How do you guarantee only one?',o:['An atomic lock or lease on the driver with expiration, and the offer only counts for whoever gets the lock','Keep both and let the driver choose','Order by the rider\'s phone clock','Check later and cancel one of the rides']}],
video:[{q:'A video went viral and the CDN didn\'t have the segments, so everything hits the origin. Now what?',o:['Collapse identical requests (request coalescing) and add a cache layer in front of the origin, so each segment is fetched once','Scale up the metadata database','Take the video down','Serve the original file without transcoding']},{q:'A 20 GB upload failed at 90%. How do you resume?',o:['Multipart upload with a presigned URL and a record of received parts to resume from the last one','Start over from scratch','Ask the person to compress the file','Send it by email']}],
type:[{q:'A new term blew up and suggestions take hours to change. How do you cut that?',o:['A near-real-time trends layer, with a recent window of events, merged into the offline index','Rebuild the whole trie every minute','Turn off the cache','Show only the person\'s own searches']},{q:'Suggestions need to be personalized. What changes?',o:['I keep the global top-k and reorder at read time with user signals stored in a per-user store','A whole trie per user','Send everyone\'s search history to the client','Nothing, personalization doesn\'t fit autocomplete']}],
crawl:[{q:'A site generates infinite URLs with calendar parameters. How do you avoid getting stuck?',o:['Depth and pages-per-host limits, URL normalization and detection of repeated patterns','Crawl everything, it ends eventually','Ignore the whole site without evaluating','Add more fetchers']},{q:'A small host went down because of the crawler. Where does politeness live?',o:['A per-host queue in the frontier, with a minimum interval between requests and respect for crawl-delay','In the HTML parser','In page storage','Politeness isn\'t the crawler\'s job']}]},
IVA:{
cache:{q:'You added a cache. How do you invalidate it when the data changes?',o:['TTL plus invalidation or update on write (cache-aside), accepting a little stale data','Never invalidate, the cache becomes the source of truth','Clear the whole cache on every write','Turn the cache off at peak hours']},
nosql:{q:'How do you avoid a hot partition in this NoSQL database?',o:['A high-cardinality key with well-spread access, with a random suffix or a cache for very popular keys','Using today\'s date as the key','Putting everything in a single partition','Raising the TTL']},
sql:{q:'Why a relational database here?',o:['I need transactions and queries with joins, and the volume fits with read replicas and partitioning','Because SQL is always faster','Because NoSQL doesn\'t really store data','Because it\'s what I know']},
queue:{q:'If the queue consumer fails halfway, what happens to the message?',o:['At-least-once delivery: it comes back after the timeout, so the consumer must be idempotent','It disappears, queues don\'t redeliver','The producer blocks until the consumer is back','The queue guarantees exactly-once with no extra care']},
ws:{q:'How do you know which WebSocket server a person is connected to?',o:['A session registry (user to gateway) in a fast store, updated on connect and by heartbeat','I send every message to all servers','By the user\'s IP','The client says so in every message']},
lb:{q:'Do the services behind the load balancer keep state?',o:['No: they stay stateless, with the session in a cache or a token, so instances can scale and be swapped freely','Yes, each server keeps the session in memory with no replica','It depends on the day','Yes, and the load balancer copies memory between them']},
cdn:{q:'What goes on the CDN and how do you invalidate it?',o:['Static or immutable content, with versioned names and TTL, and purge only when needed','Everything, including write responses','Only the home page HTML','Nothing is invalidated, the CDN figures it out']},
pubsub:{q:'What if a subscriber is down when the event is published?',o:['A durable subscription or a stream with offsets, so it consumes when it comes back','The event is lost and it doesn\'t matter','The publisher waits for every subscriber','I republish everything every minute']},
obj:{q:'How does the client send files to object storage?',o:['Straight to storage with a presigned URL, without the file going through my servers','Through the API service, holding the file in memory','Through the SQL database as a BLOB','Over WebSocket']},
search:{q:'How does the search index stay in sync with the database?',o:['Change data capture or events update the index asynchronously, accepting seconds of delay','A distributed transaction between index and database on every write','I reindex everything once a day, no exceptions','The index queries the database on every search']},
worker:{q:'What if two workers pick up the same task?',o:['Idempotent tasks with a dedup key or a lease, so repeating causes no duplicate effect','That never happens','I use a single worker to avoid it','The second worker deletes the first one\'s result']},
cron:{q:'If the scheduler runs twice or misses a run, what happens?',o:['Leader election or a distributed lock, idempotent jobs and recovery of missed runs','Nothing, schedulers don\'t fail','I run the job on every machine','I schedule it by hand when I notice']},
gw:{q:'What does the gateway do besides routing?',o:['Centralized authentication, rate limiting, TLS termination and observability','Stores user data','Runs the business logic','Nothing, it\'s just a proxy']},
as:{q:'You marked a link as async. What does the user see?',o:['They get a confirmation right away and the result arrives later, because the slow work left the critical path','Everything is consistent right away','The user waits for processing to finish','Nothing changes for the user']}},
DIMS:['Requirements and scope','Capacity estimates','High-level architecture','APIs and data model','Scalability and bottlenecks','Reliability and failures','Trade-offs and communication'],
ST:{'XP total':'Total XP','Dias seguidos':'Day streak','Melhor nota':'Best score','Ver avaliação':'See review','Nova entrevista':'New interview','Encerrar':'End','Enunciado':'Brief','Explicações e avaliação':'Explanations and review','Explicações':'Explanations','Quadro do diagrama':'Diagram board','Componentes':'Components','Diagrama da solução':'Solution diagram','Editar':'Edit','Ligar a outro card':'Link to another card','Ligar':'Link','Duplicar':'Duplicate','Excluir':'Delete','Desfazer':'Undo','Aumentar zoom':'Zoom in','Diminuir zoom':'Zoom out','Ver o diagrama inteiro':'Fit the whole diagram','Ver tudo':'Fit all','Entrevistador':'Interviewer','Rever a conversa':'Review the conversation','Conversa':'Conversation','Recolher':'Collapse','Pronto':'Done','Fechar':'Close','Avaliação':'Review','Copiar para o chat':'Copy to chat','Nome':'Name','Detalhes':'Details','Assíncrono':'Async','Inverter direção':'Flip direction','Salvar':'Save','Cancelar':'Cancel','Encerrar a entrevista?':'End the interview?','Continuar':'Continue','Sair':'Leave','Encerrar e avaliar':'End and review'}
};

let LANG='pt',LANG_SET=false;const tr=(p,e)=>LANG==='en'?e:p;
const FLAG={br:'<svg viewBox="0 0 70 49" aria-hidden="true"><rect width="70" height="49" fill="#009c3b"/><path d="M35 5L65 24.5 35 44 5 24.5z" fill="#ffdf00"/><circle cx="35" cy="24.5" r="11" fill="#002776"/><path d="M24.3 22.6c7.6-1.2 15.2 1 21.1 6l.7-1.9c-6.2-5-14.2-7-22-5.8z" fill="#fff"/></svg>',us:'<svg viewBox="0 0 76 40" aria-hidden="true"><rect width="76" height="40" fill="#fff"/><rect y="0.000" width="76" height="3.077" fill="#b22234"/><rect y="6.154" width="76" height="3.077" fill="#b22234"/><rect y="12.308" width="76" height="3.077" fill="#b22234"/><rect y="18.462" width="76" height="3.077" fill="#b22234"/><rect y="24.615" width="76" height="3.077" fill="#b22234"/><rect y="30.769" width="76" height="3.077" fill="#b22234"/><rect y="36.923" width="76" height="3.077" fill="#b22234"/><rect width="30.4" height="21.54" fill="#3c3b6e"/><circle cx="2.6" cy="2.4" r="1" fill="#fff"/><circle cx="7.6" cy="2.4" r="1" fill="#fff"/><circle cx="12.6" cy="2.4" r="1" fill="#fff"/><circle cx="17.6" cy="2.4" r="1" fill="#fff"/><circle cx="22.6" cy="2.4" r="1" fill="#fff"/><circle cx="27.6" cy="2.4" r="1" fill="#fff"/><circle cx="2.6" cy="6.699999999999999" r="1" fill="#fff"/><circle cx="7.6" cy="6.699999999999999" r="1" fill="#fff"/><circle cx="12.6" cy="6.699999999999999" r="1" fill="#fff"/><circle cx="17.6" cy="6.699999999999999" r="1" fill="#fff"/><circle cx="22.6" cy="6.699999999999999" r="1" fill="#fff"/><circle cx="27.6" cy="6.699999999999999" r="1" fill="#fff"/><circle cx="2.6" cy="11.0" r="1" fill="#fff"/><circle cx="7.6" cy="11.0" r="1" fill="#fff"/><circle cx="12.6" cy="11.0" r="1" fill="#fff"/><circle cx="17.6" cy="11.0" r="1" fill="#fff"/><circle cx="22.6" cy="11.0" r="1" fill="#fff"/><circle cx="27.6" cy="11.0" r="1" fill="#fff"/><circle cx="2.6" cy="15.299999999999999" r="1" fill="#fff"/><circle cx="7.6" cy="15.299999999999999" r="1" fill="#fff"/><circle cx="12.6" cy="15.299999999999999" r="1" fill="#fff"/><circle cx="17.6" cy="15.299999999999999" r="1" fill="#fff"/><circle cx="22.6" cy="15.299999999999999" r="1" fill="#fff"/><circle cx="27.6" cy="15.299999999999999" r="1" fill="#fff"/><circle cx="2.6" cy="19.599999999999998" r="1" fill="#fff"/><circle cx="7.6" cy="19.599999999999998" r="1" fill="#fff"/><circle cx="12.6" cy="19.599999999999998" r="1" fill="#fff"/><circle cx="17.6" cy="19.599999999999998" r="1" fill="#fff"/><circle cx="22.6" cy="19.599999999999998" r="1" fill="#fff"/><circle cx="27.6" cy="19.599999999999998" r="1" fill="#fff"/></svg>'};
function applyStatic(){const D=EN.ST,w=document.createTreeWalker(document.body,NodeFilter.SHOW_TEXT);let n;while(n=w.nextNode()){const t=n.nodeValue.trim();if(t&&D[t])n.nodeValue=n.nodeValue.replace(t,D[t])}document.querySelectorAll('[aria-label],[title],[placeholder]').forEach(e=>{for(const a of ['aria-label','title','placeholder']){const v=e.getAttribute(a);if(v&&D[v])e.setAttribute(a,D[v])}})}
function setLang(l){LANG_SET=true;LANG=l;document.documentElement.lang=l==='en'?'en':'pt-BR';if(l!=='en')return;for(const k in EN.T)T[k].n=EN.T[k];({P,CHK,PH,EXQ,INTRO,OKS,NUDGES,GEN,CB,IVA,DIMS}=EN);applyStatic();buildExpl();buildPal();updSnd()}
function aiEN(p,base){return`You are a staff engineer running a live system design interview. Problem: ${p.t}. ${p.ctx}\n\nCandidate's current board:\n${describe()}\n\nAsk the candidate a short, specific question on this topic: ${base.q}\nWhen it makes sense, mention board components by name. Then write 4 short answer options, up to 25 words each: 1 is what a good senior candidate would say and 3 are plausible but weak or wrong. All 4 should be about the same length.\nReply ONLY with valid JSON, in English, in this format: {"fala":"question in 1 or 2 sentences","opcoes":["...","...","...","..."],"certa":0} where certa is the index of the expected option.`}
function promptEN(p){return`You are a staff engineer at a big tech company running a system design interview for a senior role. Evaluate the candidate's solution rigorously and fairly, as in a hiring committee debrief.

PROBLEM: ${p.t}
${p.ctx}
Functional requirements: ${p.fr.join('; ')}
Non-functional: ${p.nfr.join('; ')}
Scale: ${p.sc.join('; ')}
Internal reference of what good candidates usually cover (don't require everything; accept well-justified alternatives): ${p.ex.join('; ')}

CANDIDATE'S SOLUTION (diagram, explanations per stage, stages and answers to questions)
${describe()}

Rules: evaluate only what is written; don't assume what isn't there. Components without a clear purpose, and missing estimates, APIs or data model count against. Consider incomplete stages and the answers to the questions. Be specific, citing diagram components. Each dimension gets a score from 1 to 4 (1 = missing/wrong, 2 = weak, 3 = solid, 4 = excellent).
Reply ONLY with a valid JSON object, in English, with no text outside it, in this format:
{"nivel":"Strong Hire|Hire|Lean Hire|Lean No Hire|No Hire","nota":0,"resumo":"2 short sentences","dimensoes":[${DIMS.map(d=>`{"nome":"${d}","nota":1,"comentario":"..."}`).join(',')}],"pontos_fortes":["..."],"lacunas":[{"gravidade":"high|medium|low","texto":"..."}],"proximo_passo":"what to study or improve first"}`}

const W=176,H=62,$=s=>document.getElementById(s);
const svg=$('svg'),vp=$('vp'),gE=$('gE'),gN=$('gN'),tmp=$('tmp'),cv=$('cv'),dock=$('dock');
const RM=matchMedia('(prefers-reduced-motion: reduce)').matches;
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const trunc=(s,n)=>s.length>n?s.slice(0,n-1)+'…':s;
const uid=()=>Math.random().toString(36).slice(2,9);
const rand=a=>a[Math.floor(Math.random()*a.length)];
const fmt=s=>`${String(Math.floor(s/60)).padStart(2,'0')}:${String(s%60).padStart(2,'0')}`;
const shuf=a=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const sleep=ms=>new Promise(r=>setTimeout(r,RM?Math.min(ms,120):ms));
const STOP={stop:1},TIME={time:1};
const IC={ok:'<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 12.5l4.5 4.5L19 7.5"/></svg>',notes:'<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 20h4L19 9l-4-4L4 16zM14 6l4 4"/></svg>',doc:'<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M7 3h7l4 4v14H7zM14 3v4h4M10 12h5M10 16h5"/></svg>'};
let cur='url',S={nodes:[],edges:[]},hist=[],sel=null,pend=null,drag=null,pan={x:20,y:20},z=1,sampleFn=null,epoch=0,G=null,W8=null,LOG=[],clockT=null;

/* ---------- face ---------- */
const FACE=`<svg class="fsv" viewBox="0 0 100 100" aria-hidden="true"><g class="fbob"><path class="shirt" d="M14 102c2-17 16-26 36-26s34 9 36 26z"/><path class="neck" d="M42 64h16v14q-8 6-16 0z"/><path class="collar" d="M40 75l10 9 10-9 5 3-15 12-15-12z"/><ellipse class="ear" cx="25" cy="48" rx="5" ry="7"/><ellipse class="ear" cx="75" cy="48" rx="5" ry="7"/><ellipse class="skin" cx="50" cy="46" rx="25" ry="27"/><path class="hair" d="M24 46c-4-19 8-31 26-31c19 0 31 12 26 31c-3-7-7-11-13-12c-5 5-16 8-27 7c-6 1-9 3-12 5z"/><path class="brow" d="M33 37q6-3 11 0"/><path class="brow bw2" d="M56 37q6-3 11 0"/><g class="eyes"><g class="eyes-in"><ellipse class="sclera" cx="39" cy="47" rx="7" ry="8"/><ellipse class="sclera" cx="61" cy="47" rx="7" ry="8"/><g class="look"><ellipse class="pupil" cx="40" cy="48" rx="3.6" ry="4.8"/><ellipse class="pupil" cx="62" cy="48" rx="3.6" ry="4.8"/><circle class="shine" cx="41.4" cy="46" r="1.3"/><circle class="shine" cx="63.4" cy="46" r="1.3"/></g></g></g><path class="nose" d="M49 52q3 5 5 1"/><ellipse class="cheek" cx="32" cy="58" rx="5" ry="3"/><ellipse class="cheek" cx="68" cy="58" rx="5" ry="3"/><path class="m m-n" d="M44 62q6 4 12 0"/><path class="m m-h" d="M41 59q9 13 18 0z"/><ellipse class="m m-o" cx="50" cy="63" rx="3.6" ry="4.6"/><path class="m m-t" d="M45 63h9"/><path class="m m-s" d="M44 65q6-5 12 0"/></g></svg>`;
$('face0').innerHTML=FACE;$('dface').innerHTML=FACE;$('face2').innerHTML=FACE;
const mood=(f,m)=>{f.dataset.mood=m};
function react(f,cls){f.classList.remove('nod','shake');void f.offsetWidth;f.classList.add(cls);setTimeout(()=>f.classList.remove(cls),650)}
function flash(f,m,ms=1300){const o=f.dataset.mood;mood(f,m);clearTimeout(f._fl);f._fl=setTimeout(()=>{if(f.dataset.mood===m)mood(f,o==='h'&&m==='h'?'n':o)},ms)}

/* ---------- typing ---------- */
const SP0={face:$('face0'),txt:$('say0'),box:$('bub0'),n:0,skip:false,go:null},SPR={face:$('dface'),txt:$('dtxt'),box:$('dcard'),n:0,skip:false,go:null};
for(const sp of [SP0,SPR])sp.box.addEventListener('click',e=>{if(e.target.closest('button'))return;if(sp.go){sfx.tap();sp.go()}else sp.skip=true});
function tapWait(sp,ep){return new Promise(res=>{sp.box.classList.add('more');sp.go=()=>{sp.go=null;sp.box.classList.remove('more');res()}}).then(()=>{if(ep!==epoch)throw STOP})}
function release(){for(const sp of [SP0,SPR])sp.go&&sp.go()}
function spot(id){const s=$('spot');if(!id){s.hidden=true;s.dataset.id='';return}const r=$(id).getBoundingClientRect(),p=5,W=innerWidth,H=innerHeight,l=Math.max(2,r.left-p),t=Math.max(2,r.top-p),R2=Math.min(W-2,r.right+p),B=Math.min(H-2,r.bottom+p);Object.assign(s.style,{left:l+'px',top:t+'px',width:R2-l+'px',height:B-t+'px'});s.dataset.id=id;s.hidden=false}
addEventListener('resize',()=>{const id=$('spot').dataset.id;if(id)spot(id)});
async function type(sp,text,md='n',ep=epoch){
  const my=++sp.n,{face,txt}=sp;sp.skip=false;mood(face,md);txt.classList.remove('typing');
  txt.innerHTML='<span class="tv"></span><span class="th"></span>';
  const tv=txt.firstChild,th=txt.lastChild;th.textContent=text;
  const t0=performance.now(),cps=55;let i=0,k=0;
  while(i<text.length){
    if(ep!==epoch)throw STOP;
    if(sp.n!==my)return;
    if(sp.skip||RM){i=text.length}
    else{await new Promise(r=>requestAnimationFrame(r));if(sp.n!==my)return;const n=Math.min(text.length,Math.floor((performance.now()-t0)/1000*cps)+1);if(n===i)continue;k+=n-i;i=n;if(k>=3){k=0;face.classList.toggle('open');if(face.classList.contains('open'))sfx.talk()}}
    tv.textContent=text.slice(0,i);th.textContent=text.slice(i);
  }
  if(sp.n===my)face.classList.remove('open');
  if(ep!==epoch)throw STOP;
}
function chk(){if(!G||G.ep!==epoch)throw STOP;if(G.timeUp&&!G.closing)throw TIME}
function renderLog(){
  const L=LOG.slice(),last=L.length&&L[L.length-1].w==='e'?L.pop():null;
  $('dlog').innerHTML=L.map(x=>`<p class="${x.w==='u'?'me':''}">${esc(x.t)}</p>`).join('');
  if(dock.classList.contains('hist'))$('dlog').scrollTop=1e6;
}
function openDock(){dock.classList.remove('min');$('dfaceBtn').classList.remove('unread')}
function minDock(){dock.classList.add('min')}
async function say(text,{md='n',pause=450,quiet=false,tap=!quiet,hi=null}={}){
  if(quiet&&dock.classList.contains('min'))$('dfaceBtn').classList.add('unread');else openDock();
  LOG.push({w:'e',t:text});renderLog();
  if(hi)spot(hi);
  try{
    await type(SPR,text,md,G.ep);
    if(tap&&!(G.timeUp&&!G.closing)){if(dock.classList.contains('min'))$('dfaceBtn').classList.add('unread');await tapWait(SPR,G.ep)}else await sleep(pause);
  }finally{if(hi)spot(null)}
  if(!quiet)chk();
}
function thinking(on){if(on){mood(SPR.face,'t');SPR.n++;$('dtxt').textContent='…';$('dtxt').classList.add('typing')}else $('dtxt').classList.remove('typing')}

/* ---------- progress ---------- */
const LS={m:{},get(k,d){return k in this.m?this.m[k]:d},set(k,v){this.m[k]=v}};
const SND={on:!LS.get('mute',false),c:null};
function ac(){if(!SND.c){const A=window.AudioContext||window.webkitAudioContext;if(!A)return null;SND.c=new A()}if(SND.c.state==='suspended')SND.c.resume();return SND.c}
function tone(f,f2,d,type='sine',v=.12,dl=0){if(!SND.on)return;const c=ac();if(!c)return;const t=c.currentTime+dl,o=c.createOscillator(),g=c.createGain();o.type=type;o.frequency.setValueAtTime(f,t);if(f2)o.frequency.exponentialRampToValueAtTime(f2,t+d);g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(v,t+.008);g.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(g).connect(c.destination);o.start(t);o.stop(t+d+.02)}
const sfx={tap:()=>tone(520,780,.07,'sine',.08),place:()=>{tone(260,420,.09,'triangle',.14);tone(640,900,.08,'sine',.06,.05)},link:()=>tone(420,700,.1,'triangle',.1),ok:()=>{tone(660,0,.14,'sine',.1);tone(880,0,.22,'sine',.1,.09)},bad:()=>tone(300,190,.24,'triangle',.1),talk:()=>tone(170+Math.random()*90,0,.045,'triangle',.045),win:()=>[523,659,784,1047].forEach((f,i)=>tone(f,0,.24,'sine',.09,i*.1))};
const SNI={on:'<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 9h4l5-4v14l-5-4H4zM16 9a4 4 0 0 1 0 6M18.5 6.5a8 8 0 0 1 0 11"/></svg>',off:'<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 9h4l5-4v14l-5-4H4zM17 9.5l5 5M22 9.5l-5 5"/></svg>'};
function updSnd(){document.querySelectorAll('[data-snd]').forEach(b=>{b.innerHTML=SND.on?SNI.on:SNI.off;b.setAttribute('aria-label',SND.on?tr('Silenciar',"Mute"):tr('Ativar som',"Unmute"));b.title=SND.on?tr('Silenciar',"Mute"):tr('Ativar som',"Unmute")})}
document.addEventListener('click',e=>{const b=e.target.closest('[data-snd]');if(!b)return;SND.on=!SND.on;LS.set('mute',!SND.on);updSnd();sfx.tap()});
document.addEventListener('pointerdown',e=>{const b=e.target.closest('button,.tile');if(b&&!b.classList.contains('chip')&&!b.hasAttribute('data-snd'))sfx.tap()},true);
updSnd();
const dayKey=d=>`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
function streak(){const s=new Set(LS.get('days',[]));const d=new Date();if(!s.has(dayKey(d)))d.setDate(d.getDate()-1);let n=0;while(s.has(dayKey(d))){n++;d.setDate(d.getDate()-1)}return n}
function stats(){$('sXp').textContent=LS.get('xp',0);$('sDays').textContent=streak();const b=LS.get('best',null);$('sBest').textContent=b==null?'–':b}
function confetti(){const c=$('conf');c.innerHTML='';if(RM)return;const cols=['#3cb4f6','#ffc22e','#ff9600','#ff5fa2','#a46bff'];for(let i=0;i<40;i++){const e=document.createElement('i');e.style.left=Math.random()*100+'%';e.style.background=cols[i%cols.length];e.style.animationDuration=(1.6+Math.random()*1.6)+'s';e.style.animationDelay=(Math.random()*.6)+'s';c.appendChild(e)}}
function reward(r){
  const ok=PH.filter(x=>G.res[x.k]==='ok').length,xp=Math.max(5,ok*10+Math.max(0,G.pts)+(r?Math.round((+r.nota||0)/2):0));
  LS.set('xp',LS.get('xp',0)+xp);const days=new Set(LS.get('days',[]));days.add(dayKey(new Date()));LS.set('days',[...days].slice(-400));
  if(r&&+r.nota>=0){const b=LS.get('best',null);if(b==null||+r.nota>b)LS.set('best',+r.nota)}
  $('xpn').innerHTML=`+${xp}<span> XP</span>`;
  $('wl').textContent=r?`${r.nivel} · ${r.nota}/100`:tr(`${ok} de ${PH.length} etapas cobertas`,`${ok} of ${PH.length} stages covered`);
  $('wdate').textContent=`${P.find(x=>x.id===cur).t} · ${new Date().toLocaleDateString(LANG==='en'?'en-US':'pt-BR',{day:'numeric',month:'short'})}`;
  const f=$('face2');mood(f,'h');f.classList.add('joy');setTimeout(()=>f.classList.remove('joy'),2600);
  $('win').hidden=false;confetti();sfx.win();
}
$('wSee').onclick=()=>{$('win').hidden=true;openDr('drNotes')};
$('wNew').onclick=()=>{$('win').hidden=true;lobby()};

/* ---------- lobby ---------- */
const TC=['#3cb4f6','#ff9600','#a46bff','#ff5fa2','#e8a800','#20b2a6','#ff6b6b','#6b7cff','#8a9aa6'];
const SI={guided:'M12 3a4 4 0 1 1 0 8a4 4 0 0 1 0-8zM5 21a7 7 0 0 1 14 0',free:'M4 20h4L19 9l-4-4L4 16zM14 6l4 4',url:'M10 14a4 4 0 0 0 5.7 0l3-3a4 4 0 0 0-5.7-5.7l-1 1M14 10a4 4 0 0 0-5.7 0l-3 3a4 4 0 0 0 5.7 5.7l1-1',feed:'M4 5h16M4 12h16M4 19h10',chat:'M4 5h16v11H9l-5 4z',rate:'M4 17a8 8 0 1 1 16 0M12 17l4-5',ride:'M5 16v-5l2-5h10l2 5v5zM4 11h16M7 19v-3M17 19v-3',video:'M7 4l13 8-13 8z',type:'M10 4a6 6 0 1 1 0 12a6 6 0 0 1 0-12M15 15l5 5',crawl:'M12 3a9 9 0 1 0 .01 0M3 12h18M12 3c3 3 3 15 0 18M12 3c-3 3-3 15 0 18',dice:'M5 5h14v14H5zM9 9h.01M15 15h.01M15 9h.01M9 15h.01M12 12h.01',time:'M12 3a9 9 0 1 0 .01 0M12 7v5l3 2',go:'M7 4l13 8-13 8z',back:'M15 5l-7 7 7 7'};
function choices(items){
  const box=$('ch0');
  box.style.gridTemplateColumns=`repeat(${Math.min(items.length,3)},minmax(0,1fr))`;
  return new Promise(res=>{
    box.innerHTML=items.map((it,i)=>`<button class="tile${it.pri?' pri':''}${it.fl?' flag':''}"${it.al?` aria-label="${it.al}"`:''} type="button" style="--i:${i};--tc:${it.tc||TC[i%TC.length]}" data-v="${i}">${it.fl?`<span class="fl">${it.fl}</span>`:''}${it.ic?`<span class="ti"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="${SI[it.ic]}"/></svg></span>`:''}${esc(it.l)}${it.sub?`<small>${esc(it.sub)}</small>`:''}</button>`).join('');
    box.onclick=e=>{const b=e.target.closest('button');if(!b)return;box.onclick=null;box.innerHTML='';react($('face0'),'nod');res(items[+b.dataset.v].v)};
  });
}
async function lobby(){
  stopRoom();epoch++;const ep=epoch;
  $('room').hidden=true;$('lobby').hidden=false;stats();$('ch0').innerHTML='';$('say0').textContent='';mood($('face0'),'n');
  const say0=(t,m='n')=>type(SP0,t,m,ep),tap0=()=>tapWait(SP0,ep);
  try{
    if(!LANG_SET){$('bub0').style.visibility='hidden';const l=await choices([{v:'pt',fl:FLAG.br,al:'Português'},{v:'en',fl:FLAG.us,al:'English'}]);if(ep!==epoch)return;$('bub0').style.visibility='';setLang(l)}
    const h=new Date().getHours(),g=tr(h<5?'Boa noite':h<12?'Bom dia':h<18?'Boa tarde':'Boa noite',h<5?'Good evening':h<12?'Good morning':h<18?'Good afternoon':'Good evening');
    await sleep(450);
    await say0(tr(`${g}! Que bom te ver por aqui.`,`${g}! Great to see you here.`),'h');await tap0();
    await say0(tr('Eu sou o Rafa, seu entrevistador de system design aqui no system_design_me.',"I'm Rafa, your system design interviewer here at system_design_me."));await tap0();
    await say0(tr('Como você quer treinar hoje?',"How do you want to practice today?"));
    const mode=await choices([{l:tr('Entrevista guiada',"Guided interview"),v:'g',ic:'guided',sub:tr('com tempo',"timed")},{l:tr('Treino livre',"Free practice"),v:'f',ic:'free',tc:'#ff9600',sub:tr('sem relógio',"no clock")}]);if(ep!==epoch)return;
    await say0(mode==='g'?tr('Boa escolha. Qual desafio?',"Good choice. Which challenge?"):tr('Tranquilo. Qual desafio?',"Sure. Which challenge?"),'h');
    const pick=await choices([...P.map(p=>({l:p.t,v:p.id,ic:p.id})),{l:tr('Me surpreenda',"Surprise me"),v:'?',ic:'dice'}]);if(ep!==epoch)return;
    const p=pick==='?'?rand(P):P.find(x=>x.id===pick);
    if(pick==='?'){mood($('face0'),'o');await sleep(500);await say0(tr(`Então vai ser ${p.t.toLowerCase()}.`,`It'll be ${p.t}.`),'h');await tap0()}
    let min=0;
    if(mode==='g'){await say0(tr('Quanto tempo você tem?',"How much time do you have?"));min=await choices([{l:'45 min',v:45,ic:'time',tc:'#3cb4f6'},{l:'30 min',v:30,ic:'time',tc:'#a46bff'},{l:'20 min',v:20,ic:'time',tc:'#ff9600'}]);if(ep!==epoch)return}
    await say0(mode==='g'?tr(`Combinado: ${p.t}, ${min} minutos.`,`Deal: ${p.t}, ${min} minutes.`):tr(`Combinado: ${p.t}, sem relógio.`,`Deal: ${p.t}, no clock.`),'h');
    const go=await choices([{l:tr('Voltar',"Back"),v:0,ic:'back',tc:'#8a9aa6'},{l:tr('Começar',"Start"),v:1,ic:'go',tc:'#3cb4f6'}]);if(ep!==epoch)return;
    if(!go)return lobby();
    start(mode,p.id,min);
  }catch(e){if(e!==STOP)throw e}
}

/* ---------- room ---------- */
function stopRoom(){release();spot(null);$('win').hidden=true;clearInterval(clockT);clockT=null;W8=null;G=null;closeDr()}
function start(mode,id,min){
  stopRoom();epoch++;cur=id;const p=P.find(x=>x.id===id);
  S={nodes:[],edges:[]};hist=[];sel=null;pend=null;drag=null;LOG=[];
  G={ep:epoch,mode,min,left:min*60,el:0,res:{},miss:{},mcq:[],pts:0,asked:new Set(),reach:mode==='f'?PH.length:0,timeUp:false,closing:false,phase:null,liveOk:false};
  PH.forEach(x=>{XT(x.k).value=''});$('resAI').innerHTML='';$('resLoc').innerHTML='';$('evs').textContent='';$('cpOut').innerHTML='';$('evBox').hidden=true;
  $('pt').textContent=p.t;$('phl').textContent=mode==='g'?'':tr('Treino livre',"Free practice");$('dpts').textContent='';$('dopts').innerHTML='';$('dact').innerHTML='';$('dtxt').textContent='';$('dcd').hidden=true;
  dock.className='dock';brief(p);renderLog();
  $('lobby').hidden=true;$('room').hidden=false;
  requestAnimationFrame(()=>{const r=svg.getBoundingClientRect();z=r.width<700?.8:1;pan={x:20,y:20};view();render()});
  clk();clockT=setInterval(tick,1000);
  run(epoch);
}
function tick(){
  if(!G||G.closing)return;
  G.el++;
  if(G.mode==='g'){G.left--;if(G.left<=0&&!G.timeUp){G.timeUp=true;kick('time');if(!G.closing)SPR.go&&SPR.go()}}
  clk();
  if(W8&&W8.limit!=null){
    const d=G.el-W8.t0;
    if(W8.bar)$('dcd').firstElementChild.style.width=Math.max(0,(W8.limit-d)/W8.limit*100)+'%';
    if(W8.nudge&&!W8.nudged&&d>=W8.nudge){W8.nudged=true;say(rand(NUDGES),{quiet:true,pause:0}).catch(()=>{})}
    if(d>=W8.limit)kick('timeout');
  }
}
function clk(){if(!G)return;const s=G.mode==='g'?Math.max(0,G.left):G.el;$('clock').textContent=fmt(s);$('clock').classList.toggle('over',G.mode==='g'&&G.left<=60)}
function act(btns,opt={}){
  return new Promise(res=>{
    W8={res,t0:G.el,limit:opt.limit??null,nudge:opt.nudge,bar:!!opt.bar,done:opt.done??null,nudged:false};
    $('dact').innerHTML=btns.map((b,i)=>`<button class="btn${b.pri?' pri':''}" type="button" style="--i:${i}" data-v="${i}"${b.v===opt.done&&opt.done!=null?' data-done':''}>${b.ic?IC[b.ic]:''}${esc(b.l)}</button>`).join('');
    $('dact').onclick=e=>{const b=e.target.closest('button');if(!b||!W8)return;const it=btns[+b.dataset.v];if(it.fn)return it.fn();if(it.lg)LOG.push({w:'u',t:it.l});kick(it.v)};
    $('dcd').hidden=!opt.bar;if(opt.bar)$('dcd').firstElementChild.style.width='100%';
    dock.classList.toggle('wait',opt.done!=null);
    live();
  });
}
function kick(v){if(!W8)return;const w=W8;W8=null;$('dact').innerHTML='';$('dcd').hidden=true;dock.classList.remove('wait');$('dok').classList.remove('ready');w.res(v)}
$('dok').onclick=()=>{if(W8&&W8.done!=null){LOG.push({w:'u',t:tr('Pronto',"Done")});renderLog();kick(W8.done)}};
$('dfaceBtn').onclick=()=>dock.classList.contains('min')?openDock():minDock();
$('dmin').onclick=minDock;
$('dhist').onclick=()=>{dock.classList.toggle('hist');renderLog()};

function check(k){
  const t=XT(k)?.value||'',miss=[];
  if(k==='req'){if(t.trim().length<50)miss.push(tr('Ainda não vi seus requisitos nas explicações.',"I haven't seen your requirements in the explanations yet."))}
  else if(k==='est'){const nums=(t.match(/\d+(?:[.,]\d+)?/g)||[]).length;if(nums<3||!/(\/s|qps|rps|por segundo|per sec|stor|req|tb|gb|mb|byte|armazen)/i.test(t))miss.push(tr('Faltou a conta: requisições por segundo e armazenamento.',"The math is missing: requests per second and storage."))}
  else if(k==='api'){if(!/\b(GET|POST|PUT|PATCH|DELETE)\b/.test(t)&&!/(^|\s)\/[a-z{:]/im.test(t))miss.push(tr('Não vi as rotas da API nas explicações.',"I didn't see the API routes in the explanations."))}
  else{
    for(const [ts,m] of CHK[cur][k])if(!S.nodes.some(n=>ts.includes(n.t)))miss.push(m);
    const real=S.nodes.filter(n=>n.t!=='note');
    const loose=real.length>1&&real.find(n=>!S.edges.some(e=>e.a===n.id||e.b===n.id));
    if(loose)miss.push(tr(`O card "${loose.label}" está solto. Como ele se liga ao resto?`,`The "${loose.label}" card is loose. How does it connect to the rest?`));
    const cl=real.filter(n=>n.t==='client');
    if(cl.length&&real.some(n=>DATA.includes(n.t))){
      const seen=new Set(cl.map(n=>n.id)),q=[...seen];
      while(q.length){const id=q.pop();for(const e of S.edges){const o=e.a===id?e.b:e.b===id?e.a:null;if(o&&!seen.has(o)){seen.add(o);q.push(o)}}}
      if(!real.some(n=>DATA.includes(n.t)&&seen.has(n.id)))miss.push(tr('Não vejo o caminho do cliente até os dados.',"I don't see the path from the client to the data."));
    }
  }
  return{ok:!miss.length,miss};
}
function live(){
  if(!G||!G.phase||!W8||W8.done==null)return;
  const ok=check(G.phase).ok;
  $('dok').classList.toggle('ready',ok);
  $('dact').querySelector('[data-done]')?.classList.toggle('ready',ok);
  if(ok&&!G.liveOk){react(SPR.face,'nod');flash(SPR.face,'h')}
  G.liveOk=ok;
}

async function run(ep){
  const p=P.find(x=>x.id===cur);
  try{
    const h=new Date().getHours(),g=tr(h<5?'Boa noite':h<12?'Bom dia':h<18?'Boa tarde':'Boa noite',h<5?'Good evening':h<12?'Good morning':h<18?'Good afternoon':'Good evening');
    await sleep(500);chk();
    if(G.mode==='f'){
      await say(`${p.t}. ${p.ctx}`);
      await say(tr('Os detalhes completos do problema ficam no enunciado, aqui em cima.',"The full problem details are in the brief, up here."),{hi:'bBrief'});
      await say(tr('O quadro é seu. Quando quiser minha opinião, toque em mim.',"The board is yours. When you want my take, tap me."),{md:'h',tap:false});
      return freeLoop();
    }
    await say(tr(`${g}! Obrigado por vir.`,`${g}! Thanks for coming.`),{md:'h',pause:700});
    await say(tr(`Temos ${G.min} minutos. Pode pensar em voz alta, eu vou acompanhando o quadro.`,`We have ${G.min} minutes. Feel free to think out loud, I'll follow along on the board.`),{pause:800});
    await say(tr(`O problema de hoje: ${p.ctx}`,`Today's problem: ${p.ctx}`));
    await say(tr('Os detalhes completos do problema, como requisitos e números, ficam no enunciado, aqui em cima. Pode abrir quando quiser.',"The full problem details, like requirements and numbers, are in the brief, up here. Open it whenever you like."),{hi:'bBrief'});
    for(const ph of PH){
      G.reach=PH.indexOf(ph)+1;updEx();
      G.phase=ph.k;G.liveOk=false;$('phl').textContent=ph.n;
      await phase(ph,p);
      G.phase=null;
      await between(ph.k);
    }
    G.timeUp=true;throw TIME;
  }catch(e){
    if(e===TIME)return closing();
    if(e!==STOP)throw e;
  }
}
async function freeLoop(){
  try{
    if(window.innerWidth<700)minDock();
    for(;;){
      const v=await act([{l:tr('Enunciado',"Brief"),ic:'doc',fn:()=>openDr('drBrief')},{l:tr('Avaliar agora',"Review now"),v:'ev',pri:1}]);
      chk();if(v==='ev')break;
    }
    G.timeUp=true;throw TIME;
  }catch(e){if(e===TIME)return closing();if(e!==STOP)throw e}
}
async function phase(ph,p){
  const budget=Math.max(60,Math.round(G.min*60*ph.f)),board=ph.k==='hl'||ph.k==='dp';
  const lines=INTRO[ph.k](p);
  for(let i=0;i<lines.length;i++)await say(lines[i],{pause:250,tap:i<lines.length-1});
  const extra=board?[]:[{l:tr('Explicações',"Explanations"),ic:'notes',fn:()=>openDr('drNotes')}];
  if(board&&window.innerWidth<700)setTimeout(()=>{if(W8)minDock()},900);
  for(;;){
    const v=await act([...extra,{l:tr('Pronto',"Done"),ic:'ok',v:'done',pri:1,lg:1}],{done:'done',nudge:budget,limit:Math.round(budget*1.6)});
    chk();
    const c=check(ph.k);
    if(v==='timeout'){
      G.res[ph.k]=c.ok?'ok':'faltou';G.miss[ph.k]=c.miss;
      await say(c.ok?tr('Isso cobre bem. Vamos seguir.',"That covers it well. Let's move on."):tr('Vamos seguir, quero ter tempo para o resto.',"Let's move on, I want time for the rest."),{md:c.ok?'h':'n'});
      return;
    }
    if(c.ok){react(SPR.face,'nod');sfx.ok();await say(rand(OKS),{md:'h',pause:600});G.res[ph.k]='ok';return}
    await say(c.miss[0],{md:'t',tap:false});
    const v2=await act([{l:tr('Seguir assim',"Move on as is"),v:'go',lg:1},{l:tr('Vou ajustar',"I'll adjust"),v:'fix',pri:1,lg:1}]);
    chk();
    if(v2==='go'){G.res[ph.k]='faltou';G.miss[ph.k]=c.miss;await say(tr('Ok, seguimos.',"Ok, let's move on."));return}
    await say(rand([tr('Fico no aguardo.',"I'll wait."),tr('Combinado, me avisa.',"Sure, let me know.")]),{pause:200,tap:false});
    if(board&&window.innerWidth<700)minDock();
  }
}
function compQ(){
  for(const k of Object.keys(IVA)){
    if(G.asked.has(k))continue;
    const has=k==='as'?S.edges.some(e=>e.as):S.nodes.some(n=>n.t===k);
    if(has){G.asked.add(k);return IVA[k]}
  }
  return null;
}
async function between(k){
  const cb=CB[cur]||CB.url;
  if(k==='est'&&G.min>=30)await mcq(GEN.est);
  if(k==='api'&&G.min>=30)await mcq(GEN.part);
  if(k==='hl')await mcq(compQ());
  if(k==='dp'){await mcq(cb[0]);await mcq(compQ());await mcq(cb[1]);await mcq(GEN.fail);await mcq(GEN.grow)}
}
async function aiQ(base){
  try{
    const p=P.find(x=>x.id===cur);
    const r=await sampleFn(LANG==='en'?aiEN(p,base):`Você é um(a) staff engineer conduzindo ao vivo uma entrevista de system design. Problema: ${p.t}. ${p.ctx}\n\nQuadro atual do candidato:\n${describe()}\n\nFaça ao candidato uma pergunta curta e específica sobre este tema: ${base.q}\nQuando fizer sentido, cite componentes do quadro pelo nome. Depois escreva 4 alternativas curtas de resposta, com até 25 palavras cada: 1 é a que um bom candidato sênior daria e 3 são plausíveis, mas fracas ou erradas. As 4 devem ter tamanho parecido.\nResponda SOMENTE com JSON válido, em português, neste formato: {"fala":"pergunta em 1 ou 2 frases","opcoes":["...","...","...","..."],"certa":0} onde certa é o índice da alternativa esperada.`,{});
    const t=String(r?.text||''),j=JSON.parse(t.slice(t.indexOf('{'),t.lastIndexOf('}')+1)),o=j.opcoes,k=+j.certa;
    if(typeof j.fala!=='string'||!Array.isArray(o)||o.length!==4||o.some(x=>typeof x!=='string'||!x.trim())||!(k>=0&&k<4))return null;
    return{q:j.fala.trim(),o:[o[k],...o.filter((_,i)=>i!==k)]};
  }catch{return null}
}
function drawOpts(opts,stage,pick){
  $('dopts').innerHTML=opts.map((o,i)=>`<button type="button" class="opt${stage==='done'?(o.ok?' ok':o===pick?' bad':' fade'):''}" style="--i:${stage==='done'?0:i}" data-i="${i}"${stage==='done'?' disabled':''}>${esc(o.t)}</button>`).join('');
}
async function mcq(base){
  if(!base)return;
  if(G.mode==='g'&&G.left<50)return;
  let it=base;
  if(sampleFn){openDock();thinking(true);it=await Promise.race([aiQ(base),sleep(12000).then(()=>null)])||base;thinking(false);chk()}
  await say(it.q,{pause:250,tap:false});
  const opts=shuf(it.o.map((t,i)=>({t,ok:i===0})));
  const v=await act([{l:tr('Pular',"Skip"),v:'skip',lg:1},{l:tr('Responder',"Answer"),v:'ans',pri:1}],{limit:30,bar:true});
  chk();
  let res='pulou',pick=null;
  if(v==='ans'){
    drawOpts(opts,'pick');
    pick=await new Promise(r=>{W8={res:r,t0:G.el,limit:null,done:null};$('dopts').onclick=e=>{const b=e.target.closest('button');if(!b||!W8)return;const o=opts[+b.dataset.i];LOG.push({w:'u',t:o.t});kick(o)}});
    chk();
    res=pick&&pick.ok?'certa':'errada';
  }
  const pts=res==='certa'?10:res==='errada'?-3:-5;
  G.pts+=pts;G.mcq.push({q:it.q,a:it.o[0],res,pts});
  $('dpts').textContent=`${G.pts} pts`;react(SPR.face,'nod');
  drawOpts(opts,'done',pick);
  react(SPR.face,res==='certa'?'nod':'shake');if(res==='certa')sfx.ok();else if(res==='errada')sfx.bad();
  await say(res==='certa'?rand([tr('Isso mesmo.',"That's right."),tr('Exatamente.',"Exactly."),tr('Boa resposta.',"Good answer.")]):res==='errada'?rand([tr('Hmm, não era bem isso.',"Hmm, not quite."),tr('Eu esperava outra coisa.',"I expected something else.")]):tr('Tudo bem, seguimos.',"That's fine, let's move on."),{md:res==='certa'?'h':'s',pause:200,tap:false});
  await act([{l:tr('Continuar',"Continue"),v:1,pri:1}],{limit:15});
  $('dopts').innerHTML='';
  chk();
}
async function closing(){
  if(!G||G.closing)return;
  G.closing=true;W8=null;clearInterval(clockT);clockT=null;
  $('dopts').innerHTML='';$('dact').innerHTML='';$('dcd').hidden=true;dock.classList.remove('wait');
  $('phl').textContent=tr('Encerrada',"Ended");
  if(G.mode==='f')for(const ph of PH){const c=check(ph.k);G.res[ph.k]=c.ok?'ok':'faltou';G.miss[ph.k]=c.miss}
  try{
    await say(G.mode==='g'&&G.left<=0&&!G.ended?tr('Bom, nosso tempo acabou.',"Well, we're out of time."):tr('Vamos encerrar por aqui.',"Let's wrap up here."),{pause:500});
    await say(G.mode==='g'?tr('Obrigado pela conversa. Deixa eu montar meu parecer.',"Thanks for the conversation. Let me put together my feedback."):tr('Deixa eu dar uma olhada no seu desenho.',"Let me take a look at your design."),{md:'h',pause:300,tap:false});
    thinking(true);
    const r=await evaluate();
    thinking(false);
    if(r){const lv=String(r.nivel||''),good=/hire/i.test(lv)&&!/no hire/i.test(lv);await say(tr(`Meu parecer: ${lv}, ${r.nota} de 100. ${r.resumo||''}`,`My verdict: ${lv}, ${r.nota} out of 100. ${r.resumo||''}`).trim(),{md:good?'h':'t'})}
    else{const ok=PH.filter(x=>G.res[x.k]==='ok').length;await say(tr(`Você cobriu ${ok} de ${PH.length} etapas${G.mcq.length?` e fez ${G.pts} pontos nas perguntas`:''}.`,`You covered ${ok} of ${PH.length} stages${G.mcq.length?` and scored ${G.pts} points on the questions`:''}.`),{md:ok>=4?'h':'t'})}
    await sleep(600);reward(r);
    for(;;){
      const btns=[{l:tr('Ver avaliação',"See review"),v:'see'}];
      if(G.mode==='f')btns.push({l:tr('Continuar desenhando',"Keep drawing"),v:'more'});
      btns.push({l:tr('Nova entrevista',"New interview"),v:'new',pri:1});
      const v=await act(btns);
      if(v==='see')openDr('drNotes');
      else if(v==='more'){G.closing=false;G.timeUp=false;$('phl').textContent=tr('Treino livre',"Free practice");clockT=setInterval(tick,1000);return freeLoop()}
      else if(v==='new')return lobby();
    }
  }catch(e){if(e!==STOP)throw e}
}

/* ---------- evaluation ---------- */
function describe(){
  const name=id=>{const n=S.nodes.find(x=>x.id===id);return n?`${n.label} [${T[n.t]?.n}]`:'?'};
  const comps=S.nodes.map(n=>`- ${n.label} [${T[n.t]?.n}]${n.notes?': '+n.notes.replace(/\n/g,' '):''}`).join('\n')||tr('- (nenhum)',"- (none)");
  const links=S.edges.map(e=>`- ${name(e.a)} → ${name(e.b)}${e.label?' ('+e.label+')':''}${e.as?tr(' [assíncrono]'," [async]"):''}`).join('\n')||tr('- (nenhuma)',"- (none)");
  const ph=G?PH.filter(x=>G.res[x.k]).map(x=>`- ${x.n}: ${G.res[x.k]==='ok'?tr('cumprida',"done"):tr('incompleta',"incomplete")+(G.miss[x.k]?.length?' ('+G.miss[x.k].join(' ')+')':'')}`).join('\n'):'';
  const mq=G?G.mcq.map(x=>`- ${x.q} → ${x.res==='certa'?tr('escolheu a resposta esperada',"picked the expected answer"):x.res==='errada'?tr('escolheu uma resposta fraca',"picked a weak answer"):tr('não respondeu',"did not answer")}`).join('\n'):'';
  if(LANG==='en')return`Components:\n${comps}\n\nLinks (source → target):\n${links}\n\nCandidate's explanations, by stage:\n${allEx()||'(empty)'}${ph?`\n\nInterview stages:\n${ph}`:''}${mq?`\n\nInterviewer questions (${G.pts} points):\n${mq}`:''}`;
  return`Componentes:\n${comps}\n\nLigações (origem → destino):\n${links}\n\nExplicações do candidato, por etapa:\n${allEx()||'(vazio)'}${ph?`\n\nEtapas da entrevista:\n${ph}`:''}${mq?`\n\nPerguntas do entrevistador (${G.pts} pontos):\n${mq}`:''}`;
}
function prompt(){
  const p=P.find(x=>x.id===cur);
  if(LANG==='en')return promptEN(p);
  return`Você é um(a) staff engineer de uma big tech conduzindo uma entrevista de system design para vaga sênior. Avalie com rigor e justiça a solução do candidato, como no debrief do comitê de contratação.

PROBLEMA: ${p.t}
${p.ctx}
Requisitos funcionais: ${p.fr.join('; ')}
Não funcionais: ${p.nfr.join('; ')}
Escala: ${p.sc.join('; ')}
Referência interna do que bons candidatos costumam cobrir (não exija tudo; aceite alternativas bem justificadas): ${p.ex.join('; ')}

SOLUÇÃO DO CANDIDATO (diagrama, explicações por etapa, etapas e respostas às perguntas)
${describe()}

Regras: avalie só o que está escrito; não presuma o que não aparece. Componentes sem propósito claro, ausência de estimativas, de APIs ou de modelo de dados pesam contra. Considere as etapas incompletas e as respostas às perguntas. Seja específico, citando componentes do diagrama. Cada dimensão recebe nota de 1 a 4 (1 = ausente/errado, 2 = fraco, 3 = sólido, 4 = excelente).
Responda SOMENTE com um objeto JSON válido, em português, sem texto fora dele, neste formato:
{"nivel":"Strong Hire|Hire|Lean Hire|Lean No Hire|No Hire","nota":0,"resumo":"2 frases curtas","dimensoes":[${DIMS.map(d=>`{"nome":"${d}","nota":1,"comentario":"..."}`).join(',')}],"pontos_fortes":["..."],"lacunas":[{"gravidade":"alta|media|baixa","texto":"..."}],"proximo_passo":"o que estudar ou melhorar primeiro"}`;
}
function showLocal(){
  const rows=PH.filter(x=>G.res[x.k]).map(x=>{const ok=G.res[x.k]==='ok';return`<div class="dim"><strong>${esc(x.n)}</strong><em class="${ok?'okc':'bdc'}">${ok?'✓':tr('incompleta',"incomplete")}</em>${!ok&&G.miss[x.k]?.length?`<p>${esc(G.miss[x.k][0])}</p>`:''}</div>`}).join('');
  const mq=G.mcq.length?`<h3>${tr('Perguntas','Questions')} · ${G.pts} ${tr('pontos','points')}</h3><ul>${G.mcq.map(x=>`<li><span class="sev ${x.res==='certa'?'ok':'alta'}">${x.pts>0?'+':''}${x.pts}</span>${esc(x.q)}${x.res!=='certa'?`<br><span class="small">${tr('Esperado','Expected')}: ${esc(x.a)}</span>`:''}</li>`).join('')}</ul>`:'';
  $('resLoc').innerHTML=(rows?`<h3>${tr('Etapas','Stages')}</h3>${rows}`:'')+mq;
}
function showEval(r){
  const lv=String(r.nivel||''),cls=/no hire/i.test(lv)&&!/lean/i.test(lv)?'no':/lean/i.test(lv)?'lean':'';
  const li=(a,f)=>Array.isArray(a)&&a.length?`<ul>${a.map(f).join('')}</ul>`:'';
  $('resAI').innerHTML=`<div class="verdict ${cls}"><b>${esc(lv)}</b><span>${esc(r.nota)}/100</span></div><p>${esc(r.resumo)}</p>
  ${(r.dimensoes||[]).map(d=>{const n=Math.max(0,Math.min(4,+d.nota||0));return`<div class="dim"><strong>${esc(d.nome)}</strong><em>${n}/4</em><div class="bar"><i style="width:${n*25}%"></i></div><p>${esc(d.comentario)}</p></div>`}).join('')}
  ${r.pontos_fortes?.length?`<h3>${tr('Pontos fortes','Strengths')}</h3>${li(r.pontos_fortes,x=>`<li>${esc(x)}</li>`)}`:''}
  ${r.lacunas?.length?`<h3>${tr('Lacunas','Gaps')}</h3>${li(r.lacunas,x=>{let g=String(x.gravidade||'baixa').normalize('NFD').replace(/[̀-ͯ]/g,'');g=({high:'alta',medium:'media',low:'baixa'})[g.toLowerCase()]||g;return`<li><span class="sev ${['alta','media','baixa'].includes(g)?g:'baixa'}">${esc(x.gravidade)}</span>${esc(x.texto)}</li>`})}`:''}
  ${r.proximo_passo?`<h3>${tr('Próximo passo','Next step')}</h3><p>${esc(r.proximo_passo)}</p>`:''}`;
}
async function evaluate(){
  $('evBox').hidden=false;showLocal();$('resAI').innerHTML='';
  if(!sampleFn||(S.nodes.length<2&&!allEx()))return null;
  $('evs').textContent=tr('Analisando…',"Analyzing…");
  try{
    const r=await sampleFn(prompt(),{modelTier:'complex'});
    const t=r.text,j=JSON.parse(t.slice(t.indexOf('{'),t.lastIndexOf('}')+1));
    showEval(j);$('evs').textContent='';return j;
  }catch(err){$('evs').textContent=err?.code==='rate_limited'?tr('Muitas avaliações seguidas. Tente de novo daqui a pouco.',"Too many reviews in a row. Try again in a bit."):'';return null}
}
$('cp').onclick=async()=>{
  const p=P.find(x=>x.id===cur),txt=LANG==='en'?`As a big tech system design interviewer, review my solution for "${p.t}".\n\n${describe()}`:`Avalie como entrevistador(a) de system design de big tech minha solução para "${p.t}".\n\n${describe()}`;
  try{await navigator.clipboard.writeText(txt);toast(tr('Copiado',"Copied"))}
  catch{$('cpOut').innerHTML='<textarea class="out" readonly></textarea>';const o=$('cpOut').querySelector('textarea');o.value=txt;o.select()}
};

/* ---------- drawers, exit ---------- */
function openDr(id){closeDr();$(id).classList.add('on');$('scrim').classList.add('on');if(id==='drNotes'){updEx();const vis=PH.filter(x=>!XT(x.k).closest('.ex').hidden),k=G&&G.phase||(vis.find(x=>!XT(x.k).value.trim())||vis[vis.length-1]||PH[0]).k;document.querySelectorAll('.ex').forEach(e=>e.classList.toggle('cur',e.dataset.k===k));setTimeout(()=>{const t=XT(k);if(t.closest('.ex').hidden)return;t.scrollIntoView({block:'center'});t.focus({preventScroll:true})},320)}}
function closeDr(){document.querySelectorAll('.drawer.on').forEach(d=>d.classList.remove('on'));$('scrim').classList.remove('on')}
$('scrim').onclick=closeDr;
document.querySelectorAll('[data-close]').forEach(b=>b.onclick=closeDr);
$('bBrief').onclick=()=>openDr('drBrief');
$('bNotes').onclick=()=>openDr('drNotes');
function buildExpl(){$('expl').innerHTML=PH.map((x,i)=>`<label class="ex" data-k="${x.k}"><span class="exh"><b>${i+1}</b>${esc(x.n)}<small>${esc(EXQ[x.k])}</small></span><textarea class="notes" data-k="${x.k}"></textarea></label>`).join('');}buildExpl();
$('expl').addEventListener('input',live);
function updEx(){const r=G?G.reach:PH.length;document.querySelectorAll('#expl .ex').forEach((e,i)=>{e.hidden=i>=r&&!e.querySelector('textarea').value.trim()})}
function brief(p){
  const li=a=>`<ul>${a.map(x=>`<li>${esc(x)}</li>`).join('')}</ul>`;
  $('bt').textContent=p.t;
  $('briefBody').innerHTML=`<p class="tag">${esc(p.tag)}</p><p>${esc(p.ctx)}</p><h3>${tr('Requisitos funcionais','Functional requirements')}</h3>${li(p.fr)}<h3>${tr('Não funcionais','Non-functional')}</h3>${li(p.nfr)}<h3>${tr('Escala','Scale')}</h3>${li(p.sc)}<details><summary>${tr('O que o entrevistador espera','What the interviewer expects')}</summary>${li(p.ex)}</details>`;
}
const dx=$('dx');
$('bExit').onclick=()=>{if(!G||G.closing)return lobby();dx.returnValue='';dx.showModal()};
dx.addEventListener('close',()=>{
  const v=dx.returnValue;if(!G)return;
  if(v==='e'){G.ended=true;G.timeUp=true;if(W8)kick('time');else{const ep=G.ep;setTimeout(()=>{if(G&&G.ep===ep&&!G.closing)closing()},0)}}
  else if(v==='q')lobby();
});
function toast(m){const t=$('toast');t.textContent=m;t.classList.add('show');clearTimeout(toast.h);toast.h=setTimeout(()=>t.classList.remove('show'),1800)}

/* ---------- board ---------- */
const nd=(t,x,y,label,notes='')=>({id:uid(),t,x,y,label:label||T[t].n,notes});
const N=id=>S.nodes.find(n=>n.id===id);
function commit(){hist.push(JSON.stringify(S));if(hist.length>80)hist.shift()}
function undo(){const h=hist.pop();if(!h)return;S=JSON.parse(h);sel=null;render()}
function anchor(a,b){
  const ca={x:a.x+W/2,y:a.y+H/2},cb={x:b.x+W/2,y:b.y+H/2},dx=cb.x-ca.x,dy=cb.y-ca.y;
  if(Math.abs(dx)*H>=Math.abs(dy)*W){const s=Math.sign(dx)||1;return{x:ca.x+s*W/2,y:ca.y,nx:s,ny:0}}
  const s=Math.sign(dy)||1;return{x:ca.x,y:ca.y+s*H/2,nx:0,ny:s};
}
function edgeSvg(e){
  const a=N(e.a),b=N(e.b);if(!a||!b)return'';
  const p=anchor(a,b),q=anchor(b,a),k=Math.max(30,Math.hypot(q.x-p.x,q.y-p.y)/3);
  let c1={x:p.x+p.nx*k,y:p.y+p.ny*k},c2={x:q.x+q.nx*k,y:q.y+q.ny*k},lx=0,ly=0;
  if(S.edges.some(o=>o.a===e.b&&o.b===e.a)){
    const vx=b.x-a.x,vy=b.y-a.y,L=Math.hypot(vx,vy)||1,ux=-vy/L,uy=vx/L,o1=12,o2=34;
    for(const pt of [p,q]){pt.x+=ux*o1;pt.y+=uy*o1}
    for(const pt of [c1,c2]){pt.x+=ux*o2;pt.y+=uy*o2}
    lx=ux*10;ly=uy*10;
  }
  const d=`M${p.x} ${p.y}C${c1.x} ${c1.y} ${c2.x} ${c2.y} ${q.x} ${q.y}`;
  const mx=.125*p.x+.375*c1.x+.375*c2.x+.125*q.x,my=.125*p.y+.375*c1.y+.375*c2.y+.125*q.y;
  const on=sel&&sel.k==='e'&&sel.id===e.id;
  return`<g class="edge${e.as?' as':''}${on?' on':''}" data-id="${e.id}"><path class="hit" d="${d}"/><path class="ln" d="${d}" marker-end="url(#${on?'ars':'ar'})"/>${e.label?`<text class="el" x="${mx+lx}" y="${my+ly+4}">${esc(trunc(e.label,26))}</text>`:''}</g>`;
}
const PORTS=[['t',W/2,0],['r',W,H/2],['b',W/2,H],['l',0,H/2]];
function nodeSvg(n){
  const t=T[n.t]||T.note,on=sel&&sel.k==='n'&&sel.id===n.id;
  return`<g class="node k-${t.c}${on?' on':''}${pend===n.id?' pend':''}" data-id="${n.id}" transform="translate(${n.x} ${n.y})"><title>${esc(n.label+(n.notes?'\n'+n.notes:''))}</title><rect class="box" width="${W}" height="${H}" rx="10"/><circle class="bub" cx="27" cy="31" r="17"/><path class="icn" transform="translate(17 21)" d="${t.i}"/><text class="ty" x="52" y="25">${esc(t.n)}</text><text class="lb" x="52" y="45">${esc(trunc(n.label,15))}</text>${n.notes?`<circle class="dot" cx="${W-12}" cy="12" r="3.5"/>`:''}${PORTS.map(p=>`<circle class="port" data-s="${p[0]}" cx="${p[1]}" cy="${p[2]}" r="7"/>`).join('')}</g>`;
}
function render(){
  gE.innerHTML=S.edges.map(edgeSvg).join('');
  gN.innerHTML=S.nodes.map(nodeSvg).join('');
  tmp.setAttribute('d',drag&&drag.k==='link'&&drag.moved?`M${drag.ox} ${drag.oy}L${drag.x} ${drag.y}`:'');
  $('seltools').hidden=!sel;
  if(sel){$('blink').hidden=$('bdup').hidden=sel.k!=='n'}
  $('hint').textContent=pend?tr('Escolha o destino',"Pick the target"):'';
  live();
}
function view(){vp.setAttribute('transform',`translate(${pan.x} ${pan.y}) scale(${z})`);cv.style.backgroundSize=`${24*z}px ${24*z}px`;cv.style.backgroundPosition=`${pan.x}px ${pan.y}px`}
function world(e){const r=svg.getBoundingClientRect();return{x:(e.clientX-r.left-pan.x)/z,y:(e.clientY-r.top-pan.y)/z}}
function zoomAt(f,cx,cy){const nz=Math.min(2.5,Math.max(.25,z*f));pan.x=cx-(cx-pan.x)*nz/z;pan.y=cy-(cy-pan.y)*nz/z;z=nz;view()}
function fit(){
  const r=svg.getBoundingClientRect();if(!r.width||!S.nodes.length)return;
  const xs=S.nodes.map(n=>n.x),ys=S.nodes.map(n=>n.y),x0=Math.min(...xs),y0=Math.min(...ys),bw=Math.max(...xs)+W-x0,bh=Math.max(...ys)+H-y0;
  z=Math.max(.25,Math.min(1.15,(r.width-90)/bw,(r.height-140)/bh));
  pan.x=(r.width-60-bw*z)/2-x0*z;pan.y=(r.height-bh*z)/2-y0*z-20;view();
}
function addNode(t,x,y){commit();const n=nd(t,Math.round(x-W/2),Math.round(y-H/2));S.nodes.push(n);sel={k:'n',id:n.id};render();sfx.place()}
function addEdge(a,b){if(a===b)return;if(S.edges.some(e=>e.a===a&&e.b===b))return;commit();const e={id:uid(),a,b,label:'',as:false};S.edges.push(e);sel={k:'e',id:e.id};render();sfx.link()}
function delSel(){if(!sel)return;commit();if(sel.k==='n'){S.nodes=S.nodes.filter(n=>n.id!==sel.id);S.edges=S.edges.filter(e=>e.a!==sel.id&&e.b!==sel.id)}else S.edges=S.edges.filter(e=>e.id!==sel.id);sel=null;render()}
function center(){const r=svg.getBoundingClientRect(),c=S.nodes.length;return{x:(r.width/2-pan.x)/z+(c?Math.random()*80-40:0),y:(r.height*.38-pan.y)/z+(c?Math.random()*80-40:0)}}
const pts=new Map();let pinch=null,last={};
function startPinch(){
  drag=null;pend=null;svg.classList.remove('linking');cv.classList.remove('panning');
  const [a,b]=[...pts.values()],r=svg.getBoundingClientRect();
  pinch={d:Math.hypot(a.x-b.x,a.y-b.y)||1,z0:z,wx:((a.x+b.x)/2-r.left-pan.x)/z,wy:((a.y+b.y)/2-r.top-pan.y)/z};
  render();
}
svg.addEventListener('pointerdown',e=>{
  if(e.button!==0)return;
  pts.set(e.pointerId,{x:e.clientX,y:e.clientY});
  if(pts.size>=2){try{svg.setPointerCapture(e.pointerId)}catch{}if(pts.size===2)startPinch();return}
  const p=world(e),port=e.target.closest('.port'),ng=e.target.closest('.node'),eg=e.target.closest('.edge');
  if(port){const n=N(ng.dataset.id),s=PORTS.find(q=>q[0]===port.dataset.s);drag={k:'link',from:n.id,ox:n.x+s[1],oy:n.y+s[2],x:p.x,y:p.y,sx:e.clientX,sy:e.clientY,moved:false};svg.classList.add('linking')}
  else if(ng){const id=ng.dataset.id;if(pend&&pend!==id){const a=pend;pend=null;addEdge(a,id);return}const n=N(id);sel={k:'n',id};drag={k:'node',id,dx:p.x-n.x,dy:p.y-n.y,sx:e.clientX,sy:e.clientY,moved:false}}
  else if(eg){sel={k:'e',id:eg.dataset.id};drag={k:'edge',id:eg.dataset.id,sx:e.clientX,sy:e.clientY,moved:false}}
  else{sel=null;pend=null;drag={k:'pan',px:pan.x,py:pan.y,sx:e.clientX,sy:e.clientY,moved:false}}
  try{svg.setPointerCapture(e.pointerId)}catch{}
  render();
});
svg.addEventListener('pointermove',e=>{
  if(pts.has(e.pointerId))pts.set(e.pointerId,{x:e.clientX,y:e.clientY});
  if(pinch){if(pts.size<2)return;const [a,b]=[...pts.values()],r=svg.getBoundingClientRect();z=Math.min(2.5,Math.max(.25,pinch.z0*Math.hypot(a.x-b.x,a.y-b.y)/pinch.d));pan.x=(a.x+b.x)/2-r.left-pinch.wx*z;pan.y=(a.y+b.y)/2-r.top-pinch.wy*z;view();return}
  if(!drag)return;
  if(!drag.moved&&Math.hypot(e.clientX-drag.sx,e.clientY-drag.sy)<4)return;
  const first=!drag.moved;drag.moved=true;const p=world(e);
  if(drag.k==='pan'){cv.classList.add('panning');pan.x=drag.px+e.clientX-drag.sx;pan.y=drag.py+e.clientY-drag.sy;view();return}
  if(drag.k==='node'){if(first)commit();const n=N(drag.id);n.x=Math.round(p.x-drag.dx);n.y=Math.round(p.y-drag.dy)}
  if(drag.k==='link'){drag.x=p.x;drag.y=p.y}
  render();
});
function finish(e,ok){
  const d=drag;drag=null;cv.classList.remove('panning');svg.classList.remove('linking');
  if(!d)return;
  if(d.k==='link'&&ok){
    if(d.moved){const el=document.elementFromPoint(e.clientX,e.clientY)?.closest('.node');if(el)addEdge(d.from,el.dataset.id)}
    else{pend=d.from;sel={k:'n',id:d.from}}
  }
  if(ok&&!d.moved&&(d.k==='node'||d.k==='edge')){const now=Date.now(),key=d.k+d.id;if(last.key===key&&now-last.t<400){last={};render();return openEdit()}last={key,t:now}}
  render();
}
function up(e,ok){pts.delete(e.pointerId);if(pinch){if(pts.size<2)pinch=null;return}finish(e,ok)}
svg.addEventListener('pointerup',e=>up(e,true));
svg.addEventListener('pointercancel',e=>up(e,false));
svg.addEventListener('lostpointercapture',e=>pts.delete(e.pointerId));
cv.addEventListener('gesturestart',e=>e.preventDefault());
svg.addEventListener('wheel',e=>{e.preventDefault();const r=svg.getBoundingClientRect();if(e.shiftKey){pan.x-=e.deltaY;view();return}const dy=e.deltaMode?e.deltaY*16:e.deltaY;zoomAt(Math.exp(-dy*(e.ctrlKey?.008:.0015)),e.clientX-r.left,e.clientY-r.top)},{passive:false});
$('zi').onclick=()=>{const r=svg.getBoundingClientRect();zoomAt(1.2,r.width/2,r.height/2)};
$('zo').onclick=()=>{const r=svg.getBoundingClientRect();zoomAt(1/1.2,r.width/2,r.height/2)};
$('fit').onclick=fit;$('undo').onclick=undo;
$('seltools').onclick=e=>{const a=e.target.closest('button')?.dataset.a;if(!a||!sel)return;
  if(a==='edit')openEdit();if(a==='del')delSel();if(a==='link'){pend=sel.id;render()}
  if(a==='dup'){const n=N(sel.id);commit();const c={...n,id:uid(),x:n.x+30,y:n.y+30};S.nodes.push(c);sel={k:'n',id:c.id};render()}};
function buildPal(){$('pal').innerHTML=Object.entries(T).map(([k,t])=>`<button type="button" class="chip k-${t.c}" data-t="${k}"><svg viewBox="-3 -3 26 26" aria-hidden="true"><circle class="bub" cx="10" cy="10" r="13"/><path class="icn" d="${t.i}"/></svg>${t.n}</button>`).join('');}buildPal();
$('pal').addEventListener('click',e=>{const b=e.target.closest('.chip');if(!b||Date.now()-(b._dragT||0)<500)return;const c=center();addNode(b.dataset.t,c.x,c.y)});
let pd=null;
const overCv=e=>!!document.elementFromPoint(e.clientX,e.clientY)?.closest('#cv');
$('pal').addEventListener('pointerdown',e=>{const b=e.target.closest('.chip');if(!b||e.button>0)return;pd={b,t:b.dataset.t,id:e.pointerId,sx:e.clientX,sy:e.clientY,on:false,g:null,mouse:e.pointerType==='mouse'}});
addEventListener('pointermove',e=>{
  if(!pd||e.pointerId!==pd.id)return;const dx=e.clientX-pd.sx,dy=e.clientY-pd.sy;
  if(!pd.on){if(Math.hypot(dx,dy)<8)return;if(!pd.mouse&&Math.abs(dx)>Math.abs(dy)){pd=null;return}pd.on=true;try{pd.b.setPointerCapture(e.pointerId)}catch{}const g=pd.b.cloneNode(true);g.classList.add('ghost');document.body.appendChild(g);pd.g=g;sfx.tap()}
  e.preventDefault();pd.g.style.left=e.clientX+'px';pd.g.style.top=e.clientY+'px';pd.g.classList.toggle('in',overCv(e));
},{passive:false});
function pdEnd(e,ok){if(!pd||e.pointerId!==pd.id)return;const d=pd;pd=null;if(!d.on)return;d.g.remove();d.b._dragT=Date.now();if(ok&&overCv(e)){const p=world(e);addNode(d.t,p.x,p.y)}}
addEventListener('pointerup',e=>pdEnd(e,true));addEventListener('pointercancel',e=>pdEnd(e,false));
const dlg=$('dlg');
for(const d of [dlg,dx])if(!('closedBy' in HTMLDialogElement.prototype))d.addEventListener('click',e=>{if(e.target!==d)return;const r=d.getBoundingClientRect();if(e.clientX<r.left||e.clientX>r.right||e.clientY<r.top||e.clientY>r.bottom)d.close()});
function openEdit(){
  if(!sel)return;const isN=sel.k==='n',o=isN?N(sel.id):S.edges.find(e=>e.id===sel.id);if(!o)return;
  $('dt').textContent=isN?(T[o.t]?.n||'Card'):tr('Ligação',"Link");
  $('fName').value=o.label||'';$('fName').placeholder=isN?'':'gRPC, POST /links…';
  $('fNotes').value=isN?o.notes:'';$('wNotes').hidden=!isN;$('wAsync').hidden=isN;$('fFlip').hidden=isN;$('fAsync').checked=!isN&&o.as;
  dlg.returnValue='';dlg.showModal();$('dt').focus({preventScroll:true});
}
$('fFlip').onclick=()=>{const e=S.edges.find(x=>x.id===sel?.id);if(!e)return;commit();[e.a,e.b]=[e.b,e.a];render()};
dlg.addEventListener('close',()=>{
  const v=dlg.returnValue;if(!sel)return;
  if(v==='del')return delSel();
  if(v!=='ok')return;
  commit();
  if(sel.k==='n'){const n=N(sel.id);n.label=$('fName').value.trim()||T[n.t].n;n.notes=$('fNotes').value.trim()}
  else{const e=S.edges.find(x=>x.id===sel.id);e.label=$('fName').value.trim();e.as=$('fAsync').checked}
  render();
});
document.addEventListener('keydown',e=>{
  if(e.key==='Escape'&&document.querySelector('.drawer.on')){closeDr();return}
  if($('room').hidden||dlg.open||dx.open||e.target.closest('input,textarea,select'))return;
  if((e.ctrlKey||e.metaKey)&&e.key.toLowerCase()==='z'){e.preventDefault();undo()}
  else if(e.key==='Delete'||e.key==='Backspace'){if(sel){e.preventDefault();delSel()}}
  else if(e.key==='Escape'){pend=null;sel=null;render()}
  else if(e.key==='Enter'&&sel)openEdit();
});
new ResizeObserver(()=>view()).observe(cv);
window.claude?.use?.('sample').then(s=>{sampleFn=s}).catch(()=>{});
stats();setTimeout(()=>{$('splash').classList.add('out');lobby();setTimeout(()=>$('splash').remove(),400)},RM?200:1300);
}
</script>
</body>
</html>
~~~~

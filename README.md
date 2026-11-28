0001  <!DOCTYPE html>
0002  <html lang="en"><head><meta charset="utf-8"><title>Flora: Plant Kingdom Study App</title>
0003  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
0004 
0005  <style>
0006  :root{--bg:#edf2e8;--sf:#fbfdf8;--ink:#15281c;--mut:#5a6e5f;--ac:#2d6a3e;--hi:#b0407a;--ok:#2d6a3e;--no:#b3392f;--ln:#cdd9c6;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
0007  @media (prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#0e1a13;--sf:#162419;--ink:#e2ecdd;--mut:#93a998;--ac:#6fc287;--hi:#e58bba;--ok:#6fc287;--no:#ff8a7d;--ln:#2a3d2f}}
0008  :root[data-theme="dark"]{color-scheme:dark;--bg:#0e1a13;--sf:#162419;--ink:#e2ecdd;--mut:#93a998;--ac:#6fc287;--hi:#e58bba;--ok:#6fc287;--no:#ff8a7d;--ln:#2a3d2f}0009  html{scroll-padding-top:env(safe-area-inset-top,0px)}
0010  *{box-sizing:border-box}
0011  body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 Bitter,Georgia,serif}
0012  header{padding:20px 16px 8px;max-width:760px;margin:auto}
0013  h1{font:700 2rem/1.1 'Familjen Grotesk',system-ui,sans-serif;margin:0;letter-spacing:-.02em}
0014  header p{margin:6px 0 0;color:var(--mut);font-size:.92rem}
0015  nav{position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);z-index:5;display:flex;gap:8px;overflow-x:auto;padding:10px 
16px;max-width:760px;margin:auto;scrollbar-width:none}
0016  body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:10}
0017  nav button{flex:none;font:600 .85rem 'Familjen Grotesk',system-ui,sans-serif;border:1.5px solid 
var(--ln);background:var(--sf);color:var(--ink);border-radius:20px;padding:7px 13px;cursor:pointer}
0018  nav button[aria-current=true]{background:var(--ac);border-color:var(--ac);color:var(--bg)}
0019  button:focus-visible{outline:3px solid var(--hi);outline-offset:2px}
0020  main{max-width:760px;margin:auto;padding:4px 16px 48px}
0021  h2{font:700 1.6rem 'Familjen Grotesk',system-ui,sans-serif;margin:14px 0 4px}
0022  h3{font:700 .95rem 'Familjen Grotesk',system-ui,sans-serif;margin:22px 0 4px;color:var(--ac)}
0023  p{margin:0 0 8px}
0024  .tl{border-left:3px solid var(--ac);padding-left:12px;margin:8px 0}
0025  .pb{border-left:3px solid var(--hi);padding-left:12px;margin:8px 0}
0026  .cur{display:grid;gap:6px;margin:0;padding:0;list-style:none}
0027  .cur li{background:var(--sf);border:1px solid var(--ln);border-radius:8px;padding:8px 12px;font-size:.88rem}
0028  .cur b{font-family:'Familjen Grotesk',system-ui,sans-serif}
0029  .q{background:var(--sf);border:1px solid var(--ln);border-radius:10px;padding:14px;margin:10px 0}
0030  .q .t{font-weight:700;margin-bottom:8px}
0031  .q button{display:block;width:100%;text-align:left;font:inherit;font-size:.92rem;margin:6px 0;padding:9px 12px;border-radius:8px;border:1.5px solid 
var(--ln);background:var(--bg);color:var(--ink);cursor:pointer}
0032  .q button.ok{border-color:var(--ok);background:color-mix(in srgb,var(--ok) 18%,var(--sf))}
0033  .q button.no{border-color:var(--no);background:color-mix(in srgb,var(--no) 16%,var(--sf))}
0034  .why{font-size:.88rem;color:var(--mut);margin-top:6px}
0035  .sc{position:sticky;bottom:0;background:var(--ac);color:var(--bg);font:600 .9rem 'Familjen Grotesk',system-ui,sans-serif;padding:8px 
14px;border-radius:20px;display:inline-block;margin-top:14px}
0036  .th{float:right;font:600 .8rem 'Familjen Grotesk',system-ui,sans-serif;background:none;border:1.5px solid var(--ln);color:var(--ink);border-radius:16px;padding:5px 10px;cursor:pointer}
0037  .f{display:grid;gap:8px;margin:10px 0}.f label{font:600 .85rem 'Familjen Grotesk',system-ui,sans-serif;display:grid;gap:3px}.f input{font:inherit;padding:8px 
10px;border:1.5px solid var(--ln);border-radius:8px;background:var(--sf);color:var(--ink)}.go{font:600 .9rem 'Familjen 
Grotesk',system-ui,sans-serif;background:var(--ac);color:var(--bg);border:0;border-radius:20px;padding:9px 16px;cursor:pointer}.card{background:var(--sf);border:1px solid var(--ln);border-radius:10px;padding:12px;margin:8px 0;white-space:pre-line}.big{min-height:180px;font-size:1.05rem;cursor:pointer;display:flex;align-items:center}.row{display:flex;gap:10px;margin-top:10px}.del{float:right;background:none;border:1px solid 
var(--ln);color:var(--no);border-radius:12px;cursor:pointer;font-size:.8rem}
0038  :root{--bg:#f3f8fc;--sf:#fff;--ink:#0b2540;--mut:#4b6480;--ac:#1769c2;--hi:#e0a800;--ok:#2e8b57;--no:#c2392f;--ln:#cfe0ee;--gr:#2e8b57;--ye:#f7c820}
0039  @media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0a1a2c;--sf:#102a44;--ink:#eaf3fb;--mut:#9ab3cc;--ac:#5aa8ff;--hi:#ffd84a;--ok:#5fd08c;--no:#ff8a7d;--ln:#244563;--gr:#5fd08c;--ye:#ffd84a}}
0040  :root[data-theme="dark"]{--bg:#0a1a2c;--sf:#102a44;--ink:#eaf3fb;--mut:#9ab3cc;--ac:#5aa8ff;--hi:#ffd84a;--ok:#5fd08c;--no:#ff8a7d;--ln:#244563;--gr:#5fd08c;--ye:#ffd84a}
0041  header{border-bottom:4px solid 
var(--ye)}h3{color:var(--gr)}.tl{border-color:var(--gr)}.pb{border-color:var(--ye)}.sc{background:var(--gr);color:#fff}h1{color:var(--ac)}
0042  #bar{display:flex;gap:8px;align-items:center;flex-wrap:wrap;padding:6px 16px 0;max-width:760px;margin:auto}#bar select,.f select,.f textarea{font:inherit;padding:7px9px;border:1.5px solid var(--ln);border-radius:8px;background:var(--sf);color:var(--ink)}
0043  .ov{position:fixed;inset:0;background:var(--bg);z-index:20;display:flex;align-items:center;justify-content:center;padding:calc(16px + env(safe-area-inset-top,0px)) 16px;overflow:auto}.ov:empty{display:none}.box{max-width:420px;width:100%}
0044  nav button{font-size:1.25rem;padding:5px 11px}.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(100px,1fr));gap:10px;margin-top:14px}.tile{display:flex;flex-direction:column;align-items:center;gap:6px;padding:14px 6px;border:1.5px solid var(--ln);border-bottom:4px solid 
var(--ye);border-radius:14px;background:var(--sf);color:var(--ink);font:600 .8rem/1.2 'Familjen Grotesk',system-ui,sans-serif;text-align:center;cursor:pointer}.tile span{font-size:2.1rem}
0045  .chb{display:block;width:100%;text-align:left;font:600 .95rem 'Familjen 
Grotesk',system-ui,sans-serif;background:none;border:0;color:var(--ink);cursor:pointer;padding:4px 

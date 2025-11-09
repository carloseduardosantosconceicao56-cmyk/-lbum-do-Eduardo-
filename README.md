<!doctype html>

<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Álbum do Eduardo — Rumo ao 50K</title>
  <meta name="description" content="Álbum digital interativo do Eduardo - abra pacotes e colecione figurinhas!">
  <style>
    /* ===== Reset & Base ===== */
    :root{
      --bg:#071029;
      --panel:#0b1a2b;
      --accent:#12a0ff;
      --slime:#1ea6ff;
      --card:#0f1724;
      --glass: rgba(255,255,255,0.06);
      --white-weak: rgba(255,255,255,0.9);
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;background:linear-gradient(180deg,#041027 0%, #071029 60%);color:var(--white-weak);-webkit-font-smoothing:antialiased}
    .app{max-width:920px;margin:0 auto;padding:18px}/* ===== Header / Capa ===== */
.cover{display:flex;gap:12px;align-items:center;background:linear-gradient(135deg,#07223a 0%, #0a2e4a 100%);border-radius:14px;padding:14px}
.cover .left{width:92px;height:92px;border-radius:12px;background:linear-gradient(135deg,#0ea5ff,#7dd3fc);display:flex;align-items:center;justify-content:center;font-weight:700;color:#01203a}
.cover h1{font-size:18px;margin:0}
.cover p{margin:4px 0 0;font-size:13px;opacity:0.9}

/* ===== Controls ===== */
.controls{display:flex;gap:10px;margin-top:12px}
.btn{background:linear-gradient(90deg,var(--accent),#7dd3fc);color:#021422;padding:10px 14px;border-radius:10px;border:0;font-weight:700;box-shadow:0 6px 18px rgba(0,0,0,0.4);}
.btn.secondary{background:transparent;color:var(--white-weak);border:1px solid rgba(255,255,255,0.06)}

/* ===== Pack Modal ===== */
.modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;padding:20px}
.modal.open{display:flex}
.packWrap{width:92%;max-width:420px;background:linear-gradient(180deg,#062439,#08324b);border-radius:16px;padding:18px;position:relative;overflow:hidden}
.slime{position:absolute;left:-10%;top:-30%;width:120%;height:160%;background:radial-gradient(circle at 20% 30%, rgba(255,255,255,0.12), transparent 10%), linear-gradient(180deg,var(--slime), #28c0ff);transform:rotate(-12deg);filter:blur(8px);opacity:0.95;z-index:0;animation:slimeFlow 1.2s ease-in-out}
@keyframes slimeFlow{0%{transform:translateY(-80%) rotate(-12deg);opacity:0}40%{transform:translateY(0) rotate(-12deg);opacity:1}100%{transform:translateY(0) rotate(-12deg);opacity:1}}
.pack{position:relative;z-index:2;background:linear-gradient(180deg,#0fb5ff 0%, #0077b3 100%);height:140px;border-radius:12px;display:flex;align-items:center;justify-content:center;color:#03222f;font-weight:800;font-size:20px;box-shadow:0 20px 45px rgba(0,0,0,0.45), inset 0 -6px 20px rgba(0,0,0,0.15)}
.pack img{max-height:110px}

/* reveal area */
.reveals{display:flex;gap:12px;justify-content:center;margin-top:14px}
.slot{width:120px;height:160px;border-radius:10px;background:linear-gradient(180deg,#091826,#0b2736);display:flex;align-items:center;justify-content:center;overflow:hidden;position:relative}
.slot img{max-width:100%;max-height:100%;transform-origin:center;transition:transform .45s ease, opacity .45s ease}
.slot.locked{filter:grayscale(40%) brightness(.7)}
.slot.revealed img{transform:rotateY(0);opacity:1}
.slot .placeholder{font-size:12px;color:rgba(255,255,255,0.55)}

/* ===== Album pages ===== */
.album{margin-top:18px;background:linear-gradient(180deg,#071028,#07172a);border-radius:12px;padding:12px}
.pager{display:flex;gap:8px;align-items:center;justify-content:space-between}
.pages{display:flex;gap:12px;overflow:hidden;margin-top:12px}
.page{min-width:100%;transition:transform .6s cubic-bezier(.2,.9,.3,1);display:flex;gap:12px;}
.slotGrid{display:grid;grid-template-columns:1fr 1fr;gap:12px;width:100%}
.albumSlot{height:180px;border-radius:10px;background:linear-gradient(135deg,#0b1b2a,#072033);display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden}
.albumSlot img{max-width:100%;max-height:100%}
.pageIndicator{font-size:13px;opacity:0.85}

/* ===== Footer / small ===== */
footer{margin-top:18px;font-size:12px;opacity:0.8;text-align:center}

/* ===== Responsive ===== */
@media (max-width:600px){
  .slot{width:100px;height:140px}
  .albumSlot{height:140px}
  .pack{height:120px;font-size:18px}
}

  </style>
</head>
<body>
  <div class="app">
    <div class="cover">
      <div class="left">EDU</div>
      <div>
        <h1>Álbum do Eduardo — Rumo ao 50K</h1>
        <p>Colecione todas as figurinhas e complete o álbum do Eduardo!</p>
      </div>
    </div><div class="controls">
  <button class="btn" id="openPackBtn">📦 Inserir código e abrir pacote</button>
  <button class="btn secondary" id="viewAlbumBtn">📖 Ver Álbum</button>
</div>

<!-- Modal / Pack -->
<div class="modal" id="packModal" aria-hidden="true">
  <div class="packWrap">
    <div class="slime" id="slime"></div>
    <div class="pack" id="packFace">Pacote do Eduardo</div>

    <div style="text-align:center;margin-top:10px">
      <input id="codeInput" placeholder="Digite o código aqui" style="width:70%;padding:10px;border-radius:8px;border:0;outline:none;background:#062b3f;color:#dff6ff;font-weight:700" />
      <button class="btn" id="redeemBtn">OK</button>
    </div>

    <div class="reveals" id="revealsArea" style="display:none">
      <div class="slot" id="r1"><div class="placeholder">?</div></div>
      <div class="slot" id="r2"><div class="placeholder">?</div></div>
    </div>

    <div style="display:flex;justify-content:center;gap:10px;margin-top:12px">
      <button class="btn secondary" id="closePack">Fechar</button>
    </div>
  </div>
</div>

<!-- Album area -->
<div class="album" id="albumArea">
  <div class="pager">
    <div class="pageIndicator">Página <span id="currentPage">1</span> / <span id="totalPages">5</span></div>
    <div style="display:flex;gap:8px">
      <button class="btn secondary" id="prevPage">◀</button>
      <button class="btn secondary" id="nextPage">▶</button>
    </div>
  </div>

  <div class="pages" id="pagesWrap">
    <!-- pages injected by JS -->
  </div>
</div>

<footer>Coloque suas imagens em uma pasta <code>images/figurinha1.png ... figurinha10.png</code> e abra este arquivo no navegador do celular.</footer>

  </div>  <script>
    /* ===== Configurações ===== */
    const CODES = [
      'EDU2012KS',
      'EDUARDO2.01',
      '2EDUARDO.0',
      '&DUARDO5',
      'DUARDO5920'
    ];
    const TOTAL_STICKERS = 10; // figurinha1.png ... figurinha10.png
    const STICKER_PATH = i => `images/figurinha${i}.png`; // change path if needed
    const STORAGE_KEY = 'album_eduardo_collected';

    /* ===== State ===== */
    let collected = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]'); // array of indices 1..10
    let currentPage = 0; // 0..4

    /* ===== Helpers ===== */
    const $ = id => document.getElementById(id);
    function saveState(){ localStorage.setItem(STORAGE_KEY, JSON.stringify(collected)); }
    function uniqueRandom(exclude=[], count=1){
      const pool = [];
      for(let i=1;i<=TOTAL_STICKERS;i++) if(!exclude.includes(i)) pool.push(i);
      const chosen = [];
      while(chosen.length<count && pool.length){
        const idx = Math.floor(Math.random()*pool.length);
        chosen.push(pool.splice(idx,1)[0]);
      }
      return chosen;
    }

    /* ===== UI: Album pages ===== */
    const pagesWrap = $('pagesWrap');
    const totalPages = Math.ceil(TOTAL_STICKERS/2);
    $('totalPages').textContent = totalPages;

    function renderPages(){
      pagesWrap.innerHTML = '';
      for(let p=0;p<totalPages;p++){
        const page = document.createElement('div'); page.className='page';
        const grid = document.createElement('div'); grid.className='slotGrid';
        const start = p*2+1;
        for(let i=0;i<2;i++){
          const idx = start + i;
          const slot = document.createElement('div'); slot.className='albumSlot';
          if(idx<=TOTAL_STICKERS){
            if(collected.includes(idx)){
              const img = document.createElement('img'); img.src=STICKER_PATH(idx); img.alt='Figurinha '+idx; slot.appendChild(img);
            } else {
              const ph = document.createElement('div'); ph.style.opacity='.6'; ph.textContent = 'Vazio'; slot.appendChild(ph);
            }
          }
          grid.appendChild(slot);
        }
        page.appendChild(grid);
        pagesWrap.appendChild(page);
      }
      updatePagePosition();
    }

    function updatePagePosition(){
      const pages = document.querySelectorAll('.page');
      pages.forEach((pg, i)=> pg.style.transform = `translateX(${(i-currentPage)*100}%)`);
      $('currentPage').textContent = currentPage+1;
    }

    /* ===== Pack modal logic ===== */
    const packModal = $('packModal');
    const openPackBtn = $('openPackBtn');
    const viewAlbumBtn = $('viewAlbumBtn');
    const redeemBtn = $('redeemBtn');
    const codeInput = $('codeInput');
    const revealsArea = $('revealsArea');
    const r1 = $('r1'); const r2 = $('r2');
    const closePack = $('closePack');

    openPackBtn.addEventListener('click', ()=>{
      packModal.classList.add('open');
      packModal.setAttribute('aria-hidden','false');
      revealsArea.style.display='none';
      codeInput.value='';
      r1.innerHTML='<div class="placeholder">?</div>';
      r2.innerHTML='<div class="placeholder">?</div>';
    });
    closePack.addEventListener('click', ()=>{ packModal.classList.remove('open'); packModal.setAttribute('aria-hidden','true'); });
    viewAlbumBtn.addEventListener('click', ()=>{ window.scrollTo({top:document.getElementById('albumArea').offsetTop,behavior:'smooth'}) });

    redeemBtn.addEventListener('click', ()=>{
      const code = (codeInput.value||'').trim();
      if(!code){ alert('Digite um código válido.'); return; }
      if(!CODES.includes(code)){
        alert('Código inválido.'); return;
      }
      // disable input while anim
      redeemBtn.disabled=true; codeInput.disabled=true;
      // play slime animation
      document.getElementById('slime').style.animation='slimeFlow 1s ease-in-out';
      setTimeout(()=>{
        // choose 2 random stickers (allow duplicates if all collected)
        const choice = uniqueRandom([],2);
        // if pool less than 2 (already collected most), allow duplicates from full set
        if(choice.length<2){
          while(choice.length<2){ choice.push(Math.floor(Math.random()*TOTAL_STICKERS)+1); }
        }
        revealsArea.style.display='flex';
        // reveal first
        revealStickerInSlot(r1, choice[0], ()=>{
          // then second
          revealStickerInSlot(r2, choice[1], ()=>{
            // add to collected (push if not exist)
            [choice[0],choice[1]].forEach(i=>{ if(!collected.includes(i)) collected.push(i); });
            saveState(); renderPages();
            redeemBtn.disabled=false; codeInput.disabled=false;
          });
        });
      },900);
    });

    function revealStickerInSlot(slotEl, stickerIndex, cb){
      slotEl.classList.remove('revealed');
      slotEl.innerHTML = '';
      const img = document.createElement('img'); img.src=STICKER_PATH(stickerIndex); img.alt='Fig '+stickerIndex; img.style.opacity='0'; img.style.transform='rotateY(90deg)';
      slotEl.appendChild(img);
      setTimeout(()=>{ img.style.transform='rotateY(0)'; img.style.opacity='1'; slotEl.classList.add('revealed');
        // small glow pulse
        slotEl.animate([{boxShadow:'0 0 0px rgba(30,166,255,0.0)'},{boxShadow:'0 10px 30px rgba(30,166,255,0.25)'}],{duration:700,iterations:1});
        setTimeout(cb,700);
      },200);
    }

    /* ===== Page controls ===== */
    $('prevPage').addEventListener('click', ()=>{ if(currentPage>0) currentPage--; updatePagePosition(); });
    $('nextPage').addEventListener('click', ()=>{ if(currentPage<totalPages-1) currentPage++; updatePagePosition(); });

    /* ===== Init ===== */
    renderPages();

    /* ===== Touch / Mobile helpers: swipe to change page ===== */
    let startX=0;
    pagesWrap.addEventListener('touchstart', e=> startX = e.touches[0].clientX);
    pagesWrap.addEventListener('touchend', e=>{
      const dx = (e.changedTouches[0].clientX - startX);
      if(dx>40 && currentPage>0) currentPage--;
      else if(dx<-40 && currentPage<totalPages-1) currentPage++;
      updatePagePosition();
    });

    /* ===== Accessibility: close modal on outside click ===== */
    packModal.addEventListener('click', e=>{ if(e.target===packModal) { packModal.classList.remove('open'); packModal.setAttribute('aria-hidden','true'); } });

    /* ===== Quick debug helper: show collected in console ===== */
    window.getCollected = ()=>collected.slice();
  </script></body>
</html>

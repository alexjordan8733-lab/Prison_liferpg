<!-- === Hacker / Debug Tools (colle ceci à la fin du script principal) === -->
<script>
// === HACKER MODE - outils de debug pour TON jeu original ===
// NOTE: Ne sert que pour ton propre prototype. N'utilise pas pour cracker des jeux commerciaux.

(function(){
  // --- utilitaires ---
  function $(id){ return document.getElementById(id); }
  function addLog(msg){ 
    if(typeof log === 'function') log('[HACK] '+msg); 
    else console.log('[HACK] '+msg);
  }

  // --- créer le panneau hacker (overlay) ---
  const panel = document.createElement('div');
  panel.id = 'hackPanel';
  Object.assign(panel.style, {
    position:'fixed', right:'12px', bottom:'80px', width:'320px', maxWidth:'90vw',
    background:'#071129', color:'#e6eef6', padding:'12px', borderRadius:'12px', zIndex:9999,
    boxShadow:'0 10px 30px rgba(0,0,0,.6)', display:'none', fontSize:'14px', gap:'8px'
  });
  panel.innerHTML = `
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
      <strong>Hacker Mode</strong>
      <button id="hackClose" style="background:#1f2937;color:#fff;border:none;padding:6px;border-radius:6px;cursor:pointer">✕</button>
    </div>
    <div style="display:grid;gap:8px">
      <div style="display:flex;gap:8px">
        <button class="hackBtn" data-action="toggleInfinite">Toggle Argent ∞</button>
        <button class="hackBtn" data-action="giveMoney">+ $10000</button>
      </div>
      <div style="display:flex;gap:8px">
        <button class="hackBtn" data-action="unlockAll">Débloquer tout</button>
        <button class="hackBtn" data-action="maxStats">Max Stats</button>
      </div>
      <div style="display:flex;gap:8px">
        <button class="hackBtn" data-action="exportSave">Export Save</button>
        <button class="hackBtn" data-action="importSave">Import Save</button>
      </div>
      <div style="display:flex;gap:8px">
        <button class="hackBtn" data-action="resetGame">Reset Game</button>
        <button class="hackBtn" data-action="healAll">Heal All</button>
      </div>
      <textarea id="hackImport" placeholder="Colle ici JSON pour import" style="width:100%;height:80px;background:#031026;color:#e6eef6;border-radius:8px;padding:8px;border:none"></textarea>
    </div>
  `;
  document.body.appendChild(panel);

  // --- actions (réutilisent les fonctions déjà présentes si possible) ---
  function toggleInfinite(){
    state.infiniteMoney = !state.infiniteMoney;
    if($('infiniteMoney')) $('infiniteMoney').checked = state.infiniteMoney;
    renderMoney();
    addLog('Argent infini ' + (state.infiniteMoney ? 'ON' : 'OFF'));
    saveGame();
  }
  function giveMoney(amount=10000){
    if(state.infiniteMoney){ addLog('Argent infini déjà activé — forcer ajout'); }
    state.money = (typeof state.money === 'number' ? state.money : 0) + amount;
    renderMoney();
    addLog('Ajouté $' + amount);
    saveGame();
  }
  function unlockAllChars(){
    characters.forEach(c=> c.unlocked = true);
    renderCharacters();
    addLog('Tous les persos débloqués');
    saveGame();
  }
  function maxStatsAll(){
    characters.forEach(c=>{
      c.maxHp = c.maxHp || c.hp || 100;
      c.hp = c.maxHp;
      c.atk = Math.max(c.atk || 1, 999);
      c.def = Math.max(c.def || 1, 999);
    });
    renderSelected(); renderCharacters();
    addLog('Stats mises au max');
    saveGame();
  }
  function healAll(){
    characters.forEach(c=> { c.hp = c.maxHp || (c.hp || 100); });
    renderSelected(); renderCharacters();
    addLog('Tous soignés');
    saveGame();
  }
  function exportSave(){
    try{
      const raw = localStorage.getItem('plrpg_save_v1') || JSON.stringify({state,chars:characters});
      const blob = new Blob([raw], {type:'application/json'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = 'plrpg_save.json'; document.body.appendChild(a); a.click(); a.remove();
      addLog('Save exportée');
    }catch(e){ addLog('Export failed: '+e.message); }
  }
  function importSave(){
    const txt = $('hackImport').value.trim();
    if(!txt){ addLog('Colle d’abord le JSON dans la zone d’import.'); return; }
    try{
      const data = JSON.parse(txt);
      // si la structure est la bonne, on fusionne
      if(data.state){
        if(typeof data.state.money === 'number') state.money = data.state.money;
        state.infiniteMoney = !!data.state.infiniteMoney;
        state.selectedCharId = data.state.selectedCharId || state.selectedCharId;
      }
      if(Array.isArray(data.chars)){
        data.chars.forEach(sc => {
          const c = characters.find(x=>x.id===sc.id);
          if(c){
            if(typeof sc.hp === 'number') c.hp = sc.hp;
            if(typeof sc.atk === 'number') c.atk = sc.atk;
            if(typeof sc.def === 'number') c.def = sc.def;
            c.unlocked = !!sc.unlocked;
            if(sc.maxHp) c.maxHp = sc.maxHp;
          }
        });
      }
      renderAll();
      saveGame();
      addLog('Importation terminée');
    }catch(e){
      addLog('JSON invalide: '+e.message);
    }
  }
  function resetEverything(){
    if(!confirm('Réinitialiser le jeu ? Cette action est irréversible.')) return;
    if(typeof resetGame === 'function') resetGame();
    else { localStorage.removeItem('plrpg_save_v1'); location.reload(); }
  }

  // --- liaison boutons ---
  panel.querySelector('#hackClose').addEventListener('click', ()=> panel.style.display='none');
  panel.querySelectorAll('.hackBtn').forEach(btn=>{
    btn.addEventListener('click', ()=>{
      const act = btn.dataset.action;
      if(act === 'toggleInfinite') toggleInfinite();
      if(act === 'giveMoney') giveMoney(10000);
      if(act === 'unlockAll') unlockAllChars();
      if(act === 'maxStats') maxStatsAll();
      if(act === 'exportSave') exportSave();
      if(act === 'importSave') importSave();
      if(act === 'resetGame') resetEverything();
      if(act === 'healAll') healAll();
    });
  });

  // --- raccourci: triple tap bottom-right pour ouvrir (utile sur mobile) ---
  let taps = 0, tLast = 0;
  document.addEventListener('touchend', function(e){
    const now = Date.now();
    // obtenir coordonnées du dernier touch
    const t = e.changedTouches && e.changedTouches[0];
    if(t){
      const vw = Math.max(document.documentElement.clientWidth || 0, window.innerWidth || 0);
      const vh = Math.max(document.documentElement.clientHeight || 0, window.innerHeight || 0);
      // zone bottom-right (20% x 20%)
      const zoneX = vw * 0.8, zoneY = vh * 0.8;
      if(t.clientX >= zoneX && t.clientY >= zoneY){
        if(now - tLast < 400) taps++; else taps = 1;
        tLast = now;
        if(taps >= 3){
          panel.style.display = panel.style.display === 'none' ? 'block' : 'none';
          addLog('Hacker panel toggled');
          taps = 0;
        }
      } else {
        taps = 0;
      }
    }
  }, {passive:true});

  // --- alternative: long-press sur le bouton Save (si présent) ---
  const saveBtn = document.getElementById('saveBtn');
  if(saveBtn){
    let timer = null;
    saveBtn.addEventListener('touchstart', ()=> { timer = setTimeout(()=> panel.style.display='block', 700); }, {passive:true});
    saveBtn.addEventListener('touchend', ()=> { clearTimeout(timer); }, {passive:true});
    saveBtn.addEventListener('mousedown', ()=> { timer = setTimeout(()=> panel.style.display='block', 700); });
    saveBtn.addEventListener('mouseup', ()=> { clearTimeout(timer); });
  }

  // expose utile pour console dev
  window.__HACK = { toggleInfinite, giveMoney, unlockAllChars, maxStatsAll, exportSave, importSave, resetEverything, panel };

  // petit style pour boutons
  const style = document.createElement('style');
  style.textContent = `
    #hackPanel .hackBtn{ background:#1f6feb; color:#fff; border:none; padding:8px 10px; border-radius:8px; cursor:pointer; font-weight:700;}
    #hackPanel .hackBtn:hover{ filter:brightness(.95) }
  `;
  document.head.appendChild(style);

  addLog('Hacker tools initialisés — triple-tap coin bas-droite pour ouvrir.');
})();
</script>


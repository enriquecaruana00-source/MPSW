(function(){
  'use strict';

  // ---------- Config ----------
  var REPORT_EMAIL = "YOUR-EMAIL@example.com"; // TODO: replace with your real email before publishing

  // ---------- State ----------
  var DB = null;
  var activeCat = "home"; // 'home' shows all-category tab picker state; specific key = one category
  var activeTab = "police";
  var query = "";
  var view = "home"; // home | favorites | recent
  var favorites = loadJSON('mps_favorites', []);
  var recents = loadJSON('mps_recents', []);

  // ---------- Utilities ----------
  function loadJSON(key, fallback){
    try{ var v = localStorage.getItem(key); return v ? JSON.parse(v) : fallback; }catch(e){ return fallback; }
  }
  function saveJSON(key, val){
    try{ localStorage.setItem(key, JSON.stringify(val)); }catch(e){}
  }
  function escapeHTML(str){
    return String(str).replace(/[&<>"']/g, function(c){
      return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];
    });
  }
  // Fold Maltese-specific letters (and general diacritics) to plain Latin so
  // "Zebbug" matches "Żebbuġ", "Ghajnsielem" matches "Għajnsielem", etc.
  var MALTESE_MAP = { 'ż':'z','Ż':'z','ġ':'g','Ġ':'g','ħ':'h','Ħ':'h','ċ':'c','Ċ':'c' };
  function foldText(str){
    if(!str) return '';
    var s = String(str);
    var out = '';
    for(var i=0;i<s.length;i++){
      var ch = s[i];
      out += MALTESE_MAP[ch] !== undefined ? MALTESE_MAP[ch] : ch;
    }
    // strip remaining combining diacritics (accents on non-Maltese letters)
    out = out.normalize('NFD').replace(/[\u0300-\u036f]/g, '');
    return out.toLowerCase();
  }
  function debounce(fn, ms){
    var t;
    return function(){
      var args = arguments, ctx = this;
      clearTimeout(t);
      t = setTimeout(function(){ fn.apply(ctx, args); }, ms);
    };
  }

  // ---------- DOM refs ----------
  var el = {};
  function grab(){
    ['tabs','search','clearSearch','categoryNote','categorySite','resultCount','grid','emptyState',
     'loadingState','bannerRow','detailOverlay','detailPanel','helpOverlay','helpBtn','helpBtn2',
     'closeHelp','themeToggle','textSizeUp','textSizeDown','printBtn','sharePageBtn','reportBtn',
     'bottomNav','stickyControls','disclaimer'].forEach(function(id){ el[id] = document.getElementById(id); });
  }

  // ---------- Theme & text size ----------
  function initTheme(){
    var saved = localStorage.getItem('mps_theme');
    var theme = saved || 'auto';
    applyTheme(theme);
  }
  function applyTheme(theme){
    if(theme === 'auto'){
      var prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
      document.body.setAttribute('data-theme', prefersDark ? 'dark' : 'light');
    } else {
      document.body.setAttribute('data-theme', theme);
    }
    localStorage.setItem('mps_theme', theme);
  }
  function toggleTheme(){
    var current = document.body.getAttribute('data-theme');
    applyTheme(current === 'dark' ? 'light' : 'dark');
  }
  function initTextSize(){
    var scale = parseFloat(localStorage.getItem('mps_textscale') || '1');
    document.documentElement.style.setProperty('--scale', scale);
  }
  function bumpTextSize(delta){
    var scale = parseFloat(localStorage.getItem('mps_textscale') || '1');
    scale = Math.min(1.35, Math.max(0.85, scale + delta));
    document.documentElement.style.setProperty('--scale', scale);
    localStorage.setItem('mps_textscale', scale);
  }

  // ---------- Data loading ----------
  function loadData(){
    if(window.__MPS_EMBEDDED_DATA){
      DB = window.__MPS_EMBEDDED_DATA;
      el.loadingState.style.display = 'none';
      el.disclaimer.textContent = DB.meta.disclaimer;
      buildTabs();
      render();
      return;
    }
    el.loadingState.style.display = 'block';
    fetch('data.json', {cache: 'no-cache'})
      .then(function(r){
        if(!r.ok) throw new Error('HTTP ' + r.status);
        return r.json();
      })
      .then(function(json){
        DB = json;
        el.loadingState.style.display = 'none';
        el.disclaimer.textContent = json.meta.disclaimer;
        buildTabs();
        render();
      })
      .catch(function(err){
        el.loadingState.textContent = 'Could not load the directory data (data.json). If you opened this file directly from your computer, that\'s expected — browsers block local file loads for security. Serve this folder over HTTP (e.g. host it on Netlify, GitHub Pages, or run a local server) and it will work.';
      });
  }

  // ---------- Tabs ----------
  function buildTabs(){
    el.tabs.innerHTML = '';
    var keys = Object.keys(DB.categories);
    keys.forEach(function(key){
      var cat = DB.categories[key];
      var count = DB.items.filter(function(i){ return i.category === key; }).length;
      var btn = document.createElement('button');
      btn.className = 'tab' + (activeTab === key && !query ? ' active' : '');
      btn.setAttribute('role','tab');
      btn.setAttribute('aria-selected', activeTab === key && !query ? 'true' : 'false');
      btn.innerHTML = escapeHTML(cat.label) + ' <span class="n">' + count + '</span>';
      btn.onclick = function(){
        activeTab = key; query = ''; el.search.value=''; el.clearSearch.style.display='none';
        view = 'home'; updateBottomNav();
        render();
        window.scrollTo({top:0, behavior:'smooth'});
      };
      el.tabs.appendChild(btn);
    });
  }

  // ---------- Search matching ----------
  function itemHaystack(item){
    return [item.name, item.locality, item.address, (item.phones||[]).join(' '), item.notes, item.serves]
      .filter(Boolean).join(' ');
  }
  function matches(item, q){
    if(!q) return true;
    var hay = foldText(itemHaystack(item));
    var needle = foldText(q);
    return hay.indexOf(needle) !== -1;
  }
  function highlight(text, q){
    if(!q || !text) return escapeHTML(text || '');
    var folded = foldText(text);
    var needle = foldText(q);
    var idx = folded.indexOf(needle);
    if(idx === -1) return escapeHTML(text);
    var before = text.slice(0, idx), match = text.slice(idx, idx + needle.length), after = text.slice(idx + needle.length);
    return escapeHTML(before) + '<mark>' + escapeHTML(match) + '</mark>' + escapeHTML(after);
  }

  // ---------- Rendering ----------
  function currentItems(){
    if(view === 'favorites'){
      return DB.items.filter(function(i){ return favorites.indexOf(i.id) !== -1; });
    }
    if(view === 'recent'){
      return recents.map(function(id){ return DB.items.find(function(i){ return i.id === id; }); }).filter(Boolean);
    }
    var searching = query.trim().length > 0;
    if(searching){
      return DB.items.filter(function(i){ return matches(i, query); });
    }
    return DB.items.filter(function(i){ return i.category === activeTab; });
  }

  function render(){
    if(!DB) return;
    var searching = query.trim().length > 0 && view === 'home';
    el.tabs.style.display = (view === 'home') ? 'flex' : 'none';

    if(view === 'favorites'){
      el.categoryNote.textContent = 'Services you\'ve starred. Saved on this device only.';
      el.categorySite.innerHTML = '';
    } else if(view === 'recent'){
      el.categoryNote.textContent = 'The last services you opened, most recent first.';
      el.categorySite.innerHTML = '';
    } else if(searching){
      el.categoryNote.textContent = 'Searching across all categories for "' + query.trim() + '".';
      el.categorySite.innerHTML = '';
    } else {
      var cat = DB.categories[activeTab];
      el.categoryNote.textContent = cat.note;
      el.categorySite.innerHTML = cat.website ? ('Official: <a href="'+escapeHTML(cat.website)+'" target="_blank" rel="noopener noreferrer">'+escapeHTML(cat.website.replace('https://',''))+' ↗</a>') : '';
    }

    buildTabs(); // refresh active states
    var items = currentItems();
    if(view === 'recent') { /* keep original recency order */ }
    else if(!searching) { /* category order as authored */ }

    el.resultCount.textContent = items.length + (searching ? ' results across all categories' : ' shown');
    el.grid.innerHTML = '';
    el.emptyState.style.display = items.length ? 'none' : 'block';

    items.forEach(function(item){
      var card = document.createElement('div');
      card.className = 'card';
      card.tabIndex = 0;
      card.setAttribute('role','button');
      card.setAttribute('aria-label', item.name + ', ' + item.locality);
      var is24 = item.hours && /24/.test(item.hours);
      var isFav = favorites.indexOf(item.id) !== -1;
      var catLabel = (view !== 'home' || searching) ? (' · <span class="card-cat">' + escapeHTML(DB.categories[item.category].label) + '</span>') : '';
      card.innerHTML =
        (is24 ? '<span class="badge-24">24H</span>' : '') +
        '<div class="card-top">' +
          '<div>' +
            '<div class="card-locality">' + highlight(item.locality, query) + catLabel + '</div>' +
            '<div class="card-name">' + highlight(item.name, query) + '</div>' +
          '</div>' +
          '<button class="favstar' + (isFav ? ' on' : '') + '" aria-label="' + (isFav ? 'Remove from favourites' : 'Add to favourites') + '" data-id="' + item.id + '">' + (isFav ? '★' : '☆') + '</button>' +
        '</div>' +
        '<div class="card-meta">' + (item.phones && item.phones.length ? highlight(item.phones.join(' · '), query) : 'No public line listed') + '</div>';

      card.addEventListener('click', function(e){
        if(e.target.closest('.favstar')) return;
        openDetail(item);
      });
      card.addEventListener('keydown', function(e){ if(e.key==='Enter') openDetail(item); });
      card.querySelector('.favstar').addEventListener('click', function(e){
        e.stopPropagation();
        toggleFavorite(item.id);
      });
      el.grid.appendChild(card);
    });
  }

  function toggleFavorite(id){
    var idx = favorites.indexOf(id);
    if(idx === -1) favorites.push(id); else favorites.splice(idx,1);
    saveJSON('mps_favorites', favorites);
    render();
    if(document.getElementById('detailOverlay').classList.contains('open')){
      var item = DB.items.find(function(i){ return i.id === id; });
      if(item) openDetail(item);
    }
  }

  function pushRecent(id){
    recents = recents.filter(function(r){ return r !== id; });
    recents.unshift(id);
    recents = recents.slice(0, 20);
    saveJSON('mps_recents', recents);
  }

  // ---------- Detail modal ----------
  function openDetail(item){
    pushRecent(item.id);
    var isFav = favorites.indexOf(item.id) !== -1;
    var html = '<div class="detail-head">' +
      '<div><div class="detail-locality">' + escapeHTML(item.locality) + ' · ' + escapeHTML(DB.categories[item.category].label) + '</div>' +
      '<h2 class="detail-name" id="detailName">' + escapeHTML(item.name) + '</h2></div>' +
      '<div style="display:flex;gap:4px;">' +
      '<button class="favstar' + (isFav?' on':'') + '" id="detailFav" aria-label="Toggle favourite">' + (isFav?'★':'☆') + '</button>' +
      '<button class="closebtn" id="detailClose" aria-label="Close">✕</button>' +
      '</div></div><div class="detail-body">';

    if(item.address){
      html += '<div class="field"><div class="field-label">Address</div><div class="field-value">' + escapeHTML(item.address) +
        '<div class="chiprow"><button class="chip" id="copyAddr">⧉ Copy address</button></div></div></div>';
    }
    if(item.phones && item.phones.length){
      html += '<div class="field"><div class="field-label">Phone</div><div class="field-value phones">';
      item.phones.forEach(function(p, idx){
        var digits = p.replace(/\s/g,'');
        var tel = digits.length <= 4 ? digits : '+356' + digits;
        html += '<div class="phone-row"><a href="tel:'+tel+'">' + escapeHTML(p) + '</a>' +
          '<button class="chip copyphone" data-phone="'+escapeHTML(p)+'">⧉ Copy</button></div>';
      });
      html += '</div></div>';
    } else {
      html += '<div class="field"><div class="field-label">Phone</div><div class="field-value">Not publicly listed — call 112 (emergency) or 2122 4001 (police control room).</div></div>';
    }
    if(item.hours){
      html += '<div class="field"><div class="field-label">Hours</div><div class="field-value">' + escapeHTML(item.hours) + '</div></div>';
    }
    if(item.serves){
      html += '<div class="field"><div class="field-label">Serves</div><div class="field-value">' + escapeHTML(item.serves) + '</div></div>';
    }
    if(item.website){
      html += '<div class="field"><div class="field-label">Website</div><div class="field-value"><a href="'+escapeHTML(item.website)+'" target="_blank" rel="noopener noreferrer">'+escapeHTML(item.website.replace('https://',''))+' ↗</a></div></div>';
    }
    if(item.notes){
      html += '<div class="field"><div class="field-label">Note</div><div class="field-value">' + escapeHTML(item.notes) + '</div></div>';
    }
    html += '<div class="field"><div class="field-label">Accessibility</div><div class="field-value">Not independently confirmed for this listing — contact ahead if you have specific access needs.</div></div>';
    html += '</div>';

    var mapQuery = encodeURIComponent((item.address ? item.address : item.name + ', ' + item.locality) + ', Malta');
    html += '<div class="actionrow">' +
      '<button class="actionbtn" id="openMaps">📍 Open in Maps</button>' +
      '<button class="actionbtn secondary" id="shareItem">↗ Share</button>' +
      '</div>';

    el.detailPanel.innerHTML = html;
    el.detailPanel.dataset.mapUrl = 'https://www.google.com/maps/search/?api=1&query=' + mapQuery;
    el.detailOverlay.classList.add('open');

    document.getElementById('detailClose').onclick = closeDetail;
    document.getElementById('detailFav').onclick = function(){ toggleFavorite(item.id); };
    var copyAddr = document.getElementById('copyAddr');
    if(copyAddr) copyAddr.onclick = function(){ copyToClipboard(item.address, copyAddr); };
    document.querySelectorAll('.copyphone').forEach(function(btn){
      btn.onclick = function(){ copyToClipboard(btn.dataset.phone, btn); };
    });
    document.getElementById('openMaps').onclick = function(){ window.open(el.detailPanel.dataset.mapUrl, '_blank', 'noopener,noreferrer'); };
    document.getElementById('shareItem').onclick = function(){ shareItem(item); };

    document.getElementById('detailFav').focus();
  }
  function closeDetail(){ el.detailOverlay.classList.remove('open'); }

  function copyToClipboard(text, btn){
    var done = function(){
      var original = btn.textContent;
      btn.textContent = '✓ Copied';
      btn.classList.add('copied');
      setTimeout(function(){ btn.textContent = original; btn.classList.remove('copied'); }, 1500);
    };
    if(navigator.clipboard && navigator.clipboard.writeText){
      navigator.clipboard.writeText(text).then(done).catch(function(){ fallbackCopy(text); done(); });
    } else {
      fallbackCopy(text); done();
    }
  }
  function fallbackCopy(text){
    var ta = document.createElement('textarea');
    ta.value = text; ta.style.position='fixed'; ta.style.opacity='0';
    document.body.appendChild(ta); ta.select();
    try{ document.execCommand('copy'); }catch(e){}
    document.body.removeChild(ta);
  }
  function shareItem(item){
    var text = item.name + ' — ' + (item.phones && item.phones.length ? item.phones.join(', ') : 'see directory') + (item.address ? ' — ' + item.address : '');
    if(navigator.share){
      navigator.share({ title: item.name, text: text }).catch(function(){});
    } else {
      copyToClipboard(text, document.getElementById('shareItem'));
    }
  }

  // ---------- Help modal ----------
  function openHelp(){ document.getElementById('helpOverlay').classList.add('open'); }
  function closeHelpModal(){ document.getElementById('helpOverlay').classList.remove('open'); }

  // ---------- Bottom nav ----------
  function updateBottomNav(){
    document.querySelectorAll('.navbtn').forEach(function(btn){
      btn.classList.toggle('active', btn.dataset.view === view);
    });
  }

  // ---------- Wire up ----------
  function wire(){
    el.search.addEventListener('input', debounce(function(e){
      query = e.target.value;
      el.clearSearch.style.display = query ? 'block' : 'none';
      view = 'home'; updateBottomNav();
      render();
    }, 120));
    el.clearSearch.addEventListener('click', function(){
      query=''; el.search.value=''; el.clearSearch.style.display='none'; el.search.focus(); render();
    });

    el.themeToggle.addEventListener('click', toggleTheme);
    el.textSizeUp.addEventListener('click', function(){ bumpTextSize(0.08); });
    el.textSizeDown.addEventListener('click', function(){ bumpTextSize(-0.08); });

    el.helpBtn.addEventListener('click', openHelp);
    el.helpBtn2.addEventListener('click', openHelp);
    el.closeHelp.addEventListener('click', closeHelpModal);
    el.helpOverlay.addEventListener('click', function(e){ if(e.target===el.helpOverlay) closeHelpModal(); });

    el.detailOverlay.addEventListener('click', function(e){ if(e.target===el.detailOverlay) closeDetail(); });
    document.addEventListener('keydown', function(e){
      if(e.key==='Escape'){ closeDetail(); closeHelpModal(); }
    });

    el.printBtn.addEventListener('click', function(){ window.print(); });
    el.sharePageBtn.addEventListener('click', function(){
      var shareData = { title: document.title, text: 'Malta & Gozo public services directory', url: location.href };
      if(navigator.share){ navigator.share(shareData).catch(function(){}); }
      else { copyToClipboard(location.href, el.sharePageBtn); }
    });
    el.reportBtn.addEventListener('click', function(){
      var subject = encodeURIComponent('Outdated info: Malta Public Services Directory');
      var body = encodeURIComponent('Page/listing: \nWhat\'s outdated: \nCorrect info (if known): \n');
      window.location.href = 'mailto:' + REPORT_EMAIL + '?subject=' + subject + '&body=' + body;
    });

    document.querySelectorAll('.navbtn').forEach(function(btn){
      btn.addEventListener('click', function(){
        view = btn.dataset.view;
        updateBottomNav();
        if(view !== 'home'){ query=''; el.search.value=''; el.clearSearch.style.display='none'; }
        render();
        window.scrollTo({top:0, behavior:'smooth'});
      });
    });
  }

  // ---------- Service worker ----------
  function registerSW(){
    if('serviceWorker' in navigator && location.protocol.indexOf('http') === 0){
      window.addEventListener('load', function(){
        navigator.serviceWorker.register('sw.js').catch(function(){ /* offline support unavailable */ });
      });
    }
  }

  // ---------- Init ----------
  document.addEventListener('DOMContentLoaded', function(){
    grab();
    initTheme();
    initTextSize();
    wire();
    updateBottomNav();
    loadData();
    registerSW();
  });
})();

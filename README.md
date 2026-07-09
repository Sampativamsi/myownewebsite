<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sri Krishna Reddy Fertilizer &mdash; Organic Fertilizers &amp; Farm Inputs</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Rajdhani:wght@600;700&family=Work+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@500&display=swap" rel="stylesheet">
<style>
  :root{
    --soil:#3E2A1E;
    --ink:#251A12;
    --ochre:#C98A2C;
    --ochre-deep:#A8701D;
    --leaf:#4B6B3A;
    --leaf-deep:#374F2A;
    --paper:#F3EAD8;
    --paper-2:#EADFC7;
    --rust:#A63D2F;
    --cream-line: rgba(37,26,18,0.16);
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--ink);
    font-family:'Work Sans', sans-serif;
    -webkit-font-smoothing:antialiased;
  }
  @media (prefers-reduced-motion: reduce){
    *{animation:none !important; transition:none !important;}
  }

  h1,h2,h3{
    font-family:'Fraunces', serif;
    margin:0;
    color:var(--ink);
  }
  .eyebrow{
    font-family:'IBM Plex Mono', monospace;
    letter-spacing:0.14em;
    text-transform:uppercase;
    font-size:12px;
    color:var(--leaf-deep);
  }
  a{color:inherit;}
  img{max-width:100%; display:block;}

  /* ---------- textured background ---------- */
  .grain{
    background-image:
      radial-gradient(circle at 20% 30%, rgba(37,26,18,0.035) 0, transparent 40%),
      radial-gradient(circle at 80% 70%, rgba(37,26,18,0.03) 0, transparent 45%);
  }

  /* ---------- topbar ---------- */
  .topbar{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:18px 6vw;
    border-bottom:1px solid var(--cream-line);
    position:sticky;
    top:0;
    background:var(--paper);
    z-index:50;
  }
  .brandmark{
    display:flex;
    align-items:center;
    gap:12px;
  }
  .brandmark .seal{
    width:42px; height:42px;
    border-radius:50%;
    border:2px solid var(--leaf-deep);
    display:flex;align-items:center;justify-content:center;
    font-family:'IBM Plex Mono', monospace;
    font-size:9px;
    color:var(--leaf-deep);
    text-align:center;
    line-height:1.1;
    flex-shrink:0;
  }
  .brand-name{
    font-family:'Rajdhani', sans-serif;
    font-weight:700;
    font-size:19px;
    letter-spacing:0.02em;
    line-height:1.05;
  }
  .brand-name span{
    display:block;
    font-family:'IBM Plex Mono', monospace;
    font-weight:500;
    font-size:10px;
    letter-spacing:0.12em;
    color:var(--leaf-deep);
    margin-top:2px;
  }
  nav{display:flex; gap:28px;}
  nav a{
    font-size:14px;
    text-decoration:none;
    color:var(--ink);
    font-weight:500;
    position:relative;
  }
  nav a::after{
    content:"";
    position:absolute; left:0; bottom:-4px;
    width:0; height:1.5px;
    background:var(--rust);
    transition:width .25s ease;
  }
  nav a:hover::after{width:100%;}
  .call-btn{
    background:var(--leaf-deep);
    color:var(--paper);
    padding:9px 18px;
    border-radius:2px;
    font-size:13px;
    font-weight:600;
    text-decoration:none;
    white-space:nowrap;
  }
  @media (max-width:820px){
    nav{display:none;}
  }

  /* ---------- hero signboard ---------- */
  .hero{
    position:relative;
    margin:5vw 6vw 0;
    background:var(--ochre);
    border:3px solid var(--ink);
    border-radius:4px;
    padding:64px 6vw 56px;
    overflow:hidden;
  }
  .hero::before{
    /* stitched rope border */
    content:"";
    position:absolute; inset:10px;
    border:2px dashed rgba(37,26,18,0.35);
    border-radius:2px;
    pointer-events:none;
  }
  .hero-inner{
    position:relative;
    max-width:780px;
  }
  .hero .eyebrow{color:var(--ink); opacity:0.75;}
  .hero h1{
    font-size:clamp(38px, 6vw, 68px);
    line-height:0.98;
    margin-top:14px;
    color:var(--ink);
  }
  .hero h1 em{
    font-style:italic;
    color:var(--paper);
    -webkit-text-stroke:1px var(--ink);
  }
  .hero p{
    font-size:17px;
    max-width:520px;
    margin-top:20px;
    line-height:1.55;
    color:var(--ink);
    opacity:0.85;
  }
  .hero-ctas{
    margin-top:32px;
    display:flex;
    gap:14px;
    flex-wrap:wrap;
  }
  .btn-primary{
    background:var(--ink);
    color:var(--paper);
    padding:14px 26px;
    border-radius:2px;
    text-decoration:none;
    font-weight:600;
    font-size:14px;
    letter-spacing:0.02em;
  }
  .btn-ghost{
    border:1.5px solid var(--ink);
    color:var(--ink);
    padding:13px 26px;
    border-radius:2px;
    text-decoration:none;
    font-weight:600;
    font-size:14px;
  }
  .stamp{
    position:absolute;
    right:6vw; top:44px;
    width:118px; height:118px;
    border:2px solid var(--rust);
    border-radius:50%;
    display:flex; align-items:center; justify-content:center;
    text-align:center;
    transform:rotate(-11deg);
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    color:var(--rust);
    letter-spacing:0.06em;
    text-transform:uppercase;
    line-height:1.4;
  }
  @media (max-width:820px){ .stamp{ display:none; } }

  /* ---------- trust strip ---------- */
  .trust-strip{
    display:flex;
    flex-wrap:wrap;
    gap:0;
    margin:0 6vw;
    border-left:1px solid var(--cream-line);
    border-right:1px solid var(--cream-line);
    border-bottom:1px solid var(--cream-line);
  }
  .trust-item{
    flex:1 1 200px;
    padding:22px 26px;
    border-right:1px solid var(--cream-line);
  }
  .trust-item:last-child{border-right:none;}
  .trust-item .num{
    font-family:'Fraunces', serif;
    font-size:26px;
    color:var(--leaf-deep);
  }
  .trust-item .lbl{
    font-size:13px;
    margin-top:4px;
    opacity:0.75;
  }

  section{padding:80px 6vw;}
  .section-head{
    display:flex;
    justify-content:space-between;
    align-items:flex-end;
    gap:24px;
    margin-bottom:42px;
    flex-wrap:wrap;
  }
  .section-head h2{
    font-size:clamp(28px,3.4vw,40px);
    margin-top:8px;
  }
  .section-head p{
    max-width:360px;
    font-size:14px;
    line-height:1.55;
    opacity:0.75;
  }

  /* ---------- products as labeled sacks ---------- */
  .products{
    background:var(--ink);
    color:var(--paper);
  }
  .products .eyebrow{color:var(--ochre);}
  .products .section-head p{color:var(--paper); opacity:0.6;}
  .sack-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
    gap:1px;
    background:rgba(243,234,216,0.15);
    border:1px solid rgba(243,234,216,0.15);
  }
  .sack{
    background:var(--ink);
    padding:30px 26px 26px;
    position:relative;
  }
  .sack .tag{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    color:var(--ochre);
    letter-spacing:0.08em;
  }
  .sack h3{
    font-family:'Fraunces', serif;
    color:var(--paper);
    font-size:22px;
    margin-top:10px;
    line-height:1.15;
  }
  .sack p{
    font-size:13.5px;
    color:var(--paper);
    opacity:0.65;
    margin-top:10px;
    line-height:1.55;
  }
  .sack .stitch{
    position:absolute; left:26px; right:26px; bottom:0;
    height:1px;
    background-image:repeating-linear-gradient(90deg, var(--ochre) 0 6px, transparent 6px 12px);
  }

  /* ---------- ledger price list ---------- */
  .ledger{
    max-width:900px;
    margin:0 auto;
  }
  .ledger-row{
    display:flex;
    justify-content:space-between;
    align-items:baseline;
    padding:18px 0;
    border-bottom:1px solid var(--cream-line);
    gap:20px;
  }
  .ledger-row .name{
    font-family:'Fraunces', serif;
    font-size:19px;
  }
  .ledger-row .desc{
    font-size:13px;
    opacity:0.65;
    margin-top:4px;
    max-width:460px;
  }
  .ledger-row .price{
    font-family:'IBM Plex Mono', monospace;
    font-size:15px;
    color:var(--leaf-deep);
    white-space:nowrap;
  }
  .ledger-head{
    display:flex; justify-content:space-between;
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    letter-spacing:0.1em;
    text-transform:uppercase;
    opacity:0.55;
    padding-bottom:10px;
    border-bottom:1.5px solid var(--ink);
  }

  /* ---------- why us / seal signature ---------- */
  .why{
    background:var(--paper-2);
    display:grid;
    grid-template-columns:1.1fr 0.9fr;
    gap:60px;
    align-items:center;
  }
  @media (max-width:900px){ .why{grid-template-columns:1fr;} }
  .why-list{list-style:none; margin:28px 0 0; padding:0;}
  .why-list li{
    display:flex; gap:16px;
    padding:16px 0;
    border-top:1px solid var(--cream-line);
    font-size:15px;
  }
  .why-list li:last-child{border-bottom:1px solid var(--cream-line);}
  .why-list .mk{
    font-family:'IBM Plex Mono', monospace;
    color:var(--rust);
    font-size:13px;
    flex-shrink:0;
  }
  .big-seal{
    aspect-ratio:1;
    border-radius:50%;
    border:3px solid var(--leaf-deep);
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    padding:40px;
    position:relative;
    margin:0 auto;
    max-width:340px;
  }
  .big-seal::before{
    content:"";
    position:absolute; inset:14px;
    border:1px dashed var(--leaf-deep);
    border-radius:50%;
    opacity:0.5;
  }
  .big-seal-text{
    font-family:'Fraunces', serif;
    font-size:15px;
    line-height:1.5;
  }
  .big-seal-text .yr{
    display:block;
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    letter-spacing:0.1em;
    color:var(--leaf-deep);
    margin-top:10px;
  }

  /* ---------- testimonials ---------- */
  .voices{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
    gap:1px;
    background:var(--cream-line);
    border:1px solid var(--cream-line);
  }
  .voice{
    background:var(--paper);
    padding:28px 26px;
  }
  .voice p{
    font-family:'Fraunces', serif;
    font-style:italic;
    font-size:17px;
    line-height:1.5;
  }
  .voice .who{
    margin-top:16px;
    font-family:'IBM Plex Mono', monospace;
    font-size:12px;
    opacity:0.6;
  }

  /* ---------- contact / bill ---------- */
  .contact{
    background:var(--ink);
    color:var(--paper);
  }
  .contact .eyebrow{color:var(--ochre);}
  .bill{
    max-width:560px;
    margin-top:36px;
    border:1px solid rgba(243,234,216,0.25);
    padding:30px 30px 10px;
  }
  .bill-row{
    display:flex;
    justify-content:space-between;
    padding-bottom:16px;
    margin-bottom:16px;
    border-bottom:1px dashed rgba(243,234,216,0.25);
    font-size:14.5px;
    gap:20px;
  }
  .bill-row .k{
    font-family:'IBM Plex Mono', monospace;
    font-size:11px;
    letter-spacing:0.08em;
    text-transform:uppercase;
    color:var(--ochre);
  }
  .bill-row .v{text-align:right;}
  .bill-row .v a{text-decoration:none; border-bottom:1px solid rgba(243,234,216,0.4);}
  .contact-cta{
    margin-top:28px;
    display:flex; gap:14px; flex-wrap:wrap;
  }

  footer{
    padding:26px 6vw 34px;
    display:flex; justify-content:space-between; flex-wrap:wrap; gap:10px;
    font-size:12px;
    color:var(--ink);
    opacity:0.55;
    border-top:1px solid var(--cream-line);
  }

  .note-flag{
    background:rgba(166,61,47,0.08);
    border:1px dashed var(--rust);
    color:var(--rust);
    font-family:'IBM Plex Mono', monospace;
    font-size:11.5px;
    padding:3px 8px;
    border-radius:2px;
    display:inline-block;
    margin-top:6px;
  }
</style>
</head>
<body class="grain">

  <div class="topbar">
    <div class="brandmark">
      <div class="seal">SKR<br>1998</div>
      <div class="brand-name">Sri Krishna Reddy<span>ORGANIC FERTILIZER STORE</span></div>
    </div>
    <nav>
      <a href="#products">Products</a>
      <a href="#prices">Price List</a>
      <a href="#why">Why Us</a>
      <a href="#contact">Visit / Order</a>
    </nav>
    <a class="call-btn" href="tel:+910000000000">Call to Order</a>
  </div>

  <!-- HERO -->
  <div class="hero">
    <div class="stamp">100%<br>Organic<br>Guaranteed</div>
    <div class="hero-inner">
      <div class="eyebrow">Farm Inputs &middot; Since 1998</div>
      <h1>Soil first.<br><em>Everything</em> follows.</h1>
      <p>Sri Krishna Reddy Fertilizer supplies vermicompost, neem cake, bone meal and other organic soil inputs to farmers and home growers &mdash; sourced, tested and sold from our own store.</p>
      <div class="hero-ctas">
        <a class="btn-primary" href="#prices">See price list</a>
        <a class="btn-ghost" href="#contact">Get directions</a>
      </div>
    </div>
  </div>

  <div class="trust-strip">
    <div class="trust-item"><div class="num">25+ yrs</div><div class="lbl">Serving local farmers</div></div>
    <div class="trust-item"><div class="num">100%</div><div class="lbl">Organic, chemical-free stock</div></div>
    <div class="trust-item"><div class="num">Same-day</div><div class="lbl">Pickup at the store</div></div>
    <div class="trust-item"><div class="num">Bulk &amp; retail</div><div class="lbl">Priced by the bag or by the sack</div></div>
  </div>

  <!-- PRODUCTS -->
  <section class="products" id="products">
    <div class="section-head">
      <div>
        <div class="eyebrow">What we stock</div>
        <h2>Organic inputs,<br>sold by the sack.</h2>
      </div>
      <p>Every product on the shelf is inspected before it's bagged. Ask in-store for a soil-specific recommendation.</p>
    </div>
    <div class="sack-grid">
      <div class="sack">
        <div class="tag">01 &mdash; Soil amendment</div>
        <h3>Vermicompost</h3>
        <p>Fine, ready-to-use compost for vegetable beds, terrace gardens and nurseries.</p>
        <div class="stitch"></div>
      </div>
      <div class="sack">
        <div class="tag">02 &mdash; Nitrogen source</div>
        <h3>Neem Cake</h3>
        <p>Slow-release nitrogen with natural pest resistance. A store favourite for paddy and vegetables.</p>
        <div class="stitch"></div>
      </div>
      <div class="sack">
        <div class="tag">03 &mdash; Root development</div>
        <h3>Bone Meal</h3>
        <p>Phosphorus-rich, steamed bone meal for flowering and fruiting stages.</p>
        <div class="stitch"></div>
      </div>
      <div class="sack">
        <div class="tag">04 &mdash; Quick feed</div>
        <h3>Liquid Bio-Fertilizer</h3>
        <p>Foliar spray for fast nutrient uptake, applied every 10&ndash;15 days.</p>
        <div class="stitch"></div>
      </div>
      <div class="sack">
        <div class="tag">05 &mdash; Mulch &amp; cover</div>
        <h3>Mustard &amp; Castor Cake</h3>
        <p>Traditional oil-cake manure for field crops and orchard beds.</p>
        <div class="stitch"></div>
      </div>
      <div class="sack">
        <div class="tag">06 &mdash; Potting mix</div>
        <h3>Cocopeat &amp; Compost Blend</h3>
        <p>Ready-mixed growing medium for grow bags and nursery trays.</p>
        <div class="stitch"></div>
      </div>
    </div>
  </section>

  <!-- PRICE LIST -->
  <section id="prices">
    <div class="section-head">
      <div>
        <div class="eyebrow">Price list</div>
        <h2>Store rates, this season.</h2>
      </div>
      <p>Prices vary with sack size and season &mdash; call ahead to confirm before visiting.</p>
    </div>
    <div class="ledger">
      <div class="ledger-head"><span>Item</span><span>Rate</span></div>
      <div class="ledger-row">
        <div><div class="name">Vermicompost</div><div class="desc">Per 25&nbsp;kg bag</div></div>
        <div class="price">&#8377; &mdash;</div>
      </div>
      <div class="ledger-row">
        <div><div class="name">Neem Cake</div><div class="desc">Per 25&nbsp;kg bag</div></div>
        <div class="price">&#8377; &mdash;</div>
      </div>
      <div class="ledger-row">
        <div><div class="name">Bone Meal</div><div class="desc">Per 25&nbsp;kg bag</div></div>
        <div class="price">&#8377; &mdash;</div>
      </div>
      <div class="ledger-row">
        <div><div class="name">Liquid Bio-Fertilizer</div><div class="desc">Per 1&nbsp;litre</div></div>
        <div class="price">&#8377; &mdash;</div>
      </div>
      <div class="ledger-row">
        <div><div class="name">Cocopeat &amp; Compost Blend</div><div class="desc">Per 5&nbsp;kg bag</div></div>
        <div class="price">&#8377; &mdash;</div>
      </div>
    </div>
    <div class="note-flag">Rates left blank &mdash; drop in your current prices here</div>
  </section>

  <!-- WHY US -->
  <section class="why" id="why">
    <div>
      <div class="eyebrow">Why farmers come back</div>
      <h2>A store run<br>on trust, not just stock.</h2>
      <ul class="why-list">
        <li><span class="mk">&mdash;</span> Every batch checked for moisture and purity before it's sold.</li>
        <li><span class="mk">&mdash;</span> Honest guidance on what your soil and crop actually need.</li>
        <li><span class="mk">&mdash;</span> Fair pricing for both small home gardens and bulk farm orders.</li>
        <li><span class="mk">&mdash;</span> Stock replenished through the season &mdash; no long waits.</li>
      </ul>
    </div>
    <div class="big-seal">
      <div class="big-seal-text">Sri Krishna Reddy Matlapui<br>Fertilizer Store<span class="yr">TRUSTED LOCAL SUPPLIER</span></div>
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section>
    <div class="section-head">
      <div>
        <div class="eyebrow">From the neighbourhood</div>
        <h2>What customers say</h2>
      </div>
    </div>
    <div class="voices">
      <div class="voice">
        <p>"Good quality vermicompost, and they tell you honestly how much you actually need."</p>
        <div class="who">&mdash; Local vegetable grower</div>
      </div>
      <div class="voice">
        <p>"Been buying neem cake here for years. Never had a bad batch."</p>
        <div class="who">&mdash; Terrace garden customer</div>
      </div>
      <div class="voice">
        <p>"Easy to deal with for bulk orders during sowing season."</p>
        <div class="who">&mdash; Field crop farmer</div>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section class="contact" id="contact">
    <div class="section-head">
      <div>
        <div class="eyebrow">Visit or order</div>
        <h2>Come by the store.</h2>
      </div>
    </div>
    <div class="bill">
      <div class="bill-row">
        <div class="k">Store</div>
        <div class="v">Sri Krishna Reddy Fertilizer</div>
      </div>
      <div class="bill-row">
        <div class="k">Address</div>
        <div class="v">[Shop No., Street, Village/Town,<br>District, State &ndash; PIN]</div>
      </div>
      <div class="bill-row">
        <div class="k">Phone</div>
        <div class="v"><a href="tel:+910000000000">+91 00000 00000</a></div>
      </div>
      <div class="bill-row">
        <div class="k">Hours</div>
        <div class="v">Mon&ndash;Sat, 8:00 AM&ndash;7:00 PM</div>
      </div>
      <div class="bill-row" style="border-bottom:none;">
        <div class="k">Payments</div>
        <div class="v">Cash &middot; UPI &middot; COD on bulk orders</div>
      </div>
    </div>
    <div class="contact-cta">
      <a class="btn-primary" href="tel:+910000000000">Call the store</a>
      <a class="btn-ghost" style="border-color:var(--paper); color:var(--paper);" href="https://wa.me/910000000000" target="_blank" rel="noopener">Message on WhatsApp</a>
    </div>
  </section>

  <footer>
    <span>&copy; <span id="yr"></span> Sri Krishna Reddy Fertilizer.</span>
    <span>Site placeholder &mdash; swap in real address, phone and prices before publishing.</span>
  </footer>

  <script>
    document.getElementById('yr').textContent = new Date().getFullYear();
  </script>
</body>
</html># myownewebsite

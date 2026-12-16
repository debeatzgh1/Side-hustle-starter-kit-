<!-- Floating Button -->
<style>
  #quizLauncher {
    position: fixed;
    right: 50px;
    bottom: 50%;
    transform: translateY(50%);
    background: #2563eb;
    color: #fff;
    border-radius: 50%;
    width: 55px;
    height: 55px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 15px;
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(0,0,0,0.25);
    z-index: 9999;
    transition: 0.3s ease;
  }
  #quizLauncher:hover {
    background: #1d4ed8;
    transform: translateY(50%) scale(1.05);
  }

  /* MODAL */
  .iframeModal-bg {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: rgba(0,0,0,0.6);
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 99999;
    animation: fadeIn 0.3s ease;
  }

  @keyframes fadeIn {
    from {opacity: 0;} to {opacity: 1;}
  }

  .iframeModal-box {
    background: #fff;
    width: 90%;
    height: 90%;
    border-radius: 14px;
    overflow: hidden;
    position: relative;
    box-shadow: 0 8px 25px rgba(0,0,0,0.3);
    animation: pop 0.3s ease;
  }

  @keyframes pop {
    from {transform: scale(0.85);} 
    to {transform: scale(1);}
  }

  .iframeModal-box iframe {
    width: 100%;
    height: 100%;
    border: none;
  }

  .closeModal {
    position: absolute;
    top: 10px;
    right: 10px;
    background: #ef4444;
    color: #fff;
    border: none;
    padding: 6px 12px;
    border-radius: 6px;
    cursor: pointer;
    z-index: 9999;
    font-size: 14px;
  }
</style>

<div id="quizLauncher">Kit</div>

<!-- Modal HTML -->
<div class="iframeModal-bg" id="quizModal">
  <div class="iframeModal-box">
    <button class="closeModal" onclick="closeQuizModal()">Close</button>
    <iframe src="https://debeatzgh1.github.io/Side-hustle-starter-kit-/"></iframe>
  </div>
</div>

<!-- Script -->
<script>
  const launcher = document.getElementById("quizLauncher");
  const modal = document.getElementById("quizModal");

  launcher.onclick = () => {
    modal.style.display = "flex";
  };

  function closeQuizModal() {
    modal.style.display = "none";
  }
</script>
<!-- ====== MULTI-GUIDE EBOOK LIBRARY (Full 10 Guides) ====== -->
<style>
  .library-container { max-width:100%; margin:auto; padding:20px; font-family:Arial, sans-serif; }
  .tabs { display:flex; gap:10px; flex-wrap:wrap; margin-bottom:20px; }
  .tab-btn {
    padding:10px 15px; background:#e5e7eb; border-radius:8px; cursor:pointer;
    transition:0.3s; font-weight:bold; font-size:14px;
  }
  .tab-btn.active { background:#2563eb; color:#fff; }
  .tab-content { display:none; }
  .tab-content.active { display:block; }
  .carousel { display:flex; overflow-x:auto; gap:15px; padding:10px 0; scroll-behavior:smooth; }
  .carousel::-webkit-scrollbar { display:none; }
  .guide-card {
    background:#fff; border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);
    min-width:260px; max-width:260px; flex:0 0 auto;
  }
  .guide-card img { width:100%; border-radius:12px 12px 0 0; }
  .guide-content { padding:12px; }
  .guide-title { font-size:16px; font-weight:bold; margin:8px 0; color:#111; }
  .guide-desc { font-size:14px; color:#444; line-height:1.5; }
  .guide-btn {
    display:block; margin-top:10px; background:#22c55e; padding:8px; text-align:center;
    color:white; font-weight:bold; border-radius:6px; text-decoration:none; cursor:pointer;
  }
  .full-post { display:none; margin-top:10px; padding:10px; background:#f9fafb; border-radius:8px; font-size:14px; line-height:1.6; }
</style>

<div class="library-container">
  <h2>📚 Multi-Guide eBook Library: Start Your Side Hustle</h2>
  <p>Swipe through carousels or click tabs to explore different side hustles. Tap "Read Guide" to expand and learn step-by-step.</p>

  <!-- Tabs -->
  <div class="tabs">
    <div class="tab-btn active" onclick="openTab(event,'freelance')">Freelancing</div>
    <div class="tab-btn" onclick="openTab(event,'ecommerce')">E-commerce</div>
    <div class="tab-btn" onclick="openTab(event,'content')">Content Creation</div>
    <div class="tab-btn" onclick="openTab(event,'digital')">Digital Products</div>
    <div class="tab-btn" onclick="openTab(event,'ai')">AI & Automation</div>
  </div>

  <!-- ========== FREELANCING ========== -->
  <div id="freelance" class="tab-content active">
    <h3>💼 Freelancing Hustles</h3>
    <div class="carousel">

      <!-- Freelance Writing -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="Freelance Writing">
        <div class="guide-content">
          <div class="guide-title">Start Freelance Writing</div>
          <div class="guide-desc">Turn your writing skills into income by working with global clients.</div>
          <div class="guide-btn" onclick="togglePost(this)">Read Guide</div>
          <div class="full-post">
            <b>Intro:</b> Freelance writing is one of the fastest side hustles you can start.<br><br>
            <b>Steps:</b><br>
            1. Pick a niche.<br>
            2. Build writing samples.<br>
            3. Join platforms like Upwork.<br>
            4. Pitch clients.<br>
            5. Deliver polished content.<br><br>
            <b>Tools:</b> Grammarly, Google Docs.<br>
            <b>Monetization:</b> $20–$100/article.<br><br>
            <i>💬 What niche would you choose?</i>
          </div>
        </div>
      </div>

      <!-- Virtual Assistant -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="Virtual Assistant">
        <div class="guide-content">
          <div class="guide-title">Become a Virtual Assistant</div>
          <div class="guide-desc">Offer email, scheduling, and admin support for entrepreneurs.</div>
          <div class="guide-btn" onclick="togglePost(this)">Explore Steps</div>
          <div class="full-post">
            <b>Intro:</b> Entrepreneurs are overloaded. VAs help manage tasks remotely.<br><br>
            <b>Steps:</b><br>
            1. Learn admin basics.<br>
            2. Create a portfolio.<br>
            3. Sign up on VA platforms.<br>
            4. Specialize in a niche.<br>
            5. Scale with packages.<br><br>
            <b>Tools:</b> Trello, Asana.<br>
            <b>Monetization:</b> $10–$30/hr.<br><br>
            <i>💬 Which task would you outsource first?</i>
          </div>
        </div>
      </div>

      <!-- Social Media Management -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="Social Media">
        <div class="guide-content">
          <div class="guide-title">Social Media Management</div>
          <div class="guide-desc">Manage Instagram, TikTok, and Facebook campaigns for brands.</div>
          <div class="guide-btn" onclick="togglePost(this)">Get Started</div>
          <div class="full-post">
            <b>Intro:</b> Brands struggle with consistent posting. Social media managers help.<br><br>
            <b>Steps:</b><br>
            1. Learn scheduling & analytics.<br>
            2. Create sample campaigns.<br>
            3. Pitch businesses.<br>
            4. Use automation tools.<br>
            5. Upsell ad management.<br><br>
            <b>Tools:</b> Canva, Buffer.<br>
            <b>Monetization:</b> $300–$1000/month.<br><br>
            <i>💬 TikTok or Instagram — which grows faster?</i>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ========== E-COMMERCE ========== -->
  <div id="ecommerce" class="tab-content">
    <h3>🛒 E-commerce Hustles</h3>
    <div class="carousel">

      <!-- Dropshipping -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="Dropshipping">
        <div class="guide-content">
          <div class="guide-title">Launch a Dropshipping Store</div>
          <div class="guide-desc">Sell products online without holding inventory.</div>
          <div class="guide-btn" onclick="togglePost(this)">See Blueprint</div>
          <div class="full-post">
            <b>Steps:</b><br>
            1. Pick a trending niche.<br>
            2. Build a Shopify store.<br>
            3. Find suppliers.<br>
            4. Run ads.<br>
            5. Focus on service.<br><br>
            <b>Tools:</b> Shopify, Spocket.<br>
            <b>Profit:</b> 20–40% per sale.<br>
          </div>
        </div>
      </div>

      <!-- Print on Demand -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="Print on Demand">
        <div class="guide-content">
          <div class="guide-title">Print-on-Demand Business</div>
          <div class="guide-desc">Sell custom T-shirts, mugs, and posters with no upfront cost.</div>
          <div class="guide-btn" onclick="togglePost(this)">Learn More</div>
          <div class="full-post">
            <b>Steps:</b><br>
            1. Pick a niche (quotes, fitness).<br>
            2. Design in Canva.<br>
            3. Connect Printful.<br>
            4. Market on TikTok.<br>
            5. Offer seasonal designs.<br><br>
            <b>Profit:</b> $5–$15 per sale.<br>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ========== CONTENT CREATION ========== -->
  <div id="content" class="tab-content">
    <h3>🎥 Content Creation Hustles</h3>
    <div class="carousel">

      <!-- Blogging -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="Blogging">
        <div class="guide-content">
          <div class="guide-title">Start a Blog</div>
          <div class="guide-desc">Share knowledge, rank on Google, and earn with ads & affiliates.</div>
          <div class="guide-btn" onclick="togglePost(this)">Read Guide</div>
          <div class="full-post">
            <b>Steps:</b><br>
            1. Choose a niche.<br>
            2. Set up WordPress/Blogger.<br>
            3. Post SEO articles.<br>
            4. Add affiliate links.<br>
            5. Monetize with ads.<br>
          </div>
        </div>
      </div>

      <!-- YouTube -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="YouTube">
        <div class="guide-content">
          <div class="guide-title">Grow a YouTube Channel</div>
          <div class="guide-desc">Teach, entertain, or review products and build an audience.</div>
          <div class="guide-btn" onclick="togglePost(this)">See Steps</div>
          <div class="full-post">
            <b>Steps:</b><br>
            1. Pick your niche.<br>
            2. Plan 10 video ideas.<br>
            3. Record with phone.<br>
            4. Optimize titles & tags.<br>
            5. Monetize with ads & sponsors.<br>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ========== DIGITAL PRODUCTS ========== -->
  <div id="digital" class="tab-content">
    <h3>💡 Digital Product Hustles</h3>
    <div class="carousel">

      <!-- Ebooks -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="Ebook">
        <div class="guide-content">
          <div class="guide-title">Publish an eBook</div>
          <div class="guide-desc">Write guides or stories and sell on Amazon Kindle or Gumroad.</div>
          <div class="guide-btn" onclick="togglePost(this)">Read Guide</div>
          <div class="full-post">
            <b>Steps:</b><br>
            1. Outline a useful topic.<br>
            2. Write & edit.<br>
            3. Design cover.<br>
            4. Upload to Kindle.<br>
            5. Promote on socials.<br>
          </div>
        </div>
      </div>

      <!-- Online Courses -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="Courses">
        <div class="guide-content">
          <div class="guide-title">Create an Online Course</div>
          <div class="guide-desc">Teach skills with structured video lessons on platforms like Udemy.</div>
          <div class="guide-btn" onclick="togglePost(this)">Learn More</div>
          <div class="full-post">
            <b>Steps:</b><br>
            1. Pick a skill.<br>
            2. Break into lessons.<br>
            3. Record screen or camera.<br>
            4. Edit & upload.<br>
            5. Market to audience.<br>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ========== AI & AUTOMATION ========== -->
  <div id="ai" class="tab-content">
    <h3>🤖 AI & Automation Hustles</h3>
    <div class="carousel">

      <!-- AI Chatbot Services -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="AI Chatbot">
        <div class="guide-content">
          <div class="guide-title">Build AI Chatbots</div>
          <div class="guide-desc">Create chatbots for small businesses to handle customer queries.</div>
          <div class="guide-btn" onclick="togglePost(this)">Explore Guide</div>
          <div class="full-post">
            <b>Steps:</b><br>
            1. Learn chatbot tools.<br>
            2. Build demo bots.<br>
            3. Pitch to local shops.<br>
            4. Automate FAQs.<br>
            5. Scale to multiple clients.<br>
          </div>
        </div>
      </div>

      <!-- Automation Services -->
      <div class="guide-card">
        <img src="https://via.placeholder.com/250x150" alt="Automation">
        <div class="guide-content">
          <div class="guide-title">Offer Automation Services</div>
          <div class="guide-desc">Help businesses automate email, social media, and sales.</div>
          <div class="guide-btn" onclick="togglePost(this)">See Steps</div>
          <div class="full-post">
            <b>Steps:</b><br>
            1. Learn Zapier or Make.com.<br>
            2. Build automation workflows.<br>
            3. Offer setup services.<br>
            4. Show ROI to clients.<br>
            5. Scale with monthly retainers.<br>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
  function openTab(evt, tabName) {
    var i, tabcontent, tabbtns;
    tabcontent = document.getElementsByClassName("tab-content");
    for (i=0; i<tabcontent.length; i++) { tabcontent[i].style.display="none"; }
    tabbtns = document.getElementsByClassName("tab-btn");
    for (i=0; i<tabbtns.length; i++) { tabbtns[i].classList.remove("active"); }
    document.getElementById(tabName).style.display="block";
    evt.currentTarget.classList.add("active");
  }
  function togglePost(el) {
    var content = el.nextElementSibling;
    content.style.display = (content.style.display === "block") ? "none" : "block";
  }
</script>
<!-- ====== END LIBRARY ====== -->



<!-- ===============================
 DeBeatzGH Premium Floating Banner
 GitHub Pages / Blogger Compatible
 Modern Interactive Top Banner
================================ -->

<style>
:root{
    --dbz-bg:#0d1117;
    --dbz-card:#161b22;
    --dbz-border:#30363d;
    --dbz-accent:#238636;
    --dbz-accent-2:#58a6ff;
    --dbz-text:#f0f6fc;
    --dbz-muted:#8b949e;
    --dbz-shadow:0 10px 35px rgba(0,0,0,.45);
}

/* GLOBAL RESET */
.dbz-banner-wrap *{
    box-sizing:border-box;
    margin:0;
    padding:0;
}

/* MAIN FLOATING BANNER */
.dbz-banner-wrap{
    position:fixed;
    top:14px;
    left:50%;
    transform:translateX(-50%);
    width:92%;
    max-width:520px;
    z-index:999999;
    animation:dbzEntry .8s cubic-bezier(.175,.885,.32,1.2);
    font-family:Inter,Segoe UI,Roboto,sans-serif;
}

@keyframes dbzEntry{
    from{
        opacity:0;
        transform:translateX(-50%) translateY(-50px);
    }
    to{
        opacity:1;
        transform:translateX(-50%) translateY(0);
    }
}

.dbz-banner{
    position:relative;
    overflow:hidden;
    display:flex;
    align-items:center;
    gap:14px;
    padding:14px 16px;
    border-radius:20px;
    background:rgba(13,17,23,.88);
    backdrop-filter:blur(18px);
    border:1px solid rgba(255,255,255,.08);
    box-shadow:var(--dbz-shadow);
    cursor:pointer;
    transition:.35s ease;
}

.dbz-banner:hover{
    transform:translateY(-2px) scale(1.01);
    border-color:rgba(88,166,255,.45);
    box-shadow:0 18px 40px rgba(0,0,0,.55);
}

/* Animated glow */
.dbz-banner::before{
    content:"";
    position:absolute;
    inset:-2px;
    background:linear-gradient(
        90deg,
        transparent,
        rgba(88,166,255,.15),
        rgba(35,134,54,.18),
        transparent
    );
    animation:dbzGlow 5s linear infinite;
}

@keyframes dbzGlow{
    0%{transform:translateX(-100%);}
    100%{transform:translateX(100%);}
}

/* ICON */
.dbz-icon{
    position:relative;
    width:48px;
    height:48px;
    border-radius:14px;
    background:linear-gradient(135deg,var(--dbz-accent),var(--dbz-accent-2));
    display:flex;
    align-items:center;
    justify-content:center;
    flex-shrink:0;
    z-index:2;
    box-shadow:0 10px 20px rgba(35,134,54,.35);
}

.dbz-icon svg{
    width:22px;
    height:22px;
    fill:#fff;
}

/* TEXT SLIDER */
.dbz-content{
    flex:1;
    overflow:hidden;
    position:relative;
    z-index:2;
}

.dbz-slide{
    display:none;
    animation:dbzFade .5s ease;
}

.dbz-slide.active{
    display:block;
}

@keyframes dbzFade{
    from{
        opacity:0;
        transform:translateY(8px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

.dbz-title{
    font-size:.92rem;
    font-weight:800;
    color:var(--dbz-text);
    letter-spacing:.2px;
}

.dbz-desc{
    margin-top:4px;
    color:var(--dbz-muted);
    font-size:.76rem;
    line-height:1.4;
}

/* LIVE BADGE */
.dbz-badge{
    display:flex;
    align-items:center;
    gap:6px;
    background:rgba(35,134,54,.15);
    border:1px solid rgba(35,134,54,.25);
    padding:5px 10px;
    border-radius:999px;
    color:#7ee787;
    font-size:.66rem;
    font-weight:800;
    text-transform:uppercase;
    letter-spacing:.8px;
    flex-shrink:0;
    z-index:2;
}

.dbz-pulse{
    width:7px;
    height:7px;
    border-radius:50%;
    background:#7ee787;
    animation:dbzPulse 1.5s infinite;
}

@keyframes dbzPulse{
    0%{
        transform:scale(1);
        opacity:1;
    }
    50%{
        transform:scale(1.6);
        opacity:.4;
    }
    100%{
        transform:scale(1);
        opacity:1;
    }
}

/* QUICK ACTION BUTTONS */
.dbz-quick-links{
    margin-top:10px;
    display:flex;
    gap:10px;
    overflow-x:auto;
    scrollbar-width:none;
}

.dbz-quick-links::-webkit-scrollbar{
    display:none;
}

.dbz-link{
    white-space:nowrap;
    text-decoration:none;
    background:rgba(255,255,255,.05);
    border:1px solid rgba(255,255,255,.06);
    color:var(--dbz-text);
    font-size:.74rem;
    padding:9px 14px;
    border-radius:999px;
    transition:.25s ease;
    display:flex;
    align-items:center;
    gap:6px;
}

.dbz-link:hover{
    background:var(--dbz-accent-2);
    color:#fff;
    transform:translateY(-2px);
}

/* MINI NOTIFICATION */
.dbz-popup{
    position:fixed;
    right:18px;
    bottom:20px;
    background:rgba(13,17,23,.94);
    border:1px solid rgba(88,166,255,.22);
    color:var(--dbz-text);
    padding:14px 16px;
    border-radius:16px;
    width:280px;
    z-index:99999;
    backdrop-filter:blur(12px);
    box-shadow:var(--dbz-shadow);
    animation:dbzPopup 1s ease;
}

@keyframes dbzPopup{
    from{
        opacity:0;
        transform:translateY(30px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

.dbz-popup h4{
    font-size:.9rem;
    margin-bottom:6px;
}

.dbz-popup p{
    font-size:.76rem;
    color:var(--dbz-muted);
    line-height:1.5;
}

.dbz-popup button{
    margin-top:12px;
    border:none;
    background:var(--dbz-accent);
    color:#fff;
    padding:8px 12px;
    border-radius:10px;
    cursor:pointer;
    font-size:.74rem;
    font-weight:700;
}

/* MOBILE */
@media(max-width:640px){

    .dbz-banner{
        padding:12px;
        gap:10px;
    }

    .dbz-icon{
        width:42px;
        height:42px;
    }

    .dbz-title{
        font-size:.82rem;
    }

    .dbz-desc{
        font-size:.7rem;
    }

    .dbz-popup{
        width:90%;
        right:5%;
    }
}
</style>

<!-- ===============================
 MAIN BANNER
================================ -->

<div class="dbz-banner-wrap">

    <div class="dbz-banner" onclick="dbzOpenMainLink()">

        <div class="dbz-icon">
            <svg viewBox="0 0 24 24">
                <path d="M4 4h7v7H4zm9 0h7v7h-7zM4 13h7v7H4zm9 3h7v4h-7z"/>
            </svg>
        </div>

        <div class="dbz-content">

            <div class="dbz-slide active">
                <div class="dbz-title">
                    DeBeatzGH Digital Creator Hub
                </div>
                <div class="dbz-desc">
                    Launch online businesses, AI tools, side hustles & premium digital resources.
                </div>
            </div>

            <div class="dbz-slide">
                <div class="dbz-title">
                    Professional GitHub Pages UI
                </div>
                <div class="dbz-desc">
                    Explore reusable widgets, premium interfaces and startup resources.
                </div>
            </div>

            <div class="dbz-slide">
                <div class="dbz-title">
                    AI & Online Business Starter Kits
                </div>
                <div class="dbz-desc">
                    Smart tools and guides designed for creators, freelancers and entrepreneurs.
                </div>
            </div>

        </div>

        <div class="dbz-badge">
            <span class="dbz-pulse"></span>
            LIVE
        </div>

    </div>

    <!-- QUICK LINKS -->
    <div class="dbz-quick-links">

        <a class="dbz-link"
           href="https://debeatzgh1.github.io/Home-/"
           target="_blank">
           🏠 Home
        </a>

        <a class="dbz-link"
           href="https://debeatzgh1.github.io/Pages-/"
           target="_blank">
           📄 Pages
        </a>

        <a class="dbz-link"
           href="https://debeatzgh1.github.io/The-Ultimate-Guide-to-Side-Hustle/"
           target="_blank">
           🚀 Starter Kits
        </a>

        <a class="dbz-link"
           href="https://github.com/debeatzgh1/Side-hustle-starter-kit-"
           target="_blank">
           ✍️ Blog
        </a>

    </div>

</div>

<!-- SMART POPUP -->
<div class="dbz-popup" id="dbzPopup">
    <h4>✨ Welcome to DeBeatzGH</h4>
    <p>
        Discover premium AI resources, side hustle starter kits, blogging tools,
        GitHub page templates and modern creator solutions.
    </p>

    <button onclick="window.open('https://debeatzgh1.github.io/Digital-Creator-s-Essential-Guides-Tools/','_blank')">
        Explore Resources
    </button>
</div>

<script>
/* ===============================
   MAIN URL OPEN
================================ */
function dbzOpenMainLink(){
    window.open(
        "https://debeatzgh1.github.io/Digital-Creator-s-Essential-Guides-Tools/",
        "_blank"
    );
}

/* ===============================
   AUTO TEXT SLIDER
================================ */
const dbzSlides = document.querySelectorAll('.dbz-slide');
let dbzCurrent = 0;

function dbzRotateSlides(){

    dbzSlides[dbzCurrent].classList.remove('active');

    dbzCurrent = (dbzCurrent + 1) % dbzSlides.length;

    dbzSlides[dbzCurrent].classList.add('active');
}

setInterval(dbzRotateSlides, 3500);

/* ===============================
   AUTO POPUP CLOSE
================================ */
setTimeout(() => {
    const popup = document.getElementById('dbzPopup');

    if(popup){
        popup.style.transition = ".5s ease";
        popup.style.opacity = "0";
        popup.style.transform = "translateY(20px)";

        setTimeout(() => {
            popup.remove();
        }, 500);
    }

}, 14000);

/* ===============================
   LAZY ENGAGEMENT EFFECT
================================ */
window.addEventListener('scroll', () => {
    const banner = document.querySelector('.dbz-banner');

    if(window.scrollY > 100){
        banner.style.backdropFilter = "blur(24px)";
        banner.style.borderColor = "rgba(88,166,255,.28)";
    } else {
        banner.style.borderColor = "rgba(255,255,255,.08)";
    }
});
</script>




<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>G-Dev Portfolio | Hiring Portal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Google+Sans:wght@400;500;700&display=swap');

        :root {
            --g-blue: #8ab4f8;
            --g-green: #34A853;
            --dark-bg: #1a1c1e;
            --dark-card: #2d2f31;
            --glass-border: rgba(255, 255, 255, 0.08);
        }

        body { font-family: 'Google Sans', sans-serif; background: #121212; margin: 0; }

        /* 1. LAUNCHER WITH ENTRANCE ANIMATION */
        #gdev-launcher {
            position: fixed; left: 20px; top: 50%; transform: translateY(-50%);
            display: flex; align-items: center; gap: 12px;
            background: var(--dark-card); padding: 8px 18px 8px 8px;
            border-radius: 40px; cursor: pointer; z-index: 9999;
            box-shadow: 0 10px 40px rgba(0,0,0,0.5);
            transition: 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            border: 1px solid var(--glass-border);
            animation: slide-wobble 1.2s ease forwards;
            opacity: 0;
        }

        @keyframes slide-wobble {
            0% { transform: translateY(-50%) translateX(-100px); opacity: 0; }
            60% { transform: translateY(-50%) translateX(10px); opacity: 1; }
            80% { transform: translateY(-50%) translateX(-2px); }
            100% { transform: translateY(-50%) translateX(0); opacity: 1; }
        }

        #gdev-launcher:hover { transform: translateY(-50%) scale(1.08) translateX(5px); border-color: var(--g-blue); }

        .dev-avatar {
            width: 20px; height: 20px; background: #121212; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            border: 2px solid var(--g-blue); color: var(--g-blue); position: relative;
        }

        .status-dot {
            position: absolute; bottom: 2px; right: 2px; width: 10px; height: 10px;
            background: var(--g-green); border-radius: 50%; border: 2px solid var(--dark-card);
        }

        .status-glow {
            position: absolute; inset: 0; background: var(--g-green);
            border-radius: 50%; animation: status-pulse 2s infinite;
        }

        @keyframes status-pulse { 0% { transform: scale(1); opacity: 0.8; } 100% { transform: scale(2.5); opacity: 0; } }

        /* 2. OVERLAY MODAL */
        #gdev-overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.85);
            backdrop-filter: blur(12px); display: none; z-index: 10000;
            justify-content: center; align-items: center; padding: 20px;
            opacity: 0; transition: opacity 0.4s ease;
        }

        #gdev-overlay.active { display: flex; opacity: 1; }

        .gdev-modal {
            width: 100%; max-width: 950px; height: 92vh;
            background: var(--dark-bg); border-radius: 28px;
            display: flex; flex-direction: column; overflow: hidden;
            border: 1px solid var(--glass-border); position: relative;
            transform: scale(0.9); transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        #gdev-overlay.active .gdev-modal { transform: scale(1); }

        /* 3. IFRAME & FOOTER */
        #gdev-frame { flex-grow: 1; width: 100%; border: none; background: #fff; }

        .close-gdev {
            position: absolute; top: 70px; right: 25px; width: 30px; height: 30px;
            background: var(--dark-card); border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            cursor: pointer; color: #fff; z-index: 20; transition: 0.3s;
        }
        .close-gdev:hover { background: #ff4d4d; }

        .hire-btn {
            background: var(--g-green); color: white; padding: 8px 18px;
            border-radius: 20px; font-size: 11px; font-weight: 800;
            text-transform: uppercase; letter-spacing: 1px; display: flex;
            align-items: center; gap: 8px; transition: 0.3s;
            box-shadow: 0 4px 15px rgba(52, 168, 83, 0.3);
        }
        .hire-btn:hover { transform: translateY(-2px); box-shadow: 0 6px 20px rgba(52, 168, 83, 0.4); background: #2e964a; }

        @media (max-width: 768px) {
            .gdev-modal { height: 100vh; border-radius: 0; }
            .footer-controls { flex-direction: column; gap: 10px; padding: 15px; }
        }
    </style>
</head>
<body>

    <div id="gdev-launcher" onclick="toggleGDev(true)">
        <div class="dev-avatar">
            <i class="fab fa-google"></i>
            <div class="status-dot"><div class="status-glow"></div></div>
        </div>
        <div class="hidden sm:block">
            <div class="flex items-center gap-2">
                <span class="text-[9px] text-[#34A853] font-bold uppercase tracking-widest">Active</span>
            </div>
            <p class="text-[14px] font-medium text-gray-200">@debeatzgh</p>
        </div>
    </div>

    <div id="gdev-overlay">
        <div class="gdev-modal">
            <div class="close-gdev" onclick="toggleGDev(true)"><i class="fas fa-times"></i></div>
            <iframe id="gdev-frame" src=""></iframe>
            <div class="footer-controls p-4 bg-[#1a1c1e] border-t border-white/5 flex justify-between items-center px-8">
                <span class="text-[9px] text-gray-600 font-bold uppercase tracking-[2px]">G-Dev Protocol v4.0</span>
                <div class="flex items-center gap-3">
                    <button id="copy-btn" class="text-[11px] text-[#8ab4f8] font-bold px-4 py-2 hover:text-white transition" onclick="copyProfileLink()">
                        Copy Profile
                    </button>
                    <a href="https://wa.me/233549757544" target="_blank" class="hire-btn">
                        <i class="fas fa-briefcase"></i> Contact Me
                    </a>
                </div>
            </div>
        </div>
    </div>

    <script>
        const overlay = document.getElementById('gdev-overlay');
        const frame = document.getElementById('gdev-frame');
        const profileUrl = "https://debeatzgh1.github.io/blogs";
        
        let autoPopTimer = null;
        let isUserInteracted = false;

        function toggleGDev(isManual = false) {
            // If user clicks, stop all automatic pop-ups/closings
            if (isManual) {
                isUserInteracted = true;
                clearTimeout(autoPopTimer);
            }

            if (overlay.classList.contains('active')) {
                overlay.classList.remove('active');
                setTimeout(() => { 
                    overlay.style.display = 'none'; 
                    frame.src = ""; 
                }, 400);
                document.body.style.overflow = 'auto';
            } else {
                overlay.style.display = 'flex';
                setTimeout(() => overlay.classList.add('active'), 10);
                frame.src = profileUrl;
                document.body.style.overflow = 'hidden';
            }
        }

        // --- AUTOMATIC ENGINE ---
        window.addEventListener('load', () => {
            // 1. Auto Open after 6 seconds
            autoPopTimer = setTimeout(() => {
                if (!isUserInteracted) {
                    toggleGDev();
                    
                    // 2. Auto Close after 6 more seconds
                    autoPopTimer = setTimeout(() => {
                        if (!isUserInteracted) toggleGDev();
                    }, 6000);
                }
            }, 6000);
        });

        async function copyProfileLink() {
            await navigator.clipboard.writeText(profileUrl);
            const btn = document.getElementById('copy-btn');
            btn.innerText = "Copied!";
            setTimeout(() => { btn.innerText = "Copy Profile"; }, 2000);
        }

        overlay.onclick = (e) => { if (e.target === overlay) toggleGDev(true); };
    </script>
</body>
</html>






<iframe src="https://debeatzgh1.github.io/The-Ultimate-Guide-to-Side-Hustle/" width="100%" height="400" frameborder="0" allowfullscreen></iframe>






<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DeBeatzGH | Side Hustle Framework</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&family=JetBrains+Mono&display=swap');

        :root {
            --accent: #00f2ff;
            --bg: #0a0a0c;
            --glass: rgba(255, 255, 255, 0.03);
            --border: rgba(255, 255, 255, 0.08);
        }

        body {
            background-color: var(--bg);
            color: #e2e8f0;
            font-family: 'Plus Jakarta Sans', sans-serif;
            line-height: 1.6;
        }

        /* --- PROFESSIONAL LAZY LOAD --- */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* --- PREMIUM FAQ ACCORDION --- */
        .faq-card {
            background: var(--glass);
            border: 1px solid var(--border);
            border-radius: 20px;
            margin-bottom: 1rem;
            overflow: hidden;
            transition: 0.3s;
        }
        .faq-card:hover { border-color: var(--accent); background: rgba(255,255,255,0.05); }

        .faq-header {
            padding: 20px 25px;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .faq-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s ease-out;
            background: rgba(0,0,0,0.2);
        }

        .faq-card.open .faq-content { max-height: 2000px; padding: 25px; border-top: 1px solid var(--border); }
        .faq-card.open i { transform: rotate(180deg); color: var(--accent); }

        /* --- TABLE & CODE STYLING --- */
        table { width: 100%; border-collapse: collapse; margin: 15px 0; font-size: 13px; }
        th { text-align: left; color: var(--accent); padding: 12px; border-bottom: 2px solid var(--border); text-transform: uppercase; font-size: 10px; }
        td { padding: 12px; border-bottom: 1px solid var(--border); }
        code { font-family: 'JetBrains Mono'; color: var(--accent); background: rgba(0,242,255,0.1); padding: 2px 6px; border-radius: 4px; }
        
        pre {
            background: #000;
            padding: 20px;
            border-radius: 12px;
            border: 1px solid var(--border);
            font-size: 12px;
            overflow-x: auto;
        }

        .badge-grid span {
            font-family: 'JetBrains Mono';
            font-size: 10px;
            padding: 4px 10px;
            border-radius: 6px;
            background: #1e293b;
            margin-right: 5px;
        }
    </style>
</head>
<body class="p-6 md:p-20">

    <header class="max-w-4xl mx-auto mb-16 text-center reveal">
        <h1 class="text-4xl md:text-6xl font-black tracking-tighter mb-4 text-white">THE SIDE HUSTLE <span class="text-cyan-400">FRAMEWORK</span></h1>
        <p class="text-gray-400 max-w-2xl mx-auto">This repository is not just a list of links. It is a <b class="text-white">mechanical system</b> for building profitable digital assets in 2026.</p>
        
        <div class="flex flex-wrap justify-center gap-4 mt-8">
            <div class="bg-white/5 px-6 py-3 rounded-2xl border border-white/10 text-xs font-bold uppercase tracking-widest"><i class="fas fa-bolt text-cyan-400 mr-2"></i> Speed Over Perfection</div>
            <div class="bg-white/5 px-6 py-3 rounded-2xl border border-white/10 text-xs font-bold uppercase tracking-widest"><i class="fas fa-check-circle text-green-400 mr-2"></i> Profit Over Revenue</div>
        </div>
    </header>

    <main class="max-w-4xl mx-auto">

        <div class="faq-card reveal">
            <div class="faq-header" onclick="toggleFaq(this)">
                <span>PHASE 1: IDEA VALIDATION & THE PAINKILLER MATRIX</span>
                <i class="fas fa-chevron-down transition-transform"></i>
            </div>
            <div class="faq-content">
                <p class="mb-4 text-gray-400">Before you buy a domain, score your idea using the <b>Pain Killer Matrix</b>. If the score is below 20, pivot.</p>
                <table>
                    <thead>
                        <tr><th>Criteria</th><th>Question</th><th>Score (1-10)</th></tr>
                    </thead>
                    <tbody>
                        <tr><td><b>Pain Level</b></td><td>Is this a "hair on fire" problem?</td><td><code>[ ]</code></td></tr>
                        <tr><td><b>Purchasing Power</b></td><td>Does this audience have money?</td><td><code>[ ]</code></td></tr>
                        <tr><td><b>Accessibility</b></td><td>Can you find 100 people today?</td><td><code>[ ]</code></td></tr>
                    </tbody>
                </table>
                <h4 class="mt-6 font-bold text-white mb-2">The "Smoke Test" Protocol:</h4>
                <ul class="list-disc ml-6 space-y-2 text-sm text-gray-400">
                    <li><b>Build:</b> A one-page site on GitHub Pages.</li>
                    <li><b>The Offer:</b> "Join waitlist for 50% off."</li>
                    <li><b>The KPI:</b> Get 10 emails from 100 clicks or the idea is dead.</li>
                </ul>
            </div>
        </div>

        <div class="faq-card reveal">
            <div class="faq-header" onclick="toggleFaq(this)">
                <span>PHASE 2: THE "NO-BUDGET" TECH STACK (2026)</span>
                <i class="fas fa-chevron-down transition-transform"></i>
            </div>
            <div class="faq-content">
                <div class="grid md:grid-cols-2 gap-6">
                    <div>
                        <h4 class="text-cyan-400 font-bold mb-3 text-sm">DESIGN & UI</h4>
                        <ul class="space-y-2 text-sm">
                            <li><b>Canva:</b> Branding & Social</li>
                            <li><b>UnDraw:</b> Open Source SVGs</li>
                            <li><b>Phosphor:</b> Premium Icons</li>
                        </ul>
                    </div>
                    <div>
                        <h4 class="text-cyan-400 font-bold mb-3 text-sm">BUILD & HOST</h4>
                        <ul class="space-y-2 text-sm">
                            <li><b>GitHub Pages:</b> Free Static Hosting</li>
                            <li><b>Tally Forms:</b> Unlimited Free Forms</li>
                            <li><b>Stripe:</b> No-Code Payment Links</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>

        <div class="faq-card reveal">
            <div class="faq-header" onclick="toggleFaq(this)">
                <span>PHASE 3: MARKETING & COLD OUTREACH SCRIPTS</span>
                <i class="fas fa-chevron-down transition-transform"></i>
            </div>
            <div class="faq-content">
                <p class="text-xs uppercase text-gray-500 font-bold mb-4">Copy-Paste Validation Script:</p>
                <div class="bg-black/50 p-6 rounded-xl border-l-4 border-cyan-400 italic text-sm">
                    "Hi [Name], I saw your post about [Problem]. I built a very ugly but functional tool to fix that. I’m looking for 5 people to tear it apart for free. Interested in a link?"
                </div>
                <div class="mt-6">
                    <h4 class="font-bold mb-2">First 100 Users Checklist:</h4>
                    <div class="space-y-2">
                        <label class="flex items-center gap-3 text-sm"><input type="checkbox" class="accent-cyan-400"> Cold DM Strategy (10/day)</label>
                        <label class="flex items-center gap-3 text-sm"><input type="checkbox" class="accent-cyan-400"> Reddit/Subreddit Helpful Comments</label>
                        <label class="flex items-center gap-3 text-sm"><input type="checkbox" class="accent-cyan-400"> Directory Submissions</label>
                    </div>
                </div>
            </div>
        </div>

        <div class="faq-card reveal">
            <div class="faq-header" onclick="toggleFaq(this)">
                <span>PHASE 4: PRICING PSYCHOLOGY & LEGAL</span>
                <i class="fas fa-chevron-down transition-transform"></i>
            </div>
            <div class="faq-content">
                <div class="space-y-4">
                    <div>
                        <h4 class="font-bold text-white">The "Anchor" Price:</h4>
                        <p class="text-sm text-gray-400">Offer Option A ($29) and Option B ($99). Option B makes A look like a bargain.</p>
                    </div>
                    <div class="p-4 bg-red-500/10 border border-red-500/20 rounded-xl">
                        <h4 class="text-red-400 font-bold text-xs uppercase">The "Tax Man" Rule:</h4>
                        <p class="text-[11px] text-gray-400 mt-1">Save 30% of every dollar you make. Put it in a separate account and do not touch it.</p>
                    </div>
                </div>
            </div>
        </div>

        <div class="mt-20 p-8 border border-dashed border-white/20 rounded-3xl text-center reveal">
            <h3 class="text-xs font-black uppercase tracking-widest text-gray-500 mb-6">Project Status Badges</h3>
            <div class="badge-grid flex flex-wrap justify-center gap-2">
                <span class="border border-yellow-500/50 text-yellow-500">⬛️ IDEA</span>
                <span class="border border-cyan-500/50 text-cyan-500">🟨 BUILDING</span>
                <span class="border border-green-500/50 text-green-400">🟩 LAUNCHED</span>
                <span class="border border-white/20">REVENUE: $0</span>
            </div>
        </div>

    </main>

    <footer class="mt-20 py-10 border-t border-white/5 text-center reveal">
        <p class="text-[10px] text-gray-600 font-bold uppercase tracking-widest">DeBeatzGH © 2026 // Dkonsult Ecosystem</p>
    </footer>

    <script>
        // --- FAQ TOGGLE LOGIC ---
        function toggleFaq(header) {
            const card = header.parentElement;
            card.classList.toggle('open');
        }

        // --- LAZY LOAD OBSERVER ---
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, { threshold: 0.1 });

        document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
    </script>
</body>
</html>

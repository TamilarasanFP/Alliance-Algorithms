---
# ── Deck settings (merge with your existing headmatter if you have one) ──
title: Design and Analysis of Algorithms
aspectRatio: 16/9
canvasWidth: 980
# ── Cover slide settings (white version, animated) ──
layout: default
---

<div class="fp-cover">
<div class="fp-stairs">
<span style="left:0;top:0;background:#F05136;"></span>
<span style="left:44px;top:0;background:#C93E27;"></span>
<span style="left:44px;top:44px;background:#F05136;"></span>
<span style="left:88px;top:44px;background:#C93E27;"></span>
<span style="left:88px;top:88px;background:#F05136;"></span>
</div>
<div class="fp-cover-body">
<div class="fp-kicker">FACE Prep · Course</div>
<div class="fp-title">Design and Analysis<br>of <span style="color:#F05136;">Algorithms</span></div>
<div class="fp-sub">How to build an algorithm — and prove how fast it is</div>
<div class="fp-bars"><i style="--a:38px;--b:18px;animation-delay:0.00s;"></i><i style="--a:62px;--b:24px;animation-delay:0.12s;"></i><i style="--a:24px;--b:30px;animation-delay:0.24s;"></i><i style="--a:70px;--b:38px;animation-delay:0.36s;"></i><i style="--a:46px;--b:42px;animation-delay:0.48s;"></i><i style="--a:30px;--b:46px;animation-delay:0.60s;"></i><i style="--a:56px;--b:56px;animation-delay:0.72s;"></i><i style="--a:18px;--b:62px;animation-delay:0.84s;"></i><i style="--a:66px;--b:66px;animation-delay:0.96s;"></i><i style="--a:42px;--b:70px;animation-delay:1.08s;"></i></div>
<div class="fp-bars-cap">unsorted → sorted, step by step</div>
</div>
<div class="fp-graph-wrap">
<svg class="fp-graph" viewBox="-10 -20 400 270" xmlns="http://www.w3.org/2000/svg">
<line x1="0" y1="220" x2="310" y2="220" stroke="#BFBFBF" stroke-width="1.5"/>
<line x1="0" y1="220" x2="0" y2="-10" stroke="#BFBFBF" stroke-width="1.5"/>
<line x1="0" y1="55" x2="300" y2="55" stroke="#EFEFEF" stroke-width="1"/>
<line x1="0" y1="110" x2="300" y2="110" stroke="#EFEFEF" stroke-width="1"/>
<line x1="0" y1="165" x2="300" y2="165" stroke="#EFEFEF" stroke-width="1"/>
<path class="fp-curve" pathLength="1" style="animation-delay:1.70s;" d="M1.5,220.0 L4.5,219.9 L7.5,219.7 L10.5,219.3 L13.5,218.9 L16.5,218.3 L19.5,217.7 L22.5,216.9 L25.5,216.0 L28.5,215.0 L31.5,213.9 L34.5,212.7 L37.5,211.4 L40.5,210.0 L43.5,208.4 L46.5,206.8 L49.5,205.0 L52.5,203.2 L55.5,201.2 L58.5,199.1 L61.5,196.9 L64.5,194.6 L67.5,192.2 L70.5,189.6 L73.5,187.0 L76.5,184.2 L79.5,181.4 L82.5,178.4 L85.5,175.3 L88.5,172.1 L91.5,168.8 L94.5,165.4 L97.5,161.9 L100.5,158.3 L103.5,154.5 L106.5,150.7 L109.5,146.7 L112.5,142.7 L115.5,138.5 L118.5,134.2 L121.5,129.8 L124.5,125.3 L127.5,120.7 L130.5,115.9 L133.5,111.1 L136.5,106.1 L139.5,101.1 L142.5,95.9 L145.5,90.6 L148.5,85.2 L151.5,79.7 L154.5,74.1 L157.5,68.4 L160.5,62.6 L163.5,56.6 L166.5,50.6 L169.5,44.4 L172.5,38.2 L175.5,31.8 L178.5,25.3 L181.5,18.7 L184.5,12.0 L187.5,5.2 L190.5,0.0" fill="none" stroke="#F05136" stroke-width="3" stroke-linecap="round"/>
<text class="fp-lbl" style="animation-delay:2.60s;font-family:Fira Code, monospace;font-size:12px;line-height:1;" x="196" y="8" fill="#F05136" font-weight="700">O(n²)</text>
<path class="fp-curve" pathLength="1" style="animation-delay:1.35s;" d="M1.5,220.0 L4.5,220.0 L7.5,220.0 L10.5,220.0 L13.5,220.0 L16.5,220.0 L19.5,220.0 L22.5,220.0 L25.5,220.0 L28.5,220.0 L31.5,219.6 L34.5,218.7 L37.5,217.8 L40.5,216.8 L43.5,215.7 L46.5,214.6 L49.5,213.4 L52.5,212.2 L55.5,211.0 L58.5,209.7 L61.5,208.3 L64.5,206.9 L67.5,205.5 L70.5,204.1 L73.5,202.6 L76.5,201.1 L79.5,199.5 L82.5,197.9 L85.5,196.3 L88.5,194.7 L91.5,193.0 L94.5,191.3 L97.5,189.6 L100.5,187.9 L103.5,186.1 L106.5,184.3 L109.5,182.5 L112.5,180.7 L115.5,178.8 L118.5,176.9 L121.5,175.1 L124.5,173.1 L127.5,171.2 L130.5,169.3 L133.5,167.3 L136.5,165.3 L139.5,163.3 L142.5,161.3 L145.5,159.2 L148.5,157.2 L151.5,155.1 L154.5,153.0 L157.5,150.9 L160.5,148.8 L163.5,146.7 L166.5,144.5 L169.5,142.4 L172.5,140.2 L175.5,138.0 L178.5,135.8 L181.5,133.6 L184.5,131.4 L187.5,129.1 L190.5,126.9 L193.5,124.6 L196.5,122.3 L199.5,120.0 L202.5,117.7 L205.5,115.4 L208.5,113.1 L211.5,110.7 L214.5,108.4 L217.5,106.0 L220.5,103.7 L223.5,101.3 L226.5,98.9 L229.5,96.5 L232.5,94.1 L235.5,91.7 L238.5,89.2 L241.5,86.8 L244.5,84.3 L247.5,81.9 L250.5,79.4 L253.5,76.9 L256.5,74.4 L259.5,71.9 L262.5,69.4 L265.5,66.9 L268.5,64.4 L271.5,61.8 L274.5,59.3 L277.5,56.7 L280.5,54.2 L283.5,51.6 L286.5,49.0 L289.5,46.4 L292.5,43.8 L295.5,41.2 L298.5,38.6" fill="none" stroke="#C93E27" stroke-width="2.5" stroke-linecap="round"/>
<text class="fp-lbl" style="animation-delay:2.25s;font-family:Fira Code, monospace;font-size:12px;line-height:1;" x="304" y="43" fill="#C93E27" font-weight="700">O(n log n)</text>
<path class="fp-curve" pathLength="1" style="animation-delay:1.00s;" d="M1.5,219.7 L4.5,219.2 L7.5,218.6 L10.5,218.1 L13.5,217.5 L16.5,217.0 L19.5,216.4 L22.5,215.9 L25.5,215.3 L28.5,214.8 L31.5,214.2 L34.5,213.7 L37.5,213.1 L40.5,212.6 L43.5,212.0 L46.5,211.5 L49.5,210.9 L52.5,210.4 L55.5,209.8 L58.5,209.3 L61.5,208.7 L64.5,208.2 L67.5,207.6 L70.5,207.1 L73.5,206.5 L76.5,206.0 L79.5,205.4 L82.5,204.9 L85.5,204.3 L88.5,203.8 L91.5,203.2 L94.5,202.7 L97.5,202.1 L100.5,201.6 L103.5,201.0 L106.5,200.5 L109.5,199.9 L112.5,199.4 L115.5,198.8 L118.5,198.3 L121.5,197.7 L124.5,197.2 L127.5,196.6 L130.5,196.1 L133.5,195.5 L136.5,195.0 L139.5,194.4 L142.5,193.9 L145.5,193.3 L148.5,192.8 L151.5,192.2 L154.5,191.7 L157.5,191.1 L160.5,190.6 L163.5,190.0 L166.5,189.5 L169.5,188.9 L172.5,188.4 L175.5,187.8 L178.5,187.3 L181.5,186.7 L184.5,186.2 L187.5,185.6 L190.5,185.1 L193.5,184.5 L196.5,184.0 L199.5,183.4 L202.5,182.9 L205.5,182.3 L208.5,181.8 L211.5,181.2 L214.5,180.7 L217.5,180.1 L220.5,179.6 L223.5,179.0 L226.5,178.5 L229.5,177.9 L232.5,177.4 L235.5,176.8 L238.5,176.3 L241.5,175.7 L244.5,175.2 L247.5,174.6 L250.5,174.1 L253.5,173.5 L256.5,173.0 L259.5,172.4 L262.5,171.9 L265.5,171.3 L268.5,170.8 L271.5,170.2 L274.5,169.7 L277.5,169.1 L280.5,168.6 L283.5,168.0 L286.5,167.5 L289.5,166.9 L292.5,166.4 L295.5,165.8 L298.5,165.3" fill="none" stroke="#3A3A3A" stroke-width="2" stroke-linecap="round"/>
<text class="fp-lbl" style="animation-delay:1.90s;font-family:Fira Code, monospace;font-size:12px;line-height:1;" x="304" y="169" fill="#3A3A3A" font-weight="700">O(n)</text>
<path class="fp-curve" pathLength="1" style="animation-delay:0.65s;" d="M1.5,220.0 L4.5,220.0 L7.5,220.0 L10.5,220.0 L13.5,220.0 L16.5,220.0 L19.5,220.0 L22.5,220.0 L25.5,220.0 L28.5,220.0 L31.5,219.6 L34.5,218.9 L37.5,218.2 L40.5,217.6 L43.5,217.1 L46.5,216.5 L49.5,216.0 L52.5,215.6 L55.5,215.1 L58.5,214.7 L61.5,214.3 L64.5,213.9 L67.5,213.6 L70.5,213.2 L73.5,212.9 L76.5,212.6 L79.5,212.3 L82.5,212.0 L85.5,211.7 L88.5,211.4 L91.5,211.2 L94.5,210.9 L97.5,210.6 L100.5,210.4 L103.5,210.2 L106.5,209.9 L109.5,209.7 L112.5,209.5 L115.5,209.3 L118.5,209.1 L121.5,208.9 L124.5,208.7 L127.5,208.5 L130.5,208.3 L133.5,208.2 L136.5,208.0 L139.5,207.8 L142.5,207.6 L145.5,207.5 L148.5,207.3 L151.5,207.2 L154.5,207.0 L157.5,206.8 L160.5,206.7 L163.5,206.5 L166.5,206.4 L169.5,206.3 L172.5,206.1 L175.5,206.0 L178.5,205.8 L181.5,205.7 L184.5,205.6 L187.5,205.5 L190.5,205.3 L193.5,205.2 L196.5,205.1 L199.5,205.0 L202.5,204.8 L205.5,204.7 L208.5,204.6 L211.5,204.5 L214.5,204.4 L217.5,204.3 L220.5,204.2 L223.5,204.1 L226.5,204.0 L229.5,203.9 L232.5,203.8 L235.5,203.7 L238.5,203.5 L241.5,203.5 L244.5,203.4 L247.5,203.3 L250.5,203.2 L253.5,203.1 L256.5,203.0 L259.5,202.9 L262.5,202.8 L265.5,202.7 L268.5,202.6 L271.5,202.5 L274.5,202.4 L277.5,202.3 L280.5,202.3 L283.5,202.2 L286.5,202.1 L289.5,202.0 L292.5,201.9 L295.5,201.8 L298.5,201.8" fill="none" stroke="#7A7A7A" stroke-width="2" stroke-linecap="round"/>
<text class="fp-lbl" style="animation-delay:1.55s;font-family:Fira Code, monospace;font-size:12px;line-height:1;" x="304" y="201" fill="#7A7A7A" font-weight="700">O(log n)</text>
<path class="fp-curve" pathLength="1" style="animation-delay:0.30s;" d="M1.5,211.8 L4.5,211.8 L7.5,211.8 L10.5,211.8 L13.5,211.8 L16.5,211.8 L19.5,211.8 L22.5,211.8 L25.5,211.8 L28.5,211.8 L31.5,211.8 L34.5,211.8 L37.5,211.8 L40.5,211.8 L43.5,211.8 L46.5,211.8 L49.5,211.8 L52.5,211.8 L55.5,211.8 L58.5,211.8 L61.5,211.8 L64.5,211.8 L67.5,211.8 L70.5,211.8 L73.5,211.8 L76.5,211.8 L79.5,211.8 L82.5,211.8 L85.5,211.8 L88.5,211.8 L91.5,211.8 L94.5,211.8 L97.5,211.8 L100.5,211.8 L103.5,211.8 L106.5,211.8 L109.5,211.8 L112.5,211.8 L115.5,211.8 L118.5,211.8 L121.5,211.8 L124.5,211.8 L127.5,211.8 L130.5,211.8 L133.5,211.8 L136.5,211.8 L139.5,211.8 L142.5,211.8 L145.5,211.8 L148.5,211.8 L151.5,211.8 L154.5,211.8 L157.5,211.8 L160.5,211.8 L163.5,211.8 L166.5,211.8 L169.5,211.8 L172.5,211.8 L175.5,211.8 L178.5,211.8 L181.5,211.8 L184.5,211.8 L187.5,211.8 L190.5,211.8 L193.5,211.8 L196.5,211.8 L199.5,211.8 L202.5,211.8 L205.5,211.8 L208.5,211.8 L211.5,211.8 L214.5,211.8 L217.5,211.8 L220.5,211.8 L223.5,211.8 L226.5,211.8 L229.5,211.8 L232.5,211.8 L235.5,211.8 L238.5,211.8 L241.5,211.8 L244.5,211.8 L247.5,211.8 L250.5,211.8 L253.5,211.8 L256.5,211.8 L259.5,211.8 L262.5,211.8 L265.5,211.8 L268.5,211.8 L271.5,211.8 L274.5,211.8 L277.5,211.8 L280.5,211.8 L283.5,211.8 L286.5,211.8 L289.5,211.8 L292.5,211.8 L295.5,211.8 L298.5,211.8" fill="none" stroke="#9A9A9A" stroke-width="2" stroke-linecap="round"/>
<text class="fp-lbl" style="animation-delay:1.20s;font-family:Fira Code, monospace;font-size:12px;line-height:1;" x="304" y="225" fill="#9A9A9A" font-weight="700">O(1)</text>
<text style="font-family:Nunito Sans, sans-serif;font-size:11px;line-height:1;" x="300" y="238" fill="#7A7A7A" text-anchor="end">input size n →</text>
<text style="font-family:Nunito Sans, sans-serif;font-size:11px;line-height:1;" x="-4" y="-8" fill="#7A7A7A">steps ↑</text>
</svg>
</div>
</div>

<style>
.fp-cover {
  position: absolute;
  inset: 0;
  z-index: 10;
  box-sizing: border-box;
  background: #FFFFFF;
  font-family: 'Nunito Sans', sans-serif;
  overflow: hidden;
}
.fp-stairs { position: absolute; top: 40px; right: 56px; width: 128px; height: 128px; }
.fp-stairs span { position: absolute; width: 40px; height: 40px; }

.fp-cover-body { position: absolute; left: 64px; top: 50%; transform: translateY(-50%); right: 220px; }

.fp-kicker {
  font-size: 12px; font-weight: 800; letter-spacing: .18em;
  text-transform: uppercase; color: #F05136; margin-bottom: 14px;
}
.fp-title {
  font-size: 46px; font-weight: 900; line-height: 1.08; margin: 0;
  color: #141414; letter-spacing: -.5px;
}
.fp-title span { font-size: inherit; font-weight: inherit; }
.fp-sub { font-size: 18px; font-weight: 600; color: #3A3A3A; margin-top: 14px; }

.fp-graph-wrap { position: absolute; right: 40px; top: 190px; width: 370px; background: #F5F5F5; border-radius: 16px; padding: 22px 14px 10px 18px; box-sizing: border-box; }
.fp-graph { width: 100%; height: auto; display: block; overflow: visible; }
.fp-graph text { font-weight: 700; }

/* curves draw themselves, then labels fade in */
.fp-curve { stroke-dasharray: 1; stroke-dashoffset: 1; animation: fp-draw 1.4s ease-out forwards; }
.fp-lbl { opacity: 0; animation: fp-fade .5s ease-out forwards; }
@keyframes fp-draw { to { stroke-dashoffset: 0; } }
@keyframes fp-fade { to { opacity: 1; } }

/* sorting bars: shuffle → sorted, on a loop */
.fp-bars { display: flex; align-items: flex-end; gap: 6px; height: 72px; margin-top: 26px; }
.fp-bars i { display: block; width: 22px; border-radius: 4px 4px 0 0; height: var(--a); background: #D9D9D9;
  animation: fp-sort 6s ease-in-out infinite; }
@keyframes fp-sort {
  0%, 20%  { height: var(--a); background: #D9D9D9; }
  45%, 85% { height: var(--b); background: #F05136; }
  100%     { height: var(--a); background: #D9D9D9; }
}
.fp-bars-cap { font-size: 11px; color: #7A7A7A; margin-top: 6px; letter-spacing: .04em; }

@media (prefers-reduced-motion: reduce) {
  .fp-curve, .fp-lbl, .fp-bars i { animation: none; stroke-dashoffset: 0; opacity: 1; }
}

</style>
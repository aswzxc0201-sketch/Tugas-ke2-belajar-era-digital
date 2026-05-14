# Tugas-ke2-belajar-era-digital
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Literasi Kontemporer: Warga Digital & Jurnalisme Warga</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
/* ══════════════════════════════════════════
   RESET & ROOT
══════════════════════════════════════════ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --navy:    #1e3a5f;
  --teal:    #0d9e75;
  --gold:    #c9933a;
  --gold-lt: #f5dfa5;
  --ink:     #1a1a2e;
  --ink-2:   #3d3d5c;
  --ink-3:   #8888aa;
  --surface: #f4f3ef;
  --white:   #ffffff;
  --green:   #0a4d3c;
  --purple:  #3b1f5c;
  --warm:    #4d2a10;
  --r:       14px;
  --r-lg:    22px;
  --ease:    cubic-bezier(.4,0,.2,1);
}
html { scroll-behavior: smooth; font-size: 16px; }
body { font-family: 'Inter', sans-serif; background: var(--surface); color: var(--ink); line-height: 1.7; overflow-x: hidden; }
img { display: block; max-width: 100%; }
strong { font-weight: 600; }

/* ══════════════════════════════════════════
   READING PROGRESS BAR
══════════════════════════════════════════ */
#progress-bar {
  position: fixed; top: 0; left: 0; height: 3px; width: 0%;
  background: linear-gradient(90deg, var(--gold), var(--teal));
  z-index: 9999; transition: width .08s linear;
}

/* ══════════════════════════════════════════
   NAVBAR
══════════════════════════════════════════ */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
  display: flex; align-items: center; justify-content: space-between;
  padding: .9rem 3rem;
  background: rgba(244,243,239,.94);
  backdrop-filter: blur(16px);
  border-bottom: 1px solid rgba(0,0,0,.06);
  transition: box-shadow .3s;
}
nav.scrolled { box-shadow: 0 2px 24px rgba(0,0,0,.08); }
.nav-logo {
  font-family: 'Playfair Display', serif;
  font-size: .95rem; font-weight: 700;
  color: var(--navy); letter-spacing: -.01em;
  display: flex; align-items: center; gap: .5rem;
}
.nav-logo span {
  width: 28px; height: 28px; border-radius: 8px;
  background: var(--navy); color: var(--gold);
  display: flex; align-items: center; justify-content: center;
  font-size: .75rem; font-weight: 700;
}
.nav-links { display: flex; gap: 0; list-style: none; }
.nav-links a {
  font-size: .78rem; font-weight: 500; color: var(--ink-2);
  text-decoration: none; padding: .45rem .9rem; border-radius: 8px;
  letter-spacing: .05em; text-transform: uppercase;
  transition: background .2s, color .2s;
}
.nav-links a:hover, .nav-links a.active { background: var(--navy); color: #fff; }

/* Side nav dots */
.side-nav {
  position: fixed; right: 1.5rem; top: 50%; transform: translateY(-50%);
  display: flex; flex-direction: column; gap: .7rem; z-index: 500;
}
.side-dot {
  width: 8px; height: 8px; border-radius: 50%;
  background: rgba(30,58,95,.2); cursor: pointer;
  transition: all .3s; position: relative;
}
.side-dot.active { background: var(--navy); transform: scale(1.4); }
.side-dot::after {
  content: attr(data-label);
  position: absolute; right: 16px; top: 50%; transform: translateY(-50%);
  white-space: nowrap; font-size: .7rem; font-weight: 500;
  color: var(--navy); background: #fff;
  padding: .2rem .55rem; border-radius: 6px;
  box-shadow: 0 2px 8px rgba(0,0,0,.12);
  opacity: 0; pointer-events: none;
  transition: opacity .2s;
}
.side-dot:hover::after { opacity: 1; }

/* ══════════════════════════════════════════
   HERO
══════════════════════════════════════════ */
.hero {
  min-height: 100vh;
  background: var(--navy);
  display: flex; flex-direction: column;
  justify-content: center; align-items: center;
  text-align: center; padding: 9rem 2rem 7rem;
  position: relative; overflow: hidden;
}
/* animated background blobs */
.hero-blob {
  position: absolute; border-radius: 50%;
  filter: blur(80px); opacity: .25; pointer-events: none;
}
.blob-1 { width: 520px; height: 520px; background: #1e6b9e; top: -120px; left: -100px; animation: blobMove1 12s ease-in-out infinite; }
.blob-2 { width: 380px; height: 380px; background: #0d9e75; bottom: -80px; right: -60px; animation: blobMove2 15s ease-in-out infinite; }
.blob-3 { width: 280px; height: 280px; background: var(--gold); top: 40%; left: 60%; animation: blobMove3 10s ease-in-out infinite; }
@keyframes blobMove1 { 0%,100%{transform:translate(0,0) scale(1)} 50%{transform:translate(40px,30px) scale(1.05)} }
@keyframes blobMove2 { 0%,100%{transform:translate(0,0) scale(1)} 50%{transform:translate(-30px,-40px) scale(1.08)} }
@keyframes blobMove3 { 0%,100%{transform:translate(0,0) scale(1)} 50%{transform:translate(20px,-30px) scale(.95)} }

.hero-eyebrow {
  font-size: .7rem; font-weight: 600; letter-spacing: .22em;
  text-transform: uppercase; color: var(--gold);
  margin-bottom: 1.6rem; position: relative;
  opacity: 0; animation: fadeUp .8s .2s var(--ease) forwards;
  display: flex; align-items: center; gap: .75rem;
}
.hero-eyebrow::before, .hero-eyebrow::after {
  content: ''; flex: 1; max-width: 40px; height: 1px; background: var(--gold); opacity: .5;
}
.hero-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.2rem, 5.5vw, 4.2rem);
  font-weight: 900; color: #fff; line-height: 1.12;
  margin-bottom: 1.6rem; max-width: 840px;
  opacity: 0; animation: fadeUp .9s .4s var(--ease) forwards; position: relative;
}
.hero-title em { font-style: italic; color: var(--gold); }
.hero-title .underline-word {
  position: relative; display: inline-block;
}
.hero-title .underline-word::after {
  content: ''; position: absolute; bottom: -4px; left: 0; width: 100%; height: 3px;
  background: var(--teal); border-radius: 2px;
}
.hero-desc {
  font-size: 1.05rem; font-weight: 300; color: rgba(255,255,255,.7);
  max-width: 540px; margin-bottom: 3rem;
  opacity: 0; animation: fadeUp .9s .6s var(--ease) forwards; position: relative;
}
.hero-chips {
  display: flex; flex-wrap: wrap; gap: .55rem; justify-content: center;
  opacity: 0; animation: fadeUp .9s .8s var(--ease) forwards; position: relative;
  margin-bottom: 1rem;
}
.chip {
  font-size: .75rem; font-weight: 500; letter-spacing: .04em;
  padding: .4rem 1rem; border-radius: 999px;
  border: 1px solid rgba(255,255,255,.18);
  color: rgba(255,255,255,.82); background: rgba(255,255,255,.07);
  transition: background .2s, color .2s;
}
.chip:hover { background: rgba(255,255,255,.15); color: #fff; }
.hero-cta {
  margin-top: 2.5rem;
  opacity: 0; animation: fadeUp .9s 1s var(--ease) forwards; position: relative;
}
.btn-primary {
  display: inline-flex; align-items: center; gap: .6rem;
  background: var(--gold); color: var(--ink);
  font-size: .85rem; font-weight: 700; padding: .8rem 2rem;
  border-radius: 999px; text-decoration: none;
  transition: transform .2s, box-shadow .2s;
  box-shadow: 0 4px 20px rgba(201,147,58,.4);
}
.btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 28px rgba(201,147,58,.5); }
.btn-primary svg { width: 16px; height: 16px; }
.hero-scroll-hint {
  position: absolute; bottom: 2.5rem; left: 50%; transform: translateX(-50%);
  display: flex; flex-direction: column; align-items: center; gap: .4rem;
  opacity: 0; animation: fadeUp .8s 1.4s var(--ease) forwards;
}
.scroll-label { font-size: .65rem; color: rgba(255,255,255,.35); letter-spacing: .14em; text-transform: uppercase; }
.scroll-chevron { width: 24px; height: 24px; border-right: 2px solid rgba(255,255,255,.3); border-bottom: 2px solid rgba(255,255,255,.3); transform: rotate(45deg); animation: bounce 1.8s infinite; }

/* ══════════════════════════════════════════
   STAT STRIP
══════════════════════════════════════════ */
.stat-strip {
  display: grid; grid-template-columns: repeat(4,1fr);
  background: var(--white); border-bottom: 1px solid rgba(0,0,0,.05);
}
.stat-item {
  padding: 2.2rem 1.5rem; text-align: center;
  border-right: 1px solid rgba(0,0,0,.05);
  transition: background .2s;
  position: relative; overflow: hidden;
}
.stat-item:last-child { border-right: none; }
.stat-item::before {
  content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 3px;
  background: var(--navy); transform: scaleX(0); transition: transform .3s;
}
.stat-item:hover::before { transform: scaleX(1); }
.stat-item:hover { background: #eef5fb; }
.stat-num {
  font-family: 'Playfair Display', serif;
  font-size: 2.6rem; font-weight: 900; color: var(--navy); line-height: 1;
  display: block;
}
.stat-label { font-size: .78rem; color: var(--ink-3); margin-top: .35rem; font-weight: 500; }

/* ══════════════════════════════════════════
   SECTION SHELLS
══════════════════════════════════════════ */
.section {
  padding: 7rem 0;
  opacity: 0; transform: translateY(48px);
  transition: opacity .75s var(--ease), transform .75s var(--ease);
}
.section.visible { opacity: 1; transform: translateY(0); }
.section-inner { max-width: 1100px; margin: 0 auto; padding: 0 2.5rem; }
.section-tag {
  display: inline-flex; align-items: center; gap: .6rem;
  font-size: .68rem; font-weight: 700; letter-spacing: .18em;
  text-transform: uppercase; margin-bottom: .9rem;
}
.section-tag .tag-bar { width: 28px; height: 2px; border-radius: 2px; background: currentColor; }
.section-h { font-family: 'Playfair Display', serif; font-size: clamp(1.9rem,3vw,2.9rem); font-weight: 900; line-height: 1.18; margin-bottom: 2.8rem; max-width: 640px; }

/* ══════════════════════════════════════════
   SECTION 1 — WARGA DIGITAL
══════════════════════════════════════════ */
.s1 { background: var(--surface); }
.s1 .section-tag { color: var(--teal); }
.s1 .section-h { color: var(--ink); }

.s1-layout { display: grid; grid-template-columns: 1fr 1fr; gap: 3.5rem; align-items: start; }
.s1-prose p { font-size: 1rem; color: var(--ink-2); margin-bottom: 1.3rem; line-height: 1.88; }
.s1-prose .quote-block {
  border-left: 3px solid var(--teal); padding: 1rem 1.4rem;
  background: #e8f8f2; border-radius: 0 var(--r) var(--r) 0;
  font-size: .92rem; color: var(--green); font-style: italic; line-height: 1.7;
  margin-top: 1.5rem;
}

.char-panel {
  background: var(--navy); border-radius: var(--r-lg); padding: 2.2rem;
  box-shadow: 0 20px 60px rgba(30,58,95,.22);
}
.char-panel-head {
  font-family: 'Playfair Display', serif;
  font-size: 1rem; font-weight: 700; color: var(--gold); margin-bottom: 1.6rem;
  display: flex; align-items: center; gap: .7rem;
}
.char-panel-head::after { content: ''; flex: 1; height: 1px; background: rgba(255,255,255,.1); }
.char-item {
  display: flex; align-items: flex-start; gap: .9rem;
  padding: .85rem 0; border-bottom: 1px solid rgba(255,255,255,.08);
  transition: background .2s; border-radius: 8px; padding-left: .3rem; padding-right: .3rem;
}
.char-item:last-child { border-bottom: none; }
.char-item:hover { background: rgba(255,255,255,.04); }
.char-num {
  flex-shrink: 0; width: 26px; height: 26px; border-radius: 50%;
  background: var(--gold); color: var(--navy);
  display: flex; align-items: center; justify-content: center;
  font-size: .65rem; font-weight: 700; margin-top: 1px;
}
.char-text { font-size: .88rem; color: rgba(255,255,255,.82); line-height: 1.55; }
.char-text strong { color: rgba(255,255,255,1); font-weight: 600; }

/* ══════════════════════════════════════════
   SECTION 2 — JURNALISME WARGA
══════════════════════════════════════════ */
.s2 { background: #182b16; }
.s2 .section-tag { color: #6ecba0; }
.s2 .section-h { color: #fff; }

.feature-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 1.5rem; margin-bottom: 3rem; }
.feat-card {
  background: rgba(255,255,255,.05); border: 1px solid rgba(255,255,255,.1);
  border-radius: var(--r-lg); padding: 1.8rem 1.5rem;
  transition: background .25s, transform .25s, border-color .25s;
  cursor: default;
}
.feat-card:hover { background: rgba(255,255,255,.09); transform: translateY(-5px); border-color: rgba(110,203,160,.35); }
.feat-icon {
  width: 48px; height: 48px; border-radius: 12px;
  background: rgba(110,203,160,.12); border: 1px solid rgba(110,203,160,.2);
  display: flex; align-items: center; justify-content: center;
  font-size: 1.4rem; margin-bottom: 1.2rem;
  transition: transform .25s;
}
.feat-card:hover .feat-icon { transform: scale(1.1); }
.feat-card h4 { font-weight: 600; color: #fff; font-size: .95rem; margin-bottom: .55rem; }
.feat-card p { font-size: .84rem; color: rgba(255,255,255,.58); line-height: 1.7; }

.s2-prose {
  background: rgba(255,255,255,.04); border: 1px solid rgba(255,255,255,.08);
  border-radius: var(--r-lg); padding: 2rem 2.5rem;
}
.s2-prose p { font-size: .98rem; color: rgba(255,255,255,.75); line-height: 1.88; margin-bottom: 1.1rem; }
.s2-prose p:last-child { margin-bottom: 0; }

/* ══════════════════════════════════════════
   SECTION 3 — KOMPARASI
══════════════════════════════════════════ */
.s3 { background: var(--white); }
.s3 .section-tag { color: var(--purple); }
.s3 .section-h { color: var(--ink); }

.compare-wrap { display: grid; grid-template-columns: 1fr 56px 1fr; gap: 1rem; align-items: start; }
.cmp-card { border-radius: var(--r-lg); padding: 2.2rem; border: 1px solid rgba(0,0,0,.07); position: relative; overflow: hidden; }
.cmp-card::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 4px; }
.cmp-card.wd { background: #eef5fb; }
.cmp-card.wd::before { background: var(--navy); }
.cmp-card.jw { background: #eaf5f0; }
.cmp-card.jw::before { background: var(--teal); }

.cmp-badge {
  display: inline-block; font-size: .68rem; font-weight: 700; letter-spacing: .1em;
  text-transform: uppercase; padding: .28rem .75rem; border-radius: 999px;
  margin-bottom: 1rem;
}
.cmp-card.wd .cmp-badge { background: #cce2f5; color: #1a4a78; }
.cmp-card.jw .cmp-badge { background: #c0e8d4; color: #0a3d25; }
.cmp-card h3 { font-family: 'Playfair Display', serif; font-size: 1.3rem; font-weight: 700; margin-bottom: 1.4rem; }
.cmp-card.wd h3 { color: var(--navy); }
.cmp-card.jw h3 { color: var(--green); }

.cmp-row {
  display: flex; align-items: flex-start; gap: .7rem;
  padding: .7rem 0; border-bottom: 1px solid rgba(0,0,0,.06);
  font-size: .88rem; color: var(--ink-2); line-height: 1.55;
  transition: background .18s; border-radius: 6px; padding-left: .3rem; padding-right: .3rem;
}
.cmp-row:last-child { border-bottom: none; }
.cmp-row:hover { background: rgba(0,0,0,.03); }
.cmp-dot { flex-shrink: 0; width: 8px; height: 8px; border-radius: 50%; margin-top: 5px; }
.cmp-card.wd .cmp-dot { background: var(--navy); }
.cmp-card.jw .cmp-dot { background: var(--teal); }

.vs-col {
  display: flex; flex-direction: column; align-items: center;
  justify-content: center; padding-top: 3.5rem; gap: .5rem;
}
.vs-badge {
  width: 56px; height: 56px; border-radius: 50%;
  background: var(--ink); color: #fff;
  display: flex; align-items: center; justify-content: center;
  font-family: 'Playfair Display', serif; font-size: 1rem; font-weight: 900;
  box-shadow: 0 4px 16px rgba(0,0,0,.18);
}
.vs-line { width: 1px; flex: 1; background: rgba(0,0,0,.1); }

.cmp-summary {
  margin-top: 2rem; background: var(--ink); border-radius: var(--r-lg);
  padding: 2rem 2.5rem; display: flex; gap: 1.5rem; align-items: center;
}
.cmp-summary-icon { font-size: 2rem; flex-shrink: 0; }
.cmp-summary p { font-size: .96rem; color: rgba(255,255,255,.8); line-height: 1.82; }
.cmp-summary strong { color: var(--gold-lt); }

/* ══════════════════════════════════════════
   SECTION 4 — IMPLEMENTASI (TABS)
══════════════════════════════════════════ */
.s4 { background: #261510; }
.s4 .section-tag { color: #e8a87c; }
.s4 .section-h { color: #fff; }

.tab-bar {
  display: flex; gap: .5rem; margin-bottom: 2rem;
  background: rgba(255,255,255,.06); border-radius: 999px; padding: .35rem;
  width: fit-content;
}
.tab-btn {
  font-size: .82rem; font-weight: 600; padding: .5rem 1.4rem;
  border-radius: 999px; border: none; cursor: pointer;
  color: rgba(255,255,255,.55); background: transparent;
  transition: background .25s, color .25s; letter-spacing: .03em;
}
.tab-btn.active { background: var(--gold); color: var(--ink); }

.tab-content { display: none; }
.tab-content.active { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; animation: fadeIn .4s var(--ease); }
.impl-card {
  border-radius: var(--r-lg); padding: 2.2rem;
  position: relative; overflow: hidden;
  transition: transform .25s;
}
.impl-card:hover { transform: translateY(-4px); }
.impl-card.a { background: rgba(30,107,158,.18); border: 1px solid rgba(30,107,158,.3); }
.impl-card.b { background: rgba(13,158,117,.18); border: 1px solid rgba(13,158,117,.3); }
.impl-label {
  font-size: .68rem; font-weight: 700; letter-spacing: .16em;
  text-transform: uppercase; margin-bottom: .8rem;
}
.impl-card.a .impl-label { color: #7ec8f0; }
.impl-card.b .impl-label { color: #6ecb9d; }
.impl-card h3 { font-family: 'Playfair Display', serif; font-size: 1.25rem; font-weight: 700; color: #fff; margin-bottom: 1.1rem; }
.impl-card p { font-size: .9rem; color: rgba(255,255,255,.7); line-height: 1.78; }
.impl-num { position: absolute; bottom: 1rem; right: 1.5rem; font-family: 'Playfair Display', serif; font-size: 6rem; font-weight: 900; color: #fff; opacity: .05; line-height: 1; }

.impl-combined {
  display: none; gap: 2rem; flex-direction: column;
  animation: fadeIn .4s var(--ease);
}
.impl-combined.active { display: flex; }
.impl-combined .both-card {
  display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem;
}
.impl-combined .impl-card { flex: 1; }

.impl-note {
  margin-top: 1.5rem;
  background: rgba(201,147,58,.12); border: 1px solid rgba(201,147,58,.3);
  border-radius: var(--r); padding: 1.4rem 1.8rem;
  display: flex; gap: 1rem; align-items: flex-start;
}
.impl-note-icon { font-size: 1.3rem; flex-shrink: 0; margin-top: .1rem; }
.impl-note p { font-size: .9rem; color: var(--gold-lt); line-height: 1.78; }
.impl-note strong { color: var(--gold); }

/* ══════════════════════════════════════════
   QUIZ SECTION
══════════════════════════════════════════ */
.quiz-section {
  background: var(--surface); padding: 7rem 0;
  opacity: 0; transform: translateY(48px);
  transition: opacity .75s var(--ease), transform .75s var(--ease);
}
.quiz-section.visible { opacity: 1; transform: translateY(0); }
.quiz-wrap { max-width: 700px; margin: 0 auto; padding: 0 2.5rem; }
.quiz-header { text-align: center; margin-bottom: 3rem; }
.quiz-header .section-tag { justify-content: center; }
.quiz-header h2 { font-family: 'Playfair Display', serif; font-size: 2.2rem; font-weight: 900; color: var(--ink); margin-top: .6rem; }

.quiz-card {
  background: var(--white); border-radius: var(--r-lg); padding: 2.5rem;
  box-shadow: 0 4px 32px rgba(0,0,0,.07);
}
.quiz-progress-wrap { margin-bottom: 1.8rem; }
.quiz-meta { display: flex; justify-content: space-between; align-items: center; margin-bottom: .6rem; }
.quiz-meta span { font-size: .78rem; font-weight: 600; color: var(--ink-3); }
.quiz-meta .q-count { color: var(--navy); }
.quiz-bar-bg { height: 4px; background: #e5e5ef; border-radius: 4px; }
.quiz-bar-fill { height: 4px; background: linear-gradient(90deg, var(--navy), var(--teal)); border-radius: 4px; transition: width .4s var(--ease); }

.quiz-q { font-size: 1.05rem; font-weight: 600; color: var(--ink); margin-bottom: 1.5rem; line-height: 1.55; }
.quiz-options { display: flex; flex-direction: column; gap: .65rem; }
.quiz-opt {
  display: flex; align-items: center; gap: .85rem;
  padding: .9rem 1.2rem; border-radius: 10px;
  border: 1.5px solid #e0e0ec; cursor: pointer;
  font-size: .92rem; color: var(--ink-2);
  transition: border-color .2s, background .2s;
  user-select: none;
}
.quiz-opt:hover { border-color: var(--navy); background: #eef5fb; }
.quiz-opt.correct { border-color: var(--teal); background: #eaf8f2; color: var(--green); font-weight: 600; }
.quiz-opt.wrong { border-color: #e05252; background: #fdf0f0; color: #b03030; }
.quiz-opt .opt-icon { width: 22px; height: 22px; border-radius: 50%; border: 1.5px solid currentColor; display: flex; align-items: center; justify-content: center; font-size: .7rem; flex-shrink: 0; }
.quiz-opt.correct .opt-icon { background: var(--teal); border-color: var(--teal); color: #fff; }
.quiz-opt.wrong .opt-icon { background: #e05252; border-color: #e05252; color: #fff; }

.quiz-feedback {
  margin-top: 1.2rem; padding: 1rem 1.2rem; border-radius: 10px;
  font-size: .88rem; line-height: 1.6; display: none;
}
.quiz-feedback.show { display: block; }
.quiz-feedback.ok { background: #eaf8f2; color: var(--green); border: 1px solid #a8dfc2; }
.quiz-feedback.err { background: #fdf0f0; color: #b03030; border: 1px solid #f0b0b0; }

.quiz-actions { display: flex; justify-content: flex-end; margin-top: 1.5rem; gap: .7rem; }
.btn-quiz {
  font-size: .83rem; font-weight: 600; padding: .65rem 1.5rem;
  border-radius: 999px; border: none; cursor: pointer;
  transition: background .2s, transform .15s;
}
.btn-quiz:hover { transform: translateY(-1px); }
.btn-quiz.next { background: var(--navy); color: #fff; }
.btn-quiz.restart { background: var(--surface); color: var(--ink); border: 1.5px solid #d0d0e0; }

.quiz-result {
  text-align: center; padding: 2rem 0; display: none;
}
.quiz-result.show { display: block; }
.quiz-score { font-family: 'Playfair Display', serif; font-size: 4rem; font-weight: 900; color: var(--navy); }
.quiz-score-sub { font-size: 1rem; color: var(--ink-3); margin-bottom: 1.5rem; }
.quiz-result-msg { font-size: .95rem; color: var(--ink-2); line-height: 1.7; margin-bottom: 1.5rem; }

/* ══════════════════════════════════════════
   CLOSING
══════════════════════════════════════════ */
.closing {
  background: var(--navy); padding: 8rem 2rem;
  text-align: center;
  opacity: 0; transform: translateY(48px);
  transition: opacity .75s var(--ease), transform .75s var(--ease);
  position: relative; overflow: hidden;
}
.closing.visible { opacity: 1; transform: translateY(0); }
.closing-bg-text {
  position: absolute; font-family: 'Playfair Display', serif;
  font-size: 20vw; font-weight: 900; color: rgba(255,255,255,.03);
  top: 50%; left: 50%; transform: translate(-50%,-50%);
  pointer-events: none; white-space: nowrap; user-select: none;
}
.closing h2 { font-family: 'Playfair Display', serif; font-size: clamp(2rem,4vw,3.4rem); font-weight: 900; color: #fff; margin-bottom: 1.1rem; position: relative; }
.closing-sub { font-size: 1.02rem; color: rgba(255,255,255,.65); max-width: 540px; margin: 0 auto 2.8rem; position: relative; line-height: 1.75; }
.closing-tags { display: flex; flex-wrap: wrap; gap: .55rem; justify-content: center; position: relative; }
.c-tag {
  font-size: .78rem; font-weight: 500; padding: .45rem 1.1rem; border-radius: 999px;
  background: rgba(255,255,255,.1); color: rgba(255,255,255,.85);
  border: 1px solid rgba(255,255,255,.18);
  transition: background .2s;
}
.c-tag:hover { background: rgba(255,255,255,.18); }

/* ══════════════════════════════════════════
   FOOTER
══════════════════════════════════════════ */
footer { background: #0e1720; color: rgba(255,255,255,.4); text-align: center; padding: 1.6rem; font-size: .75rem; letter-spacing: .05em; }
footer span { color: var(--gold); opacity: .7; }

/* ══════════════════════════════════════════
   ANIMATIONS
══════════════════════════════════════════ */
@keyframes fadeUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
@keyframes bounce { 0%,100% { transform: rotate(45deg) translateY(0); } 50% { transform: rotate(45deg) translateY(7px); } }
@keyframes countUp { from { opacity: 0; transform: scale(.8); } to { opacity: 1; transform: scale(1); } }

/* ══════════════════════════════════════════
   RESPONSIVE
══════════════════════════════════════════ */
@media (max-width: 900px) {
  nav { padding: .9rem 1.4rem; }
  .nav-

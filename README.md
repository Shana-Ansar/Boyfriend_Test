<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#fff8f5">
  <title>How Well Do You Know Me?</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #392d3c;
      --muted: #827481;
      --pink: #e87991;
      --pink-dark: #c95473;
      --rose: #fff0f2;
      --lavender: #f2efff;
      --line: #eee5e9;
      --white: #fff;
      --shadow: 0 24px 70px rgba(87, 52, 72, .11);
    }

    * { box-sizing: border-box; }

    body {
      min-height: 100vh;
      margin: 0;
      padding: 32px 18px;
      display: grid;
      place-items: center;
      color: var(--ink);
      background:
        radial-gradient(ellipse at 10% 12%, #ffe6eb 0, transparent 34%),
        radial-gradient(ellipse at 92% 84%, #eae5ff 0, transparent 34%),
        #fffaf8;
      font-family: "Segoe UI", "Trebuchet MS", sans-serif;
    }

    .romantic-background {
      position: fixed;
      z-index: 0;
      inset: 0;
      overflow: hidden;
      pointer-events: none;
    }

    .romance-scene {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
    }

    .scene-hearts { animation: show-hearts 180s linear infinite; }
    .scene-petals { animation: show-petals 180s linear infinite; }
    .scene-letters { animation: show-letters 180s linear infinite; }
    .bg-heart { transform-box: fill-box; transform-origin: center; animation: float-up 8s ease-in-out infinite; }
    .twinkle { transform-box: fill-box; transform-origin: center; animation: twinkle 2.4s ease-in-out infinite alternate; }
    .petal { transform-box: fill-box; transform-origin: center; animation: petal-fall 10s ease-in-out infinite; }
    .love-letter { transform-box: fill-box; transform-origin: center; animation: letter-sway 5s ease-in-out infinite; }
    .letter-heart { transform-box: fill-box; transform-origin: center; animation: letter-heart-pop 4s ease-in-out infinite; }

    @keyframes show-hearts {
      0%, 32.7% { opacity: 1; }
      33.4%, 100% { opacity: 0; }
    }

    @keyframes show-petals {
      0%, 33.2% { opacity: 0; }
      34%, 65.9% { opacity: 1; }
      66.7%, 100% { opacity: 0; }
    }

    @keyframes show-letters {
      0%, 66.5% { opacity: 0; }
      67.3%, 99.3% { opacity: 1; }
      100% { opacity: 0; }
    }

    @keyframes float-up {
      0%, 100% { opacity: .45; transform: translateY(8px) scale(.9); }
      50% { opacity: .9; transform: translateY(-18px) scale(1.08); }
    }

    @keyframes twinkle {
      from { opacity: .3; transform: scale(.7); }
      to { opacity: 1; transform: scale(1.15); }
    }

    @keyframes petal-fall {
      0%, 100% { opacity: 0; transform: translateY(-22px) rotate(0); }
      15%, 80% { opacity: .75; }
      55% { opacity: .9; transform: translateY(42px) rotate(65deg); }
    }

    @keyframes letter-sway {
      0%, 100% { transform: translateY(4px) rotate(-5deg); }
      50% { transform: translateY(-7px) rotate(5deg); }
    }

    @keyframes letter-heart-pop {
      0%, 25%, 100% { opacity: 0; transform: translateY(8px) scale(.5); }
      40%, 75% { opacity: .9; transform: translateY(-8px) scale(1); }
    }

    button, input { font: inherit; }
    button { cursor: pointer; }

    .app {
      position: relative;
      z-index: 1;
      width: min(100%, 660px);
      overflow: hidden;
      border: 1px solid rgba(255,255,255,.9);
      border-radius: 28px;
      background: rgba(255,255,255,.94);
      box-shadow: var(--shadow);
    }

    .top {
      padding: 28px 34px 22px;
      text-align: center;
      background: linear-gradient(135deg, #fff1f2, #f8f2ff);
    }

    .love-scene {
      display: block;
      width: min(100%, 220px);
      height: 118px;
      margin: 0 auto 8px;
      overflow: visible;
    }

    .couple-art {
      transform-origin: 120px 90px;
      animation: cuddle 3.8s ease-in-out infinite;
    }

    .floating-heart {
      transform-box: fill-box;
      transform-origin: center;
      animation: float-heart 2.7s ease-in-out infinite;
    }

    .floating-heart:nth-of-type(2) { animation-delay: .6s; }
    .floating-heart:nth-of-type(3) { animation-delay: 1.2s; }

    @keyframes cuddle {
      0%, 100% { transform: translateY(1px) rotate(-1deg); }
      50% { transform: translateY(-2px) rotate(1deg); }
    }

    @keyframes float-heart {
      0%, 100% { opacity: .6; transform: translateY(3px) scale(.92); }
      50% { opacity: 1; transform: translateY(-5px) scale(1.08); }
    }

    .eyebrow {
      margin: 0 0 9px;
      color: var(--pink-dark);
      font-size: .75rem;
      font-weight: 800;
      letter-spacing: .15em;
      text-transform: uppercase;
    }

    h1 {
      margin: 0;
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(2rem, 7vw, 3rem);
      font-weight: 600;
      letter-spacing: -.045em;
    }

    .subtitle {
      max-width: 430px;
      margin: 10px auto 0;
      color: var(--muted);
      font-size: .98rem;
      line-height: 1.55;
    }

    main { padding: 28px 34px 34px; }

    .intro {
      margin: 0 0 22px;
      color: var(--muted);
      font-size: .94rem;
      line-height: 1.6;
    }

    .setup-list { display: grid; gap: 14px; }

    .setup-card {
      padding: 17px;
      border: 1px solid var(--line);
      border-radius: 17px;
      background: #fffdfd;
      transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
    }

    .setup-card:focus-within { border-color: #e9a1b2; }

    .setup-card h2 {
      margin: 0 0 12px;
      font-size: 1rem;
      line-height: 1.4;
    }

    .options {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
    }

    .option {
      position: relative;
      display: flex;
      min-height: 43px;
      align-items: center;
      gap: 9px;
      padding: 9px 11px;
      border: 1px solid var(--line);
      border-radius: 12px;
      color: #665a67;
      background: white;
      font-size: .86rem;
      line-height: 1.35;
      cursor: pointer;
      transition: border-color .16s, background .16s, transform .16s;
    }

    .option:hover { border-color: #e9a1b2; }
    .option:focus-within { outline: 2px solid #e87991; outline-offset: 2px; }
    .option:has(input:checked) { border-color: var(--pink); color: var(--pink-dark); background: var(--rose); }
    .option input { accent-color: var(--pink-dark); margin: 0; flex: 0 0 auto; }

    .field-label {
      display: block;
      margin: 22px 0 7px;
      font-size: .86rem;
      font-weight: 700;
    }

    .text-input {
      width: 100%;
      min-height: 47px;
      padding: 11px 14px;
      border: 1px solid var(--line);
      border-radius: 12px;
      outline: none;
      background: #fffdfd;
    }

    .text-input:focus { border-color: var(--pink); box-shadow: 0 0 0 3px #e8799122; }

    .primary, .secondary {
      min-height: 49px;
      border: 0;
      border-radius: 14px;
      font-weight: 750;
      transition: transform .16s, box-shadow .16s, background .16s;
    }

    .primary {
      width: 100%;
      margin-top: 21px;
      padding: 12px 20px;
      color: white;
      background: linear-gradient(100deg, #e87991, #d96f9d);
      box-shadow: 0 8px 18px #d96f9d35;
    }

    .primary:hover { transform: translateY(-2px); box-shadow: 0 11px 22px #d96f9d45; }
    .primary:focus-visible, .secondary:focus-visible { outline: 3px solid #aa5a9a; outline-offset: 3px; }

    .quiz-head {
      display: flex;
      justify-content: space-between;
      margin-bottom: 10px;
      color: var(--muted);
      font-size: .83rem;
      font-weight: 700;
    }

    .progress {
      height: 8px;
      overflow: hidden;
      margin-bottom: 27px;
      border-radius: 10px;
      background: #f1ebef;
    }

    .progress-fill {
      height: 100%;
      border-radius: inherit;
      background: linear-gradient(90deg, #e87991, #bd8edb);
      transition: width .25s ease;
    }

    .selection-hint { margin: -13px 0 20px; color: var(--muted); font-size: .86rem; line-height: 1.5; }
    .selection-rule { margin: -4px 0 11px; color: var(--muted); font-size: .82rem; }
    .validation-message { margin: 14px 0 0; color: #bd6478; font-size: .9rem; font-weight: 700; }

    .question {
      margin: 0 0 20px;
      font-family: Georgia, "Times New Roman", serif;
      font-size: clamp(1.45rem, 5vw, 1.9rem);
      line-height: 1.3;
    }

    .answer-list { display: grid; gap: 10px; }
    .answer {
      display: flex;
      align-items: center;
      gap: 12px;
      min-height: 56px;
      padding: 13px 15px;
      border: 1px solid var(--line);
      border-radius: 14px;
      color: var(--ink);
      background: white;
      text-align: left;
      transition: border-color .18s ease, background .18s ease, transform .18s ease, box-shadow .18s ease;
    }

    .answer:hover { border-color: #e9a1b2; background: #fff9fa; }
    .answer.selected { border-color: var(--pink); background: var(--rose); box-shadow: 0 0 0 2px #e879911c; }
    .answer:focus-visible { outline: 2px solid #e87991; outline-offset: 3px; }
    .answer-mark {
      display: grid;
      width: 25px;
      height: 25px;
      flex: 0 0 25px;
      place-items: center;
      border: 1px solid #e8dfe5;
      border-radius: 50%;
      color: var(--pink-dark);
      font-size: .75rem;
      font-weight: 800;
    }

    .answer.selected .answer-mark { border-color: var(--pink); background: white; }
    .quiz-actions { display: flex; gap: 10px; margin-top: 22px; }
    .quiz-actions .primary { margin: 0; flex: 1; }
    .secondary { padding: 12px 18px; border: 1px solid var(--line); color: var(--ink); background: white; }
    .secondary:hover { background: #faf6f8; }

    .result { text-align: center; }
    .result-emoji { margin: 4px 0 7px; font-size: 3.4rem; }
    .result-score { margin: 0; color: var(--pink-dark); font-size: 2.4rem; font-weight: 800; }
    .result-title { margin: 7px 0; font-family: Georgia, "Times New Roman", serif; font-size: 1.8rem; }
    .result-copy { max-width: 420px; margin: 10px auto 22px; color: var(--muted); line-height: 1.6; }
    .review { display: grid; gap: 9px; text-align: left; }
    .review-item { padding: 12px 14px; border-radius: 12px; background: #faf7fa; font-size: .88rem; line-height: 1.45; }
    .review-title { margin: 24px 0 10px; text-align: left; font-size: 1rem; }
    .review-question { margin: 0 0 6px; font-size: .96rem; line-height: 1.4; }
    .review-status { margin: 0 0 5px; font-weight: 800; }
    .answer-line { margin: 3px 0 0; color: #665a67; }
    .review-item strong { display: inline; }
    .correct { color: #39836b; }
    .wrong { color: #bd6478; }
    [hidden] { display: none !important; }

    @media (hover: hover) {
      .setup-card:hover {
        transform: translateY(-2px);
        border-color: #e9a1b2;
        box-shadow: 0 12px 24px rgba(87, 52, 72, .08);
      }

      .option:hover { transform: translateY(-1px); box-shadow: 0 5px 12px rgba(87, 52, 72, .07); }
      .answer:hover { transform: translateY(-2px); box-shadow: 0 9px 20px rgba(87, 52, 72, .08); }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        scroll-behavior: auto !important;
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: .01ms !important;
      }
    }

    @media (max-width: 540px) {
      body { padding: 14px 10px; }
      .app { border-radius: 22px; }
      .top { padding: 24px 20px 19px; }
      main { padding: 23px 19px 25px; }
      .options { grid-template-columns: 1fr; }
      .setup-card { padding: 14px; }
      .quiz-actions { flex-direction: column-reverse; }
    }
  </style>
</head>
<body>
  <div class="romantic-background" aria-hidden="true">
    <svg class="romance-scene scene-hearts" viewBox="0 0 1200 800" preserveAspectRatio="none">
      <g transform="translate(145 220)"><path class="bg-heart" d="M0 10 C-38 -14 -18 -42 0 -22 C18 -42 38 -14 0 10Z" fill="#e87991"/></g>
      <g transform="translate(1050 280)"><path class="bg-heart" d="M0 10 C-38 -14 -18 -42 0 -22 C18 -42 38 -14 0 10Z" fill="#bd8edb" style="animation-delay:2s"/></g>
      <g transform="translate(220 665)"><path class="bg-heart" d="M0 10 C-38 -14 -18 -42 0 -22 C18 -42 38 -14 0 10Z" fill="#ef9aa8" style="animation-delay:1s"/></g>
      <g transform="translate(1000 645)"><path class="bg-heart" d="M0 10 C-38 -14 -18 -42 0 -22 C18 -42 38 -14 0 10Z" fill="#e87991" style="animation-delay:3s"/></g>
      <path class="twinkle" d="M325 180 L331 195 L346 201 L331 207 L325 222 L319 207 L304 201 L319 195Z" fill="#d6b7e8"/>
      <path class="twinkle" d="M875 490 L880 502 L892 507 L880 512 L875 524 L870 512 L858 507 L870 502Z" fill="#f0bd76" style="animation-delay:1.2s"/>
      <circle class="twinkle" cx="1040" cy="150" r="5" fill="#e87991" style="animation-delay:.7s"/>
      <circle class="twinkle" cx="180" cy="470" r="4" fill="#bd8edb" style="animation-delay:1.7s"/>
    </svg>
    <svg class="romance-scene scene-petals" viewBox="0 0 1200 800" preserveAspectRatio="none">
      <g transform="translate(130 125)"><path class="petal" d="M0 0 C-28 -27 -20 -53 0 -60 C20 -53 28 -27 0 0Z" fill="#ef9aa8"/></g>
      <g transform="translate(330 300)"><path class="petal" d="M0 0 C-28 -27 -20 -53 0 -60 C20 -53 28 -27 0 0Z" fill="#d8b8e9" style="animation-delay:2s"/></g>
      <g transform="translate(1010 145)"><path class="petal" d="M0 0 C-28 -27 -20 -53 0 -60 C20 -53 28 -27 0 0Z" fill="#f3b4bd" style="animation-delay:1s"/></g>
      <g transform="translate(910 560)"><path class="petal" d="M0 0 C-28 -27 -20 -53 0 -60 C20 -53 28 -27 0 0Z" fill="#d8b8e9" style="animation-delay:3s"/></g>
      <g transform="translate(185 680)"><path class="petal" d="M0 0 C-28 -27 -20 -53 0 -60 C20 -53 28 -27 0 -60Z" fill="#f3b4bd" style="animation-delay:4s"/></g>
      <path class="twinkle" d="M520 175 L527 191 L543 198 L527 205 L520 221 L513 205 L497 198 L513 191Z" fill="#f0bd76"/>
      <path class="twinkle" d="M740 630 L746 643 L759 649 L746 655 L740 668 L734 655 L721 649 L734 643Z" fill="#e87991" style="animation-delay:1.3s"/>
    </svg>
    <svg class="romance-scene scene-letters" viewBox="0 0 1200 800" preserveAspectRatio="none">
      <g transform="translate(150 280)">
        <g class="love-letter">
          <rect x="-47" y="-32" width="94" height="64" rx="9" fill="#fff5f5" stroke="#e5a0b1" stroke-width="3"/>
          <path d="M-44 -27 L0 7 L44 -27" fill="none" stroke="#e5a0b1" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
          <path class="letter-heart" d="M0 -19 C-10 -29 -23 -14 0 2 C23 -14 10 -29 0 -19Z" fill="#e87991"/>
        </g>
      </g>
      <g transform="translate(1040 505)">
        <g class="love-letter" style="animation-delay:1.5s">
          <rect x="-47" y="-32" width="94" height="64" rx="9" fill="#f8f3ff" stroke="#b89bd1" stroke-width="3"/>
          <path d="M-44 -27 L0 7 L44 -27" fill="none" stroke="#b89bd1" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
          <path class="letter-heart" d="M0 -19 C-10 -29 -23 -14 0 2 C23 -14 10 -29 0 -19Z" fill="#bd8edb" style="animation-delay:1s"/>
        </g>
      </g>
      <g transform="translate(330 600)"><path class="bg-heart" d="M0 10 C-38 -14 -18 -42 0 -22 C18 -42 38 -14 0 10Z" fill="#ef9aa8"/></g>
      <g transform="translate(870 180)"><path class="bg-heart" d="M0 10 C-38 -14 -18 -42 0 -22 C18 -42 38 -14 0 10Z" fill="#bd8edb" style="animation-delay:2s"/></g>
    </svg>
  </div>
  <div class="app">
    <header class="top">
      <svg class="love-scene" viewBox="0 0 240 132" role="img" aria-label="A little animated illustration of a couple cuddling, surrounded by hearts">
        <ellipse cx="120" cy="83" rx="91" ry="45" fill="#ffe2e9"/>
        <path class="floating-heart" d="M56 42 C47 34 36 47 56 60 C76 47 65 34 56 42Z" fill="#e87991"/>
        <path class="floating-heart" d="M185 35 C179 29 171 38 185 48 C199 38 191 29 185 35Z" fill="#c08bd3"/>
        <path class="floating-heart" d="M207 74 C202 69 195 77 207 86 C219 77 212 69 207 74Z" fill="#ef9aa8"/>
        <g class="couple-art">
          <path d="M57 132 C61 104 77 88 101 88 C120 88 130 102 135 132Z" fill="#e87991"/>
          <path d="M109 132 C114 101 127 87 148 87 C173 87 184 105 188 132Z" fill="#a88ac9"/>
          <path d="M78 95 C96 108 134 109 163 91" fill="none" stroke="#f1bc9e" stroke-width="11" stroke-linecap="round"/>
          <path d="M90 95 C102 107 125 111 142 106" fill="none" stroke="#e9ac8d" stroke-width="7" stroke-linecap="round"/>
          <circle cx="103" cy="64" r="23" fill="#f3c4a4"/>
          <circle cx="143" cy="61" r="23" fill="#eab18f"/>
          <path d="M80 62 C79 39 94 32 108 37 C118 40 122 50 120 62 C114 57 110 52 108 47 C102 55 92 60 80 62Z" fill="#59404b"/>
          <path d="M121 57 C120 39 133 32 147 36 C160 40 166 51 164 64 C156 61 151 54 148 47 C142 54 133 58 121 57Z" fill="#493943"/>
          <path d="M97 67 Q100 70 103 67 M110 67 Q113 70 116 67" fill="none" stroke="#69494a" stroke-width="2" stroke-linecap="round"/>
          <path d="M136 64 Q139 67 142 64 M149 64 Q152 67 155 64" fill="none" stroke="#69494a" stroke-width="2" stroke-linecap="round"/>
          <path d="M104 77 Q108 81 113 77 M143 74 Q147 78 152 74" fill="none" stroke="#bf6f70" stroke-width="2" stroke-linecap="round"/>
          <circle cx="93" cy="73" r="4" fill="#e98d91" opacity=".55"/>
          <circle cx="158" cy="70" r="4" fill="#e98d91" opacity=".55"/>
        </g>
      </svg>
      <p class="eyebrow">A little love quiz <span aria-hidden="true">♡</span></p>
      <h1>How well do you know me?</h1>
      <p class="subtitle">Fifteen questions, one very important person, and absolutely no pressure. (Okay, maybe a tiny bit.)</p>
    </header>

    <main>
      <section id="setup-screen">
        <p class="intro"><span aria-hidden="true">🤫 </span>First, secretly set your correct answers. Select exactly 2 for questions 5, 6, 8, 9, and 14, and exactly 1 for every other question. Then hand over the phone and see how well he knows you.</p>
        <div id="setup-list" class="setup-list"></div>
        <label class="field-label" for="boyfriend-name">Who's taking the quiz? <span style="font-weight:400;color:var(--muted)">(optional)</span></label>
        <input id="boyfriend-name" class="text-input" type="text" maxlength="30" placeholder="His name">
        <p id="setup-error" class="validation-message" role="alert" hidden></p>
        <button id="start-button" class="primary" type="button">Set my answers &amp; start the quiz <span aria-hidden="true">→</span></button>
      </section>

      <section id="quiz-screen" hidden aria-live="polite">
        <div class="quiz-head"><span id="question-count"></span><span id="score-count"></span></div>
        <div class="progress" role="progressbar" aria-label="Quiz progress" aria-valuemin="0" aria-valuemax="9" aria-valuenow="1">
          <div id="progress-fill" class="progress-fill"></div>
        </div>
        <p id="selection-hint" class="selection-hint" role="status"></p>
        <h2 id="question-text" class="question"><span id="question-emoji" aria-hidden="true"></span> <span id="question-copy"></span></h2>
        <div id="answer-list" class="answer-list"></div>
        <div class="quiz-actions">
          <button id="back-button" class="secondary" type="button">← Back</button>
          <button id="next-button" class="primary" type="button" disabled>Next question →</button>
        </div>
      </section>

      <section id="result-screen" class="result" hidden aria-live="polite">
        <div id="result-emoji" class="result-emoji" aria-hidden="true"></div>
        <p id="result-score" class="result-score"></p>
        <h2 id="result-title" class="result-title"></h2>
        <p id="result-copy" class="result-copy"></p>
        <h3 class="review-title">Answer-by-answer review <span aria-hidden="true">📝</span></h3>
        <div id="review-list" class="review"></div>
        <button id="retry-button" class="primary" type="button">Try again <span aria-hidden="true">↻</span></button>
      </section>
    </main>
  </div>

  <script>
    const questions = [
      { emoji: "🗓️", text: "What's my idea of a perfect date?", choices: ["A cozy night in with snacks", "A fun day exploring somewhere new", "Dinner somewhere fancy", "A spontaneous little adventure"] },
      { emoji: "🍿", text: "Which treat would make my day instantly better?", choices: ["Chocolate or something sweet", "My favorite spicy snack", "A fancy coffee or tea", "Surprise me with anything"] },
      { emoji: "🍛", text: "What's my favorite food?", choices: ["Mandhi", "Briyani", "loaded fries", "burger "] },
      { emoji: "🍰", text: "If I could pick a dessert, what would I choose?", choices: ["Chocolate cake", "Ice cream", "Cookies or brownies", "Cheesecake"] },
      { emoji: "💌", text: "What kind of romance makes me happiest?", choices: ["A heartfelt handwritten note", "A surprise date planned just for me", "Care me like a kid", "A cozy night with quality time"] },
      { emoji: "📸", text: "Which moment we've shared is my favorite memory?", choices: ["Our first date", "our trucking", "A cozy night talking", "That time we couldn't stop laughing"] },
      { emoji: "🤗", text: "When I need cheering up, what works best?", choices: ["A big hug and a listen", "Make me laugh", "Bring me a treat", "Give me a little space, then check in"] },
      { emoji: "🥰", text: "What's my perfect kind of weekend?", choices: ["Relaxing at home with my Boyfriend", "Going out with friends", "A mini trip or day out", "A mix of plans and downtime"] },
      { emoji: "💖", text: "Which little thing makes me feel most loved?", choices: ["Sweet words and compliments", "Thoughtful little surprises", "Quality time together", "Help with the things on my plate"] },
      { emoji: "🎶", text: "What kind of music do I enjoy most?", choices: ["Pop", "Feel good", "Rock or indie", "Whatever fits my mood"] },
      { emoji: "✈️", text: "Where would I most love to go on a trip?", choices: ["A sunny beach", "A lively city", "Somewhere in the mountains", "A cozy little town"] },
      { emoji: "🌷", text: "What's my favorite way to spend a free afternoon?", choices: ["Watching a movie or show", "Going for a walk", "Go for a date", "Relaxing with a book or hobby"] },
      { emoji: "🥤", text: "Which drink would I choose first?", choices: ["Coffee", "Tea", "Chocolate milkshake", "A fizzy drink"] },
      { emoji: "🎁", text: "What kind of gift would make me happiest?", choices: ["Something that reminds me of you", "An experience together", "Something I've been wanting", "A handwritten card or letter"] },
      { emoji: "💕", text: "If we planned a spontaneous date, what would I pick?", choices: ["A cute cafe", "A movie night", "A scenic drive", "Trying something new together"] }
    ];

    const requiredSelectionCounts = questions.map((_, index) =>
      [4, 5, 7, 8, 13].includes(index) ? 2 : 1
    );
    const answers = questions.map(() => []);
    const boyfriendName = document.getElementById("boyfriend-name");
    const setupScreen = document.getElementById("setup-screen");
    const quizScreen = document.getElementById("quiz-screen");
    const resultScreen = document.getElementById("result-screen");
    let correctAnswers = [];
    let currentQuestion = 0;

    function renderSetup() {
      const list = document.getElementById("setup-list");
      list.innerHTML = questions.map((question, questionIndex) => `
        <fieldset class="setup-card" style="margin:0;min-width:0">
          <legend style="position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0">${question.text}</legend>
          <h2 aria-hidden="true">${questionIndex + 1}. <span>${question.emoji}</span> ${question.text}</h2>
          <p class="selection-rule">Select exactly ${requiredSelectionCounts[questionIndex]} correct answer${requiredSelectionCounts[questionIndex] === 1 ? "" : "s"}.</p>
          <div class="options">
            ${question.choices.map((choice, choiceIndex) => `
              <label class="option">
                <input type="checkbox" name="correct-${questionIndex}" value="${choiceIndex}">
                <span>${choice}</span>
              </label>
            `).join("")}
          </div>
        </fieldset>
      `).join("");
    }

    function showScreen(screen) {
      setupScreen.hidden = screen !== "setup";
      quizScreen.hidden = screen !== "quiz";
      resultScreen.hidden = screen !== "result";
    }

    function startQuiz() {
      const chosen = questions.map((_, index) =>
        [...document.querySelectorAll(`input[name="correct-${index}"]:checked`)].map(choice => Number(choice.value))
      );
      const firstInvalid = chosen.findIndex((choices, index) => choices.length !== requiredSelectionCounts[index]);
      if (firstInvalid !== -1) {
        const required = requiredSelectionCounts[firstInvalid];
        const setupError = document.getElementById("setup-error");
        setupError.textContent = `Question ${firstInvalid + 1} needs exactly ${required} correct answer${required === 1 ? "" : "s"}.`;
        setupError.hidden = false;
        const firstCheckbox = document.querySelector(`input[name="correct-${firstInvalid}"]`);
        firstCheckbox.focus();
        document.getElementById("setup-list").children[firstInvalid].scrollIntoView({ behavior: "smooth", block: "center" });
        return;
      }

      document.getElementById("setup-error").hidden = true;
      correctAnswers = chosen;
      answers.forEach(answer => answer.splice(0));
      currentQuestion = 0;
      document.getElementById("score-count").textContent = "";
      showScreen("quiz");
      renderQuestion();
    }

    function renderQuestion() {
      const question = questions[currentQuestion];
      const required = requiredSelectionCounts[currentQuestion];
      const selectedCount = answers[currentQuestion].length;
      document.getElementById("question-count").textContent = `QUESTION ${currentQuestion + 1} OF ${questions.length}`;
      document.getElementById("selection-hint").textContent = `Select exactly ${required} answer${required === 1 ? "" : "s"}. ${selectedCount} of ${required} selected.`;
      document.getElementById("progress-fill").style.width = `${((currentQuestion + 1) / questions.length) * 100}%`;
      document.querySelector(".progress").setAttribute("aria-valuemax", questions.length);
      document.querySelector(".progress").setAttribute("aria-valuenow", currentQuestion + 1);
      document.getElementById("question-emoji").textContent = question.emoji;
      document.getElementById("question-copy").textContent = question.text;
      document.getElementById("answer-list").innerHTML = question.choices.map((choice, index) => {
        const isSelected = answers[currentQuestion].includes(index);
        return `
        <button class="answer${isSelected ? " selected" : ""}" type="button" aria-pressed="${isSelected}" data-answer="${index}">
          <span class="answer-mark" aria-hidden="true">${String.fromCharCode(65 + index)}</span>
          <span>${choice}</span>
        </button>`;
      }).join("");
      document.getElementById("back-button").hidden = currentQuestion === 0;
      document.getElementById("next-button").textContent = currentQuestion === questions.length - 1 ? "See the results ♡" : "Next question →";
      document.getElementById("next-button").disabled = selectedCount !== required;

      document.querySelectorAll(".answer").forEach(button => {
        button.addEventListener("click", () => {
          const selectedAnswers = answers[currentQuestion];
          const answerIndex = Number(button.dataset.answer);
          const selectedIndex = selectedAnswers.indexOf(answerIndex);
          if (selectedIndex === -1) {
            if (selectedAnswers.length >= required) {
              document.getElementById("selection-hint").textContent = `You can select only ${required} answer${required === 1 ? "" : "s"} for this question.`;
              return;
            }
            selectedAnswers.push(answerIndex);
          } else {
            selectedAnswers.splice(selectedIndex, 1);
          }
          renderQuestion();
        });
      });
    }

    function showResults() {
      const questionIsCorrect = answers.map((selected, index) =>
        selected.length === correctAnswers[index].length &&
        selected.every(answer => correctAnswers[index].includes(answer))
      );
      const score = questionIsCorrect.filter(Boolean).length;
      const name = boyfriendName.value.trim();
      const results = [
        { min: 1, emoji: "🏆", title: "Okay, soulmate energy!", copy: "You know me inside and out. I'm keeping you." },
        { min: .75, emoji: "💖", title: "You really get me!", copy: "So close to a perfect score! Clearly, you pay attention." },
        { min: .4, emoji: "😊", title: "Not bad, cutie!", copy: "There's always more to learn about each other. Date night quiz rematch?" },
        { min: 0, emoji: "😏", title: "We need to talk…", copy: "Good thing I'm cute and willing to give you another chance." }
      ];
      const result = results.find(item => score / questions.length >= item.min);
      document.getElementById("result-emoji").textContent = result.emoji;
      document.getElementById("result-score").textContent = `${score} / ${questions.length}`;
      document.getElementById("result-title").textContent = name ? `${name}, ${result.title.toLowerCase()}` : result.title;
      document.getElementById("result-copy").textContent = result.copy;
      document.getElementById("review-list").innerHTML = questions.map((question, index) => {
        const isCorrect = questionIsCorrect[index];
        const picked = answers[index].map(answer => question.choices[answer]).join(", ") || "No answers selected";
        const correct = correctAnswers[index].map(answer => question.choices[answer]).join(", ");
        return `<article class="review-item"><h4 class="review-question">${index + 1}. <span aria-hidden="true">${question.emoji}</span> ${question.text}</h4><p class="review-status ${isCorrect ? "correct" : "wrong"}">${isCorrect ? "✓ Correct" : "✗ Incorrect"}</p><p class="answer-line"><strong>His answer(s):</strong> ${picked}</p><p class="answer-line"><strong>Correct answer(s):</strong> ${correct}</p></article>`;
      }).join("");
      showScreen("result");
    }

    document.getElementById("start-button").addEventListener("click", startQuiz);
    document.getElementById("next-button").addEventListener("click", () => {
      if (answers[currentQuestion].length !== requiredSelectionCounts[currentQuestion]) return;
      if (currentQuestion === questions.length - 1) {
        showResults();
      } else {
        currentQuestion += 1;
        renderQuestion();
      }
    });
    document.getElementById("back-button").addEventListener("click", () => {
      if (currentQuestion > 0) {
        currentQuestion -= 1;
        renderQuestion();
      }
    });
    document.getElementById("retry-button").addEventListener("click", () => showScreen("setup"));

    renderSetup();
  </script>
</body>
</html>

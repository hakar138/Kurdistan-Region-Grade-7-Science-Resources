<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Unit 7: Elements — Visual Science Lab</title>
  <style>
    /* Reset & Base Styles */
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    :root {
      --bg: #f0f6fc;
      --surface: #ffffff;
      --surface-soft: #f8fafc;
      --text: #0f172a;
      --text-muted: #475569;
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --gold: #f59e0b;
      --gold-light: #fde047;
      --gold-dark: #b45309;
      --metal: #2563eb;
      --metal-bg: #dbeafe;
      --metalloid: #7c3aed;
      --metalloid-bg: #ede9fe;
      --nonmetal: #ea580c;
      --nonmetal-bg: #ffedd5;
      --success: #16a34a;
      --danger: #dc2626;
      --radius: 20px;
      --shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.08), 0 4px 10px -4px rgba(15, 23, 42, 0.04);
      --font: system-ui, -apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      overflow-x: hidden;
      line-height: 1.3;
    }

    /* Header & Navigation */
    header {
      background: var(--surface);
      padding: 12px 16px;
      box-shadow: 0 2px 12px rgba(15, 23, 42, 0.06);
      position: sticky;
      top: 0;
      z-index: 50;
    }

    .header-inner {
      max-width: 1100px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .brand {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand-title {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: clamp(1.1rem, 2.5vw, 1.45rem);
      font-weight: 800;
      color: var(--text);
      letter-spacing: -0.02em;
    }

    .brand-badge {
      background: var(--primary);
      color: #fff;
      font-size: 0.78rem;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 999px;
      letter-spacing: 0.03em;
    }

    /* Tabs */
    .tabs {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }

    .tab-btn {
      appearance: none;
      border: 2px solid transparent;
      background: var(--surface-soft);
      color: var(--text-muted);
      font-family: inherit;
      font-size: clamp(0.78rem, 2vw, 0.95rem);
      font-weight: 700;
      padding: 10px 6px;
      border-radius: 14px;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      transition: all 0.22s ease;
    }

    .tab-btn .tab-icon {
      font-size: 1.35rem;
      line-height: 1;
    }

    .tab-btn:hover {
      background: #e2e8f0;
      color: var(--text);
    }

    .tab-btn.active {
      background: var(--primary);
      color: #ffffff;
      box-shadow: 0 6px 14px rgba(37, 99, 235, 0.28);
      transform: translateY(-1px);
    }

    /* Main Container */
    main {
      flex: 1;
      max-width: 1100px;
      width: 100%;
      margin: 0 auto;
      padding: 16px;
    }

    .panel {
      display: none;
      animation: panelFade 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .panel.active {
      display: block;
    }

    @keyframes panelFade {
      from { opacity: 0; transform: translateY(10px) scale(0.99); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    .card {
      background: var(--surface);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 20px;
      margin-bottom: 16px;
    }

    .panel-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 14px;
    }

    .panel-title {
      font-size: clamp(1.2rem, 3vw, 1.6rem);
      font-weight: 800;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .pill-hint {
      background: #e0f2fe;
      color: #0369a1;
      font-weight: 700;
      font-size: 0.9rem;
      padding: 6px 14px;
      border-radius: 999px;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    /* Big Action Buttons */
    .btn {
      appearance: none;
      border: none;
      font-family: inherit;
      font-size: 1rem;
      font-weight: 800;
      padding: 12px 20px;
      border-radius: 14px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform 0.15s ease, box-shadow 0.2s ease, background 0.2s ease;
      box-shadow: 0 4px 0 rgba(0, 0, 0, 0.14);
    }

    .btn:active {
      transform: translateY(3px);
      box-shadow: 0 1px 0 rgba(0, 0, 0, 0.14);
    }

    .btn-primary { background: var(--primary); color: #fff; }
    .btn-primary:hover { background: var(--primary-dark); }
    .btn-amber { background: #f59e0b; color: #0f172a; }
    .btn-amber:hover { background: #d97706; color: #fff; }
    .btn-green { background: #16a34a; color: #fff; }
    .btn-green:hover { background: #15803d; }
    .btn-red { background: #dc2626; color: #fff; }
    .btn-red:hover { background: #b91c1c; }
    .btn-purple { background: #7c3aed; color: #fff; }
    .btn-purple:hover { background: #6d28d9; }
    .btn-slate { background: #e2e8f0; color: #0f172a; }
    .btn-slate:hover { background: #cbd5e1; }

    /* =========================================
       TAB 1: PURE SUBSTANCE (GOLD NUGGET)
       ========================================= */
    .pure-stage {
      position: relative;
      height: 310px;
      border-radius: 18px;
      background: linear-gradient(180deg, #dbeafe 0%, #eff6ff 68%, #cbd5e1 68%, #94a3b8 100%);
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      border: 3px solid #e2e8f0;
      margin-bottom: 16px;
    }

    .lab-nugget-wrap {
      position: relative;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      transition: transform 0.2s ease, opacity 0.2s ease;
    }

    .atoms-overlay {
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at center, #1e293b 0%, #0f172a 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }

    .atoms-grid {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 14px;
      padding: 18px;
      transition: transform 0.25s ease;
    }

    .atom-ball {
      width: 42px;
      height: 42px;
      border-radius: 50%;
      background: radial-gradient(circle at 32% 30%, #fef08a 0%, #f59e0b 55%, #b45309 100%);
      box-shadow: 0 0 12px rgba(245, 158, 11, 0.55);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      font-size: 0.78rem;
      color: #451a03;
      transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1), background 0.3s ease;
    }

    .atom-label-bar {
      position: absolute;
      bottom: 12px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(15, 23, 42, 0.85);
      color: #fff;
      padding: 6px 16px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 0.95rem;
      white-space: nowrap;
      border: 2px solid #f59e0b;
    }

    .action-fx {
      position: absolute;
      font-size: 4rem;
      pointer-events: none;
      opacity: 0;
      z-index: 10;
    }

    .fx-hammer {
      top: 20px;
      right: 32%;
      transform-origin: bottom right;
    }

    .fx-hammer.swing {
      animation: hammerStrike 0.65s ease;
    }

    @keyframes hammerStrike {
      0% { opacity: 0; transform: rotate(25deg) translateY(-30px); }
      25% { opacity: 1; transform: rotate(35deg) translateY(-10px); }
      50% { opacity: 1; transform: rotate(-55deg) translateY(50px); }
      75% { opacity: 1; transform: rotate(-30deg) translateY(30px); }
      100% { opacity: 0; transform: rotate(10deg) translateY(-20px); }
    }

    .fx-acid {
      top: 16px;
      left: 50%;
      transform: translateX(-50%);
    }

    .fx-acid.drip {
      animation: acidDrip 0.9s ease;
    }

    @keyframes acidDrip {
      0% { opacity: 0; transform: translate(-50%, -25px); }
      25% { opacity: 1; transform: translate(-50%, 0); }
      70% { opacity: 1; transform: translate(-50%, 10px); }
      100% { opacity: 0; transform: translate(-50%, 10px); }
    }

    .shake {
      animation: stageShake 0.4s ease;
    }

    @keyframes stageShake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-8px); }
      40% { transform: translateX(8px); }
      60% { transform: translateX(-5px); }
      80% { transform: translateX(5px); }
    }

    .controls-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
    }

    .zoom-box {
      flex: 1 1 260px;
      background: var(--surface-soft);
      padding: 12px 16px;
      border-radius: 16px;
      border: 2px solid #e2e8f0;
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .zoom-box label {
      font-weight: 800;
      white-space: nowrap;
      font-size: 0.95rem;
    }

    input[type="range"] {
      flex: 1;
      height: 12px;
      border-radius: 999px;
      accent-color: var(--primary);
      cursor: pointer;
    }

    .pure-status {
      margin-top: 14px;
      padding: 12px 16px;
      border-radius: 14px;
      background: #fef9c3;
      border: 2px solid #facc15;
      color: #713f12;
      font-weight: 800;
      font-size: 1rem;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      text-align: center;
    }

    /* =========================================
       TAB 2: BALLOONS (DENSITY)
       ========================================= */
    .balloon-scene {
      position: relative;
      height: 360px;
      border-radius: 18px;
      background: linear-gradient(180deg, #38bdf8 0%, #bae6fd 58%, #e0f2fe 82%, #4ade80 82%, #16a34a 100%);
      overflow: hidden;
      border: 3px solid #cbd5e1;
      display: flex;
      justify-content: space-around;
      align-items: center;
      padding: 0 16px;
    }

    .cloud {
      position: absolute;
      background: rgba(255, 255, 255, 0.85);
      border-radius: 999px;
      height: 28px;
      pointer-events: none;
    }

    .cloud::before, .cloud::after {
      content: "";
      position: absolute;
      background: rgba(255, 255, 255, 0.85);
      border-radius: 50%;
    }

    .cloud1 { width: 90px; top: 28px; left: 10%; }
    .cloud1::before { width: 42px; height: 42px; top: -20px; left: 14px; }
    .cloud1::after { width: 32px; height: 32px; top: -12px; left: 46px; }

    .cloud2 { width: 110px; top: 55px; right: 12%; }
    .cloud2::before { width: 48px; height: 48px; top: -22px; left: 18px; }
    .cloud2::after { width: 36px; height: 36px; top: -14px; left: 54px; }

    .balloon-lane {
      position: relative;
      width: 44%;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    .balloon-obj {
      position: absolute;
      bottom: 86px;
      display: flex;
      flex-direction: column;
      align-items: center;
      transition: transform 2.2s cubic-bezier(0.22, 1, 0.36, 1);
      z-index: 5;
    }

    .balloon-obj.he-released {
      transform: translateY(-165px);
    }

    .balloon-obj.kr-released {
      transform: translateY(42px);
    }

    .balloon-bulb {
      width: 92px;
      height: 110px;
      border-radius: 50% 50% 48% 48% / 44% 44% 56% 56%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: #fff;
      font-weight: 900;
      box-shadow: inset -12px -12px 24px rgba(0, 0, 0, 0.18), 0 12px 20px rgba(0, 0, 0, 0.15);
      position: relative;
    }

    .balloon-bulb.he {
      background: radial-gradient(circle at 32% 28%, #f472b6, #db2777);
    }

    .balloon-bulb.kr {
      background: radial-gradient(circle at 32% 28%, #818cf8, #4338ca);
    }

    .balloon-symbol {
      font-size: 2rem;
      line-height: 1;
    }

    .balloon-name {
      font-size: 0.82rem;
      opacity: 0.95;
      margin-top: 2px;
    }

    .balloon-string {
      width: 3px;
      height: 36px;
      background: #475569;
    }

    .balloon-tag {
      position: absolute;
      bottom: 12px;
      background: rgba(255, 255, 255, 0.95);
      padding: 6px 12px;
      border-radius: 12px;
      font-weight: 800;
      font-size: 0.85rem;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    }

    .density-meters {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 14px;
      margin-top: 16px;
    }

    .meter-card {
      background: var(--surface-soft);
      border: 2px solid #e2e8f0;
      border-radius: 16px;
      padding: 14px;
    }

    .meter-title {
      font-weight: 800;
      font-size: 1rem;
      margin-bottom: 10px;
      display: flex;
      justify-content: space-between;
    }

    .meter-bar-bg {
      position: relative;
      height: 18px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .meter-air-line {
      position: absolute;
      left: 50%;
      top: 0;
      bottom: 0;
      width: 3px;
      background: #0f172a;
      z-index: 3;
    }

    .meter-fill {
      height: 100%;
      border-radius: 999px;
      transition: width 0.5s ease;
    }

    .meter-labels {
      display: flex;
      justify-content: space-between;
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--text-muted);
      margin-top: 6px;
    }

    /* =========================================
       TAB 3: ELEMENT ID (Co, Fe, Ni)
       ========================================= */
    .id-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 16px;
      justify-content: center;
    }

    .thermometer-bar {
      background: var(--surface-soft);
      border: 2px solid #e2e8f0;
      border-radius: 16px;
      padding: 12px 16px;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .thermo-track {
      flex: 1;
      height: 20px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .thermo-fill {
      height: 100%;
      width: 2%;
      background: linear-gradient(90deg, #38bdf8, #f59e0b, #ef4444);
      border-radius: 999px;
      transition: width 0.1s linear;
    }

    .thermo-readout {
      font-weight: 900;
      font-size: 1.15rem;
      min-width: 96px;
      text-align: right;
      color: #dc2626;
    }

    .id-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
    }

    @media (max-width: 720px) {
      .id-grid {
        grid-template-columns: 1fr;
      }
    }

    .el-card {
      background: var(--surface-soft);
      border: 3px solid #cbd5e1;
      border-radius: 20px;
      padding: 16px;
      text-align: center;
      position: relative;
      transition: all 0.4s ease;
    }

    .el-card.rusting {
      background: #fee2e2;
      border-color: #b45309;
    }

    .el-card.melted {
      background: #ffedd5;
      border-color: #ea580c;
    }

    .el-block {
      width: 86px;
      height: 86px;
      margin: 0 auto 10px;
      border-radius: 18px;
      background: linear-gradient(145deg, #e2e8f0, #94a3b8);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: #0f172a;
      font-weight: 900;
      box-shadow: inset 0 2px 6px rgba(255,255,255,0.7), 0 6px 14px rgba(15, 23, 42, 0.14);
      position: relative;
      transition: all 0.6s ease;
    }

    .el-card.rusting .el-block {
      background: linear-gradient(145deg, #b45309, #7c2d12);
      color: #ffedd5;
    }

    .el-card.melted .el-block {
      border-radius: 50% 50% 35% 35%;
      transform: scaleY(0.65) translateY(16px);
      background: linear-gradient(145deg, #fb923c, #dc2626);
      color: #fff;
    }

    .rust-dot {
      position: absolute;
      background: #9a3412;
      border-radius: 50%;
      opacity: 0;
      transition: opacity 0.8s ease;
    }

    .el-card.rusting .rust-dot {
      opacity: 0.9;
    }

    .el-symbol {
      font-size: 2rem;
      line-height: 1;
    }

    .el-name {
      font-size: 1.15rem;
      font-weight: 800;
      margin-bottom: 10px;
    }

    .el-bulb-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      margin: 8px 0;
      font-weight: 700;
      font-size: 0.9rem;
    }

    .mini-bulb {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      background: #cbd5e1;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 1rem;
      transition: all 0.3s ease;
    }

    .mini-bulb.on {
      background: #facc15;
      box-shadow: 0 0 18px 6px rgba(250, 204, 21, 0.8);
    }

    .el-stat {
      background: #ffffff;
      border-radius: 10px;
      padding: 6px 10px;
      margin-top: 6px;
      font-size: 0.88rem;
      font-weight: 700;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .density-bar-wrap {
      height: 10px;
      background: #e2e8f0;
      border-radius: 999px;
      margin-top: 6px;
      overflow: hidden;
    }

    .density-bar-fill {
      height: 100%;
      width: 0%;
      background: var(--primary);
      border-radius: 999px;
      transition: width 0.6s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .el-badge {
      display: inline-block;
      margin-top: 8px;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 800;
      background: #e2e8f0;
      color: #334155;
    }

    /* =========================================
       TAB 4: 3 GROUPS (LAB BENCH)
       ========================================= */
    .groups-picker {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 16px;
    }

    @media (max-width: 720px) {
      .groups-picker {
        grid-template-columns: 1fr;
      }
    }

    .group-col {
      border-radius: 16px;
      padding: 12px;
    }

    .group-col.metal { background: var(--metal-bg); border: 2px solid #93c5fd; }
    .group-col.metalloid { background: var(--metalloid-bg); border: 2px solid #c4b5fd; }
    .group-col.nonmetal { background: var(--nonmetal-bg); border: 2px solid #fdba74; }

    .group-col-title {
      font-weight: 900;
      font-size: 0.95rem;
      margin-bottom: 8px;
      text-align: center;
    }

    .pill-list {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      justify-content: center;
    }

    .el-pill {
      border: 2px solid transparent;
      background: #fff;
      color: var(--text);
      font-family: inherit;
      font-weight: 800;
      font-size: 0.88rem;
      padding: 8px 12px;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.15s ease;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.08);
    }

    .el-pill:hover { transform: translateY(-2px); }
    .el-pill.selected {
      background: #0f172a;
      color: #fff;
      transform: scale(1.06);
    }

    .lab-bench {
      background: linear-gradient(180deg, #1e293b 0%, #334155 72%, #64748b 72%, #475569 100%);
      border-radius: 20px;
      padding: 20px;
      min-height: 250px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      position: relative;
      overflow: hidden;
      margin-bottom: 16px;
    }

    .bench-top-info {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      z-index: 4;
    }

    .cat-badge {
      padding: 6px 14px;
      border-radius: 999px;
      font-weight: 900;
      font-size: 0.95rem;
      color: #fff;
    }

    .bench-stage {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 28px;
      width: 100%;
      margin: 18px 0;
      position: relative;
      min-height: 110px;
    }

    .sample-block {
      width: 112px;
      height: 82px;
      border-radius: 16px;
      background: #94a3b8;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      font-size: 1.5rem;
      color: #0f172a;
      position: relative;
      transition: all 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
      box-shadow: 0 10px 20px rgba(0, 0, 0, 0.25);
    }

    .sample-block.shine-bright {
      box-shadow: 0 0 36px 12px rgba(255, 255, 255, 0.92);
      filter: brightness(1.35);
    }

    .sample-block.shine-dim {
      box-shadow: 0 0 18px 4px rgba(226, 232, 240, 0.55);
      filter: brightness(1.12);
    }

    .sample-block.flat {
      transform: scaleX(1.35) scaleY(0.55);
      border-radius: 8px;
    }

    .sample-block.crack {
      transform: rotate(-6deg) scaleY(0.88);
      border: 3px dashed #0f172a;
    }

    .sample-block.shatter {
      opacity: 0;
      transform: scale(0.4);
    }

    .shatter-pieces {
      position: absolute;
      display: none;
      gap: 8px;
    }

    .shatter-pieces.show {
      display: flex;
    }

    .piece {
      width: 22px;
      height: 22px;
      background: #fb923c;
      border-radius: 4px;
      transform: rotate(22deg);
      box-shadow: 0 4px 8px rgba(0,0,0,0.25);
    }

    .bench-bulb {
      width: 58px;
      height: 58px;
      border-radius: 50%;
      background: #475569;
      border: 4px solid #cbd5e1;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.8rem;
      transition: all 0.3s ease;
    }

    .bench-bulb.bright {
      background: #facc15;
      border-color: #fef08a;
      box-shadow: 0 0 35px 14px rgba(250, 204, 21, 0.85);
    }

    .bench-bulb.dim {
      background: #fde68a;
      border-color: #fef9c3;
      box-shadow: 0 0 18px 4px rgba(253, 230, 138, 0.5);
    }

    .bench-result {
      background: rgba(15, 23, 42, 0.82);
      color: #fff;
      padding: 8px 18px;
      border-radius: 999px;
      font-weight: 800;
      font-size: 1rem;
      text-align: center;
    }

    .bench-tests {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
    }

    .summary-badges {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
      margin-top: 14px;
    }

    .sum-box {
      background: var(--surface-soft);
      border: 2px solid #e2e8f0;
      border-radius: 14px;
      padding: 10px;
      text-align: center;
      font-weight: 800;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <header>
    <div class="header-inner">
      <div class="brand">
        <div class="brand-title">
          <span>🧪</span>
          <span>Elements Visual Lab</span>
        </div>
        <span class="brand-badge">UNIT 7 • GRADE 7</span>
      </div>

      <nav class="tabs" role="tablist">
        <button class="tab-btn active" data-tab="pure">
          <span class="tab-icon">🔍</span>
          <span>Pure Substance</span>
        </button>
        <button class="tab-btn" data-tab="balloons">
          <span class="tab-icon">🎈</span>
          <span>Balloons</span>
        </button>
        <button class="tab-btn" data-tab="id">
          <span class="tab-icon">🔥</span>
          <span>Element ID</span>
        </button>
        <button class="tab-btn" data-tab="groups">
          <span class="tab-icon">⚡</span>
          <span>3 Groups</span>
        </button>
      </nav>
    </div>
  </header>

  <main>

    <!-- =====================================
         TAB 1: PURE SUBSTANCE
         ===================================== -->
    <section id="tab-pure" class="panel active">
      <div class="card">
        <div class="panel-header">
          <h2 class="panel-title">🥇 Gold = Pure Substance</h2>
          <button id="togglePureBtn" class="btn btn-slate">🔄 Compare: Pure vs. Mix</button>
        </div>

        <div id="pureStage" class="pure-stage">
          <!-- Gold Nugget SVG -->
          <div id="nuggetWrap" class="lab-nugget-wrap">
            <svg width="210" height="150" viewBox="0 0 210 150" aria-label="Gold Nugget">
              <defs>
                <linearGradient id="goldGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#fef08a"/>
                  <stop offset="45%" stop-color="#f59e0b"/>
                  <stop offset="100%" stop-color="#b45309"/>
                </linearGradient>
              </defs>
              <ellipse cx="105" cy="132" rx="76" ry="12" fill="rgba(15,23,42,0.22)"/>
              <path d="M40 105 C28 78, 52 38, 86 28 C118 18, 152 24, 168 58 C184 92, 164 124, 128 128 C88 132, 52 126, 40 105 Z" fill="url(#goldGrad)" stroke="#78350f" stroke-width="4"/>
              <path d="M68 56 C86 42, 114 38, 134 50" fill="none" stroke="#fef9c3" stroke-width="6" stroke-linecap="round" opacity="0.8"/>
              <circle cx="76" cy="84" r="5" fill="#fef9c3" opacity="0.85"/>
              <circle cx="142" cy="72" r="4" fill="#fef08a" opacity="0.7"/>
            </svg>
            <div style="font-weight:900; font-size:1.1rem; color:#78350f;">Gold Nugget (Au)</div>
          </div>

          <!-- Atoms Overlay -->
          <div id="atomsOverlay" class="atoms-overlay">
            <div id="atomsGrid" class="atoms-grid"></div>
            <div id="atomLabelBar" class="atom-label-bar">ALL Gold (Au) Atoms = IDENTICAL!</div>
          </div>

          <!-- FX Icons -->
          <div id="fxHammer" class="action-fx fx-hammer">🔨</div>
          <div id="fxAcid" class="action-fx fx-acid">🧪💧</div>
        </div>

        <div class="controls-row">
          <div class="zoom-box">
            <label for="zoomSlider">🔍 Zoom In</label>
            <input id="zoomSlider" type="range" min="0" max="100" value="0">
            <span id="zoomPct" style="font-weight:800; min-width:44px; text-align:right;">0%</span>
          </div>

          <button id="hitHammerBtn" class="btn btn-amber">🔨 Hit with Hammer</button>
          <button id="addAcidBtn" class="btn btn-green">🧪 Add Acid</button>
        </div>

        <div id="pureStatus" class="pure-status">
          👉 Slide "Zoom In" to see the tiny identical Gold atoms inside!
        </div>
      </div>
    </section>

    <!-- =====================================
         TAB 2: BALLOONS (DENSITY)
         ===================================== -->
    <section id="tab-balloons" class="panel">
      <div class="card">
        <div class="panel-header">
          <h2 class="panel-title">🎈 Helium vs. Krypton</h2>
          <div style="display:flex; gap:10px;">
            <button id="releaseBalloonsBtn" class="btn btn-primary">🚀 RELEASE!</button>
            <button id="resetBalloonsBtn" class="btn btn-slate">↺ Reset</button>
          </div>
        </div>

        <div class="balloon-scene">
          <div class="cloud cloud1"></div>
          <div class="cloud cloud2"></div>

          <!-- Helium -->
          <div class="balloon-lane">
            <div id="heBalloon" class="balloon-obj">
              <div class="balloon-bulb he">
                <div class="balloon-symbol">He</div>
                <div class="balloon-name">Helium</div>
              </div>
              <div class="balloon-string"></div>
            </div>
            <div class="balloon-tag">⬆️ Less dense than air</div>
          </div>

          <!-- Krypton -->
          <div class="balloon-lane">
            <div id="krBalloon" class="balloon-obj">
              <div class="balloon-bulb kr">
                <div class="balloon-symbol">Kr</div>
                <div class="balloon-name">Krypton</div>
              </div>
              <div class="balloon-string"></div>
            </div>
            <div class="balloon-tag">⬇️ Denser than air</div>
          </div>
        </div>

        <div class="density-meters">
          <div class="meter-card">
            <div class="meter-title">
              <span>🎈 Helium (He)</span>
              <span style="color:#db2777;">Lighter ↑</span>
            </div>
            <div class="meter-bar-bg">
              <div class="meter-air-line"></div>
              <div class="meter-fill" style="width:18%; background:#db2777;"></div>
            </div>
            <div class="meter-labels">
              <span>Lighter</span>
              <span>AIR</span>
              <span>Heavier</span>
            </div>
          </div>

          <div class="meter-card">
            <div class="meter-title">
              <span>🎈 Krypton (Kr)</span>
              <span style="color:#4338ca;">Heavier ↓</span>
            </div>
            <div class="meter-bar-bg">
              <div class="meter-air-line"></div>
              <div class="meter-fill" style="width:86%; background:#4338ca;"></div>
            </div>
            <div class="meter-labels">
              <span>Lighter</span>
              <span>AIR</span>
              <span>Heavier</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================
         TAB 3: ELEMENT ID (Co, Fe, Ni)
         ===================================== -->
    <section id="tab-id" class="panel">
      <div class="card">
        <div class="panel-header">
          <h2 class="panel-title">🔍 Element ID: Same or Different?</h2>
          <button id="idResetBtn" class="btn btn-slate">↺ Reset All</button>
        </div>

        <div class="id-controls">
          <button id="idElecBtn" class="btn btn-amber">💡 Test Electricity</button>
          <button id="idAirBtn" class="btn btn-red">🌬️ Add Air + Time</button>
          <button id="idHeatBtn" class="btn btn-primary">🔥 Heat Up (Melt)</button>
          <button id="idDensityBtn" class="btn btn-purple">⚖️ Check Density</button>
        </div>

        <div class="thermometer-bar">
          <span style="font-size:1.5rem;">🌡️</span>
          <div class="thermo-track">
            <div id="thermoFill" class="thermo-fill"></div>
          </div>
          <div id="thermoReadout" class="thermo-readout">20 °C</div>
        </div>

        <div class="id-grid">
          <!-- Cobalt -->
          <div id="cardCo" class="el-card">
            <div class="el-block">
              <div class="el-symbol">Co</div>
            </div>
            <div class="el-name">Cobalt</div>
            <div class="el-bulb-row">
              <span id="bulbCo" class="mini-bulb">💡</span>
              <span>Conducts</span>
            </div>
            <div class="el-stat"><span>🔥 Melt</span><span>1,495 °C</span></div>
            <div class="el-stat"><span>⚖️ Density</span><span>8.9 g/cm³</span></div>
            <div class="density-bar-wrap"><div id="denCo" class="density-bar-fill"></div></div>
            <div id="badgeCo" class="el-badge">✨ No Rust</div>
          </div>

          <!-- Iron -->
          <div id="cardFe" class="el-card">
            <div class="el-block">
              <div class="el-symbol">Fe</div>
              <span class="rust-dot" style="width:16px;height:16px;top:12px;left:12px;"></span>
              <span class="rust-dot" style="width:20px;height:20px;bottom:14px;right:12px;"></span>
              <span class="rust-dot" style="width:12px;height:12px;top:38px;right:20px;"></span>
            </div>
            <div class="el-name">Iron</div>
            <div class="el-bulb-row">
              <span id="bulbFe" class="mini-bulb">💡</span>
              <span>Conducts</span>
            </div>
            <div class="el-stat"><span>🔥 Melt</span><span>1,535 °C</span></div>
            <div class="el-stat"><span>⚖️ Density</span><span>7.9 g/cm³</span></div>
            <div class="density-bar-wrap"><div id="denFe" class="density-bar-fill"></div></div>
            <div id="badgeFe" class="el-badge">🦠 Forms Rust</div>
          </div>

          <!-- Nickel -->
          <div id="cardNi" class="el-card">
            <div class="el-block">
              <div class="el-symbol">Ni</div>
            </div>
            <div class="el-name">Nickel</div>
            <div class="el-bulb-row">
              <span id="bulbNi" class="mini-bulb">💡</span>
              <span>Conducts</span>
            </div>
            <div class="el-stat"><span>🔥 Melt</span><span>1,455 °C</span></div>
            <div class="el-stat"><span>⚖️ Density</span><span>8.9 g/cm³</span></div>
            <div class="density-bar-wrap"><div id="denNi" class="density-bar-fill"></div></div>
            <div id="badgeNi" class="el-badge">✨ No Rust</div>
          </div>
        </div>
      </div>
    </section>

    <!-- =====================================
         TAB 4: 3 GROUPS (LAB BENCH)
         ===================================== -->
    <section id="tab-groups" class="panel">
      <div class="card">
        <div class="panel-header">
          <h2 class="panel-title">⚡ Tap an Element & Test It!</h2>
          <span class="pill-hint">Blue = Metal • Purple = Metalloid • Orange = Nonmetal</span>
        </div>

        <div class="groups-picker">
          <div class="group-col metal">
            <div class="group-col-title" style="color:#1d4ed8;">🔵 Metals</div>
            <div class="pill-list">
              <button class="el-pill selected" data-el="Iron">Iron</button>
              <button class="el-pill" data-el="Copper">Copper</button>
              <button class="el-pill" data-el="Aluminum">Aluminum</button>
              <button class="el-pill" data-el="Lead">Lead</button>
            </div>
          </div>
          <div class="group-col metalloid">
            <div class="group-col-title" style="color:#6d28d9;">🟣 Metalloids</div>
            <div class="pill-list">
              <button class="el-pill" data-el="Silicon">Silicon</button>
              <button class="el-pill" data-el="Boron">Boron</button>
              <button class="el-pill" data-el="Germanium">Germanium</button>
              <button class="el-pill" data-el="Antimony">Antimony</button>
            </div>
          </div>
          <div class="group-col nonmetal">
            <div class="group-col-title" style="color:#c2410c;">🟠 Nonmetals</div>
            <div class="pill-list">
              <button class="el-pill" data-el="Sulfur">Sulfur</button>
              <button class="el-pill" data-el="Bromine">Bromine</button>
              <button class="el-pill" data-el="Neon">Neon</button>
            </div>
          </div>
        </div>

        <div class="lab-bench">
          <div class="bench-top-info">
            <span id="benchName" style="color:#fff; font-weight:900; font-size:1.25rem;">Iron (Fe)</span>
            <span id="benchCatBadge" class="cat-badge" style="background:#2563eb;">METAL</span>
          </div>

          <div class="bench-stage">
            <div style="font-size:2.4rem;">🔋</div>
            <div style="color:#facc15; font-size:1.5rem;">━━</div>
            <div id="sampleBlock" class="sample-block">Fe</div>
            <div id="shatterPieces" class="shatter-pieces">
              <div class="piece"></div>
              <div class="piece" style="transform:rotate(-35deg);"></div>
              <div class="piece" style="transform:rotate(50deg);"></div>
            </div>
            <div style="color:#facc15; font-size:1.5rem;">━━</div>
            <div id="benchBulb" class="bench-bulb">💡</div>
          </div>

          <div id="benchResult" class="bench-result">Tap a test button below!</div>
        </div>

        <div class="bench-tests">
          <button id="testElecBtn" class="btn btn-amber">⚡ Electricity Test</button>
          <button id="testShineBtn" class="btn btn-primary">🔦 Shine Test</button>
          <button id="testHammerBtn" class="btn btn-red">🔨 Hammer Test</button>
        </div>

        <div class="summary-badges">
          <div id="sumElec" class="sum-box">⚡ Electricity: ?</div>
          <div id="sumShine" class="sum-box">🔦 Shine: ?</div>
          <div id="sumHammer" class="sum-box">🔨 Hammer: ?</div>
        </div>
      </div>
    </section>

  </main>

  <script>
    /* ================================
       TAB NAVIGATION
       ================================ */
    const tabBtns = document.querySelectorAll('.tab-btn');
    const panels = document.querySelectorAll('.panel');

    tabBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        tabBtns.forEach(b => b.classList.remove('active'));
        panels.forEach(p => p.classList.remove('active'));
        btn.classList.add('active');
        document.getElementById('tab-' + btn.dataset.tab).classList.add('active');
      });
    });

    /* ================================
       TAB 1: PURE SUBSTANCE
       ================================ */
    const zoomSlider = document.getElementById('zoomSlider');
    const zoomPct = document.getElementById('zoomPct');
    const nuggetWrap = document.getElementById('nuggetWrap');
    const atomsOverlay = document.getElementById('atomsOverlay');
    const atomsGrid = document.getElementById('atomsGrid');
    const atomLabelBar = document.getElementById('atomLabelBar');
    const togglePureBtn = document.getElementById('togglePureBtn');
    const pureStatus = document.getElementById('pureStatus');
    const pureStage = document.getElementById('pureStage');
    const fxHammer = document.getElementById('fxHammer');
    const fxAcid = document.getElementById('fxAcid');

    let isPure = true;
    const mixColors = [
      { bg: 'radial-gradient(circle at 32% 30%, #93c5fd, #2563eb)', label: 'Cu' },
      { bg: 'radial-gradient(circle at 32% 30%, #f9a8d4, #db2777)', label: 'Ag' },
      { bg: 'radial-gradient(circle at 32% 30%, #86efac, #16a34a)', label: 'Ni' },
      { bg: 'radial-gradient(circle at 32% 30%, #fef08a, #f59e0b)', label: 'Au' }
    ];

    function buildAtoms() {
      atomsGrid.innerHTML = '';
      for (let i = 0; i < 18; i++) {
        const div = document.createElement('div');
        div.className = 'atom-ball';
        if (isPure) {
          div.textContent = 'Au';
        } else {
          const c = mixColors[i % mixColors.length];
          div.style.background = c.bg;
          div.textContent = c.label;
          div.style.color = '#ffffff';
        }
        atomsGrid.appendChild(div);
      }
      atomLabelBar.textContent = isPure
        ? 'ALL Gold (Au) Atoms = IDENTICAL! (Pure)'
        : 'DIFFERENT Atoms Mixed Together (Not Pure)';
      atomLabelBar.style.borderColor = isPure ? '#f59e0b' : '#38bdf8';
    }
    buildAtoms();

    zoomSlider.addEventListener('input', () => {
      const val = Number(zoomSlider.value);
      zoomPct.textContent = val + '%';
      const scale = 1 + (val / 100) * 1.4;
      nuggetWrap.style.transform = `scale(${scale})`;

      if (val >= 55) {
        atomsOverlay.style.opacity = '1';
        atomsOverlay.style.pointerEvents = 'auto';
        const atomScale = 0.85 + ((val - 55) / 45) * 0.25;
        atomsGrid.style.transform = `scale(${atomScale})`;
        pureStatus.textContent = isPure
          ? '✅ Every single atom is Gold (Au) — Pure Element!'
          : '⚠️ Mix of different atoms — NOT a pure element!';
      } else {
        atomsOverlay.style.opacity = '0';
        atomsOverlay.style.pointerEvents = 'none';
        pureStatus.textContent = '👉 Slide "Zoom In" to see the tiny atoms inside!';
      }
    });

    togglePureBtn.addEventListener('click', () => {
      isPure = !isPure;
      buildAtoms();
      if (Number(zoomSlider.value) < 60) {
        zoomSlider.value = 85;
        zoomSlider.dispatchEvent(new Event('input'));
      }
      pureStatus.textContent = isPure
        ? '✅ Gold = PURE (All atoms are exact same!)'
        : '⚠️ Mix = NOT PURE (Different atoms mixed!)';
    });

    document.getElementById('hitHammerBtn').addEventListener('click', () => {
      fxHammer.classList.remove('swing');
      pureStage.classList.remove('shake');
      void fxHammer.offsetWidth;
      fxHammer.classList.add('swing');
      pureStage.classList.add('shake');
      pureStatus.textContent = '🔨 Hammer hit! Still the EXACT same Gold atoms!';
    });

    document.getElementById('addAcidBtn').addEventListener('click', () => {
      fxAcid.classList.remove('drip');
      void fxAcid.offsetWidth;
      fxAcid.classList.add('drip');
      pureStatus.textContent = '🧪 Acid added! Cannot break Gold into simpler substances!';
    });

    /* ================================
       TAB 2: BALLOONS
       ================================ */
    const heBalloon = document.getElementById('heBalloon');
    const krBalloon = document.getElementById('krBalloon');

    document.getElementById('releaseBalloonsBtn').addEventListener('click', () => {
      heBalloon.classList.add('he-released');
      krBalloon.classList.add('kr-released');
    });

    document.getElementById('resetBalloonsBtn').addEventListener('click', () => {
      heBalloon.classList.remove('he-released');
      krBalloon.classList.remove('kr-released');
    });

    /* ================================
       TAB 3: ELEMENT ID (Co, Fe, Ni)
       ================================ */
    let heatTimer = null;

    function resetID() {
      clearInterval(heatTimer);
      ['Co', 'Fe', 'Ni'].forEach(sym => {
        document.getElementById('bulb' + sym).classList.remove('on');
        document.getElementById('card' + sym).classList.remove('rusting', 'melted');
        document.getElementById('den' + sym).style.width = '0%';
      });
      document.getElementById('thermoFill').style.width = '2%';
      document.getElementById('thermoReadout').textContent = '20 °C';
      document.getElementById('badgeCo').textContent = '✨ No Rust';
      document.getElementById('badgeFe').textContent = '🦠 Forms Rust';
      document.getElementById('badgeNi').textContent = '✨ No Rust';
    }

    document.getElementById('idResetBtn').addEventListener('click', resetID);

    document.getElementById('idElecBtn').addEventListener('click', () => {
      ['Co', 'Fe', 'Ni'].forEach(sym => {
        document.getElementById('bulb' + sym).classList.add('on');
      });
    });

    document.getElementById('idAirBtn').addEventListener('click', () => {
      document.getElementById('cardFe').classList.add('rusting');
      document.getElementById('badgeFe').textContent = '🦠 RUSTED!';
      document.getElementById('badgeCo').textContent = '✨ Still Shiny!';
      document.getElementById('badgeNi').textContent = '✨ Still Shiny!';
    });

    document.getElementById('idDensityBtn').addEventListener('click', () => {
      document.getElementById('denCo').style.width = '89%';
      document.getElementById('denFe').style.width = '79%';
      document.getElementById('denNi').style.width = '89%';
    });

    document.getElementById('idHeatBtn').addEventListener('click', () => {
      clearInterval(heatTimer);
      ['Co', 'Fe', 'Ni'].forEach(sym => document.getElementById('card' + sym).classList.remove('melted'));
      let temp = 1200;
      heatTimer = setInterval(() => {
        temp += 15;
        const pct = Math.min(100, ((temp - 20) / 1580) * 100);
        document.getElementById('thermoFill').style.width = pct + '%';
        document.getElementById('thermoReadout').textContent = temp.toLocaleString() + ' °C';

        if (temp >= 1455) {
          document.getElementById('cardNi').classList.add('melted');
          document.getElementById('badgeNi').textContent = '🔥 Melted 1st (1,455 °C)';
        }
        if (temp >= 1495) {
          document.getElementById('cardCo').classList.add('melted');
          document.getElementById('badgeCo').textContent = '🔥 Melted 2nd (1,495 °C)';
        }
        if (temp >= 1535) {
          document.getElementById('cardFe').classList.add('melted');
          document.getElementById('badgeFe').textContent = '🔥 Melted 3rd (1,535 °C)';
        }
        if (temp >= 1600) {
          clearInterval(heatTimer);
        }
      }, 65);
    });

    /* ================================
       TAB 4: 3 GROUPS (LAB BENCH)
       ================================ */
    const elementsData = {
      Iron:      { sym: 'Fe', group: 'METAL',     color: '#2563eb', bg: '#94a3b8' },
      Copper:    { sym: 'Cu', group: 'METAL',     color: '#2563eb', bg: '#d97706' },
      Aluminum:  { sym: 'Al', group: 'METAL',     color: '#2563eb', bg: '#cbd5e1' },
      Lead:      { sym: 'Pb', group: 'METAL',     color: '#2563eb', bg: '#64748b' },
      Silicon:   { sym: 'Si', group: 'METALLOID', color: '#7c3aed', bg: '#a78bfa' },
      Boron:     { sym: 'B',  group: 'METALLOID', color: '#7c3aed', bg: '#8b5cf6' },
      Germanium: { sym: 'Ge', group: 'METALLOID', color: '#7c3aed', bg: '#c4b5fd' },
      Antimony:  { sym: 'Sb', group: 'METALLOID', color: '#7c3aed', bg: '#94a3b8' },
      Sulfur:    { sym: 'S',  group: 'NONMETAL',  color: '#ea580c', bg: '#facc15' },
      Bromine:   { sym: 'Br', group: 'NONMETAL',  color: '#ea580c', bg: '#c2410c' },
      Neon:      { sym: 'Ne', group: 'NONMETAL',  color: '#ea580c', bg: '#fb923c' }
    };

    let currentEl = 'Iron';
    const sampleBlock = document.getElementById('sampleBlock');
    const shatterPieces = document.getElementById('shatterPieces');
    const benchBulb = document.getElementById('benchBulb');
    const benchName = document.getElementById('benchName');
    const benchCatBadge = document.getElementById('benchCatBadge');
    const benchResult = document.getElementById('benchResult');
    const sumElec = document.getElementById('sumElec');
    const sumShine = document.getElementById('sumShine');
    const sumHammer = document.getElementById('sumHammer');

    function resetBenchFX() {
      sampleBlock.className = 'sample-block';
      shatterPieces.classList.remove('show');
      benchBulb.className = 'bench-bulb';
    }

    function selectElement(name) {
      currentEl = name;
      const d = elementsData[name];
      benchName.textContent = `${name} (${d.sym})`;
      benchCatBadge.textContent = d.group;
      benchCatBadge.style.background = d.color;
      sampleBlock.textContent = d.sym;
      sampleBlock.style.background = d.bg;
      resetBenchFX();
      benchResult.textContent = 'Tap a test button below!';
      sumElec.textContent = '⚡ Electricity: ?';
      sumShine.textContent = '🔦 Shine: ?';
      sumHammer.textContent = '🔨 Hammer: ?';
    }

    document.querySelectorAll('.el-pill').forEach(pill => {
      pill.addEventListener('click', () => {
        document.querySelectorAll('.el-pill').forEach(p => p.classList.remove('selected'));
        pill.classList.add('selected');
        selectElement(pill.dataset.el);
      });
    });

    document.getElementById('testElecBtn').addEventListener('click', () => {
      resetBenchFX();
      const g = elementsData[currentEl].group;
      if (g === 'METAL') {
        benchBulb.classList.add('bright');
        benchResult.textContent = '💡 BRIGHT Glow! Great conductor!';
        sumElec.textContent = '⚡ Electricity: GOOD';
      } else if (g === 'METALLOID') {
        benchBulb.classList.add('dim');
        benchResult.textContent = '💡 DIM Glow! Semiconductor!';
        sumElec.textContent = '⚡ Electricity: MEDIUM';
      } else {
        benchResult.textContent = '❌ Bulb OFF! Poor conductor!';
        sumElec.textContent = '⚡ Electricity: POOR';
      }
    });

    document.getElementById('testShineBtn').addEventListener('click', () => {
      resetBenchFX();
      const g = elementsData[currentEl].group;
      if (g === 'METAL') {
        sampleBlock.classList.add('shine-bright');
        benchResult.textContent = '✨ SHINY & Bright!';
        sumShine.textContent = '🔦 Shine: SHINY';
      } else if (g === 'METALLOID') {
        sampleBlock.classList.add('shine-dim');
        benchResult.textContent = '✨ Slightly Shiny!';
        sumShine.textContent = '🔦 Shine: SOME';
      } else {
        benchResult.textContent = '☁️ DULL (Not Shiny)!';
        sumShine.textContent = '🔦 Shine: DULL';
      }
    });

    document.getElementById('testHammerBtn').addEventListener('click', () => {
      resetBenchFX();
      const g = elementsData[currentEl].group;
      if (g === 'METAL') {
        sampleBlock.classList.add('flat');
        benchResult.textContent = '🔨 Flattens smoothly! (Malleable)';
        sumHammer.textContent = '🔨 Hammer: BENDS';
      } else if (g === 'METALLOID') {
        sampleBlock.classList.add('crack');
        benchResult.textContent = '🔨 Bends a little & cracks!';
        sumHammer.textContent = '🔨 Hammer: CRACKS';
      } else {
        sampleBlock.classList.add('shatter');
        shatterPieces.classList.add('show');
        benchResult.textContent = '💥 SHATTERS into pieces! (Brittle)';
        sumHammer.textContent = '🔨 Hammer: BREAKS';
      }
    });

    selectElement('Iron');
  </script>
</body>
</html>

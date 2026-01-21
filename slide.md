---
marp: true
paginate: true
size: 16:9
---

<style>
  :root {
    --accent: #1f6feb;
    --ink: #1a1a1a;
    --muted: #6b7280;
    --line: #e5e7eb;
    --bg: #f7f8fa;
  }
  section {
    font-family: "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Yu Gothic", sans-serif;
    color: var(--ink);
  }
  h1 {
    letter-spacing: 0.02em;
  }
  .accent {
    color: var(--accent);
    font-weight: 700;
  }
  .note {
    color: var(--muted);
  }
  .grid-3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
    margin-top: 16px;
  }
  .card {
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 12px 14px;
    background: #fff;
  }
  .pill {
    display: inline-block;
    border: 1px solid var(--accent);
    color: var(--accent);
    border-radius: 999px;
    padding: 2px 10px;
    font-size: 0.7em;
    font-weight: 700;
  }
  .stack {
    border: 1px solid var(--line);
    border-radius: 10px;
    overflow: hidden;
    width: 55%;
  }
  .stack div {
    padding: 8px 12px;
    border-top: 1px solid var(--line);
  }
  .stack div:first-child { border-top: 0; }
  .flow {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-top: 12px;
    font-weight: 700;
  }
  .flow .box {
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 6px 10px;
    background: #fff;
  }
  .timeline {
    position: relative;
    margin-top: 10px;
    padding: 12px 8px 8px;
    border-top: 2px solid var(--line);
  }
  .timeline .dot {
    display: inline-block;
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: var(--accent);
  }
  .timeline .dot.right {
    float: right;
  }
  .timeline .label {
    font-size: 0.7em;
    color: var(--muted);
  }
  .list-4 {
    margin-top: 12px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px 20px;
  }
  .list-4 div {
    border-left: 4px solid var(--accent);
    padding-left: 10px;
  }
  .balance {
    display: grid;
    grid-template-columns: 1fr 40px 1fr;
    align-items: center;
    gap: 8px;
    margin-top: 12px;
  }
  .balance .bar {
    height: 2px;
    background: var(--line);
    position: relative;
  }
  .balance .bar::after {
    content: "";
    position: absolute;
    left: 12px;
    top: -6px;
    width: 16px;
    height: 16px;
    border-radius: 50%;
    background: var(--accent);
  }
  .pyramid {
    margin-top: 12px;
    width: 70%;
  }
  .pyramid div {
    background: #fff;
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 8px 10px;
    text-align: center;
    margin: 6px auto;
  }
  .caption {
    margin-top: 6px;
    font-size: 0.75em;
    color: var(--muted);
  }
</style>

<!-- _class: lead -->

# なぜエンジニアに自己研鑽が必要なのか

エンジニアの自己研鑽は根性論ではなく、構造要因で「必要になりやすい」局面が多い。  
この前提で短く整理する。

<div class="grid-3">
  <div class="card"><span class="pill">変化</span><div class="caption">更新の連鎖</div></div>
  <div class="card"><span class="pill">リスク</span><div class="caption">遅れて効く</div></div>
  <div class="card"><span class="pill">レバレッジ</span><div class="caption">仕組み化</div></div>
</div>

---

# 今日の結論

自己研鑽が必要になりやすいのは構造要因。  
変化が速い × 失敗コストが遅れて効く × 学びのレバレッジが大きい。  
この3点が重なるため。

<div class="flow">
  <div class="box">変化</div>
  <div class="accent">×</div>
  <div class="box">リスク</div>
  <div class="accent">×</div>
  <div class="box">レバレッジ</div>
  <div class="accent">→</div>
  <div class="box">必要になりやすい</div>
</div>

---

# 理由A 変化が速い

言語 / フレームワーク / クラウド / セキュリティ。  
レイヤごとに更新が続く。  
勤務時間内だけだと、追いつきにくい局面が出る。

<div class="stack">
  <div>言語 <span class="note">↻ 更新</span></div>
  <div>フレームワーク <span class="note">↻ 更新</span></div>
  <div>クラウド <span class="note">↻ 更新</span></div>
  <div>セキュリティ <span class="note">↻ 更新</span></div>
</div>

---

# 理由B リスクは遅れて効く

「今動く」≠「将来困らない」。  
負債 / セキュリティ / 運用。  
時間差でコストが表面化。  
学びは予防に働く。

<div class="timeline">
  <span class="dot"></span>
  <span class="dot right"></span>
  <div class="label">今動く</div>
  <div class="label" style="float:right">将来困る</div>
  <div class="caption">リスクは時間差で表面化 → 学びが予防</div>
</div>

---

# 理由C レバレッジが大きい

学び → 仕組み化 → 再利用 → 継続的な生産性向上。  
テスト / 自動化 / 設計改善が長期の効率に効く。

<div class="flow">
  <div class="box">学び</div>
  <div class="accent">→</div>
  <div class="box">仕組み化</div>
  <div class="accent">→</div>
  <div class="box">再利用</div>
  <div class="accent">→</div>
  <div class="box">生産性 ↑</div>
</div>
<div class="caption">レバレッジが効く</div>

---

# 必要になる瞬間

脆弱性対応。  
負荷増で性能問題。  
仕様変更で設計やり直し。  
チーム拡大で標準化が必要。

<div class="list-4">
  <div>脆弱性対応</div>
  <div>負荷増で性能問題</div>
  <div>仕様変更で設計やり直し</div>
  <div>チーム拡大で標準化</div>
</div>

---

# 反論と落としどころ

「業務時間で学べないのは会社の問題？」それも一理ある。  
ただ、個人のリスク管理として、必要になりやすい場面に備える。

<div class="balance">
  <div class="card">会社側の課題</div>
  <div class="bar"></div>
  <div class="card">個人のリスク管理</div>
</div>

---

# まとめ：学びの優先順位

変化しにくい基礎 → 仕事に直結 → 時流は試す程度。  
自己研鑽は根性ではなく合理的な投資。

<div class="pyramid">
  <div>変化しにくい基礎</div>
  <div>仕事に直結</div>
  <div>時流は試す程度</div>
</div>

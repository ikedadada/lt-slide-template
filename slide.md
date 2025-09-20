marp: true
paginate: true
size: 16:9
---

<!-- _class: lead -->

# ✨ DRY の原則

## Don't Repeat Yourself

**知識は 1 つの場所に集約する**

---

## 今日のゴール

<div class="emoji-large">🔁 → 🔎 → 🛠 → 🎯</div>

1. **DRY とは何か**
2. **重複が生むコスト**
3. **具体例と直し方**
4. **実務での適用ポイント**

---

## DRY とは？

<div class="emoji-large">🎯</div>

<span class="highlight">システム内の「知識」を一意に表現する</span>

- 同じルール・意味・仕様を複数箇所に書かない
- 単一の情報源（Single Source of Truth, SSOT）を持つ
- コードだけでなく設定、ドキュメント、テストも対象

---

## 重複が生むコスト

- 変更漏れとバグ（1 箇所修正 = 影響箇所 N）
- 意味の分岐（どれが正しいか不明）
- 学習・理解コストの増大（読み手の負担）
- リリース遅延（レビュー・検証が膨らむ）

---

## 重複の種類（よくある）

- ビジネスルールの重複（バリデーション、権限）
- 定数・スキーマの重複（Status, ErrorCode）
- コピペ実装（似たような関数・テスト）
- ドキュメントの二重化（README と Wiki で乖離）

---

#### 例1: バリデーションの重複（NG）

```java
class RegistrationService {
  boolean isValidPassword(String s) {
    return s.matches("^(?=.*[A-Z])(?=.*[a-z])(?=.*\\d)(?=.*[^\\w\\s]).{12,}$"); // 12文字以上 + 大/小/数字/記号 を要求
  }
}
class PasswordResetService {
  boolean isValidPassword(String s) {
    return s.matches("^.{8,}$");     // 8文字以上のみ（弱い基準）
  }
}
```
<div class="danger-box">
同一ドメインのパスワードポリシーが二重実装され乖離 → 不整合（厳密にNG）
</div>

---

#### 例1: 単一の知識源に寄せる（OK）

```java
// com.example.shared.PasswordPolicy
import java.util.regex.*;
public final class PasswordPolicy {
  private static final Pattern RULE = Pattern.compile(
    "^(?=.*[A-Z])(?=.*[a-z])(?=.*\\d)(?=.*[^\\w\\s]).{12,}$"
  );
  public static boolean isValid(String s) { return RULE.matcher(s).matches(); }
}

// すべての箇所で PasswordPolicy.isValid(s) を使用（直接ルールを書かない）
```

<div class="success-box">
バリデーションの知識は 1 箇所に集約
</div>

---

#### 例2: 定数・スキーマの重複（NG）

```java
// com.example.shipping.CountryCode（配送: ISO alpha-2）
enum CountryCode { JP, US }

// com.example.billing.CountryCode（請求: ISO alpha-3）
enum CountryCode { JPN, USA }
// 同じ概念（国コード）を別表記で二重定義 → 直列化/DB/外部連携が破綻（厳密にNG）
```

<div class="danger-box">
**結果:** API は "JP" を期待、請求は "JPN" を保存 → 突合不能
</div>

---

## 例2: 共有モデル/生成で統一（OK）

- 単一のスキーマ/辞書で語彙を定義（例: Status）
- 共有モジュールに集約し、各層がそれを参照

```java
// com.example.shared.Country
public enum Country {
  JP("JP", "JPN"), US("US", "USA");
  public final String alpha2; public final String alpha3;
  Country(String a2, String a3){ this.alpha2 = a2; this.alpha3 = a3; }
}

// すべてのモジュールで Country を使用し、外部契約に応じて alpha2/alpha3 を選択
```

---

## 例3: 設計書・運用書の重複（NG）

```md
NG（乖離しやすい例）
- README に詳細なリリース手順を記載
- Wiki にも似た手順を記載（更新頻度が違う）
- 当番用Runbookにも手順を複製（微妙に差分）
```

<div class="danger-box">
→ どれが正か不明・作業ミス増加
</div>

---
## 例3: Runbook とスクリプトで分離（OK）

```
OK（単一情報源）
- docs/runbooks/release.md に手順を一元化
- 実行コマンドは scripts/release.sh に実装し、Runbookは呼び方だけ記載
- README は目的とリンクのみ（詳細は Runbook へ）
```

<div class="success-box">
「手順の知識」は Runbook に、「実装」はスクリプトに集約（DRY）
</div>

---

## 中間まとめ（概念の要点）

- DRY = 重複を消すことではなく、知識を一意にすること
- 痛みは「不整合・更新漏れ・結合の増大」に現れる
- 同じ意味の知識が点在していないかを探す（コード/設定/文書）

---

## 知識の整理 = スコープと配置

- 情報のスコープを明確化し、その範囲に最適な場所へ集約
- スコープが大きすぎる: 過度な共通化・隠れた結合・影響過大
- スコープが小さすぎる: 重複・矛盾・更新漏れ
- SSOT: 「唯一の責任者」がいる最小スコープに置く
  - SSOT = Single Source of Truth

---

## スコープを決める4質問

1. 誰が責任者か（所有と承認の所在）
2. 変更理由は何か（変化の軸はどこか）
3. 利用者は誰か（参照・再利用パターン）
4. 境界はどこか（システム/チーム/契約の境界）

---

## SSOT配置ガイド（何をどこに置くか）

- ルール/ポリシー: ドメイン層（ポリシー/モジュール）
- 語彙/辞書: 共通辞書（コード体系や用語集）
- 意思決定: ADR（判断と背景を一意に）
- 手順: Runbook（実作業はスクリプト化して参照）
- 実処理: スクリプト/タスク（環境差は設定で吸収）

---

## チェックリスト＆アンチパターン

- 高凝集（Cohesion）: 変更理由が同じものはまとめる、違うものは分離
- Rule of Three: 3 回現れてから共通化（早すぎる抽象化を避ける）
- 複製禁止: 参照/生成/依存で同期し、手動コピーをなくす
- 三重管理を避ける: README/Wiki/Runbook の役割を分ける

<div class="danger-box">
過度な共通化、安易なコピペ、曖昧な責任者に注意
</div>

---

## 最終まとめ（行動指針）

<div class="emoji-large">🎯</div>

<span class="highlight">最小スコープのSSOTに集約し、派生物は生成・参照で同期する</span>

- まずはスコープと責任者を決める
- SSOT へ集約し、参照側を置き換える
- 手動コピーをやめ、生成とCIでズレを防ぐ

---

<!-- _class: lead -->

# 🚀 Let's DRY!

**質問・ディスカッション**

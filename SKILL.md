---
name: remotion-product-video
description: Remotion で SaaS 製品紹介動画を作成するワークフロー。画面収録の埋め込み、テロップ、アニメーション、日本語ナレーション (edge-tts)、BGM を含む完全なパイプライン。
---

# Remotion Product Video Workflow

SaaS 製品の紹介動画を Remotion で作成するための包括的ワークフロー。

## 前提条件

- Node.js 18+
- Python 3.10+（ナレーション生成用）
- ffmpeg（音声処理・レンダリング用）
- `pip3 install edge-tts`（無料日本語TTS）

---

## 1. プロジェクトセットアップ

```bash
npx create-video@latest --template blank my-product-video
cd my-product-video
npm install
```

### ディレクトリ構成

```
src/
  compositions/           # メインコンポジション（Series で全シーンを結合）
  scenes/
    [feature-name]/       # 機能ごとにフォルダ分け（例: site-management-walkthrough/）
  components/             # 再利用可能コンポーネント
  theme.ts                # デザインシステム定数
public/
  images/                 # 背景画像、スクリーンショット
  videos/                 # 画面収録 MP4
  audio/
    bgm.mp3               # BGM
    narration/             # ナレーション MP3（edge-tts 生成）
  logo.png                # ロゴ
scripts/
  generate-narration-*.sh # ナレーション生成スクリプト
```

---

## 2. デザインシステム (theme.ts)

**重要:** 色やサイズは実際のプロダクトの CSS/SCSS から抽出すること。

```typescript
import { loadFont } from "@remotion/google-fonts/NotoSansJP";

const { fontFamily } = loadFont("normal", {
  weights: ["400", "500", "700"],
});

export { fontFamily };

export const colors = {
  primary: "#00981D",       // _variables.scss から抽出
  primaryDark: "#006B14",
  primaryLight: "#E8F5E9",
  accent: "#FD6210",
  warning: "#D93B65",
  link: "#1E68C0",          // リンク色
  bgCream: "#FFF1CB",
  bgWhite: "#FFFFFF",
  textDark: "#404B59",
  textMuted: "#6B7280",
  textWhite: "#FFFFFF",
};

export const fontSize = {
  heroTitle: 72,
  sectionTitle: 56,
  featureTitle: 48,
  body: 36,
  subtitle: 32,
  caption: 28,
  badge: 24,
};

export const FPS = 30;
export const WIDTH = 1920;
export const HEIGHT = 1080;
```

---

## 3. 動画制作ワークフロー（実証済み）

### Step 1: ナレーション台本 → 音声生成 → 尺計測

**先に音声を生成し、ffprobe で正確な秒数を計測してからフレーム数を決定する。**

```bash
# 生成
python3 -m edge_tts --voice "ja-JP-NanamiNeural" \
  --text "ナレーションテキスト" \
  --write-media "public/audio/narration/scene-1.mp3"

# 計測
ffprobe -i public/audio/narration/scene-1.mp3 \
  -show_entries format=duration -v quiet -of csv="p=0"

# フレーム数 = ceil(秒数 × 30) + 90〜150（余白）
```

### Step 2: シーン設計（フェーズ分割パターン）

1シーン内を複数フェーズに分割するのが効果的：

```tsx
export const MyScene: React.FC = () => (
  <AbsoluteFill>
    {/* Phase A: メインコンテンツ */}
    <Sequence durationInFrames={330}>
      <PhaseA />
    </Sequence>

    {/* Phase B: 強調表示 */}
    <Sequence from={330} durationInFrames={240}>
      <PhaseB />
    </Sequence>

    {/* ナレーション（from={10} で少し遅延開始） */}
    <Sequence from={10} durationInFrames={500}>
      <Audio src={staticFile("audio/narration/my-scene.mp3")} />
    </Sequence>
  </AbsoluteFill>
);
```

### Step 3: コンポジション → Root.tsx 登録 → プレビュー → レンダー

---

## 4. シーン構成パターン

### 推奨構成（2〜3分動画）

| Scene | Duration | Type | 内容 |
|-------|----------|------|------|
| Introduction | 15-20s | Animation | ロゴ → タイトル → 機能プレビュー |
| Access | 10-12s | Mock UI | ナビゲーション経路の提示 |
| Feature 1-N | 15-30s each | Mock UI + Animation | 各機能の詳細 |
| Closing | 20-30s | Animation | まとめ + エンドカード |

### フレーム計算

```
30fps × 秒数 = フレーム数
10秒 = 300f, 15秒 = 450f, 20秒 = 600f, 30秒 = 900f
```

### 命名規則

コンポジションごとにプレフィックスを付与し衝突を防ぐ：
- `SM` = Site Management（既存）
- `SMW` = Site Management Walkthrough（新規）
- `OM` = Order Management

---

## 5. コンポーネントパターン

### BrandBackground — ブランド背景画像

**重要:** Remotion の `<Img>` は `objectFit: "cover"` が効かない場合がある。
以下の手動カバー手法を使うこと：

```tsx
import { AbsoluteFill, Img, staticFile } from "remotion";

export const BrandBackground: React.FC = () => (
  <AbsoluteFill>
    <Img
      src={staticFile("images/brand-bg.png")}
      style={{
        position: "absolute",
        top: "50%",
        left: "50%",
        transform: "translate(-50%, -50%)",
        minWidth: "100%",
        minHeight: "100%",
        width: "auto",
        height: "auto",
      }}
    />
    {/* 一貫した半透明オーバーレイ（全シーン同じ色にする） */}
    <AbsoluteFill style={{ background: "rgba(255, 255, 255, 0.55)" }} />
  </AbsoluteFill>
);
```

**学んだこと:**
- 背景画像はすべてのシーンで **同じ見た目** にする。色バリアント（dark/light/green）を作ると一貫性が失われる
- 強調シーンでテキストを白にしたい場合は、**局所的に**オーバーレイを追加する：

```tsx
{/* 背景は共通 */}
<BrandBackground />
{/* このシーンだけ暗くする */}
<AbsoluteFill style={{ background: "rgba(0, 0, 0, 0.4)" }} />
{/* 白テキストのコンテンツ */}
<AbsoluteFill>...</AbsoluteFill>
```

### VideoFrame — 画面収録埋め込み

```tsx
const VideoFrame: React.FC<{ videoSrc: string; startFrom?: number; width?: number; height?: number }> = ({
  videoSrc, startFrom = 0, width = 1400, height = 750,
}) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const entrance = spring({ frame, fps, config: { damping: 200 } });
  const scale = interpolate(entrance, [0, 1], [0.9, 1]);
  const opacity = interpolate(entrance, [0, 1], [0, 1]);

  return (
    <div style={{ width, opacity, transform: `scale(${scale})`,
                   borderRadius: 16, overflow: "hidden",
                   boxShadow: "0 20px 60px rgba(0,0,0,0.15)" }}>
      <div style={{ height: 36, background: "#E8E8E8", display: "flex",
                     alignItems: "center", paddingLeft: 12, gap: 6 }}>
        {["#FF5F57", "#FFBD2E", "#28C840"].map((c) => (
          <div key={c} style={{ width: 12, height: 12, borderRadius: "50%", background: c }} />
        ))}
      </div>
      <div style={{ width, height, overflow: "hidden" }}>
        <OffthreadVideo src={staticFile(videoSrc)} startFrom={startFrom}
          style={{ width: "100%", height: "100%", objectFit: "cover" }} />
      </div>
    </div>
  );
};
```

### Telop — テロップ表示

```tsx
const Telop: React.FC<{ text: string; position?: "bottom" | "top" }> = ({ text, position = "bottom" }) => {
  const frame = useCurrentFrame();
  const opacity = interpolate(frame, [0, 10], [0, 1], { extrapolateRight: "clamp" });

  return (
    <div style={{ position: "absolute", left: 0, right: 0,
                   ...(position === "bottom" ? { bottom: 60 } : { top: 60 }),
                   display: "flex", justifyContent: "center", opacity }}>
      <div style={{ background: "rgba(55,65,81,0.88)", padding: "16px 48px",
                     borderRadius: 12, color: "#fff", fontSize: 32 }}>
        {text}
      </div>
    </div>
  );
};
```

### HeadingReveal — 見出しアニメーション

```tsx
const HeadingReveal: React.FC<{ text: string; fontSize: number; color: string; delay?: number }> = ({
  text, fontSize, color, delay = 0,
}) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const progress = spring({ frame: frame - delay, fps, config: { damping: 200 } });
  return (
    <div style={{ fontSize, fontWeight: 700, color,
                   opacity: interpolate(progress, [0, 1], [0, 1]),
                   transform: `translateY(${interpolate(progress, [0, 1], [30, 0])}px)` }}>
      {text}
    </div>
  );
};
```

### LogoWatermark — 右上ウォーターマーク

```tsx
const LogoWatermark: React.FC = () => (
  <div style={{ position: "absolute", top: 32, right: 40, opacity: 0.8 }}>
    <Img src={staticFile("logo.png")} style={{ width: 120, height: "auto" }} />
  </div>
);
```

**注意:** LogoWatermark は右上 120px+40px の領域を占有する。
コンテンツ配置時に `paddingRight: 200` を確保するか、重ならないよう注意。

---

## 6. Mock UI シーン制作ガイドライン（実証済み）

### 原則: 実際のプロダクトに忠実に

1. **実データを使う** — 実際のページのスクリーンショットから現場名、担当者名、日付などを転記
2. **実際のCSS値を使う** — `border: 1px solid #C2C2C2`、`borderRadius: 4`（丸すぎる pill は避ける）
3. **実際のアイコンを使う** — フロントエンドの SVG パスを抽出して React コンポーネント化
4. **実際のカラムを再現** — テーブルのカラム構成、ヘッダー名を正確に再現
5. **機能にない要素を追加しない** — 存在しない金額表示などを勝手に加えない

### カーソルアニメーション

位置決めは **必ず `remotion still` でスクリーンショットを撮って確認** する：

```bash
npx remotion still "SceneID" --frame=80 out/check.png
```

座標はレイアウト変更（padding、width、justify）で大きくずれるため、コード上の推測だけでは不十分。

```tsx
// カーソルの典型パターン
const cursorX = interpolate(frame, [50, 80], [startX, targetX], {
  extrapolateLeft: "clamp", extrapolateRight: "clamp",
});
const cursorY = interpolate(frame, [50, 80], [startY, targetY], {
  extrapolateLeft: "clamp", extrapolateRight: "clamp",
});

<div style={{
  position: "absolute", left: cursorX, top: cursorY,
  fontSize: 28, zIndex: 10,
  filter: "drop-shadow(0 2px 4px rgba(0,0,0,0.3))",
}}>
  👆
</div>
```

### Mock テーブルの実装パターン（現場管理リスト例）

```tsx
// カラム幅を定数で定義
const COL = { name: 140, client: 120, delivery: 115, status: 65, progress: 200 };

// 行をスタガーアニメーションで表示
{rows.map((row, i) => {
  const delay = 15 + i * 8;
  const progress = spring({ frame: frame - delay, fps, config: { damping: 200 } });
  return (
    <div style={{
      opacity: interpolate(progress, [0, 1], [0, 1]),
      transform: `translateX(${interpolate(progress, [0, 1], [-15, 0])}px)`,
    }}>
      {/* カラムレンダリング */}
    </div>
  );
})}
```

---

## 7. 日本語ナレーション生成（edge-tts, 無料）

### インストール

```bash
pip3 install edge-tts
```

### 生成コマンド

```bash
python3 -m edge_tts --voice "ja-JP-NanamiNeural" \
  --text "ナレーションテキスト" \
  --write-media "public/audio/narration/scene-1.mp3"
```

**注意:** `$EDGE_TTS` 変数に代入して `$EDGE_TTS --voice ...` とすると shell が正しく展開できない場合がある。
`python3 -m edge_tts` を直接使うのが確実。

### 読み修正辞書（edge-tts 誤読対策）

edge-tts でテキストを渡す際、以下の単語は誤読されるため、
ナレーションスクリプト内でカタカナ/ひらがなに置換すること。

| 原文 | 修正後 | 理由 |
|------|--------|------|
| Kiinnovator | キーイノベーター | 英語名の読みが不正確 |
| 発行 | はっこう | 「はつこう」と誤読される |

> **運用ルール:** 新たな誤読を発見した場合はこの辞書に追記する。
> ナレーション生成スクリプト (`generate-narration-*.sh`) では、
> `--text` に渡すテキスト内で上記の置換を適用済みにすること。
> 画面上のテロップ (`<Telop>`) は原文のままでよい。

### 利用可能な日本語音声

| Voice | 性別 | 特徴 |
|-------|------|------|
| ja-JP-NanamiNeural | 女性 | 明るく自然、製品紹介向き |
| ja-JP-KeitaNeural | 男性 | 落ち着いたトーン |

---

## 8. メインコンポジション

```tsx
import { AbsoluteFill, Audio, Series, staticFile } from "remotion";

export const SCENE_DURATIONS = {
  scene1: 540,   // 18s — ナレーション14.78s + 余白
  scene2: 360,   // 12s
  scene3: 420,   // 14s
  // ...
} as const;

export const TOTAL_FRAMES = Object.values(SCENE_DURATIONS).reduce((s, d) => s + d, 0);

export const ProductVideo: React.FC = () => (
  <AbsoluteFill>
    <Audio src={staticFile("audio/bgm.mp3")} volume={0.08} loop />
    <Series>
      <Series.Sequence durationInFrames={SCENE_DURATIONS.scene1}>
        <Scene1 />
      </Series.Sequence>
      {/* ... */}
    </Series>
  </AbsoluteFill>
);
```

### Root.tsx 登録

```tsx
import { Composition, Folder } from "remotion";

export const RemotionRoot: React.FC = () => (
  <>
    {/* メインコンポジション */}
    <Composition
      id="ProductVideo"
      component={ProductVideo}
      durationInFrames={TOTAL_FRAMES}
      fps={30} width={1920} height={1080}
    />
    {/* 個別シーンプレビュー */}
    <Folder name="Scenes">
      <Composition id="Scene1" component={Scene1Component}
        durationInFrames={SCENE_DURATIONS.scene1} fps={30} width={1920} height={1080} />
      {/* ... */}
    </Folder>
  </>
);
```

---

## 9. アニメーションパターン

### spring 基本パターン

```typescript
// スムーズ登場（damping: 200 が標準）
const entrance = spring({ frame, fps, config: { damping: 200 } });

// 遅延付き
const delayed = spring({ frame: frame - 20, fps, config: { damping: 200 } });

// バウンス効果（ボタンのパルスなど）
const bounce = spring({ frame: frame - 30, fps, config: { damping: 12, stiffness: 80 } });

// フェードアウト（シーン末尾）
const fadeOut = interpolate(frame, [totalFrames - 30, totalFrames], [1, 0], {
  extrapolateLeft: "clamp", extrapolateRight: "clamp",
});
```

---

## 10. レンダリング

```bash
# Studio プレビュー
npx remotion studio

# 個別シーンのスクリーンショット（位置確認に必須）
npx remotion still "SceneID" --frame=80 out/check.png

# 全体レンダー
npx remotion render ProductVideo out/product-video.mp4

# 個別シーンレンダー
npx remotion render Scene1-Opening out/opening.mp4
```

---

## 11. チェックリスト

- [ ] 実プロダクトのスクリーンショットを取得
- [ ] theme.ts の色・フォントを実プロダクトの CSS から抽出
- [ ] 背景画像を `public/images/` に配置
- [ ] ロゴ PNG を `public/logo.png` に配置
- [ ] BGM MP3 を `public/audio/bgm.mp3` に配置
- [ ] ナレーション台本作成 → `generate-narration-*.sh` で音声生成
- [ ] ffprobe で音声尺を計測 → フレーム数を確定
- [ ] シーン実装（Mock UI は実プロダクトに忠実に）
- [ ] `remotion still` でカーソル位置・レイアウト確認
- [ ] `npx tsc --noEmit` で型チェック
- [ ] Studio でプレビュー確認
- [ ] LogoWatermark との重なりがないか確認
- [ ] `npx remotion render` で最終レンダー

---

## 12. 成功事例: 現場管理 Walkthrough (SMW)

7シーン構成、約2:19の動画を以下のワークフローで完成：

1. ナレーション台本から edge-tts で7つの音声ファイル生成
2. ffprobe で各音声の尺を計測しフレーム数を確定
3. 木目背景画像（`BrandBackground`）を全シーン統一で使用
4. 実プロダクトのスクリーンショットからテーブル構造・データ・色を正確に再現
5. フロントエンドコードから SVG アイコンを抽出し `KiinnovatorIcons.tsx` に集約
6. `remotion still` でカーソル位置を実画像で確認・微調整
7. 全型チェック通過後にレンダー

### 成果物構成
```
scenes/site-management-walkthrough/
  SMW1Introduction.tsx   — ロゴ + タイトル → 機能カード
  SMW2Access.tsx         — Mock TOP ページ + カーソルアニメーション
  SMW3StatusSearch.tsx   — 状態タブ + 検索フィルター
  SMW4ListView.tsx       — 実データテーブル + 警告表示 + 納品日強調
  SMW5Registration.tsx   — 新規登録フォーム + 状態変更
  SMW6EstimatesProgress.tsx — 見積タブ + 受注→入金フロー
  SMW7ArchiveClosing.tsx — 入金検索 + キーメッセージ + エンドカード
```

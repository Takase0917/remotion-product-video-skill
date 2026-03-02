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
  scenes/                 # シーンごとのコンポーネント
    [feature-name]/       # 機能ごとにフォルダ分け
  components/             # 再利用可能コンポーネント
  theme.ts                # デザインシステム定数
public/
  videos/                 # 画面収録 MP4
  audio/
    bgm.mp3               # BGM
    narration/             # ナレーション MP3（edge-tts 生成）
  screenshots/            # スクリーンショット PNG
  logo.png                # ロゴ
scripts/
  generate-narration.sh   # ナレーション生成スクリプト
```

---

## 2. デザインシステム (theme.ts)

```typescript
import { loadFont } from "@remotion/google-fonts/NotoSansJP";

const { fontFamily } = loadFont("normal", {
  weights: ["400", "500", "700"],
});

export { fontFamily };

export const colors = {
  primary: "#00981D",
  primaryDark: "#006B14",
  primaryLight: "#E8F5E9",
  accent: "#FD6210",
  warning: "#D93B65",
  bgCream: "#FFF1CB",
  bgWhite: "#FFFFFF",
  bgDark: "#1A1A2E",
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

## 3. シーン設計パターン

### 推奨構成（3分動画の場合）

| Scene | Duration | Type | 内容 |
|-------|----------|------|------|
| Opening | 30s (900f) | Animation | 課題提起 → 解決提示 → タイトル |
| Overview | 20-30s | Video | 全体画面の紹介 |
| Feature 1-N | 30-40s each | Video + Overlay | 各機能の詳細 |
| Closing | 15s (450f) | Animation | まとめ + エンドカード |

### フレーム計算

```
30fps × 秒数 = フレーム数
10秒 = 300f, 15秒 = 450f, 20秒 = 600f, 30秒 = 900f
```

---

## 4. コンポーネントパターン

### VideoFrame — 画面収録埋め込み

OffthreadVideo をブラウザクロームで囲む。

```tsx
import { OffthreadVideo, staticFile, useCurrentFrame, useVideoConfig, spring, interpolate } from "remotion";

interface VideoFrameProps {
  videoSrc: string;
  startFrom?: number;
  width?: number;
  height?: number;
}

const VideoFrame: React.FC<VideoFrameProps> = ({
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
      {/* ブラウザクローム */}
      <div style={{ height: 36, background: "#E8E8E8", display: "flex",
                     alignItems: "center", paddingLeft: 12, gap: 6 }}>
        {["#FF5F57", "#FFBD2E", "#28C840"].map((c) => (
          <div key={c} style={{ width: 12, height: 12, borderRadius: "50%", background: c }} />
        ))}
      </div>
      {/* 動画 */}
      <div style={{ width, height, overflow: "hidden" }}>
        <OffthreadVideo
          src={staticFile(videoSrc)}
          startFrom={startFrom}
          style={{ width: "100%", height: "100%", objectFit: "cover" }}
        />
      </div>
    </div>
  );
};
```

### Telop — テロップ表示

```tsx
import { useCurrentFrame, interpolate } from "remotion";

interface TelopProps {
  text: string;
  position?: "bottom" | "top" | "center";
}

const Telop: React.FC<TelopProps> = ({ text, position = "bottom" }) => {
  const frame = useCurrentFrame();
  const opacity = interpolate(frame, [0, 10, 0, 0], [0, 1, 1, 0]);
  // ※ durationInFrames は親 Sequence で制御

  const positionStyle = {
    bottom: { bottom: 60 },
    top: { top: 60 },
    center: { top: "50%", transform: "translateY(-50%)" },
  }[position];

  return (
    <div style={{ position: "absolute", left: 0, right: 0, ...positionStyle,
                   display: "flex", justifyContent: "center", opacity }}>
      <div style={{ background: "rgba(55,65,81,0.88)", padding: "16px 48px",
                     borderRadius: 12, color: "#fff", fontSize: 32 }}>
        {text}
      </div>
    </div>
  );
};
```

### GradientBackground — 背景グラデーション

```tsx
const VARIANTS = {
  cream: "linear-gradient(135deg, #FFF8E1 0%, #FFF1CB 50%, #FFE082 100%)",
  green: "linear-gradient(135deg, #00981D 0%, #006B14 50%, #004D0F 100%)",
  dark:  "linear-gradient(135deg, #1A1A2E 0%, #16213E 50%, #0F3460 100%)",
};

const GradientBackground: React.FC<{ variant: keyof typeof VARIANTS }> = ({ variant }) => (
  <AbsoluteFill style={{ background: VARIANTS[variant] }} />
);
```

### HeadingReveal — 見出しアニメーション

```tsx
const HeadingReveal: React.FC<{ text: string; fontSize: number; color: string; delay?: number }> = ({
  text, fontSize, color, delay = 0,
}) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const progress = spring({ frame: frame - delay, fps, config: { damping: 200 } });
  const translateY = interpolate(progress, [0, 1], [30, 0]);
  const opacity = interpolate(progress, [0, 1], [0, 1]);

  return (
    <div style={{ fontSize, fontWeight: 700, color, opacity,
                   transform: `translateY(${translateY}px)` }}>
      {text}
    </div>
  );
};
```

### LogoWatermark — 右上ウォーターマーク

```tsx
const LogoWatermark: React.FC = () => (
  <Img src={staticFile("logo.png")}
       style={{ position: "absolute", top: 24, right: 24, width: 64, height: 64, opacity: 0.7 }} />
);
```

### BulletList — スタガーアニメーション箇条書き

```tsx
const BulletList: React.FC<{ items: string[]; staggerDelay?: number }> = ({
  items, staggerDelay = 8,
}) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
      {items.map((item, i) => {
        const progress = spring({
          frame: frame - i * staggerDelay, fps,
          config: { damping: 200 },
        });
        return (
          <div key={i} style={{ opacity: progress, transform: `translateX(${(1-progress)*20}px)`,
                                 fontSize: 28, color: "#404B59" }}>
            {item}
          </div>
        );
      })}
    </div>
  );
};
```

---

## 5. シーンテンプレート

### ビデオシーン（画面収録 + テロップ + ナレーション）

```tsx
import { AbsoluteFill, Audio, Sequence, staticFile } from "remotion";

const VideoScene: React.FC = () => (
  <AbsoluteFill style={{ background: "#FFF1CB" }}>
    <AbsoluteFill style={{ display: "flex", justifyContent: "center", alignItems: "center" }}>
      <VideoFrame videoSrc="videos/screen-recording.mp4" startFrom={0} width={1400} height={750} />
    </AbsoluteFill>

    <LogoWatermark />

    <Sequence from={20} durationInFrames={400}>
      <Telop text="テロップテキスト" />
      <Audio src={staticFile("audio/narration/scene-1.mp3")} />
    </Sequence>
  </AbsoluteFill>
);
```

### アニメーションシーン（タイトル / まとめ）

```tsx
const AnimationScene: React.FC = () => (
  <AbsoluteFill>
    <GradientBackground variant="green" />
    <AbsoluteFill style={{ display: "flex", flexDirection: "column",
                            justifyContent: "center", alignItems: "center", gap: 24 }}>
      <HeadingReveal text="メインタイトル" fontSize={72} color="#FFFFFF" delay={5} />
      <HeadingReveal text="サブタイトル" fontSize={36} color="rgba(255,255,255,0.85)" delay={20} />
    </AbsoluteFill>
  </AbsoluteFill>
);
```

### メインコンポジション

```tsx
import { AbsoluteFill, Audio, Series, staticFile } from "remotion";

const SCENE_DURATIONS = {
  opening: 900,   // 30s
  overview: 630,  // 21s
  feature1: 1200, // 40s
  closing: 450,   // 15s
} as const;

export const TOTAL_FRAMES = Object.values(SCENE_DURATIONS).reduce((s, d) => s + d, 0);

export const ProductVideo: React.FC = () => (
  <AbsoluteFill>
    <Audio src={staticFile("audio/bgm.mp3")} volume={0.08} />
    <Series>
      <Series.Sequence durationInFrames={SCENE_DURATIONS.opening}>
        <OpeningScene />
      </Series.Sequence>
      <Series.Sequence durationInFrames={SCENE_DURATIONS.overview}>
        <OverviewScene />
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
    <Composition
      id="ProductVideo"
      component={ProductVideo}
      durationInFrames={TOTAL_FRAMES}
      fps={30}
      width={1920}
      height={1080}
    />
    <Folder name="Scenes">
      {/* 個別シーンプレビュー用 */}
    </Folder>
  </>
);
```

---

## 6. 日本語ナレーション生成（edge-tts, 無料）

### インストール

```bash
pip3 install edge-tts
```

### 生成スクリプト (scripts/generate-narration.sh)

```bash
#!/bin/bash
set -e

EDGE_TTS="edge-tts"  # or full path like /Library/Frameworks/Python.framework/Versions/3.11/bin/edge-tts
VOICE="ja-JP-NanamiNeural"  # 女性。男性は ja-JP-KeitaNeural
OUT_DIR="public/audio/narration"

mkdir -p "$OUT_DIR"

$EDGE_TTS --voice "$VOICE" \
  --text "ナレーションテキスト" \
  --write-media "$OUT_DIR/scene-1.mp3"

# 各シーンのテロップテキストに対して繰り返す
```

### 利用可能な日本語音声

| Voice | 性別 | 特徴 |
|-------|------|------|
| ja-JP-NanamiNeural | 女性 | 明るく自然、製品紹介向き |
| ja-JP-KeitaNeural | 男性 | 落ち着いたトーン |

### Audio 統合

Telop と同じ `<Sequence>` 内に配置して自動同期：

```tsx
<Sequence from={20} durationInFrames={400}>
  <Telop text="テロップテキスト" />
  <Audio src={staticFile("audio/narration/scene-1.mp3")} />
</Sequence>
```

---

## 7. BGM

### 配置

`public/audio/bgm.mp3` にフリーBGMを配置。

### メインコンポジションで再生

```tsx
<Audio src={staticFile("audio/bgm.mp3")} volume={0.08} />
```

`volume={0.08}` でナレーションの邪魔にならない音量。必要に応じて調整。

---

## 8. アニメーションパターン

### spring 基本パターン

```typescript
import { spring, interpolate, useCurrentFrame, useVideoConfig } from "remotion";

const frame = useCurrentFrame();
const { fps } = useVideoConfig();

// スムーズ登場
const entrance = spring({ frame, fps, config: { damping: 200 } });

// 遅延付き
const delayed = spring({ frame: frame - 20, fps, config: { damping: 200 } });

// スケール + 透過
const scale = interpolate(entrance, [0, 1], [0.9, 1]);
const opacity = interpolate(entrance, [0, 1], [0, 1]);

// フェードアウト（シーン末尾）
const fadeOut = interpolate(frame, [totalFrames - 30, totalFrames], [1, 0], {
  extrapolateLeft: "clamp", extrapolateRight: "clamp",
});
```

### スタガーアニメーション

```typescript
// 複数要素を順番に登場
items.map((item, i) => {
  const progress = spring({
    frame: frame - i * 8, // 8フレーム間隔
    fps,
    config: { damping: 200 },
  });
  return <div style={{ opacity: progress }}>{item}</div>;
});
```

---

## 9. レンダリング

```bash
# Studio プレビュー
npm run studio

# 全体レンダー
npx remotion render ProductVideo out/product-video.mp4

# 個別シーンレンダー
npx remotion render Scene1-Opening out/opening.mp4
```

---

## 10. チェックリスト

- [ ] 画面収録 MP4 を `public/videos/` に配置
- [ ] ロゴ PNG を `public/logo.png` に配置
- [ ] BGM MP3 を `public/audio/bgm.mp3` に配置
- [ ] `theme.ts` でブランドカラー・フォントを設定
- [ ] シーン構成を決定（Opening → Features → Closing）
- [ ] 各シーンのフレーム配分を計算
- [ ] `generate-narration.sh` でナレーション生成
- [ ] `<Audio>` を各シーンに配置
- [ ] `npx tsc --noEmit` で型チェック
- [ ] Studio でプレビュー確認
- [ ] `npx remotion render` で最終レンダー

---
title: パックマンのゴーストAIをJavaScriptで実装してみた（ターゲットタイル方式）
tags: JavaScript Canvas ゲーム開発 AI パックマン
---

## はじめに

初代『パックマン』のゴーストは、迷路全体を探索しているわけではありません。**ターゲットタイルの決め方が4匹で違う**だけで、追跡・待ち伏せ・挟み撃ち・撤退という性格の違いが生まれます。これをHTML + Canvas の単一ファイルで実装しました。

- ターゲット可視化（ゴーストから目標タイルへの線）付き
- 原作の「上向き時のPinky/Inkyのずれ」をON/OFFできる

## 4匹のターゲット

| ゴースト | Chaseモードの目標 |
|---|---|
| Blinky（赤） | パックマンの現在タイル |
| Pinky（ピンク） | パックマンの4タイル先 |
| Inky（水色） | パックマン2タイル先と Blinky を結ぶベクトルを2倍した点 |
| Clyde（橙） | 8タイル以上離れていればパックマン、未満なら自分のScatter隅 |

```js
function chaseTarget(g) {
  const p = G.pac, b = G.ghosts[0];
  switch (g.id) {
    case 0: return [p.tx, p.ty];
    case 1: return [p.tx + 4 * p.fx, p.ty + 4 * p.fy];
    case 2: {
      const ax = p.tx + 2 * p.fx, ay = p.ty + 2 * p.fy;   // 2タイル先
      return [b.tx + 2 * (ax - b.tx), b.ty + 2 * (ay - b.ty)];
    }
    default: {
      const d2 = (g.tx - p.tx) ** 2 + (g.ty - p.ty) ** 2;
      return d2 >= 64 ? [p.tx, p.ty] : g.def.scatter;
    }
  }
}
```

## 進路選択は局所的な判断

交差点（タイル中心）に着くたびに、次の候補方向を比較します。

1. 壁・Uターンは除外
2. 隣接タイルから目標までの**距離の二乗**が最小の方向を選ぶ
3. 同距離なら **上 → 左 → 下 → 右**

```js
for (const d of PRIORITY) {            // [UP, LEFT, DOWN, RIGHT]
  if (d.x === -g.dx && d.y === -g.dy) continue;
  if (!canEnter(g.tx + d.x, g.ty + d.y, eyes)) continue;
  cands.push(d);
}
let best = Infinity;
for (const d of cands) {
  const dd = (g.tx + d.x - target[0]) ** 2 + (g.ty + d.y - target[1]) ** 2;
  if (dd < best) { best = dd; pick = d; }   // 厳密な "<" なので同距離は先勝ち
}
```

A* などは使っていません。この単純さが「賢そうで完璧ではない」動きになります。

## モード切替

Scatter 7s → Chase 20s → Scatter 7s → Chase 20s → Scatter 5s → Chase 20s → Scatter 5s → Chase 永続。切替時は全ゴーストが反転します。パワーエサ中（Frightened）は分岐でランダムに進み、速度が落ちます。

## 工夫した点

- エンティティは「タイル座標 + 進行度(0〜1)」で持ち、タイル中心通過時だけ判断（`advance` 関数）
- 原作の「上へ曲がれない交差点」を再現
- ワープトンネル、ゴーストハウスの出入り、目だけ状態での帰還
- `G`キーでターゲット表示、`B`キーで原作の上向きバグ再現

## 操作

矢印キー / WASD / スワイプ、`Enter`で開始、`P`で一時停止。

## 参考

- [The Pac-Man Dossier](https://www.gamedeveloper.com/design/the-pac-man-dossier)

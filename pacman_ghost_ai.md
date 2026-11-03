# パックマンのゴーストAI：単純なルールから生まれる複雑な追跡

初代アーケード版『パックマン』（1980年）のゴーストAIは、レトロゲームのアルゴリズムを目で見て理解するのに適した題材です。4匹は同じ迷路を移動しますが、**目標地点（ターゲットタイル）の決め方**が異なります。その結果、直接追跡・待ち伏せ・挟み撃ち・接近と離脱という、性格の違う動きに見えます。

> **対象**：主に1980年のアーケード版。ファミコン版にも通じる題材ですが、細部の実装やタイミングをすべての移植版で同一とはみなしません。

## 1. 4匹のゴーストのルール

| ゴースト | 色 | 基本的な狙い（Chaseモード） | 見た目の特徴 |
|---|---|---|---|
| **Blinky** | 赤 | パックマンが現在いるタイル | まっすぐ追ってくる |
| **Pinky** | ピンク | パックマンの進行方向の**4タイル先** | 進行方向を先読みして待ち伏せする |
| **Inky** | 水色 | パックマンの**2タイル先**を基点として、Blinkyからのベクトルを2倍した位置 | 赤と組んで挟み撃ちをするように見える |
| **Clyde** | オレンジ | パックマンから**8タイル以上**ならパックマンの位置、**8タイル未満**なら自分のScatterターゲット | 近づくと離れていく |

### 簡単な座標例

- パックマンの座標を `P = (7, 5)`、向きを右 `D = (1, 0)` とする。
- 赤（Blinky）の目標：`T = P = (7, 5)`。
- ピンク（Pinky）の目標：`T = P + 4D = (11, 5)`。
- 水色（Inky）の目標：赤の位置が `B = (3, 5)` なら、`Q = P + 2D = (9, 5)`、`T = B + 2(Q − B) = (15, 5)`。
- オレンジ（Clyde）の目標：現在位置とパックマンの距離によって切り替わる。

**実機の重要な例外**：パックマンが上を向いている場合、Pinkyの目標は単純な「真上4タイル」ではなく、**上に4・左に4**ずれます。Inkyの計算にも同系統の座標処理の癖があります。一般的な学習用実装では、この挙動を再現せず単純な方向ベクトル式にすることがあります。

## 2. 進路選択：A*ではなく局所的な判断

ゴーストは通常、迷路全体の最短経路を計算しているわけではありません。分岐点に近づくと、進める候補方向を比較し、**その先のタイルからターゲットまでの直線距離が最も短い方向**を選びます。

```text
       目標 T
          ●
          │
    ┌─────┼─────┐
    │     │     │
    │     ↑     │
    │   ゴースト │
    └─────┼─────┘
          │

分岐点で「次のタイルから目標へ近い方向」を選ぶ。
```

距離比較は平方根を求めなくてもよく、次の**距離の二乗**で十分です。

```text
d² = (candidateX − targetX)² + (candidateY − targetY)²
```

基本的な特徴：

1. 壁などで進めない方向は除外する。
2. **原則として通常の分岐判断ではUターンしない**（モード切替などによる反転指示は例外）。
3. 候補の距離の二乗を比較する。
4. 距離が同じなら **上 → 左 → 下 → 右** の優先順位で選ぶ。

この方式は、遠くにある壁や行き止まりを見越した経路探索ではありません。単純だからこそ、プレイヤーから見ると「頭はよさそうだが完璧ではない」動きになります。

## 3. 全体のモード切替

| モード | 挙動 | プレイヤーから見た印象 |
|---|---|---|
| **Chase（追跡）** | 4匹それぞれのルールに従いターゲットを設定 | 迫ってくる |
| **Scatter（分散）** | 各ゴーストの担当コーナー付近をターゲットにする | 敵が散っていく |
| **Frightened（恐怖）** | パワーエサの効果中は青くなり、分岐で通常と異なる擬似ランダム的な進路選択を行う | 逃げたり食べられたりする |

ChaseとScatterはゲーム内のスケジュールに従って切り替わります。この切替に伴って進行方向が反転する場面もあります。モードの切替スケジュールや速度はステージ等によって変わります。

## 4. Unity / C# で考える最小構成

ロジックは「各ゴーストごとのターゲット算出」と「共通の分岐選択」に分けると実装しやすくなります。

```csharp
using UnityEngine;

public enum GhostType { Blinky, Pinky, Inky, Clyde }

public static class GhostAI
{
    // 学習用の簡略版。上向き時の原作固有の座標バグは再現しない。
    public static Vector2Int GetChaseTarget(
        GhostType type,
        Vector2Int pacman,
        Vector2Int pacmanDirection,
        Vector2Int blinky,
        Vector2Int ghostPosition,
        Vector2Int clydeScatterTarget)
    {
        switch (type)
        {
            case GhostType.Blinky:
                return pacman;
            case GhostType.Pinky:
                return pacman + 4 * pacmanDirection;
            case GhostType.Inky:
                Vector2Int ahead = pacman + 2 * pacmanDirection;
                return blinky + 2 * (ahead - blinky);
            case GhostType.Clyde:
                Vector2 delta = (Vector2)(ghostPosition - pacman);
                return delta.sqrMagnitude >= 64f ? pacman : clydeScatterTarget;
            default:
                return pacman;
        }
    }

    // 呼び出し側で「壁に進まない」「原則Uターン禁止」の候補を用意する。
    // ties: Up, Left, Down, Right の優先順で渡す。
    public static Vector2Int ChooseNextTile(
        Vector2Int[] candidateTilesInPriorityOrder,
        Vector2Int target)
    {
        if (candidateTilesInPriorityOrder.Length == 0)
            throw new System.ArgumentException("No candidates");

        Vector2Int best = candidateTilesInPriorityOrder[0];
        long bestDist = long.MaxValue;
        foreach (var tile in candidateTilesInPriorityOrder)
        {
            long dx = (long)tile.x - target.x;
            long dy = (long)tile.y - target.y;
            long distanceSquared = dx * dx + dy * dy;
            if (distanceSquared < bestDist)
            {
                bestDist = distanceSquared;
                best = tile;
            }
        }
        return best;
    }
}
```

このコードは**ターゲット算出と次タイル選択の核だけ**です。実際のゲームには、マップの通行可能判定、交差点検出、移動速度、反転ルール、モード切替、ワープ通路、ゴーストハウスへの出入りなどが別途必要です。

## 5. 面白さの本質

**4種類の目標地点の計算 ＋ 1種類の単純な進路選択 ＋ 全体モード切替**。

これだけの組み合わせで、複数の敵が協調してプレイヤーを囲い込んでいるような動きが生まれます。大規模な探索処理を使わずに、見た目とゲーム体験の豊かさを作る好例です。

## 参考資料

- [The Pac-Man Dossier（GameDeveloper）](https://www.gamedeveloper.com/design/the-pac-man-dossier) — ゴーストのターゲット計算・分岐優先順位・モードの詳細
- [Pac-Man（Wikipedia）](https://en.wikipedia.org/wiki/Pac-Man) — 作品の基本情報

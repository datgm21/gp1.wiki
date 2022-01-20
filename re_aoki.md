## 正月作品の簡素化

### レーンが決まっている時の動かし方
いくつかのレーンで移動する方法(Nレーン)を検討する。

#### 要件
- どのレーンにいるかをどのように表すか？仮画面を作って大きさを確認
  - Xが1.2ごとなどの場合
    - どのレーンにいるかは0～N-1の整数で表して、画面描画時に、X座標に変換する
  - Xが1ごとなどの分かりやすい場合
    - X座標でそのまま表す
  - ここでは、前者を選択する。レーンとX座標の変換はレーンを管理するLaneクラスにstaticで公開する
- 移動
  - 左右キーで、レーン1つ分、移動
  - レーン間の移動は、滑らかに補間する
  - 左右キーを連打したらどうなる？
    - 移動中は操作は受け付けない
    - キー操作で目的先のレーンを常に変更して、プレイヤーは現在いるはずのレーンを目指して補間して移動する
    - とりあえず「前者の移動中は受け付けない」で実装してみる
- 当たり判定
  - UnityのColliderを利用する
  - RigidbodyのMovePosition()でFixedUpdate()内で移動
  - Time.deltaTimeでよい。FixedUpdate()ないから呼ばれた場合、Time.fixedDeltaTimeが返されるので(2019.4から)
    - https://docs.unity3d.com/ScriptReference/Time-deltaTime.html

#### 作業内容検討
1. プレイヤーを画面中心に表示する
  - プレイヤーを指定のレーンに表示する関数
1. キー操作にあわせて瞬時にプレイヤーを移動させる
  - 現在のレーンを保持
  - キー操作でレーンを変更
  - 変更したレーンにプレイヤーを表示
1. テストコードを考える
  - Nlaneシーンを読み込む
  - プレイヤーは自分でレーンの中心へ移動(シーン管理から呼び出したいが、今回はStart()から自分で呼ぶ)
  - 移動した方向をプレイヤーに指示するMove(MoveDirection dir)メソッドを呼び出す
  - 移動結果の座標をAssertで確認

テスト駆動開発(Test Driven Development) = TDD という。

#### Todo
1. PlayerMoverクラスを作成
1. PlayerMoverクラスをシングルトンにする
1. MoveDirectionとMoveをpublicで定義
1. テストコードを作成 https://am1tanaka.hatenablog.com/entry/yuru-unitytest-2021
  - シーンを読み込んで、プレイヤーが中心にいるのを確認、左に移動、左に移動したことを確認、左に移動、移動していないことを確認、右に移動を端まで試す
1. Laneクラスを作成して、レーン数と、レーンとX座標の変換を提供
1. PlayerMoverのSetLane()関数を作成して、初期化に対応
1. PlayerMoverのMove()関数を実装

以上で、押した瞬間にレーン移動する処理が完了。次に、なめらか移動を検討。

#### 3の時点のPlayerMoverクラス
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerMover : MonoBehaviour
{
    public static PlayerMover Instance { get; private set; }

    /// <summary>
    /// 移動方向
    /// </summary>
    public enum MoveDirection
    {
        Left = -1,
        Right = 1
    }

    private void Awake()
    {
        Instance = this;
    }

    /// <summary>
    /// 指定の方向にレーンを移動する。
    /// </summary>
    /// <param name="dir">方向</param>
    public void Move(MoveDirection dir)
    {
        // todo あとで実装
    }
}
```

#### テストコード PlayerMoverTest
```cs
using System.Collections;
using System.Collections.Generic;
using NUnit.Framework;
using UnityEngine;
using UnityEngine.TestTools;
using UnityEngine.SceneManagement;

namespace Tests
{
    public class PlayerMoverTest
    {
        [UnityTest]
        public IEnumerator PlayerMoverTestWithEnumeratorPasses()
        {
            SceneManager.LoadScene("Nlane");
            yield return null;
            Assert.That(
                Mathf.Approximately(PlayerMover.Instance.transform.position.x, 0f),
                Is.True, "初期位置が0");

            PlayerMover.Instance.Move(PlayerMover.MoveDirection.Left);
            yield return null;
            yield return null;
            Assert.That(
                Mathf.Approximately(PlayerMover.Instance.transform.position.x, -1.2f),
                Is.True, "左に1つ移動"
                );

            PlayerMover.Instance.Move(PlayerMover.MoveDirection.Left);
            yield return null;
            yield return null;
            Assert.That(
                Mathf.Approximately(PlayerMover.Instance.transform.position.x, -1.2f),
                Is.True, "左で静止"
                );

            PlayerMover.Instance.Move(PlayerMover.MoveDirection.Right);
            yield return null;
            yield return null;
            Assert.That(
                Mathf.Approximately(PlayerMover.Instance.transform.position.x, 0f),
                Is.True, "中心に移動"
                );

            PlayerMover.Instance.Move(PlayerMover.MoveDirection.Right);
            yield return null;
            yield return null;
            Assert.That(
                Mathf.Approximately(PlayerMover.Instance.transform.position.x, 1.2f),
                Is.True, "右レーンに移動"
                );

            PlayerMover.Instance.Move(PlayerMover.MoveDirection.Right);
            yield return null;
            yield return null;
            Assert.That(
                Mathf.Approximately(PlayerMover.Instance.transform.position.x, 1.2f),
                Is.True, "右レーンに固定"
                );

            PlayerMover.Instance.Move(PlayerMover.MoveDirection.Left);
            yield return null;
            yield return null;
            Assert.That(
                Mathf.Approximately(PlayerMover.Instance.transform.position.x, 0),
                Is.True, "中央に戻ってくる"
                );

            yield return new WaitForSeconds(3);
        }
    }
}
```

#### 定数について

constは、ビルド時にコードに値に置き換えられる。変更の可能性がない定数に利用する。変更の可能性がある場合は、readonlyなどを利用。

```cs
    public static int LaneCount => 3;   // getを省略したもの
    // public const int LaneCount = 3; // ビルド時に、LaneCountを3に置換
    // public static readonly int LaneCount = 3; // 値の代入を禁じている変数
    // public static int LaneCount { get {return 3;}} // 値を返す関数の省略形
```

#### Laneクラス
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public static class Lane
{
    /// <summary>
    /// レーン数
    /// </summary>
    public static int LaneCount => 3;   // getを省略したもの
    // public const int LaneCount = 3; // ビルド時に、LaneCountを3に置換
    // public static readonly int LaneCount = 3; // 値の代入を禁じている変数
    // public static int LaneCount { get {return 3;}} // 値を返す関数の省略形

    /// <summary>
    /// 1レーン分の座標
    /// </summary>
    public static float PositionPerLane => 1.2f;

    /// <summary>
    /// 0レーンからLaneCount-1レーンのX座標を返す。
    /// </summary>
    /// <param name="lane">0～LaneCount-1</param>
    /// <returns>X座標</returns>
    public static float LaneToPosition(int lane)
    {
        return ((float)lane - Mathf.Floor(LaneCount * 0.5f)) * PositionPerLane;
    }
}
```

- Rigidbodyのpositionでの移動は、IsKinematicをtrueにする必要がある。

## おまけ
- ライトの影響を無視したい場合、Unlitシェーダーを使う
- 2Dで奥行きによって大きさが変わらない場合は、Orthographicカメラにする


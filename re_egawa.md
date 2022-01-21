# Unityでの当たり判定

Unityでの当たり判定には以下のような手法がある。

- 移動時にRigidbodyで発生した衝突を、OnCollisionEnter()やOnTriggerEnter()で処理する
- [`Physics`クラス](https://docs.unity3d.com/ja/2018.4/ScriptReference/Physics.html)の`Raycast()`や`BoxCast()`, `SphereCast()`, `CapsuleCast()`などを使って、指定の形状を指定の方向に投げかけた時に、接触するものがあるかどうかを判定
- `Physics`クラスの`RaycastNonAlloc()`, `BoxCastNonAlloc()`, `SphereCastNonAlloc()`, `CapsuleCastNonAlloc()`を使って、線や立方体、球体、カプセルを指定方向に指定距離投げかけて、接触するオブジェクトの情報を取得
  - 2Dでは[`Physics2D`](https://docs.unity3d.com/ja/2018.4/ScriptReference/Physics2D.html)に同様の関数が用意されている
- `Physics`クラスや`Physics2D`クラスの、`OverlapBoxNonAlloc()`や`OverlapCapsuleNonAlloc()`, `OverlapSphereNonAlloc`などを使って、指定の形状の場所にあるオブジェクトの情報を取得
- Canvasのオブジェクトの場合、Buttonコンポーネントをアタッチして、クリックされた時に処理したいイベントを設定する
- EventSystemの[`IPointerClickHander`](https://docs.unity3d.com/ja/2018.4/ScriptReference/EventSystems.IPointerClickHandler.html)などのインターフェースを実装して、マウスやタップをイベントとして受け取る
- 距離などを使ってif文などで自前で判定する




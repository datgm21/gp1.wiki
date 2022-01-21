# Correct the way

## 壁に張り付く問題
UnityのRigidbodyでキャラクターを動かした際によく発生する症状。原因は以下のいずれかや、両方の場合が多い。

- オブジェクトの摩擦が大きい
- オブジェクトが壁に向かって動き続けている

Unityでは、摩擦は最大で、全く跳ね返らない状態がデフォルトである。摩擦を小さい値にすれば、接触した時に滑るようになるので壁の張り付きはなくなる。

[PhysicMaterial](https://docs.unity3d.com/ja/2019.4/Manual/class-PhysicMaterial.html)を参考に以下を設定する。

- Dynamic FrictionとStatic Frictionを`0`などの小さい値にする
  - 横方向にも滑るようになるため、AddForce()などで動かしていた場合は横移動で滑るようになる。キー入力に合わせて速度を設定したり、不自然じゃないように摩擦係数を少し高くするなどの対処方法が考えられる

### 摩擦を`0`にしても落下しない場合

接触した相手の値も関係するため、こちらだけ滑るようにしても、相手が全く滑らなかった場合は、半分滑る状態にしかならない。相手にもPhysicMaterialを設定するか、Friction CombineにMinimumを設定して最小値を優先するように設定することで調整する。

## 様々な仕掛け

- PhysicMaterialで弾性係数を設定すればバウンドするブロックが作れる
- PhysicMaterialで床をツルツルにすれば滑る床が作れる
- OnTriggerEnter()やOnCollisionEnter()時にAddForce()で力を加えれば、ジャンプしたり、跳ね飛ばす仕掛けが作れる
- オブジェクトをIs Triggerにして、OnTriggerStay()時にAddForce()などで力を加えれば加速ゾーンが作れる

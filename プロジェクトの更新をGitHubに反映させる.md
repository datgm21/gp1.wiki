GitHubにPublishしたVisual StudioやUnityのプロジェクトの変更をGitHubに反映させる手順。

- Visual Studioならすべてを保存、UnityならFile > Save、File > Save Projectを実行して、変更を保存
- GitHub Desktopを起動するか切り替える
- Fileメニューから Options を選択
- 自分のアカウントでSign inされていれば作業を続ける。サインインされていなかったり他のアカウントなら[こちら](https://docs.google.com/document/d/1cVAS5IC22OBEy5YMAo-degFrwUws9nDNRiDFee_BHfY/)の手順で自分のアカウントでサインインする
- 左上のリポジトリー名のボタンをクリックして、変更したプロジェクトを選択
- *Summary*欄に、変更内容を簡潔に記載
- *Commit to main*ボタンをクリック

以上の手順を**コミット**といい、変更点がローカルPCのGitリポジトリーに保存される。コミットは1作業ごとに行うぐらい小まめに行うとよい。作業中でも構わない。

ある程度の作業が完了したり、作業を中断や終了する時には**プッシュ**する。

- 右上の*Push*ボタンをクリックする
- *Push*ではなく*Pull origin*のようになっていたら、クリックすると*Push*に変わるので、改めて*Push*する

プッシュすることで、コミットしたローカルの作業記録がインターネット上のGitHubにアップロードされる。これにより、家など学校外でもGitHubにサインインすれば作業内容を確認したり取得したり作業を進めることができる。


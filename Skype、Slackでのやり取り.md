### 2019/10/17 
* [Githubのブランチモデルについて][]を読んで不明であれば他のサイトも見る。

  [Githubのブランチモデルについて]:https://qiita.com/okuderap/items/0b57830d2f56d1d51692

* [SourceTreeでdevelopブランチを作って作業する方法][]のようにまず最初にdevelopブランチを作ってそのあとdevelop を基にしたfuture/xxxを作って作業する。

 [SourceTreeでdevelopブランチを作って作業する方法]:https://www.lisz-works.com/entry/sourcetree-develop-brunch

* release ブランチは今回の試作では作らない予定

### 2019/10/18 
* wikiに困ったことのトピックを作成
   * 次世代に展開していく場合にそれを振り返ってより良くしていくため
   * 試作開発を進めていく上で、困ったことと、それをどう解決したのかってところを何か残していく。

### 2019/10/24 
* 画面イメージのIssueに画像を添付したら、そのIssueにコメントで指摘とかできる
  * 参考リンク：[Issue およびプルリクエストのファイル添付](https://help.github.com/ja/github/managing-your-work-on-github/file-attachments-on-issues-and-pull-requests)
* Issueに画像あげる際は、画像の位置情報とか削除してからアップロードしたほうがいいかも

### 2019/10/30
* プルリクは1タスクの最後に行う
* 作業順はProjectsの開発管理上で見たときの上から順で行う。Projectsの開発管理上でのIssueの順番は、ReadMeの開発の流れに書いてる順番にしている。
* Issueの番号は、単純に作成時に連番で振られるから、作業の順番とは別となっている。
* プルリク時のルール
  * プルリクするときのプルリクのコメント欄は、関連するIssueとしてIssue番号を"#"付きで記載する。
  * ReviewersとAssigneesに中田、Projectsに開発管理の未着手を入力する。
* feature/createScreensListは一旦Closeする。タスクで画面一覧を作成後に再度新規プルリクする。
* Issue作るときはLabelを選択する。Issueが増えてくるとProjectsが見づらくなるため。

### 2019/10/31
* [https://qiita.com/akiko-pusu/items/77ff9e642a9b24cdab85 ](https://qiita.com/akiko-pusu/items/77ff9e642a9b24cdab85 )
* [https://qiita.com/NagaokaKenichi/items/28a067042cdb71d92fe1 ](https://qiita.com/NagaokaKenichi/items/28a067042cdb71d92fe1 )

### 2019/11/07
* ProjectsのタスクのIssue、着手したら着手中に移動する。
* 更新が完了したら、Issueの中に「完了しました」とコメントする。
* レビューを受けて指摘がなければIssueクローズしてもらう。
* 完了報告は不要。

### 2019/11/11(issue#1関連)
wikiの指摘
1. ”マスタ作成機能”と”マスタ登録機能”を分けた理由はありますか？同じでいいような。。
→イメージとして、「データを変更後、登録ボタンを押下」、  
「データを削除後、登録ボタンを押下」、「データを作成後、登録ボタンを押下」  
という風に登録の処理は共通の処理というイメージで、登録機能として独立させた。(柏木)    
→

2. 変更機能も追加してください。
→追加する。(柏木)
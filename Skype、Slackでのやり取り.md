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
  →メリットとしては、一般的に一括登録や一括削除、一括変更のように、  
   毎回登録せずに１回のDBアクセスでまとめて処理できるという手軽さ？がある  
   デメリットとして、途中で処理が失敗したらどうするか？とか１画面に対する情報量が膨大になって画面レスポンスが低下する、  
   複数データを入力可能にするような画面のデザインが必要になるので、一般的に開発工数が上がるということがある。(中田)  
  → 一覧上での入力は、ﾗｲﾌﾞﾗﾘ使わないとWebで実現するのはしんどい。(中田)  
  → 一括で処理するメリットも特にないと思うので、１レコード単位でDBアクセスするように設計しましょう。(中田)  
  → 一括更新機能みたいなのは、後々の拡張案としておくといい。(中田)  

→SPAを意識した設計にしてたか？(中田)  
→意識していない。(柏木)  

2. 変更機能も追加してください。
→追加する。(柏木)

### 2019/11/14
* GitHubにActionsのメニューが追加された
  * 以下がリンク↓
  * [https://codezine.jp/article/detail/11450](https://codezine.jp/article/detail/11450)
  * [https://help.github.com/ja/actions/automating-your-workflow-with-github-actions/about-github-actions](https://help.github.com/ja/actions/automating-your-workflow-with-github-actions/about-github-actions)

### 2019/11/22  
* Issue #4以降は各自で追加
* ReadMeの開発の流れをベースに各Issueの中に、必要な詳細タスクをチェックボックス付きで追加する。
* 大まかなスケジュールを決めておくとベスト。Issueの説明の中にメモしておく程度でいい。  

### 2019/11/25  
* 「開発中に困ったこと」→「開発メモ」に変更。
* 「開発メモ」内で「困ったこと」と「技術、ツール関係」の章を作成。
* 相談せずに好きに改善して良い。こうした方が良いなどがあれば指摘される。

### 2019/12/04(関連Issue#1)  
* プルリクについて、修正したコメントごとに修正した旨を、修正不要のものはその理由を、各コメントにリプライでコメントする。  
* コメントをレビュアが確認してOKの場合はResolve押される。
* 全部のコメントが解決したらクローズされる。  
* [Resolve conversation?](https://qiita.com/azujuuuuuun/items/b93f33e6135228bcdec5 )

### 2019/12/05(関連Issue#1)  
* 中田さんと自分でマスタフォームの考え方のずれがある。  
* [https://news.mynavi.jp/article/fmxphp-4/](https://news.mynavi.jp/article/fmxphp-4/ )←こんな感じが基本。(「結果画面」は不要)  
* 自分のイメージと[https://news.mynavi.jp/article/fmxphp-4/]で2パターン画面遷移図を作成する。
* 作成方法はExcelでもペイントでもなんでもいい  
* 今回のCRUD対象のテーブルは1テーブル。1テーブル少なくとも3画面(一覧画面、登録画面、更新画面、削除機能)  
* 将来のために、役・点数テーブルのＤＢ設計をやっておくのもあり→今回はやらない。  
* 他のIssueのタスクの期限が分かりにくい。  
→ レビュー→指摘修正→レビュー完了 というような書き方に修正する。  

### 2019/12/09(関連Issue#1)
* 画面遷移図について
  * 1つ目→登録変更削除が同一画面だと、１画面の中のコードが肥大化するから、画面分けて分散したいところ。  
  * 2つ目→ちょっと違う。メインメニューから詳細画面に行けるのおかしい。あと、戻るの矢印は表現しなくてもいい。進むの方向だけで。  
         戻るの仕様は、前に戻るだけだと思うので、あとのフェーズで詳細設計書とかに記載でいい。  
* 画面一覧の英名について  
  * 画面をDisplayで表現しているが、実際は拡張子が.htmlになって、画面＝htmlで表現できるので、不要。
  * 全画面言えるが、何の画面かを表現すればいい。例えば....
     * 牌一覧画面→PieceList.html
     * 牌登録画面→PieceInsert.html 
     * 牌変更画面→PieceUpdate.html  
  * →12/05のやり取りの話に繋がる。
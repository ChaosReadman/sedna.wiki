| Sedna コマンドライン命令|内容|
| ------------- | ------------- |
| se_gov|sedna起動|
|se_stop|setna停止|
|se_cdb test1|test1データベースを作成|
|se_term -file query test1|queryをtest1で実行|
|queryでバルクロードする場合|LOAD "test1.xml" "test1"<BR/>という内容をqueryに記述しse_termて実行する
|se_sm test1|test1データベースを起動|
|se_smsd test1|test1データベースをシャットダウン|
|se_ddb test1|test1データベースを削除|
|se_exp export test1 exp1|test1データベースをexp1フォルダにエクスポート（exp1は前もって作成する）<BR/>importにすればインポートも可能|
|se_hb -make-dir test1 hb1 |test1をhb1へホットバックアップ|







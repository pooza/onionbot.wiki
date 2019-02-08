# onionbot

[Chinachu](https://github.com/Chinachu/Chinachu)のイベントを、Slack（及び互換性があるwebhook）に通知するBOT。  
現在は録画の開始と終了にのみ対応。

- [[動作環境]]
- [[設置の手順]]


## ■操作

loader.rbを実行する。root権限不要。  
通常はcronで5分毎等で起動すればよいと思う。

## ■設定ファイルの検索順

local.yamlは、上記設置例ではconfigディレクトリ内に置いているが、
実際には以下の順に検索している。（ROOT_DIRは設置先）

- /usr/local/etc/onionbot/local.yaml
- /usr/local/etc/onionbot/local.yml
- /etc/onionbot/local.yaml
- /etc/onionbot/local.yml
- __ROOT_DIR__/config/local.yaml
- __ROOT_DIR__/config/local.yml

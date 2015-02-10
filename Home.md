![ひばりちゃん](https://raw.githubusercontent.com/yantene/hibarichan/master/illust/header.png)

hibarichanは技科大生のツイートを学習し，
技科大生らしく振る舞うTwitter botです．

[@hibari_ch](http://twitter.com/hibari_ch)
をフォローしたフォロワーのうち，
技科大生であろう人についてはフォロー返しを行っています(現在手動)．

そしてフォローしている相手のツイートを常に学習しています．

機能は一部を除き全てがプラグインとして構成されています．
以下にその機能の一覧を示します．

## 機能

### [Speech Center]()

ひとりごと機能です．
TLの流速に合わせて時々ツイートを行います．

また，学習もこのプラグインが担っています．

ソースコードは
[こちら](https://github.com/yantene/hibarichan/blob/master/plugins/speech_center.rb)
です．

### [Replier]()

返信機能です．
リプライが行われた場合，
適当な文を連ねて返信を行います．

ソースコードは
[こちら](https://github.com/yantene/hibarichan/blob/master/plugins/replier.rb)
です．
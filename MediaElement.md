## 用途
オーディオファイル、動画ファイルの再生
## プロパティ
* HasAudio  
メディアにオーディオが含まれているかどうかを示す値を取得します。
* HasVideo  
メディアにビデオが含まれているかどうかを示す値を取得します。
* IsMuted  
オーディオがミュートされているかどうかを示す値を取得または設定します。
* LoadedBehavior  
メディアの読み込み時の動作の MediaState を取得または設定します。
* NaturalDuration(System.Windows.Duration)  
メディアの自然な継続時間を取得します。
* Position(TimeSpan)  
メディアの再生時間全体の中の現在の経過位置を取得または設定します。
* ScrubbingEnabled  
一時停止中のシーク操作で MediaElement がフレームを更新するかどうかを示す値を取得または設定します。
* Source(Uri)  
MediaElementのメディア ソースを取得または設定します。
* SpeedRatio(double)  
メディアの速度比率を取得または設定します。
* Volume(double)  
メディアのボリュームを取得または設定します。

## メソッド
* Play()  
メディアを現在の位置から再生します。
* Stop()  
メディアを停止し、最初から再生できるようにリセットします。
* Close()  
メディアを閉じます。
* Pause()  
現在の位置でメディアを一時停止します。
* OnCreateAutomationPeer()  
この AutomationPeer の MediaElement オブジェクトを作成して返します。
## イベント

## ノウハウ
* MediaElementクラスはMediaPlayerクラスのラッパー  
どちらのクラスもできることは同じだが、MediaElementはGUIもデザインしたいときに使用する。
* どんなファイルが再生できるのか  
現時点で不明。SourceプロパティにテキストファイルのUriインスタンスを設定しても特にエラーは発生しない。
MediaElementクラスは、SourceプロパティにUriインスタンスを設定した際にファイルが開かれるため、なんでも開くのではないか、という予想。
HasVideoプロパティやHasAudioプロパティの値で再生可否を判定するのがよさそう。
## リファレンス
https://docs.microsoft.com/ja-jp/dotnet/api/system.windows.controls.mediaelement?view=netcore-3.1  
https://docs.microsoft.com/ja-jp/dotnet/framework/wpf/graphics-multimedia/multimedia-overview
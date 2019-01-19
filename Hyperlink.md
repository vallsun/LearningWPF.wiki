## 用途
一般的なハイパーリンク。  
webページなど、他の場所に存在する情報にユーザを導くために使用する。
## プロパティ（重要なもの）
* NavigateUri  
リンク先のアドレス。
* ToolTip  
Hyperlinkコントロール特有のプロパティではないが、Hyperlinkをクリックする前にどこへ誘導されるかを示すほうがユーザビリティが高い。
（クリックしてみないとわからないのは怖い。）  
前述のNavigateUriプロパティをバインドして、マウスオーバー時にリンク先を表示する。
* Command  
Hyperlinkコントロール特有のプロパティではないが、クリック時の処理をコマンドとして設定する。
## イベント
* RequestNavigate  
クリック時のイベント。クリック時の処理メソッドをイベントハンドラとして設定する。  
（MVVMを意識するのであれば、Commandのほうを使用すること。）
## 実装例
* XAML  
```
<Hyperlink Name="hyperlink"
	   NavigateUri="https://github.com/vallsun/LearningWPF/"
	   ToolTip="{Binding ElementName=hyperlink, Path=NavigateUri}"
	   RequestNavigate="hyperlink_RequestNavigate">
	   (GitHub) vallsun/LearningWPF/
</Hyperlink>
```
* C#  
```
        private void hyperlink_RequestNavigate(object sender, RequestNavigateEventArgs e)
        {
            System.Diagnostics.Process.Start(e.Uri.AbsoluteUri);
            e.Handled = true;
        }
```
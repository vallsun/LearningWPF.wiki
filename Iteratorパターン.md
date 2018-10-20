集合体(配列、リスト等)の各要素を統一された方法で取得するパターン。    

## 必要な要素
* bool HasNext()    
    現在のIndexの要素に対して次の要素が存在するかを返すメソッド。集合体の最後を判定するために使用する。
* object Next()    
    現在のIndexの次の要素を取得するメソッド。

## コード実装例
```cs:Iterator.cs
public interface Iterator{
    public abstract bool HasNext();
    public abstract object Next();
}
```

## 参考
[https://qiita.com/shoheiyokoyama/items/3f42d0057d9d5a861039][1]

[1]:https://qiita.com/shoheiyokoyama/items/3f42d0057d9d5a861039
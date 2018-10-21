集合体(配列、リスト等)の各要素を統一された方法で取得するパターン。    

## メリット
### 各要素の列挙のためのメソッドを集合体クラスが提供するため、その集合体を使用する側がデータ構造を意識することなく要素へアクセスできる。    
例えば、要素列挙のメソッドが提供されない場合に、ユーザがfor文などで、各要素を取得するような場面を考える。    
この場合、ユーザは集合体の実装方法（e.g. 配列 or リスト）に合わせて繰り返し制御の実装（e.g. 繰り返し回数）を変更する必要がある。  
つまり、集合体のデータ構造を変更する場合には、その使用側も変更する必要があり、両者に依存関係が生じてしまう。    
一方、Iteratorパターンでは、集合体が各要素の取得方法を提供する。    
よって、データ構造の変更は、集合体クラスが持つ取得方法の実装の変更にとどまるため、この取得方法のインターフェースに変更がなければ、データ構造の変更がユーザには影響しない。    
つまり、ユーザは実装を変更することなく集合体の各要素へアクセスできる。

## 使用例    
要素へのアクセス方法として、最初の要素から順に一つずつ要素を取得する場合。
### 必要な要素
* bool HasNext()    
    現在のIndexの要素に対して次の要素が存在するかを返すメソッド。集合体の最後を判定するために使用する。
* object Next()    
    現在のIndexの要素を取得し、Indexをインクリメントするメソッド。

### コード実装例
* IIterator.cs（Iteratorのインターフェース）
```
    /// <summary>
    /// 次の要素を取得するインターフェース
    /// </summary>
    public interface IIterator
    {
        /// <summary>
        /// 次の要素が存在するか
        /// </summary>
        /// <returns></returns>
        bool HasNext();

        /// <summary>
        /// 現在の要素を取得し、Indexをインクリメントする
        /// </summary>
        /// <returns></returns>
        object Next();
    }
```
* ImplementIterator.cs（Iteratorの実装）
```
    class ImplementIIterator : IIterator
    {
        private IList<string> m_AggregateList;
        private int m_Index;

        /// <summary>
        /// コンストラクタ
        /// </summary>
        /// <param name="list">対象の集合体</param>
        public ImplementIIterator(IList<string> list)
        {
            m_AggregateList = list;
            m_Index = 0;
        }

        public bool HasNext()
        {
            return m_Index < m_AggregateList.Count; 
        }

        public object Next()
        {
            var item = m_AggregateList.ElementAt(m_Index);
            m_Index++;
            return item;
        }
    }
```
* AggregateSample.cs（集合体のクラス）
```
    class AggregateSample
    {
        private List<string> m_NameList;

        public AggregateSample()
        {
            m_NameList = new List<string>();
            m_NameList.Add("A");
            m_NameList.Add("B");
            m_NameList.Add("C");
        }

        public ImplementIIterator GetIterator()
        {
            return new ImplementIIterator(m_NameList);
        }
    }
```
* Mainクラス(ユーザの実装)
```
        /// <summary>
        /// Iteratorパターンを使用して集合体の要素を取得する
        /// </summary>
        /// <param name="args"></param>
        static void Main(string[] args)
        {
            var aggregateSample = new AggregateSample();
            var iterator = aggregateSample.GetIterator();

            while(iterator.HasNext())
            {
                Console.WriteLine(iterator.Next());
            }

            Console.ReadLine();
        }
```

## 気になったこと
Indexのリセットについて何も言及されていない為、2周目以降の要素取得ができない。    
前提として、要素取得時には前のインスタンスを破棄して、再度インスタンス化する（使いまわしはしない）らしい。
使用側としては、Indexのリセットメソッドを呼ぶか、再インスタンス化するかであまり手間が変わらないから、
パターンとしてはシンプルな方が採択されたのだろうか。

## 参考
[https://qiita.com/shoheiyokoyama/items/3f42d0057d9d5a861039][1]

[1]:https://qiita.com/shoheiyokoyama/items/3f42d0057d9d5a861039
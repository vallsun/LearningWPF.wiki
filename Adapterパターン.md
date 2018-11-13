既存のクラスを変更することなくインターフェースの差異を適合させるパターン。    

## メリット
* 既存クラスを再利用するため、テスト範囲を狭くできる。    
* API仕様さえわかれば適用できる。（既存クラスのコードを変更できないとか、APIが公開されているのみとか）

## 使用例
既存クラスを継承する方法と、既存クラスへ処理を委譲する方法がある。

### 既存クラスを継承する方法
* Banner.cs(既存クラス)
```
    /// <summary>
    /// 既存の文字列表示クラス
    /// </summary>
    public class Banner
    {
        /// <summary>
        /// 文字列
        /// </summary>
        private string String;

        /// <summary>
        /// コンストラクタ
        /// </summary>
        /// <param name="str"></param>
        public Banner(string str)
        {
            this.String = str;
        }

        /// <summary>
        /// 文字列を強調表示
        /// </summary>
        public void ShowWithParen()
        {
            Console.WriteLine("(" + String + ")");
        }

        public void ShowWithAster()
        {
            Console.WriteLine("*" + String + "*");
        }

    }
}
```
* IPrint.cs
```
    /// <summary>
    /// Printインターフェース
    /// </summary>
    public interface IPrint
    {
        /// <summary>
        /// 文字列を弱く表示
        /// </summary>
        void PrintWeak();

        /// <summary>
        /// 文字列を強く表示
        /// </summary>
        void PrintStrong();
    }
```

* PrintBannerAdapter.cs
```
    /// <summary>
    /// 既存のBannerクラスを継承してPrintインターフェースを実装するクラス
    /// </summary>
    public class PrintBannerAdapter : Banner, IPrint
    {

        #region 構築・消滅

        /// <summary>
        /// コンストラクタ
        /// </summary>
        /// <param name="str"></param>
        public PrintBannerAdapter(string str)
            :base(str)
        {

        }

        #endregion

        #region IPrintメンバ

        /// <summary>
        /// 文字列を強く出力
        /// </summary>
        public void PrintStrong()
        {
            //既存クラスのメソッドを実行
            ShowWithParen();
        }

        /// <summary>
        /// 文字列を強く出力
        /// </summary>
        public void PrintWeak()
        {
            //既存クラスのメソッドを実行
            ShowWithAster();
        }

        #endregion
    }
```
* Program.cs(main)
```
    class Program
    {
        static void Main(string[] args)
        {

            //既存のクラスを使用して文字列を表示
            var banner = new Banner("AAA");
            banner.ShowWithAster();
            banner.ShowWithParen();

            //Adapterを適用してAPIを変更（既存クラスを継承）
            Console.WriteLine("----------");
            var inheritancePrintBannerAdapter = new InheritanceVersion.PrintBannerAdapter("AAA");
            inheritancePrintBannerAdapter.PrintWeak();
            inheritancePrintBannerAdapter.PrintStrong();

            //Adapterを適用してAPIを変更（既存クラスへ処理を委譲）
            Console.WriteLine("----------");
            var delegatePrintBannerAdapter = new DelegateVersion.PrintBannerAdapter("AAA");
            delegatePrintBannerAdapter.PrintWeak();
            delegatePrintBannerAdapter.PrintStrong();

            Console.Read();
        }
    }
```
### 既存クラスに処理を委譲する方法
* Banner.cs(継承する方法と同じ)
* Print.cs(抽象クラス)
```
    /// <summary>
    /// 文字列表示の抽象クラス
    /// </summary>
    public abstract class Print
    {
        /// <summary>
        /// 文字列を弱く表示
        /// </summary>
        public abstract void PrintWeak();

        /// <summary>
        /// 文字列を強く表示
        /// </summary>
        public abstract void PrintStrong();
    }
```
* PrintBannerAdapter.cs
```
    /// <summary>
    /// 継承したPrintクラスのメソッド内で、内部に保持するBannerクラスのインスタンスのメソッドを実行するクラス
    /// </summary>
    public class PrintBannerAdapter : Print
    {

        #region フィールド

        /// <summary>
        /// 既存クラスのインスタンス
        /// </summary>
        private Banner m_Banner;

        #endregion

        #region 構築・消滅

        public PrintBannerAdapter(string str)
        {
            m_Banner = new Banner(str);
        }

        #endregion

        #region Printクラスメンバ

        /// <summary>
        /// 文字列を強く表示
        /// </summary>
        public override void PrintStrong()
        {
            m_Banner.ShowWithParen();
        }

        /// <summary>
        /// 文字列を弱く表示
        /// </summary>
        public override void PrintWeak()
        {
            m_Banner.ShowWithAster();
        }

        #endregion
    }
```
* Program.cs(継承する方法と同じ)
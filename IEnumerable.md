foreach文でコレクションを処理するためのインターフェース。    
このインターフェースを実装していないコレクションをforeach文で使用できない。

## 規約内容（必要な実装）
* GetEnumerator()    
IEnumeratorインターフェースを実装したクラスのインスタンス（または同等の処理）を返すこと。    
IEnumeratorインターフェースでは、ざっくりいうと、    
**コレクションの現在のIndexの要素を返したり、次の要素へIndexを変更したり、最初の要素にもどる**    
ことが規約として定められている。

## 実装例
* yieldを使用したIEnumeableの実装
```
    public class AggregateSample :IEnumerable
    {
        private List<string> m_NameList;
        private bool m_IsReturnedItemOnce;
        private int m_Index;

        public AggregateSample()
        {
            m_NameList = new List<string>();
            m_NameList.Add("A");
            m_NameList.Add("B");
            m_NameList.Add("C");

            m_IsReturnedItemOnce = false;
            m_Index = 0;
            
        }

        /// <summary>
        /// コレクションの要素を2回ずつ返すEnumeratorを取得する
        /// </summary>
        /// <returns></returns>
        IEnumerator IEnumerable.GetEnumerator()
        {
            while (m_Index < m_NameList.Count)
            {
                var value = m_NameList.ElementAt(m_Index);
                if (m_IsReturnedItemOnce)
                {
                    m_IsReturnedItemOnce = false;
                    m_Index++;
                }
                else
                {
                    m_IsReturnedItemOnce = true;
                }

                yield return value;
            }
        }
```
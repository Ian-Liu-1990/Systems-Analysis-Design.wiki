## 抽象化"類別"
* 定義: **只能制定屬性和操作方法介面**而被繼承，**不可被實例化**，被宣告作為參考型別給多型目的使用，但可以有**static的屬性和方法**
* 目的: **沒有值，沒有用途，更沒有目的**

* 語法:
```
    "abstract" public class subClassName "extends" supperClassName{
    屬性...
    方法...
}
```

## 抽象化"方法"
* 定義: **只能宣告操作方法介面**而被繼承並覆寫Override，**不可被實作而是直接 ; 結束**
* 目的: **沒有值，沒有用途，更沒有目的**

* 語法:
```
  public "abstract" void Hello();
```

## 不用允許多重繼承，Interface救心
* 語法:
```
  public interface interfaceName{
       public abstract void Hello();
       public abstract void World();
}
```
* 實作
```
   public class Dog extends animal implements interfaceName, ....(可實作多個){
       public void Hello(){}
       public void World(){} // 就直接實作
}   
```
* super.method() // 呼叫父類別方法

* super(.., .., .., ) // 呼叫父類別建構子

* this.method() // 呼叫自己類別方法

* this(.., .., ..,  ) // 呼叫可初始化共同介面的建構子

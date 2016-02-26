# Practical Object-Oriented Design in Ruby

#Ruby
 
 Responsibilities, Dependencies, Interfaces, Duck Typing, Interfaces, Behaviour Sharing, Composition, Testing
  
## Chapter 2. Responsibilities

- ClassのResponsibilityを考えよう
- MethodのResponsibilityを考えよう
- Future cost of doing nothing todayを考えよう
- Instance variableは常にaccessorにラップしよう
	- => 万が一戻り値を加工したくなった場合、accessorであればgetterに加工処理を書くことができるが@variableでアクセスするとそれができない
- initializeするための構造、それからメソッドが返すデータ構造を知らなければいけないクラス（Chapter内のObscuringReferences）のデザインは危険である。
- 戻り値にStructを使うことで、Output順番的な制約から解放される。
	- => 先述のoutputが返す構造が変わった場合に参照先のコードが全て影響を受ける問題を解消できる
- StructにMethodを生やすこともできる[^](http://apidock.com/ruby/Struct#1055-Passing-a-block-with-methods)
	- Methodが１つのうちはそれを使う
	- Methodが複数になったらStructをやめて専用のClassを作る


## Chapter 3. Dependencies
- Coupling [^](https://en.wikipedia.org/wiki/Coupling_(computer_programming))
- Law of Demeter [^](https://ja.wikipedia.org/wiki/%E3%83%87%E3%83%A1%E3%83%86%E3%83%AB%E3%81%AE%E6%B3%95%E5%89%87) [^](http://c2.com/cgi/wiki/LawOfDemeter?LawOfDemeter)
- [Principle of least astonishment] (https://ja.wikipedia.org/wiki/%E9%A9%9A%E3%81%8D%E6%9C%80%E5%B0%8F%E3%81%AE%E5%8E%9F%E5%89%87)
- [Dependency Injection](http://qiita.com/hshimo/items/1136087e1c6e5c5b0d9f) 
- 依存関係逆転の原則[^](http://think-on-object.blogspot.jp/2011/11/didependency-injectioniocinversion-of_18.html) [^](http://glassonion.hatenablog.com/entry/20070330/1175244709)

## Chapter 4. Interfaces

## Chapter 5. Duck Typing

```ruby
# Trip preparation becomes more complicated
class Trip
  attr_reader :bicycles, :customers, :vehicle

  def prepare(preparers)
    preparers.each {|preparer|
      case preparer
      when Mechanic
        preparer.prepare_bicycles(bicycles)
      when TripCoordinator
        preparer.buy_food(customers)
      when Driver
        preparer.gas_up(vehicle)
        preparer.fill_water_tank(vehicle)
      end
    }
  end
end

# when you introduce TripCoordinator and Driver
class TripCoordinator
  def buy_food(customers)
    # ...
  end
end

class Driver
  def gas_up(vehicle)
    #...
  end

  def fill_water_tank(vehicle)
    #...
  end
end  
```

## Chapter 6. Interfaces

## Chapter7. Behaviour Sharing

- [LSP](http://qiita.com/hirokidaichi/items/d6c473d8011bd9330e63) 

## Chapter 8. Composition
- [継承元クラスと継承したクラスの関係が、本当のサブタイプ関係があるときだけ継承を使うべき](http://qiita.com/mikamikuh@github/items/1cdcd8b25a2e23f10525)

## Chapter9. Testing

### 継承がある場合のテスト
- Superclassとsubclassのインターフェイスに関するテスト（メソッドの存在テスト）はそれぞれモジュール化する
- Superclassのテストはsuperclassのテストモジュールをincludeする
- Subclassのテストはsuperclassとsubclassのテストモジュールをincludeする

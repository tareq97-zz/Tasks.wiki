Important Scala links [Scala Important blog by kubuszok](https://kubuszok.com/)

# Implicits 

[Don't Fear the Implicits: Everything You Need to Know About Typeclasses by Daniel Westheide](https://www.youtube.com/watch?v=1e9tcymPl7w&t=13s)

### Many use cases

1. Dependencies
```
def map[S](f:T=>S)
          (implicits executor: ExecutionContext):Future[S]
```
2. configuration
```
def ?(message: Any)(implicit timeout: Timeout)
```
3. context
```
def !(message: Any)
     (implicit sender : ActorRef = Actor.noSender)
```
4. context
```
def errorAsJson(implicit lang:Lang): JsValue
```

All above are use cases of implicit in scala but here we are going to see only with the Typeclasses pattern. 

Reason:
1. Less Familiarity
2. Discouraged to use the implicit

Annotations also give the same problem to the developers

Example problem:
**given:** big data framework for processing distributed data sets
**need:** processing of various types of quantities

```
trait DistributedDataSet[A]{
  def foldLeft[B](z: B)(op: (B, A) => B): B
  def count: Int
}
```

```
case class Kilograms(value: BigDecimal){
  def +(y: Kilograms): Kilograms = Kilograms(value + y. value)
  def -(y: Kilograms): Kilograms = Kilograms(value - y. value)
  def *(y: BigDecimal): Kilograms = Kilograms(value * y. value)
  def /(y: BigDecimal): Kilograms = Kilograms(value / y. value)
}

object Kilograms{
  val zero: Kilograms = Kilograms(BigDecimal(0))
  
  def sum(xs: DistributedDataset[Kilograms]): Kilograms = 
          xs.foldLeft(zero)(_ + _)
  def mean(xs: DistributedDataset[Kilogram]): Kilograms = 
          sum(xs)/xs.count
}

```

```
case class Kilometers(value: BigDecimal){
  def +(y: Kilometers): Kilometers = Kilometers(value + y. value)
  def -(y: Kilometers): Kilometers = Kilometers(value - y. value)
  def *(y: BigDecimal): Kilometers = Kilometers(value * y. value)
  def /(y: BigDecimal): Kilometers = Kilometers(value / y. value)
}

object Kilograms{
  val zero: Kilometers = Kilometers(BigDecimal(0))
  
  def sum(xs: DistributedDataset[Kilometers]): Kilometers = 
          xs.foldLeft(zero)(_ + _)
  def mean(xs: DistributedDataset[Kilometers]): Kilometers = 
          sum(xs)/xs.count
}

```

```
trait Quantity[A <: Quantity[A]]{
  def value: BigDecimal
  def unit(x: BigDecimal): A
  def +(y: A): A = unit(value + y.value)
  def -(y: A): A = unit(value - y.value)
  def *(y: BigDecimal): A = unit(value * y.value)
  def /(y: BigDecimal): A = unit(value / y.value)
}

object Quantity{
  def sum[A <: Quantity[A]](xs: DistributedDataset[A], zero: A): A=
    xs.foldLeft(zero)(_ + _)
  def mean[A <: Quantity[A]](xs:DistributedDataset[A], zero: A): A=
    sum(xs, zero) / xs.count
}
```

Info:
[Implicit Parameters in Scala](http://baddotrobot.com/blog/2015/07/03/scala-implicit-parameters/)

Scala “implicits” allow you to omit calling methods or referencing variables directly but instead rely on the compiler to make the connections for you. For example, you could write a function to convert from and Int to a String and rather than call that function explicitly, you can ask the compiler to do it for you, implicitly.

Example i implicit parameters: 
scala> def mul(implicit x: Int) = 2 * x
def mul(implicit x: Int) = 2 * x
mul: (implicit x: Int)Int

scala> implicit val multiplier = 10
implicit val multiplier = 10
multiplier: Int = 10

scala> mul
mul
res0: Int = 20

scala> implicit def f: Int = if(true) 90 else 30
implicit def f: Int = if(true) 90 else 30
f: Int

scala> mul
mul
<console>:15: error: ambiguous implicit values:
 both value multiplier of type => Int
 and method f of type => Int
 match expected type Int
       mul
       ^

scala> mul(f())
mul(f())
<console>:15: error: Int does not take parameters
       mul(f())


# Second video
[Part 1: Scala Implicits, the Real Story](https://www.youtube.com/watch?v=SH8aGSWJRHE&t=1343s)






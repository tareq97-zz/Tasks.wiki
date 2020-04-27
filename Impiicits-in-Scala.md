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
```java
/**
 * @author loustler
 * @since 11/20/2016 22:29
 */
public class Generics2 {
  private static <T extends Comparable<? super T>> T max(List<? extends T> list) {
    return list.stream()
               .reduce((a, b) -> a.compareTo(b) > 0 ? a : b)
               .get();
  }
}
```
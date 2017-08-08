```java
import java.io.Serializable;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/**
 * @author loustler
 * @since 11/20/2016 14:37
 */
public class Generics {
  static class Animal {
  }


  static class Dog extends Animal {
  }

  static <T> void print1(T t) {
    System.out.println(t);
  }

  static <T extends Comparable> void print2(T t) {
    System.out.println(t);
  }

  static <T extends Comparable & Serializable> void print3(T t) {
    System.out.println(t);
  }

  public static void main(String[] args) {
    // Object type의 element를 가지는 List
    List<Object> objectList;

    // 모든 타입
    // wildcard인 ? 은 ? extends Object 라고 봐도 될 것 같다
    List<?> someList;

    // 상속체크
    Dog animal = new Dog();

    // Generics subtype
    List<Dog> dogList = Arrays.asList(animal);

    // compile error
    List<Animal> animalList = dogList;

    // 정상 동작
    ArrayList<Animal> animalArrayList = new ArrayList<Animal>(Arrays.asList(animal));
    List<Animal> animalList1 = animalArrayList;

    print1("print1");
    print2("print2");
    print3("print3");
  }
}
```
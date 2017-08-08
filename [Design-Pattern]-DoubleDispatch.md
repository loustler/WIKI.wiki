```java
  import java.util.Arrays;
  import java.util.List;

  /**
   * Double Dispatch
   * Tobi님 유투브 보고 작성
   * 이중 다형성
   * Design Pattern : 비지터 패턴 (visitor pattern)
   *
   * @author loustler
   * @since 10/29/2016 23:11
   */
  public class DoubleDispatch {
      interface Post {
          void postOn(SNS sns);
      }

      static class Text implements Post {
          @Override
          public void postOn(SNS sns) {
              sns.post(this);
          }
      }

      static class Picture implements Post {
          @Override
          public void postOn(SNS sns) {
              sns.post(this);
          }
      }

      interface SNS {
          void post(Text post);
          void post(Picture post);
      }

      static class Facebook implements SNS {
          @Override
          public void post(Text post) {
              System.out.println("SNS text -> facebook");
          }

          @Override
          public void post(Picture post) {
              System.out.println("SNS picture -> facebook");
          }
      }

      static class Twitter implements SNS {
          @Override
          public void post(Text post) {
              System.out.println("SNS text -> twitter");
          }

          @Override
          public void post(Picture post) {
              System.out.println("SNS picture -> twitter");
          }
      }

      static class GooglePlus implements SNS {
          @Override
          public void post(Text post) {
              System.out.println("SNS text -> google plus");
          }

          @Override
          public void post(Picture post) {
              System.out.println("SNS picture -> google plus");
          }
      }

      public static void main(String[] args) {
          List<Post> posts = Arrays.asList(new Text(), new Picture());
          List<SNS> sns = Arrays.asList(new Facebook(), new Twitter(), new GooglePlus());

          // s = Social p = Post
          posts.forEach(p -> sns.forEach( s -> p.postOn(s)));
      }
  }
```
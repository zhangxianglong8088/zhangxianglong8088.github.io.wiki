1、什么是注解
      注解是放在Java源码的类、方法、字段、参数前的一种特殊“注释”，可以理解为一种标记，对程序代码逻辑没有任何影响，
      注解会被打包进class文件中


2、定义注解：
          Java语言使用@interface语法来定义注解（Annotation），它的格式如下：
            
           public @interface Report {
            int type() default 0;   //
            String level() default "info";
            String value() default "";
          }

     元注解：修饰自定义注解的注解
             @Target 表示 该注解使用的地方
             类或接口：ElementType.TYPE；
             字段：ElementType.FIELD；
            方法：ElementType.METHOD；
             构造方法：ElementType.CONSTRUCTOR；
             方法参数：ElementType.PARAMETER。
             
            @Retention
              定义了Annotation的生命周期：
              仅编译期：RetentionPolicy.SOURCE；
              仅class文件：RetentionPolicy.CLASS；
              运行期：RetentionPolicy.RUNTIME。


    

2、注解的使用
          通过反射拿到类的Class信息，然后判断Class信息中是否有指定的注解
          拿到方法上的注解：
         @Target(ElementType.METHOD)
         @Retention(RetentionPolicy.RUNTIME)
        public @interface ChcekHouse {
         }

          
   public class TestClient {

    @ChcekHouse
    public void test1() {
        System.out.println("hello");
    }

    public static void main(String[] args) throws NoSuchMethodException {
        Class cla = TestClient.class;
        Method method = cla.getMethod("test1");

        ChcekHouse chcekHouse = method.getAnnotation(ChcekHouse.class);

        if (chcekHouse!=null) {
            System.out.println("方法加了注解");
        }
    }
}
          

动态代理：对于某一个接口，不编写实现类的情况下，动态的在运行期创建某个interface的实例，执行方法

       //接口
       public interface RelayInterface {

            void sayHello();

            void sayWord();
           }



 public class Client {

    public static void main(String[] args) {

        InvocationHandler handler = new InvocationHandler() {
            @Override
            public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
                System.out.println(method);
                if ("sayHello".equals(method.getName())) {
                    System.out.println("say hello");
                }
                return null;
            }
        };

        RelayInterface relayInterface = (RelayInterface) Proxy.newProxyInstance(RelayInterface.class.getClassLoader(), new Class[]{RelayInterface.class}, handler);
        relayInterface.sayHello("i say hello");
    }
}


    动态代理实际上是JVM在运行期动态创建class字节码并加载的过程，相当于JVM创建了一个类

    public class HelloDynamicProxy implements RelayInterface {
    InvocationHandler handler;
    public RelayInterfaceDynamicProxy(InvocationHandler handler) {
        this.handler = handler;
    }
    
      public void sayHello() {
        handler.invoke(
           this,
           RelayInterface.class.getMethod("sayHello"),
           new Object[] { name });
    }
}
       
   

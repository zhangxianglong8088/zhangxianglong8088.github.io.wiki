Spring Framework
   容器：容器是一种为某种特定组件的运行提供必要支持的一个软件环境 Spring的核心就是提供了一个IoC容器，它可以管理所有轻量级的JavaBean组件，提供的底层服务包括组件的生命 
        周期管理、配置和组装服务、AOP支持，以及建立在AOP基础上的声明式事务服务等。

   IOC：控制反转、依赖注入
        控制反转就是组件依赖的对象的创建权利交由Spring容器管理，不再有组件自己维护，这样组件的创建和组件的使用解耦
           public class OrderService {
            UserService userService = new UserService();
            OrderDao orderDao = new OrderDao();

          public Order getOrderByUserId(String userName) {
              User user =  userService.getUserByName(name);
              Long userId = user.getUserId;
              Order order =  orderDao.getOrderByUserId(userId);
             return order;  
        }
      如上，通过用户名称查询用户的订单，订单service依赖 用户service，需要在订单的service里面new Uservice，用户service和订单service相互耦合

      如何通过xml配置 Spring容器创建Bean:
     (1)在resource下建立application.xml 文件
            <?xml version="1.0" encoding="UTF-8"?>
        <beans xmlns="http://www.springframework.org/schema/beans"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://www.springframework.org/schema/beans
            https://www.springframework.org/schema/beans/spring-beans.xsd">

           <bean id="userService" class="com.ke.demo.UserService">
           </bean>
          </beans>
     （2）、添加Spring的依赖
          <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>5.2.3.RELEASE</version>
        </dependency>
      （3）、获取Bean
            ApplicationContext context = new ClassPathXmlApplicationContext("application.xml");
            UserService userService =  context.getBean(UserService.class);
            userService.sayHello();
            Spring默认获取单例


        使用Annotation配置 Spring容器创建bean
（1）、创建一个AppConfig
      @Configuration
      @ComponentScan
      public class AppConfig {
         public static void main(String[] args) {
         ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
         UserService userService = context.getBean(UserService.class);
         userService.sayHello();
       }
     }
（2）、UserService添加注解
        @Component
        public class UserService {

        @Resource
        private OrderService orderService;
  
          public void sayHello() {
          System.out.println("hello world");
          orderService.getOrder();
        }
     }
     @Configuration：表示是一个配置类‘
     @ComponentScan：告诉容器，自动搜索当前类所在包及其子包
     注解Annotation使用注意点：
     每个Bean被标注为@Component并正确使用@Autowired注入；
     配置类被标注为@Configuration和@ComponentScan；
     所有Bean均在指定包以及子包内。
       

    
        
    
      
            
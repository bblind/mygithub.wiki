# SPRING 的 AOP面向切面编程
## 什么是AOP？
_**面向切面编程，就是指 对很多功能都有的重复的代码抽取，再在运行的时候往业务方法上动态植入“切面类代码”。**_

_**功能： 让关注点代码与业务代码分离！**_

 **切入点(拦截的作用)：**  
             执行目标对象方法，动态植入切面代码。        
             可以通过切入点表达式，指定拦截哪些类的哪些方法； 给指定的类在运行的时候植入切面类代码。

## 注解方式实现AOP编程

步骤：

1） 先引入aop相关jar文件   
       spring-aop-3.2.5.RELEASE.jar  

　　　 aopalliance.jar         

　　   aspectjweaver.jar                    

　　　 aspectjrt.jar                           
 

2） bean.xml中引入aop名称空间

`````````

<?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xmlns:context="http://www.springframework.org/schema/context"
      xmlns:aop="http://www.springframework.org/schema/aop"
      xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
          http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-4.3.xsd
          http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.3.xsd">
      <!-- 开启注解扫描 -->
     <context:component-scan base-package="com.ddjf.c"/>
     <!-- 开启aop注解方式，此步骤不能少，这样java类中的aop注解才会生效 -->
     <aop:aspectj-autoproxy/>
 </beans>

`````````

3） 开启aop注解

4） 使用注解

`````````
@Aspect                                                              //指定一个类为切面类             

@Pointcut("execution(* cn.itcast.e_aop_anno.*.*(..))")  //指定切入点表达式

@Before("pointCut_()")                                  　　//前置通知: 目标方法之前执行

@After("pointCut_()")                                         //后置通知：目标方法之后执行（始终执行）

@AfterReturning("pointCut_()")                       　 //返回后通知： 执行方法结束前执行(异常不执行)

@AfterThrowing("pointCut_()")                          //  异常通知:  出现异常时候执行

@Around("pointCut_()")                                     // 环绕通知： 环绕目标方法执行
  `````````

pring MVC是Spring提供的一个强大而灵活的web框架。借助于注解，Spring MVC提供了几乎是POJO的开发模式，使得控制器的开发和测试更加简单。这些控制器一般不直接处理请求，而是将其委托给Spring上下文中的其他bean，通过Spring的依赖注入功能，这些bean被注入到控制器中。

Spring MVC主要由DispatcherServlet、处理器映射、处理器(控制器)、视图解析器、视图组成。他的两个核心是两个核心：

处理器映射：选择使用哪个控制器来处理请求
视图解析器：选择结果应该如何渲染

通过以上两点，Spring MVC保证了如何选择控制处理请求和如何选择视图展现输出之间的松耦合。

SpringMVC接口解释
（1）DispatcherServlet接口：
Spring提供的前端控制器，所有的请求都有经过它来统一分发。在DispatcherServlet将请求分发给Spring Controller之前，需要借助于Spring提供的HandlerMapping定位到具体的Controller。
（2）HandlerMapping接口：
能够完成客户请求到Controller映射。
（3）Controller接口：
需要为并发用户处理上述请求，因此实现Controller接口时，必须保证线程安全并且可重用。
Controller将处理用户请求，这和Struts Action扮演的角色是一致的。一旦Controller处理完用户请求，则返回ModelAndView对象给DispatcherServlet前端控制器，ModelAndView中包含了模型（Model）和视图（View）。
从宏观角度考虑，DispatcherServlet是整个Web应用的控制器；从微观考虑，Controller是单个Http请求处理过程中的控制器，而ModelAndView是Http请求过程中返回的模型（Model）和视图（View）。
（4）ViewResolver接口：
Spring提供的视图解析器（ViewResolver）在Web应用中查找View对象，从而将相应结果渲染给客户。

4.DispatcherServlet：
是整个Spring MVC的核心。它负责接收HTTP请求组织协调Spring MVC的各个组成部分。其主要工作有以下三项：
（1）截获符合特定格式的URL请求。
（2）初始化DispatcherServlet上下文对应WebApplicationContext，并将其与业务层、持久化层的WebApplicationContext建立关联。
（3）初始化Spring MVC的各个组成组件，并装配到DispatcherServlet中。  

MVC，先说的居然是C，Controller，下面说View，就是视图，展示。用户的浏览器，看到的都是比较美观的网页，这就是HTML，它负责来将苦涩的数据，展现成各种样式，让普通用户看起来也不错，而不是一堆JSON数据。用户的请求进来之后，肯定还是要返回给用户页面的，这每个页面就是一个VIEW，view就像一个网页的框架，某个页面的框架是固定的，不同的是其中的数据。比方说购物车页面，就是一个框架。那你的购物车和我的大体看起来是一样的，但其中的具体内容不同，因为买的商品不同，而这具体的东西，或叫做数据，就是Model。现在M和V就有了。


下面再串一个这个流程，刚才说到请求已经到了Controller，这个类的作用就是1，选择适当的view返回给用户，2，组织数据，即生成Model。网络传输和信息技术主要处理的就是数据，而现在数据就放在Model中，或者把放数据的地方叫做Model，比如用户在请求查询用户信息，那么Controller做的就是，在数据库中找到这些信息，然后把信息添加到Model中，然后把Model和对应的View一起返回给DispatcherServlet。

微服务之间的调用也是通过http请求来实现通信
也就是可以用SpringMVC模式，Controller其实用@RequestMapping注解来实现依赖注入方式（即本来是通过web.xml配置servlet），这个类就是servlet，
可通过注入HttpServletRequest，来获取请求信息
    @Autowired
    private HttpServletRequest request;




public interface ihello{

	public abstract void hi();
}

public class Dad implements ihello{

	@Override
	public void hi() {
		System.out.println("hi dad");
	}

}

public class Hello{

	private ihello h;

	public ihello geth() {
		return h;
	}

	public void setReadable(ihello h) {
		this.h= h;
	}

	

	public void hi() {
		h.hi();
	}

}

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans 
     http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

	<bean id="dadhi" class="com.alpgul.dad"></bean>

	<bean id="hello" class="com.alpgul.hello">
		<property name="h" ref="dadhi"></property>		
	</bean>

</beans>

public class hiapp{

	public static void main(String[] args) {
	    ApplicationContext context = 
	            new ClassPathXmlApplicationContext("spring.xml");	    

	    hello hi= (hello) context.getBean("hello");
	    hi.hi();
	}

}
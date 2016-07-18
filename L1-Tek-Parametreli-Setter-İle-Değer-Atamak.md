`public class HelloWorld {`
	
`private String name;`

	`public void setName(String name) {`
		`this.name = name;`
	`}`

	`public void printHello() {`
		`System.out.println("Hello ! " + name);`
	`}`
`}`

`<beans xmlns="http://www.springframework.org/schema/beans"`
	`xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
	`xsi:schemaLocation="http://www.springframework.org/schema/beans`
	`http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">`

	`<bean id="helloBean" class="com.alpgul.HelloWorld">`
		`<property name="name" value="alpgul" />`
	`</bean>`

`</beans>`

`import org.springframework.context.ApplicationContext;`

`import org.springframework.context.support.ClassPathXmlApplicationContext;`

`public class App {`

	`public static void main(String[] args) {`

		`ApplicationContext context = new ClassPathXmlApplicationContext(`
				`"Spring-Module.xml");`

		`HelloWorld obj = (HelloWorld) context.getBean("helloBean");`

		`obj.printHello();`
	`}`
`}`
Spring Expression Language ile annotation veya 'xml'e  integer,string ve bean enjekte etmeyi goreceğiz.
 
public class Customer {

	private Item item;

	private String itemName;

}

public class Item {

	private String name;

	private int qty;

}

1.SpEL with XML
Xml işerisinde property tagında tanımlaması şu şekildedir:#{ SpEL expression }

<bean id="itemBean" class="com.alpgul.core.Item">
		<property name="name" value="itemA" />
		<property name="qty" value="10" />
	</bean>

	<bean id="customerBean" class="com.alpgul.core.Customer">
		<property name="item" value="#{itemBean}" />
		<property name="itemName" value="#{itemBean.name}" />
	</bean>
2.SpEL with annotation

package com.alpgul.core;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

@Component("itemBean")
public class Item {

	@Value("itemA") //inject String directly
	private String name;

	@Value("10") //inject interger directly
	private int qty;

	public String getName() {
		return name;
	}

	//...
}

Konfigurasyon: <context:component-scan base-package="com.alpgul.core" /> tagını spring xml dosyasına eklenir.

public class App {
	public static void main(String[] args) {
	    ApplicationContext context = new ClassPathXmlApplicationContext("SpringBeans.xml");

	    Customer obj = (Customer) context.getBean("customerBean");
	    System.out.println(obj);
	}

Customer [item=Item [name=itemA, qty=10], itemName=itemA]
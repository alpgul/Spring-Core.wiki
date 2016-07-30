Javada kullandıgımız extend kalıtımının Springde kullanımı aşağıdaki örnekte göreceğiz

public class Customer {

	private int type;
	private String action;
	private String Country;
}

<bean id="csTurkey" class="com.alpgul.common.Customer">
		<property name="country" value="Turkey" />
</bean>

<bean id="CustomerBean" parent="csTurkey">
		<property name="action" value="buy" />
		<property name="type" value="1" />
</bean>
	
Output: Customer [type=1, action=buy, Country=Turkey]
L19da interface ile yaptığımız işlemi xml dosyasından da yapılabilir.

<bean id="customerService" class="com.alpgul.customer.services.CustomerService" 
		init-method="initIt" destroy-method="cleanUp">
   		
		<property name="message" value="i'm property message" />
	</bean>

init-method: kurucu method tanımlama
destroy-method: yokedici method tanımlama

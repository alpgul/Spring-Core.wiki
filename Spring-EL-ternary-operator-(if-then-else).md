Ternary Operatör tam olarak if - else oparatörleri ile yapılan işlemleri tek satırda yapmamızı sağlayan bir operatör.(koşul ? doğru : yanlış)

Spring EL in Annotation

@Component("itemBean")
public class Item {

	@Value("99")
	private int qtyOnHand;

	public int getQtyOnHand() {
		return qtyOnHand;
	}

	public void setQtyOnHand(int qtyOnHand) {
		this.qtyOnHand = qtyOnHand;
	}

}

@Component("customerBean")
public class Customer {

	@Value("#{itemBean.qtyOnHand < 100 ? true : false}")
	private boolean warning;

	public boolean isWarning() {
		return warning;
	}

	public void setWarning(boolean warning) {
		this.warning = warning;
	}

	@Override
	public String toString() {
		return "Customer [warning=" + warning + "]";
	}

}

Output:

Customer [warning=true]

Spring EL in XML

<bean id="customerBean" class="com.mkyong.core.Customer">
		<property name="warning"
                          value="#{itemBean.qtyOnHand < 100 ? true : false}" />
	</bean>

	<bean id="itemBean" class="com.mkyong.core.Item">
		<property name="qtyOnHand" value="99" />
	</bean>
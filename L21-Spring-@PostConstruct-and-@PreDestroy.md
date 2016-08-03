L19 ve L20 de gordugumuz işlemleri annotation kullanarak yaparız.

import javax.annotation.PostConstruct;
import javax.annotation.PreDestroy;

public class CustomerService
{
	String message;
	
	public String getMessage() {
	  return message;
	}

	public void setMessage(String message) {
	  this.message = message;
	}
	
	@PostConstruct
	public void initIt() throws Exception {
	  System.out.println("Init method after properties are set : " + message);
	}
	
	@PreDestroy
	public void cleanUp() throws Exception {
	  System.out.println("Spring Container is destroy! Customer clean up");
	}
	
}

	@PostConstruct: kurucu method uzerinde tanımlanır.

	@PreDestroy: Yok olduğunda çalıcak method uzerinde tanımlanır.

<context:annotation-config /> tagı veya 
	<bean class="org.springframework.context.annotation.CommonAnnotationBeanPostProcessor" /> beani spring.xml dosyasına  eklenmelidir. Annotation kullanıldığı için.
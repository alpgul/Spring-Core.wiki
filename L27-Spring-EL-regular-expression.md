# [Regular Expression][re]
Regular Expression, ile çeşitli karakter sınıfları tanımlayarak belirli bir harf, sayı, kelime veya cümle kalıpları oluşturulabilir ve bu kalıplar işlenerek çeşitli eşleşmelerin kontrolleri sağlanabilir. http://www.tutorialspoint.com/java/java_regular_expressions.htm bu linkte javada kullanılan Regular Expression ifadelerini ve kullanımını görebilirsiniz.

Subexpression| Matches | Example
    --- | --- |  ---
    ^ | Satır Başını İfade Eder |  ^abc.* `başlangıcı abc ile başlayan ifadeler`
    $ | Satır Sonunu İfade Eder |  ^abc$ `abc ile başlayıp biten ifadeler`
    . | Herhangi bir karakter |  a.* `a dan sonra herhangi bir karakter gelen ifadeler`
     [...]|Köşeli parantez içerisindeki karakterlerden herhangi birini ifade eder  | [abc] `a veya b veya c karakteri bulunduran ifadeler`
     [^...]| Köşeli parantez içerisindeki karakterleri bulundurmayanı ifade eder | [^abc] `a,b ve c ifadelerini bulundurmayan karakter anlamındadır Örneğin: d degeri true ifade ederken c degeri false dondurur.`
    \A |Stringin başı  |  \Aabc abc ile başlayan ifade
     \z| Stringin sonu | abc\z ile biten ifade
    \Z |String sonu haricinde satır sonu  |  -
re* | * önündeki ifade 0 veya daha çok anlamın |  abc*=ab den sonra 0 veya daha çok c gelebilen ifadeleri belirtir
    re+ | + önündeki ifade 0 veya daha çok anlamın |  abc+=ab den sonra 1 veya daha çok c gelebilen ifadeleri belirtir
re? | ? önündeki ifade 0 veya 1 defa gelebilir |  abc?=ab den sonra 0 veya 1 c gelebilen ifadeleri belirtir
re{ n} | { n} önündeki ifade n defa |  abc{3}=abccc şeklinde ifade eder
re{ n,} | { n} önündeki ifade n defa veya daha çok |  abc{3,}=ab den sonra gelen c ifadesi 3 veya daha fazla ifade eder.
    re{ n, m} | { n, m} önündeki ifade en az n en çok m defa |  abc{1,3}=ab den sonra c en az 1 en çok 3 defa ifade eder.
    `a| b` | `|` veya anlamındadır |  `a|b=a` veya b bulunduran ifadeleri belirtir
    (re) | parantez arasındaki ifadeyi gruplandırma yapar | `(x|y)+="x" ya da "y"nin` birden fazla tekrarlanmasını ifade etmektedir. 
    \w | kelime karakteri |  [a-zA-Z0-9]
    \W | özel karakterler |  !/%&
\s|boşluk karakteri| boşluk,tab gibi ifadeler  [\t\n\r\f]
\S|boşluk olmayan ifadeler| [^\s]
\d|rakam|[0-9]
\D|rakam olmayan|[^0-9]
\G|Bir önceki eşleşmenin sonu<|-
\b|Sınırlı bir kelime|\babc\b abc sonu başı sınırlandırılmıştır başından once sonundan sonra kelime gelemez
\B|Sınırlı olmayan bir kelime|\babc\B abc başı sınırlandırılmıştır sonu sınırlandırılmamıştır başından once kelime gelemez sonundan sonra kelime gelir
&&|kesişim anlamındadır|[a-z&&[b-h]]=[b-h]=a dan z ye kadar olan harfler ile b den h kadar olan harflerin kesişimi
    \ | kendinden sonraki özel işareti karaktere döndürür |  abc.\=abc. ifade eder

#Spring Kullanımı:
```java
 @Value("#{'100' matches '\\d+' }")  
   private boolean isDigit;
```
```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

@Component("emailBean")
public class Email {

	@Value("nospam@abc.com")
	String emailAddress;

	//...
}
```

```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

@Component("customerBean")
public class Customer {

	// email regular expression
	String emailRegEx = "^[_A-Za-z0-9-]+(\\.[_A-Za-z0-9-]+)" +
			"*@[A-Za-z0-9]+(\\.[A-Za-z0-9]+)*(\\.[A-Za-z]{2,})$";

	// if this is a digit?
	@Value("#{'100' matches '\\d+' }")
	private boolean validDigit;

	// if this is a digit + ternary operator
	@Value("#{ ('100' matches '\\d+') == true ? " +
			"'yes this is digit' : 'No this is not a digit'  }")
	private String msg;

	// if this emailBean.emailAddress contains a valid email address?
	@Value("#{emailBean.emailAddress matches customerBean.emailRegEx}")
	private boolean validEmail;

	//getter and setter methods, and constructor
}
```
>
 #{'100' matches '\\d+' } burada ilk '' içerisindeki değeri matches ifadesiyle  sonda ifade edilen'' içerisindeki d+ ile 1 veya daha fazla sayı değeri ifadesi sağlanıyorsa true değerini dondurecektir.

##Spring.xml de kullanımı

```java
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans
	http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

	<bean id="customerBean" class="com.alpgul.core.Customer">
	  <property name="validDigit" value="#{'100' matches '\d+' }" />
	  <property name="msg"
		value="#{ ('100' matches '\d+') == true ? 'yes this is digit' : 'No this is not a digit'  }" />
	  <property name="validEmail"
		value="#{emailBean.emailAddress matches '^[_A-Za-z0-9-]+(\.[_A-Za-z0-9-]+)*@[A-Za-z0-9]+(\.[A-Za-z0-9]+)*(\.[A-Za-z]{2,})$' }" />
	</bean>

	<bean id="emailBean" class="com.alpgul.core.Email">
	  <property name="emailAddress" value="nospam@abc.com" />
	</bean>

</beans>
```


 


[re]: http://www.fatihkabakci.com/Makaleler-JAVA_REGULAR_EXPRESSION(DUZENLI_DEYIM) "Regular Expression"
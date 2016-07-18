Spring Dependency Injection: Sınıflar arası bağımlılığı dinamik hale getirerek yazılımdaki ekleme ve değişikliklerden en az etkilenmesini sağlama.
İki çeşit:
Setter Injection
Constructor Injection

Setter Injection

import com.alpgul.output.IOutputGenerator;

public class OutputHelper
{

	IOutputGenerator outputGenerator;
	
	public void setOutputGenerator(IOutputGenerator outputGenerator){
		this.outputGenerator = outputGenerator;
	}
	
}

`<bean id="OutputHelper" class="com.alpgul.output.OutputHelper">`

		`<property name="outputGenerator">`

			`<ref bean="CsvOutputGenerator" />`

		`</property>`

	`</bean>`

`<bean id="CsvOutputGenerator" class="com.alpgul.output.impl.CsvOutputGenerator" />`

Constructor Injection

	<bean id="OutputHelper" class="com.alpgul.output.OutputHelper">
		<constructor-arg>
			<bean class="com.alpgul.output.impl.CsvOutputGenerator" /> //or <ref bean="CsvOutputGenerator" />
		</constructor-arg>
	</bean>
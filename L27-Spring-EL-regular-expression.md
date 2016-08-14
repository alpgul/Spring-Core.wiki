# [Regular Expression][re]
Regular Expression, ile çeşitli karakter sınıfları tanımlayarak belirli bir harf, sayı, kelime veya cümle kalıpları oluşturulabilir ve bu kalıplar işlenerek çeşitli eşleşmelerin kontrolleri sağlanabilir. http://www.tutorialspoint.com/java/java_regular_expressions.htm bu linkte javada kullanılan Regular Expression ifadelerini ve kullanımını görebilirsiniz.

Subexpression| Matches | Example
    --- | --- |  ---
    ^ | Satır Başını İfade Eder |  ^abc.* `başlangıcı abc ile başlayan ifadeler`
    $ | Satır Sonunu İfade Eder |  ^abc$ `abc ile başlayıp biten ifadeler`
    . | Herhangi bir karakter |  a.* `a dan sonra herhangi bir karakter gelen ifadeler`
     [...]|Köşeli parantez içerisindeki karakterlerden herhangi birini ifade eder  | [abc] `a veya b veya c karakteri bulunduran ifadeler`
     [^...]| Köşeli parantez içerisindeki karakterleri bulundurmayanı ifade eder | [^abc] `a,b ve c ifadelerini bulundurmayan karater anlamındadır Örneğin: d degeri true ifade ederken c degeri false dondurur.`
    \A |  |  ``
     |  |  ``
     |  |  ``

 


[re]: http://www.fatihkabakci.com/Makaleler-JAVA_REGULAR_EXPRESSION(DUZENLI_DEYIM) "Regular Expression"
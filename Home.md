ReflectedSpring is a library made mostly for those who have existing Java code and would like to expose it through a REST like web service in the easiest possible way. All it takes are two lines of code:


    
    ApiClassHolder.mapNameToClass("YourClassExposed", YourClass.class);
    
    RestGenerator.restRun();
    
    
Ok, it takes four if you count imports:

`import com.ugligovic.reflectedspring.classprovider.ApiClassHolder;`                                                       
`import com.ugligovic.reflectedspring.starter.RestGenerator;`
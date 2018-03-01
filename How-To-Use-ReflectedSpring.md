Making your pojo become a REST like service example:

a) let's say that we have DummyClass with following methods (note that methods should be static and public)

    public static void dummyMethodA(String a){
        System.out.println("aaaaa " + a);
        
    }
    
    public static void dummyMethodB(String b){
        System.out.println("bbbbb " + b);
        
    }


b) we can just map it and run it as a REST service by:
 
    public static void main(String[] args) {
        
        ApiClassHolder.mapNameToClass("DummyClass", DummyClass.class);
        
        RestGenerator.restRun(apiProv);
        
        
    }
    
Now we can access it on localhost:8080/Api/DummyClass/dummyMethodB and pass parameters with POST method as:
{"b":"parameter value"}

or with GET method like localhost:8080/Api/DummyClass/dummyMethodB?b=value

NOTE: You should include -parameters compiler argument or use @ParameterDesc annotation on method parameters

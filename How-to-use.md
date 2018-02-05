Making your pojo become a REST like service example:

a) just put annotations on your method parameters (note that methods should be static)

    public static void dummyMethodA(@ParameterDesc(name = "a") String a){
        System.out.println("aaaaa " + a);
        
    }
    
    public static void dummyMethodB(@ParameterDesc(name = "b") String b){
        System.out.println("bbbbb " + a);
        
    }


b) map it and run it
 
    public static void main(String[] args) {
        
        ApiClassProvider apiProv = new ApiClassProvider();
        apiProv.mapNameToClass("DummyClass", DummyClass.class);
        
        RestGenerator.restRun(apiProv);
        
        
    }
    



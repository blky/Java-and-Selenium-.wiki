##Junit annotation methods 
###Junit suite
    	import org.junit.runner.RunWith;
	import org.junit.runners.Suite;
	import org.junit.runners.Suite.SuiteClasses;
	
	@RunWith(Suite.class)
	@SuiteClasses({testingJunit.class, SecondClass.class})
	public class TestSuite {
	
		
	}

### JUnit assert for test result 

    	Assert.assertEquals(true, false);

### juint test and class
 

    import org.junit.After;
    import org.junit.AfterClass;
    import org.junit.Assume;
    import org.junit.Before;
    import org.junit.BeforeClass;
    import org.junit.Ignore;
    import org.junit.Test;

    import junit.framework.Assert;

    public class testingJunit {

	public static boolean dbConnection(){
		return true ;
	}
	
	public static boolean valiatingLink(){
		return false ;
	}
	
	@BeforeClass
	public static void setupMethod () {
		System.out.println("testingJunit class Setup method");
		Assume.assumeTrue(dbConnection()) ;
	}

	
	@Before
	public void testOpenConnection(){
		System.out.println("Opening firefox driver ");
		
	}
	
	@Test
	public void testNavigation(){
		System.out.println(" test 1 Opening web site");		
		
		try {

			Assert.assertEquals(true, false);
		} catch(Throwable t) {
			System.out.print("error caught");
		}
		System.out.println("test done");
	}
		
	//@Ignore
	@Test
	public void testLoginDetails(){
		System.out.println("test 2 login in detail ");		
	}
	
	@After
	public void closeBrowser () {
		System.out.println("closing browser");
		System.out.println();
		
	}
	
	
	@Test 
	public void testLink () {
		System.out.println("validating link");
		Assume.assumeTrue(valiatingLink()) ;
		
	}
	
	
	@AfterClass 
	public static  void setdown() {
		System.out.println("testJunit class shut down ");
		System.out.println();
	}
	
}

Junit annotation methods 
   
    	import org.junit.runner.RunWith;
	import org.junit.runners.Suite;
	import org.junit.runners.Suite.SuiteClasses;
	
	@RunWith(Suite.class)
	@SuiteClasses({testingJunit.class, SecondClass.class})
	public class TestSuite {
	
		
	}



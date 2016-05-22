### assertTrue and assertFalse 
    	public static void main(String[] args) throws InterruptedException {
		String baseURL="http://www.makemytrip.com";
		WebDriver driver = new FirefoxDriver ();
		driver.get(baseURL);
		if (driver.findElements(By.xpath(".//*[@id='multi_city_button']/span")).size() == 0 ) {
			System.out.println("the element is not there");	
			 driver.findElements(By.xpath("//a[@data-code='F']")).get(0).click();
		}
				  
		System.out.println("before click on the multi city radion button , if isDisplay()");
		System.out.println(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed());
		Assert.assertTrue(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed()); 	
		
		Thread.sleep(3000L );
		driver.findElement(By.xpath(".//*[@id='multi_city_button']/span")).click();		
		System.out.println("after click on the multi city radion button,, if isDisplay()");
		
		// isDisplay only false if it is in code, but not visible , use size() to check if the element is exist
		System.out.println(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed());
		
		System.out.println("use size to figure out if the following item in the web page code");
		System.out.println(driver.findElements(By.xpath("adsfsd")).size());
		System.out.println("--------------------");
		Assert.assertFalse(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed()); 	
		
	}

###using size() to valid existance of an element. 

    		String baseURL="http://www.makemytrip.com";
		WebDriver driver = new FirefoxDriver ();
		
		
		
		driver.get(baseURL);
		if (driver.findElements(By.xpath(".//*[@id='multi_city_button']/span")).size() == 0 ) {
			System.out.println("the element is not there");	
			 driver.findElements(By.xpath("//a[@data-code='F']")).get(0).click();
		}
		
		  
		System.out.println("before click on the multi city radion button , if isDisplay()");
		System.out.println(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed());
		Thread.sleep(3000L );
		driver.findElement(By.xpath(".//*[@id='multi_city_button']/span")).click();		
		System.out.println("after click on the multi city radion button,, if isDisplay()");
		
		// isDisplay only false if it is in code, but not visible , use size() to check if the element is exist
		System.out.println(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed());
		
		System.out.println("use size to figure out if the following item in the web page code");
		System.out.println(driver.findElements(By.xpath("adsfsd")).size());
		
		
### isDisplay()  
		String baseURL="http://www.makemytrip.com/flights";
		WebDriver driver = new FirefoxDriver ();
		driver.get(baseURL);
		System.out.println("before click on the multi city radion button , if isDisplay()");
		System.out.println(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed());
		
		driver.findElement(By.xpath(".//*[@id='multi_city_button']/span")).click();		
		System.out.println("after click on the multi city radion button,, if isDisplay()");
		// isDisplay only false if it is in code, but not visible , use size() to check if the element is exist
		System.out.println(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed());
		
		System.out.println("use size to figure out if the following item in the web page code");
		System.out.println(driver.findElements(By.xpath("adsfsd")).size());
	
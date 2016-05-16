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
		
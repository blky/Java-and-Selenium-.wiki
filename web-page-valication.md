### isDisplay()
    	String baseURL="http://www.makemytrip.com/flights";
		WebDriver driver = new FirefoxDriver ();
		driver.get(baseURL);
		System.out.println("before click on the multi city radion button");
		System.out.println(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed());
		
		driver.findElement(By.xpath(".//*[@id='multi_city_button']/span")).click();		
		System.out.println("after click on the multi city radion button");
		System.out.println(driver.findElement(By.xpath(".//*[@id='return_date_sec']")).isDisplayed());
		

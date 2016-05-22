### frame 
    
### get source code of the page 
easier to find out if a page is using frame , by search keywords iframe or frameset

    	System.out.println(driver.getPageSource());

    

#### switch to another window if click into new tab /window
   		// TODO Auto-generated method stub
		WebDriver driver = new FirefoxDriver();
		driver.get("https://accounts.google.com/SignUp");
		System.out.println(driver.getTitle());
		
		driver.findElement(By.cssSelector(".why-information>a")).click();
		Set<String> ids = driver.getWindowHandles();
		Iterator<String> it = ids.iterator();
		String parentID = it.next();
		String childID = it.next();		 
		driver.switchTo().window(childID);				
		System.out.println(driver.getTitle());
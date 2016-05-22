### action class and mouseMoveto
     	WebDriver driver = new FirefoxDriver();
		driver.get("http://www.amazon.com/");
		Actions action1 = new Actions (driver);
 		WebElement toElement1 = driver.findElement(By.xpath(".//*[@id='nav-link-shopall']/span[2]")) ;
 		action1.moveToElement(toElement1).build().perform();	
 		action1.moveToElement(toElement1).contextClick().click().build().perform();
 		
		
		WebElement toElement2 = driver.findElement(By.xpath(".//*[@id='twotabsearchtextbox']"));	
		//action1.moveToElement(toElement2).contextClick().click();
		action1.moveToElement(toElement2).keyDown(Keys.SHIFT).sendKeys("small letter ").build().perform();
		
		action1.keyDown(Keys.SHIFT).moveToElement(toElement2).sendKeys("smallletters").build().perform();
		
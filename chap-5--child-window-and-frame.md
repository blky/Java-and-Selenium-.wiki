###conditional wait 
    		WebDriver driver = new FirefoxDriver();
		driver.get("https://fantasycricket.dream11.com/"); 
		
		By myBy = By.xpath(".//*[@id='m_txtEmailId']");
		WebDriverWait wdw = new WebDriverWait(driver,5);
		wdw.until(ExpectedConditions.visibilityOfElementLocated(myBy));\
		driver.findElement(myBy);
		

### dynamic frame handling 
    
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		WebDriver driver = new FirefoxDriver();
		//driver.get("https://fantasycricket.dream11.com/");
		driver.get("https://netbanking.hdfcbank.com/netbanking/");
		By myBy = By.xpath(".//input[@class='input_password']");
		
		int iframeID = findElementInFrame(driver, myBy ) ;	
		
		if (iframeID == -1) {
			System.out.println("not found ");
		}  else {
			driver.switchTo().frame(iframeID);
			System.out.println( " found is frame, and isdisplay () is " + driver.findElement(myBy).isDisplayed());
			driver.findElement(myBy).sendKeys(" test test " );
		}
		
	}

	public static int findElementInFrame(WebDriver driver, By by) {
		
		int fi = -1;
		int count=  driver.findElements(By.tagName("frame")).size();		
		System.out.println("total frame size " + count);
		for (  int i = 0 ; i <  count ; i++) {
			driver.switchTo().frame(i);
			System.out.println("search in ..." + i);
			if ( driver.findElements(by).size() > 0 ) {
				System.out.println("found it in frame" + i);	
				fi =i;
				break;				
			}else {
				System.out.println("keep looking");
			}
			
		}
		driver.switchTo().defaultContent();		
		return fi;
		
				
	}
### frame 
    		WebDriver driver = new FirefoxDriver ();
		driver.get("https://netbanking.hdfcbank.com/netbanking/");
		
		//System.out.println(driver.getPageSource());
		
		driver.switchTo().frame(1);
	    driver.findElement(By.className("input_password")).sendKeys("test test ");;
		//driver.findElement(By.xpath("//*[contains(@class, 'input_password')]")).sendKeys("testsetset ");
		
		driver.switchTo().frame("login_page");
		//driver.findElement(By.name("fldLoginUserId")).sendKeys("nice code by IDE");
		driver.findElement(By.xpath("//input [@name='fldLoginUserId']")).sendKeys("testtest");
	
  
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
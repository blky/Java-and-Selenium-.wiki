### java exception handle conditions
   public static void main(String[] args) {
		// TODO Auto-generated method stub
		WebDriver driver = new FirefoxDriver();
		driver.get("https://fantasycricket.dream11.com/"); 
		
		
		driver.findElement(By.xpath(".//*[@id='m_rtxtEmail1']")).sendKeys("aa");
		
		By myBy = By.xpath(".//*[@id='m_frmRegister']/div[1]/ul/li[2]/pERR");
		
//		WebDriverWait wdw = new WebDriverWait(driver,5);
//		wdw.until(ExpectedConditions.visibilityOfElementLocated(myBy)); 
//		driver.findElement(myBy).click();
	
		try {
			driver.findElement(myBy).click();
			System.out.println("found and click");
			
		} catch (Exception e) {
			System.out.println("not showed");
		}
	}


###conditional wait 
    		WebDriver driver = new FirefoxDriver();
		driver.get("https://fantasycricket.dream11.com/"); 
		
		By myBy = By.xpath(".//*[@id='m_txtEmailId']");
		WebDriverWait wdw = new WebDriverWait(driver,5);
		wdw.until(ExpectedConditions.visibilityOfElementLocated(myBy));\
		driver.findElement(myBy);
		

### dynamic link 

    	public static void main(String[] args) {
		// TODO Auto-generated method stub
		WebDriver driver = new FirefoxDriver();
		driver.get("http://www.ebay.com");
		WebElement footer =  driver.findElement(By.xpath(".//*[@id='glbfooter']")) ;
		System.out.println("how many links in the footer section ");
		System.out.println(footer.findElements(By.tagName("a")).size() );
		
		System.out.println("in column 2. all links here");
		
		WebElement col2 =  footer.findElement(By.xpath(".//*[@id='gf-BIG']/table/tbody/tr/td[2]/ul"));
		
		int linksNum = col2.findElements(By.tagName("a")).size();
		
		for ( int i  = 1; i < linksNum ; i ++) {
			//System.out.println(col2.findElements(By.tagName("a")).get(i).getText());
			 
			String linkContent = col2.findElements(By.tagName("a")).get(i).getText();
			 
			if (linkContent.contains("Site map")) {
				System.out.println("get to the site map link");
				col2.findElements(By.tagName("a")).get(i).click();
				System.out.println(driver.getTitle());
			}
		
		}
		
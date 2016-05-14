String baseURL = "http://spicejet.com" ;
WebDriver driver = new FirefoxDriver();
driver.get(baseURL);

##check box 
    	 if (driver.findElement(By.xpath(".//*[@id='ctl00_mainContent_chk_IndArm']")).isSelected()  == false ) {
			 driver.findElement(By.xpath(".//*[@id='ctl00_mainContent_chk_IndArm']")).click() ;
		 }
		
		 System.out.println(driver.findElement(By.xpath(".//*[@id='ctl00_mainContent_chk_IndArm']")).isSelected());
		 

## drop down class, for static drop down 
    	Select dropdown = new Select(driver.findElement(By.xpath(".//*[@id='ctl00_mainContent_ddl_Adult']")));
		dropdown.selectByValue("5");
		dropdown.selectByVisibleText("8 Adults");

## web driver for all browsers:
 
 		WebDriver driver = new FirefoxDriver();
		driver.get(baseURL );  
		System.setProperty("webdriver.chrome.driver","C:\\Users\\pzheng\\eclipse\\java-mars\\eclipse\\chromedriver.exe");
		WebDriver driver2 = new ChromeDriver();
		driver2.get(baseURL);
		
		System.setProperty("webdriver.ie.driver", "C:\\selenium\\IEDriverServer_x64_2.53.0\\IEDriverServer.exe");
		WebDriver driver = new InternetExplorerDriver();
		driver.get(baseURL);

## select by  ..
   			  driver.get(baseUrl + "/Account/login.aspx");
			  driver.findElement(By.id("Login1_UserName")).sendKeys("csm33");
			  driver.findElement( By.id("Login1_Password")).sendKeys("P@ssword11");
			  driver.findElement(By.className("dxbButton")).click();
			  
			  Select select = new Select(driver.findElement(By.id("ctl00_ContentPlaceHolder1_ProjectDDL"))); 
			  select.selectByVisibleText("M14-115");
			  

## identify with specified identifier with xpath - dynamic select 
    		WebDriver driver = new FirefoxDriver();
		driver.get(baseURL);
		driver.findElement(By.xpath(".//*[@id='ctl00_mainContent_ddl_originStation1_CTXTaction']")).click();
		driver.findElement(By.xpath("//a[@value='GOI']")).click();
		
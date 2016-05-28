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
		
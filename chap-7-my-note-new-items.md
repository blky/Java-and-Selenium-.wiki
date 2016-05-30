### this is my item 1 
    	public static void main(String[] args) {
		// TODO Auto-generated method stub
		WebDriver driver = new FirefoxDriver();
		driver.get("https://fantasycricket.dream11.com/"); 
		
		
		driver.findElement(By.xpath(".//*[@id='m_rtxtEmail1']")).sendKeys("aa");
		
		By myBy = By.xpath(".//*[@id='m_frmRegister']/div[1]/ul/li[2]/pERR");
		
 
	
		try {
			driver.findElement(myBy).click();
			System.out.println("found and click");
			
		} catch (Exception e) {
			System.out.println("not showed");
		}
	}

}
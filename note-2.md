### work on java alert
    	 	String baseURL =  "http://www.tizag.com/javascriptT/javascriptalert.php" ;
		 WebDriver driver = new FirefoxDriver();
			driver.get(baseURL);
			driver.findElement(By.xpath("html/body/table[3]/tbody/tr[1]/td[2]/table/tbody/tr/td/div[4]/form/input")).click(); 
			
			//driver.switchTo().alert().accept();
			String text = driver.switchTo().alert().getText();
			
			System.out.println(text);
			
			driver.switchTo().alert().sendKeys("test phrase");
			//driver.switchTo().alert().dismiss();
	}

### radio button in  deepth 
    		int count =  driver.findElements(By.xpath("//input[@type='radio' and @name='group1' ] ")).size() ;
		
		for ( int i=0; i< count; i++) {
			//driver.findElements(By.xpath("//input[@type='radio' and @name='group1' ] ")).get(1).click();
			String text =driver.findElements(By.xpath("//input[@name='group1' ] ")).get(i).getAttribute("value");
			System.out.println(text);
			if (text.equals("Cheese")) {
				System.out.println("match");
				driver.findElements(By.xpath("//input[ @name='group1' ] ")).get(i).click();
			}
		}
	 

### radio button size and click
also using two attributes for xpath 
   
		int count =  driver.findElements(By.xpath("//input[@type='radio' and @name='group1' ] ")).size() ;
		
		for ( int i=0; i< count; i++) {
			driver.findElements(By.xpath("//input[@type='radio' and @name='group1' ] ")).get(1).click();
		}
	 
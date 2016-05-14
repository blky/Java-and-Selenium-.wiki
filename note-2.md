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
	 
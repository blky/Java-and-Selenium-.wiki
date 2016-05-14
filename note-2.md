### radio button 
also using two attributes for xpath 
   
		int count =  driver.findElements(By.xpath("//input[@type='radio' and @name='group1' ] ")).size() ;
		
		for ( int i=0; i< count; i++) {
			driver.findElements(By.xpath("//input[@type='radio' and @name='group1' ] ")).get(1).click();
		}
	 
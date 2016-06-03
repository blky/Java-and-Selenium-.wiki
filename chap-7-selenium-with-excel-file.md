 [link](http://www.guru99.com/all-about-excel-in-selenium-poi-jxl.html)

access excel via jxl
    public class MySheet {
 
	
	public void readExcel() throws BiffException, IOException {
		String FilePath = "C:\\Users\\pzheng\\workspace\\Selenium.Dynamic\\test.pz.xls";
		FileInputStream fs = new FileInputStream(FilePath);
		Workbook wb = Workbook.getWorkbook(fs);

		// TO get the access to the sheet
		Sheet sh = wb.getSheet("Input"); 
		for (int row = 0; row < sh.getRows() ; row ++) {
			for ( int col = 0 ; col < sh.getColumns(); col ++ ) {
				System.out.print(sh.getCell(col, row).getContents() + "\t") ;
			}
			System.out.println();
		} 
		
		
	}

	public static void main(String args[]) throws BiffException, IOException {
		MySheet DT = new MySheet();
		DT.readExcel();
	}
}
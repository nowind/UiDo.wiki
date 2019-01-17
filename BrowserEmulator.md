该类中的方法分成大类：
  * 原dagger的操作方法
  * 新增的用户操作方法
  * 新增派发到周边的方法
  * 表示流程顺序的方法
除了派发到周边和end方法外，其他的方法都返回this

1. 2个实用的滚屏函数
``` java
        public BrowserEmulator scrollPageButtom()
	{
		getBrowserCore().executeScript("window.scrollTo(0,document.body.scrollHeight)");
		pause(500);
		return log("window scroll  page To Buttom");
	}
	public BrowserEmulator scrollPage()
	{
		getBrowserCore().executeScript("window.scrollTo(0,window.screen.height)");
		pause(500);
		return log("window scroll  one page down");
	}
```

2. 显式超时等待 （隐式超时等待一般较长，用于可忍受的较长等待，显式等待则要处理比较急迫的情况）
``` java
public BrowserEmulator wait4path(String path,long time)
	{
		new WebDriverWait(this.getBrowserCore(), time)
			.until(new ExpectedCondition<WebElement>() {
	            @Override
	            public WebElement apply(WebDriver d) {
	            	if(path.startsWith(".")||path.startsWith("#"))return d.findElement(By.cssSelector(path));
	        		if(path.startsWith("//"))return d.findElement(By.xpath(path));
	        		else return d.findElement(By.cssSelector(path));
	            }
	        });
		return this;
	}
``` 
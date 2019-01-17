## 整体说明
   按照需求，将 BrowserEmulator 进行增强，在Dagger中他是一个webdriver的代理，对外提供具体webdriver实现上不方便的地方，在本项目中,它作为所有周边的派发器，完成切换，支持派发的线程单例包括:
   * db 数据库操作方法集合，支持直接用sql语句操作数据库
   * action 是一些业务内
## 各类说明
   * BrowserEmulator增强
   * Action行为集合
   * Assertion Ui断言
   * CapAssert 底层断言（断言增加截图/云端记录）
   * DBHelper 数据库操作
   * UiContext 线程上下文
   * RemoteLog 云端记录实现
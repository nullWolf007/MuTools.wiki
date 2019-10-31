## 前言
* 整理了常用的工具类

## MuToast
* 对Toast进行了二次封装
### 基本使用使用
```java
MuToast.info("ceshi");
```
提供了四种方法:
* info()
* success()
* error()
* warning()
### 特殊使用
```java
MuToast.Config.getInstance().allowQueue(flase).apply();
```
* 可以通过MuToast.Config来进行一些属性的设定，设定完成之后需要apply()才能生效
```java
MuToast.custom(...);
```
* 如需额外属性色黄之，如图标样式等，可使用custom方法，传入参数去完成
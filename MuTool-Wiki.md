## 前言
* 整理了常用的工具类

## 一、MuToast
* 对Toast进行了二次封装
### 1.基本使用
```java
MuToast.info("ceshi");
```
提供了四种方法:
* info()
* success()
* error()
* warning()
### 2.特殊使用
```java
MuToast.Config.getInstance().allowQueue(flase).apply();
```
* 可以通过MuToast.Config来进行一些属性的设定，设定完成之后需要apply()才能生效
```java
MuToast.custom(...);
```
* 如需额外属性色黄之，如图标样式等，可使用custom方法，传入参数去完成

## 二、MuSP
* 对SharedPreferences进行封装
### 1.基本使用
```java
MuSP.putString(this, "avatar", "name", "nullWolf");//写入数据
MuSP.getString(this, "avatar", "name", "");//读数据
MuSP.clearPreferenceByNameAndKey(this, "avatar", "name");//清空指定xml的key值
MuSP.clearPreferenceByName(this, "avatar");//清空整个指定的xml
```
* putString()
* getString()
* putInt()
* getInt()
* putLong()
* getLong()
* putFloat()
* getFloat()
* putBoolean()
* getBoolean()
* clearPreferenceByNameAndKey()
* clearPreferenceByName()
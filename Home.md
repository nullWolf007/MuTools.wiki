- <!-- TOC -->
  - [ 前言](#前言)
  - [ 一、MuToast](#一MuToast)
    - [ 1.基本使用](#1基本使用)
    - [ 2.特殊使用](#2特殊使用)
  - [ 二、MuSP](#二MuSP)
    - [ 1.基本使用](#1基本使用)
  - [ 三、MuActivityTool](#三MuActivityTool)
    - [ 1.基本使用](#1基本使用)
  - [ 四、MuPermissionsTool](#四MuPermissionsTool)
    - [ 1.基本使用](#1基本使用)
  <!-- /TOC -->
[TOC]

## 前言

* **如需查看详细的函数文档，[点击进入](https://github.com/nullWolf007/projectApi)，下载MuTool即可查看详细api文档**

* 整理了常用的工具类

## 一、MuToast
* 对Toast进行了二次封装
### 1.基本使用
```java
MuToast.info("ceshi");//消息toast
MuToast.success("ceshi");//成功toast
MuToast.error("ceshi");//错误toast
MuToast.warning("ceshi");//警告toast
```
### 2.特殊使用
```java
MuToast.Config.getInstance().allowQueue(flase).apply();
```
* 可以通过MuToast.Config来进行一些属性的设定，设定完成之后需要apply()才能生效
```java
MuToast.custom(...);
```
* 如需额外属性设置，如图标样式等，可使用custom方法，传入参数去完成

## 二、MuSP
* 对SharedPreferences进行封装
### 1.基本使用
```java
MuSP.putString(this, "avatar", "name", "nullWolf");//写入数据
MuSP.getString(this, "avatar", "name", "");//读数据
MuSP.clearPreferenceByNameAndKey(this, "avatar", "name");//清空指定xml的key值
MuSP.clearPreferenceByName(this, "avatar");//清空整个指定的xml
```
## 三、MuActivityTool

* 对Activity进行封装

### 1.基本使用

```java
MuActivityTool.addActivity(this,getClass());//添加Activity
MuActivityTool.removeActivity(this);//移除activity
MuActivityTool.finishActivity(this);//移除activity并且finsih当前页面
```

## 四、MuPermissionsTool

* 对Permissions权限进行封装

### 1.基本使用

```java
 	public static String[] STORAGE_PERMISSIONS = {Manifest.permission.WRITE_EXTERNAL_STORAGE,
            Manifest.permission.RECORD_AUDIO};//需要的权限
	public static int REQUEST_CODE = 233;//requestCode的值

	@Override
    protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == REQUEST_CODE) {//进入设置 之后返回的处理
            permissionsDeal();
        }
    }

    public void permissionsDeal() {
        MuPermissionsTool.requestPermission(this, REQUEST_CODE, new MuPermissionsTool.PermissionListener() {
            @Override
            public void onPermissionSucceed(int requestCode, List<String> grantedList) {
               //权限申请成功 可跳转
            }

            @Override
            public void onPermissionFailed(int requestCode, List<String> deniedList) {
                //权限申请失败 需要再次请求 并相应弹出对话框
                String[] strings = new String[deniedList.size()];
                deniedList.toArray(strings);
                MuPermissionsTool.requestRationalePermission(SplashActivity.this, this, strings);
            }

            @Override
            public void onPermissionsDialogCancel() {
                //对话框取消的处理
                SplashActivity.this.finish();
            }
        }, STORAGE_PERMISSIONS);
    }
```

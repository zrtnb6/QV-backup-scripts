  # QV数据备份批处理脚本

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

## 简介
这是一个用于备份QQ、微信及企业微信数据的Windows批处理脚本，使用7-Zip压缩备份数据目录。  
脚本会检测7-Zip是否已安装（且在环境变量中），并根据用户选择备份指定数据。支持多选(使用空格分隔选项)和一键备份全部。

## 版本说明
- `数据备份v1.bat`的备份路径为QQ备份\备份YYYYMMDDHHMM.zip，同时删除旧备份
- `数据备份v2.bat`的备份路径为QQ备份\备份YYYYMMDDHHMM\备份YYYYMMDDHHMM.zip，同时保留旧备份
- 请根据习惯任选v1和v2其一即可

## 功能介绍
- 检测7-Zip是否安装  
- 支持备份QQ数据、微信数据、企业微信数据  
- 自动创建备份目录，备份文件以时间命名  
- 备份文件分卷压缩（4GB大小分卷）  
- 将脚本放置在云盘的同步文件夹内，即可实现自动云备份

## 使用说明
1. 请确保已安装7-Zip，并已将`7z.exe`加入系统环境变量PATH。  

   7-Zip官方下载地址：https://www.7-zip.org/

   添加系统环境变量教程：http://baidu.physton.com/?q=%E6%80%8E%E4%B9%88%E6%8A%8A7zip%E6%B7%BB%E5%8A%A0%E5%88%B0windows%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F

3. 备份前请关闭QQ、微信及企业微信客户端，避免文件占用导致备份失败。  

4. 如果你的数据存放在默认路径以外的位置，可以修改脚本中的路径变量：  
   ```bat
   set QQdata=你的数据存放位置
   set WeChatdata=你的数据存放位置
   set QYWXdata=你的数据存放位置

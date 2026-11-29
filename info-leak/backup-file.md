# [ACTF 2020 新生赛] BackupFile

## 一、题目概述

页面只有一句提示 `Try to find out source file!`，没有任何表单或可见源码。
## 二、漏洞原理

### 1. 备份文件泄露的成因

开发或运维过程中常把源文件另存为备份（手动复制、编辑器临时文件、打包压缩包等），若这些文件残留在 Web 可访问目录且未被删除，攻击者可直接下载到后端源码，绕过前端界面直接审计逻辑漏洞。

### 2. 常见备份文件名与后缀

**单文件备份**（给原文件加后缀，比如 index.phpxxx） 

后缀：.bak、.swp、.swo、.swn、~、.old、.txt、.save    
例子：index.php.bak、.index.php.swp、index.php~ 
**整站打包备份**（文件名 + 压缩后缀） 

基础名：`www`、`back`、`backup`、`temp`、`wwwroot`、`web`、`website`  
带点形式：`.www`、`.back`、`.backup`、`.temp`、`.wwwroot`、`.web`、`.website`  
压缩后缀：`.zip`、`.tar`、`.tar.gz`、`.rar`   
示例：`www.zip`、`backup.tar.gz`、`website.rar`

**版本控制 & 特殊敏感文件**   
.git/ 、.svn/ ：版本管理目录，能拉完整源码    
.bash_history：命令历史记录

### 3. PHP 弱类型松散比较规则

`==`（松散相等）只比较值、不比较类型；`===`（严格相等）会先比较类型。当**数字与字符串比较**时，字符串会被转换为整数再比较：

- 字符串以合法数字开头时，取开头的数字部分，后面的非数字字符直接截断丢弃；
- 字符串不以数字开头时，转为 `0`；
- 例如 `123 == "123ffwsf..."` 为真，因为右侧字符串转整数后就是 `123`。

## 三、复现步骤

### 1. 探测备份文件

可以使用上面的方法遍历尝试，也可以使用dirsearch
如下：
```
Extensions: php, asp, aspx, jsp, html, htm | HTTP method: GET | Threads: 25 | Wordlist size: 12295

Target: http://c764daf53850f107b8da7070.http-ctf2.dasctf.com/

[17:00:32] Scanning:
[17:01:42] 200 -    6KB - /favicon.ico
[17:01:43] 200 -     0B - /flag.php
[17:01:47] 200 -     2B - /health
[17:01:51] 200 -   347B - /index.php.bak
[17:01:59] 200 -     9B - /manager/jmxproxy/?get=BEANNAME&att=MYATTRIBUTE&key=MYKEY

Task Completed
```

### 2. 审计备份源码

下载后用记事本/编辑器打开 `index.php.bak`，源码如下：

```php
<?php
include_once "flag.php";

if(isset($_GET['key'])) {
    $key = $_GET['key'];
    if(!is_numeric($key)) {
        exit("Just num!");
    }
    $key = intval($key);
    $str = "123ffwsfwefwf24r2f32ir23jrw923rskfjwtsw54w3";
    if($key == $str) {
        echo $flag;
    }
}
else {
    echo "Try to find out source file!";
}


```

逻辑分析：

1. `key` 必须是数字（`is_numeric` 校验），否则退出；
2. `$key` 经 `intval()` 转成整数；
3. 用 `==` 与字符串 `$str` 比较，相等则输出 `$flag`。

### 3. 绕过弱类型比较

`$str = "123ffwsf..."` 以数字 `123` 开头，松散比较时转整数结果为 `123`。因此只要让 `$key` 的整数值为 `123` 即可：

```text
/?key=123
```

页面输出CTF2{97e16949-13d2-4891-8156-5086774c2df0}。


## 四、防御与总结

### 漏洞成因

- 备份/临时文件残留在 Web 可访问目录，未被清理或禁止访问；
- 业务代码使用 `==` 松散比较，且比较参与方类型不一致（整数 vs 字符串），存在类型转换绕过；
- 敏感逻辑（flag）依赖一个可被弱类型绕过的比较条件。

### 修复建议

1. **清理线上备份**：部署后删除 `.bak`、`.swp`、压缩包、`.git/.svn` 等非发布文件，Web 服务器配置禁止访问备份与版本控制目录；
2. **使用严格比较**：判断相等用 `===`，先比较类型再比较值；
3. **避免类型混淆比较**：对需要精确匹配的值（如令牌、验证码）使用常量时间比较或哈希比较；
4. **源码不外泄**：后端源码、配置文件不放入 Web 可下载目录。

### 关键收获

- 页面无源码、提示"找源文件/备份"时，优先按 `.bak/.swp/~` 和整站压缩包两类字典爆破；也可以使用工具
- 审计 PHP 比较逻辑时先分清 `==` 与 `===`，留意数字与字符串、`0e` 科学计数法、`0x` 十六进制、布尔值等弱类型陷阱；
- 字符串转整数只取开头数字部分，后面的字母会被截断；
- 备份文件泄露本身不直接造成危害，但会把后端逻辑暴露给攻击者，是后续代码审计和漏洞利用的起点。

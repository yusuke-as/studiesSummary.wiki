## java
<https://github.com/yusuke-as/503javalessons>
* abstract→extends,interface→implements
* 日付 Date型をSimpleDateFormat,Calendar型
* fis,fos 
* list→add,size,get,remove,set,clear HashMap(LinkedMap)→key,value

## jsp
<https://github.com/yusuke-as/ejword>

## sql
```sql
create database app default character set utf8;
drop database if exists app;
create table members(
    id int primary key auto_increment,name varchar(30),depart varchar(20) default '無',age int,updated date);
trancate table members;
incert into members(name,age) values('test',20);
select name,age/*as '年'*/ from members where age>=20 or updated <='?-?' or name IN('田中') or name not like '%田%'
    order by age desc limit 3 offset 1 group by depart having avg(age)>30;
update members set depart='人事部',age=age+1 where name='田中';
delete from members where id=3;
```
## html/css/js
<https://github.com/yusuke-as/jsLesson/tree/master/trump> <br>
<https://github.com/yusuke-as/jsLesson/tree/master/ninenine>

## cs
<https://github.com/yusuke-as/c-Lesson>


## unity
Ray:<https://github.com/yusuke-as/RayLesson/tree/master/Assets> <br>
CandyDozer:<https://github.com/yusuke-as/unityCandyDozer/tree/master/Assets> <br>
NejikoRun:<https://github.com/yusuke-as/unityNejikoRun/tree/master/Assets>


## Json
<https://github.com/yusuke-as/HttpCon-jsonAPI-> <br>
<https://github.com/yusuke-as/HttpCon-catch-API-in-jsp-> <br>
<https://github.com/yusuke-as/HttpCon-use-jsonAPI-at-unity-/blob/master/Assets/Calc.cs>
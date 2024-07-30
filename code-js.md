##  trim 
برای حذف  فاصله ها 
> `let new = "".trim`

***

## setTimeout
> `setTimeout(function){code},time`

***
# on
 وقتی میخایم واکنشی  در صفحه رخ بده
### scoroll

> زمانی که صفحه بالا پایین میشود
### scorollto()
`window.scrollto (500,0);`
> با زدن این دکمه به مکان مشخص شده میریم
### blur
### focus
### mousemove
> زمانی که موس روی  شکل حرکت میکند

### click()




### load()
 زمانی که کامل صفحه لود میشه
برای ست کردن بر روی بادی از window استفاده  میشه



### keydown()
> این ایونت یک نوبت بعد تر استفاده میشود 
inlength.addEventListener("keydown",function(){ console.log(i++);}) /// 0
inlength.addEventListener("keyup",function(){ console.log(i++);}) /// 1
 

### keypress()



### keyup()



### ContextMenu()
> برای دستور کلیک راست روی صفحه



### DOMContentLoaded()
> فقط html لود میشه 
### select 
> اگر کاربر قسمتی از متن را سلکت کند فعال میشود 
نکته فقط برای inpit و textarea قابل استفاده است

***


## classList
> وقتی میخایم کلاسی به حذف یا اضافه کنیم
### add
> کلسی اضافه میکنه 
`(let).classlist.add("nameclass")`
### remove
> کلسی حذف میکنه
`(let).classList.remove("myStyle");`
### Toggle 
> میتونه کلسی اضافه و اگر وج.ئ دارد حذف کنه
`document.getElementById("myDIV").classList.toggle("myStyle");`

***

## className
> برای اضافه کردن یک کلس 
دریافت اسم کلس استفاده میشه

***
## setInterval() 
> انجام کاری بعد از گذشت مدتی
`setInterval(function () {element.innerHTML += "Hello"}, 1000)`

***







# event
## addEventListener
## removeEventListener

***
# parent
## parentElement
## parentNode
## nextElementSibling
## nextSibling
## previousElementSibling
## previousSibling
## childElementCount
## lastChild
## lastElementChild
## firstChild
## firstElementChild
# for
## forEach
> array.forEach(function(){})

***

# aooend 
> اضافه کردن متغیریبه متغیر دیگر
`let div = document.createElement("div");
let p = document.createElement("p");
div.append(p);

console.log(div.childNodes); // NodeList [ <p> ]
`

***
## target
> اگه ایونت خالی  لاگ بگیریم اطلاعات منطقه که کلیک کردیم به ما میدهد 
با تارگت اطلاعات  کدی که رو کلیک کردیم به ما میدهد
Strona główna aplikacji podlega konfiguracji z poziomu panelu administratora.

Istnieją następujące sekcje:

* ```home:start```
* ```home:anonymous```
* ```home:user```

Dodatkowo widoczna jest stopka ```footer```.
# Kolumny

Możliwy jest układ kilkukolumnowy na stronie głównej, aby np. wyekspanować kilka zagadnień. 

Przykładowo:
![Przykładowy układ wielokolumnowy](http://cdn.files.jawne.info.pl/private_html/2015_07_2611906beecf74bae06caaff553962c3df4c85b3/Zaznaczenie_357.png)
Kod: 
```html
<div class="row">
	<div class="col-md-3 text-center">
		<i class="fa fa-check-square-o fa-5x"></i>
		<p>Lorem ipsum</p>
		<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ducimus quaerat veritatis, accusantium. Voluptatibus quos ducimus dolor quisquam nostrum, esse excepturi perferendis eaque porro impedit vitae velit, debitis ad, delectus consectetur!</p>
	</div>
	<div class="col-md-3 text-center">
		<i class="fa fa-book fa-5x"></i>
		<p>Lorem ipsum</p>
		<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ducimus quaerat veritatis, accusantium. Voluptatibus quos ducimus dolor quisquam nostrum, esse excepturi perferendis eaque porro impedit vitae velit, debitis ad, delectus consectetur!</p>
	</div>
	<div class="col-md-3 text-center">
		<i class="fa fa-binoculars fa-5x"></i>
		<p>Lorem ipsum</p>
		<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ducimus quaerat veritatis, accusantium. Voluptatibus quos ducimus dolor quisquam nostrum, esse excepturi perferendis eaque porro impedit vitae velit, debitis ad, delectus consectetur!</p>
	</div>
	<div class="col-md-3 text-center">
		<i class="fa fa-calendar fa-5x"></i>
		<p>Lorem ipsum</p>
		<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ducimus quaerat veritatis, accusantium. Voluptatibus quos ducimus dolor quisquam nostrum, esse excepturi perferendis eaque porro impedit vitae velit, debitis ad, delectus consectetur!</p>
	</div>
</div>
```
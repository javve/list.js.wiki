**Why read this?** 
If you use list.js often and need filter functions but don't want to write a filter function every-time, this page is for you.

Background: I use a HTML templating engine (Rain TPL) and have 'object' templates. This is an object-oriented approach where there are many small 'object' templates and these objects are called as and when needed. Many objects give shape to a webpage or an app or whatever.

One of my templates is for list.js. Including this template-object, given certain parameters, invokes and instantiates list.js.

Problem: **Have all-purpose (list.js) filter function for different kinds of lists without having to define a function each and every time**.

Solution: Dynamically create filters given a column, compare-operation and compare-value.


***

**Example**

Example of a list:
```HTML
<ul id="list-1" class="list" data-cols='["fname", "lname", "somecolumn"]' data-pag-items=25>
    <li><h3><span class="fname">Jack</span><span class="lname">Storm</span></h3>
        <p class="somecolumn">Some value</p>
    </li>
    <li><h3><span class="fname">Jack</span><span class="lname">Hill</span></h3>
        <p class="somecolumn">Some value</p>
    </li>
    <li><h3><span class="fname">Jane</span><span class="lname">Wonder</span></h3>
        <p class="somecolumn">Some value</p>
    </li>
    <li><h3><span class="fname">Jane</span><span class="lname">Calm</span></h3>
        <p class="somecolumn">Some value</p>
    </li>
    <li><h3><span class="fname">Lasse</span><span class="lname">Hvitved</span></h3>
        <p class="somecolumn">Some value</p>
    </li>
    <li><h3><span class="fname">Pranav</span><span class="lname">Kumar</span></h3>
        <p class="somecolumn">Some value</p>
    </li>
</ul>
```

Example of a filter list (A button drop-down with two filters):
```HTML
<div class="btn-group">
	<button type="button" class="btn btn-default dropdown-toggle padL20 padR20" data-toggle="dropdown" data-tooltip="Click to view filters" data-hasqtip="485" aria-describedby="qtip-485"><i class="fa fa-filter"></i> Filter</button>
	<ul class="dropdown-menu" role="menu">
		<li><a href="#" data-list-filter="enabled" data-list-filter-target="list-1" data-list-filter-remove="true">Show all</a></li>
		<li><a href="#" data-list-filter="enabled" data-list-filter-target="list-1" data-list-filter-column="fname" data-list-filter-compare="==" data-list-filter-value="jack">Show everything Jack</a></li>
		<li><a href="#" data-list-filter="enabled" data-list-filter-target="list-1" data-list-filter-column="fname" data-list-filter-compare="!=" data-list-filter-value="jack">Show everything other than Jack</a></li>
	</ul>
</div>
```

I use:

* data-list-filter
* data-list-filter-target
* data-list-filter-column
* data-list-filter-compare
* data-list-filter-value

Here is my JS declaration:

```javascript
var $J = jQuery.noConflict(); // For those wondering why $J was used
var listFilter = {};
$J('[data-listjs="enabled"]').each(function(){
	
	var options = {
		valueNames: JSON.parse($J(this).attr('data-cols')),
		page: $J(this).attr('data-pag-items'),
		plugins: [ ListPagination({}) ],
		indexAsync:true
	};
	
	var list	=	new List(this.id, options);
		
	$J('a[data-list-filter="enabled"][data-list-filter-target="'+this.id+'"]').click(function(){
		
		var self		=	$J(this);
		var remove 		=	self.attr('data-list-filter-remove');
		
		if (typeof remove!='undefined'){
			list.filter();
		}else{
			listFilter.column 		=	self.attr('data-list-filter-column');
			listFilter.compare 		=	self.attr('data-list-filter-compare');
			listFilter.value 		=	self.attr('data-list-filter-value');
			list.filter(function(item) {
				switch (listFilter.compare) {
					case '>':   return (item.values()[listFilter.column] > listFilter.value)?true:false;
					case '<':   return (item.values()[listFilter.column] < listFilter.value)?true:false;
					case '>=':  return (item.values()[listFilter.column] >= listFilter.value)?true:false;
					case '<=':  return (item.values()[listFilter.column] <= listFilter.value)?true:false;
					case '==':  return (item.values()[listFilter.column] == listFilter.value)?true:false;
					case '!=':  return (item.values()[listFilter.column] != listFilter.value)?true:false;
					case '===': return (item.values()[listFilter.column] === listFilter.value)?true:false;
					case '!==': return (item.values()[listFilter.column] !== listFilter.value)?true:false;
				};
			});
		}
	});
});

```

Result: 
* Filter 1 (show-all) shows everything
* Filter 2 (column 'fname' == 'jack') shows everything jack
* Filter 3 (column 'fname' != 'jack') shows everything not jack

I hope this was of help to you.
````
$(document).ready(function(){
	var height = $(window).height() - $('#header').height();
	if($('body').height() > $(window).height()){
		$('#footer').css({'position':'relative'});
		$('#container').css({'min-height':'auto'});
	}else if($('body').height() <= $(window).height()){
		$('#footer').css({'position':'absolute'});
		$('#container').css({'min-height':height});
	}
	$(window).resize(function(){
		var height = $(window).height() - $('#header').height();
		if($('body').height() > $(window).height()){
			$('#footer').css({'position':'relative'});
			$('#container').css({'min-height':'auto'});
		}else if($('body').height() <= $(window).height()){
			$('#footer').css({'position':'absolute'});
			$('#container').css({'min-height':height});
		}
	});
})
````

````
$(window).height();
var height = $(window).height();
$('body').css({'min-height':height});
$(window).resize(function(){
  $(window).height();
  var height = $(window).height();
  $('body').css({'min-height':height});
});
````
Welcome to the ppt wiki!

<script src="jquery.min.js"></script>
<script>
var w_w = $(window).width(); 	
$(".pic").css({"width": w_w});	
$(".allpic").css({"width": w_w * $(".pic").length, "height": $(".pic").height});
$(".nav-ppt").css({"height": $(".allpic").height()});	
	
	
var i = 0;
$(".c").eq(i).addClass("h").siblings(".c").removeClass("h");	
	
var set;
function ppt(){	
	set = setInterval(function(){
		if(i < $(".pic").length - 1){
			i++;
		} else {
			i = 0;
		}
		$(".allpic").stop(true).animate({"left": -i * w_w});
		$(".c").eq(i).addClass("h").siblings(".c").removeClass("h");	
	}, 1000);
}
	

$(window).resize(function(){
	w_w = $(window).width(); 
	$(".pic").css({"width": w_w});	
	$(".allpic").css({"width": w_w * $(".pic").length, "height": $(".pic").height});
	$(".nav-ppt").css({"height": $(".allpic").height()});	
		$(".allpic").css({"left": -i * w_w});		
})	
	
	ppt();
	
	$(".nav-ppt").mouseover(function(){
		clearInterval(set);
	});
	
	$(".nav-ppt").mouseleave(function(){
		ppt();
	})
	
	$(".c").mouseover(function(){
		i = $(this).index();
		$(".allpic").stop(true).animate({"left": -i * w_w});
		$(".c").eq(i).addClass("h").siblings(".c").removeClass("h");		
	})
</script>
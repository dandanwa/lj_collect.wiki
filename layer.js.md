* ```* ```//移动端弹窗

function layer(ops){
	
	var layerText=ops.layerText,
		autoClose=ops.autoClose,
		layerKind=ops.layerKind;
	
	var _html="";
	
	
	if(layerKind=="confirm"){
		_html='<div class="layer-table">'+
		    	'<div class="table-cell">'+
		    		'<div class="layer-con">'+
		    			'<div class="layer-text">'+layerText+'</div>'+
		    			'<div class="layer-btn">'+
		    				'<a href="javascript:;" class="confirm cancle-bnt">取消</a>'+
		    				'<a href="javascript:;" class="confirm confirm-bnt">确定</a>'+
		    			'</div>'+
		    		'</div>'+
		    	'</div>'+
		    '</div>';
	};
	
	if(layerKind=="alert"){
		_html='<div class="layer-table">'+
    	'<div class="table-cell">'+
    		'<div class="layer-con">'+
    			'<div class="layer-text">'+layerText+'</div>'+
    			'<div class="layer-btn">'+
    				'<a href="javascript:;" class="confirm-bnt">确定</a>'+
    			'</div>'+
    		'</div>'+
    	'</div>'+
    '</div>';
		
	};

	$("body").append(_html);
	stopScroll();
	/*生成弹窗*/	
	function closeLayer(){
		$("body .layer-table").fadeOut('slow',function(){
			$("body .layer-table").remove();
			ableScroll();
			if(ops.callback){
				ops.callback();
			}
		});
	};//关闭弹窗/有返回调用函数
	function closeLayer1(){
		$("body .layer-table").fadeOut('slow',function(){
			$("body .layer-table").remove();
			ableScroll();
		});
	};//关闭弹窗/无返回调用函数
	
	if(autoClose){
		setTimeout(function(){
			closeLayer1();
		},2000)
	};//自动关闭

	$("body").on("click",".layer-btn a.confirm-bnt",function(){
		closeLayer();
	});//点击确定按钮关闭
	$("body").on("click",".layer-btn a.cancle-bnt",function(){
		closeLayer1();
	});//点击确定按钮关闭
};

var mo=function(e){e.preventDefault();};

/***禁止滑动***/

function stopScroll(){

        document.body.style.overflow='hidden';  
      
        document.addEventListener("touchmove",mo,false);//禁止页面滑动

};


/***取消滑动限制***/

function ableScroll(){

        document.body.style.overflow='';//出现滚动条

        document.removeEventListener("touchmove",mo,false);  
      
};




//调用方法：
layer({

 	layerKind:'confirm',

 	layerText:'这是一个确认弹窗！',

 	autoClose:true,

 	callback:fun1

 });

 		
 function fun1(){

      alert(1);

 } ;


//样式：

.layer-table{

	position:fixed;

	left:0;

	top:0;

	z-index:999;

	width:100%;

	height:100%;

	background-color:rgba(0,0,0,0.5);

	display:table;

}

.layer-table .table-cell{

	display:table-cell;

	height:100%;

	vertical-align: middle;

}

.layer-table .layer-con{

	width:5.8rem;

	margin:-1rem auto 0;

	font-size:.26rem;

}

.layer-table .layer-text{

	padding:.5rem .3rem;

	background-color:#fff;

	border-radius:.2rem .2rem 0 0;

	color:#333;

	line-height:.4rem;

	border-bottom:1px #e6e6e6 solid;

}

.layer-table .layer-btn{

	background-color:#fff;

	border-radius:0 0 .2rem .2rem;

	overflow:hidden;

	height:.78rem;

	line-height:.78rem;

}

.layer-table .layer-btn a{

	float:left;

	color:#ff924a;

	width:100%;

	text-align:center;

	
}

.layer-table .layer-btn a.confirm{

	width:50%;

	box-sizing:border-box;

}

.layer-table .layer-btn a.confirm:first-child{

	border-right:1px #e6e6e6 solid;

}

